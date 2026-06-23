---
name: pattern-chain-of-responsibility
description: Use ao precisar processar uma requisição por uma sequência de handlers em que cada um decide tratá-la ou repassá-la adiante, sem que o emissor saiba quem vai atendê-la. Chain of Responsibility (Cadeia de Responsabilidade) é um padrão de projeto comportamental que encadeia objetos handlers, passando a requisição pela cadeia até que algum a processe.
---

# Cadeia de Responsabilidade / Chain of Responsibility (Comportamental)

## Explicação
Imagine um sistema de pedidos online onde só usuários autenticados podem criar pedidos, administradores têm acesso total, dados precisam ser validados, requisições repetidas devem ser barradas por um cache, e assim por diante. Conforme essas verificações vão sendo adicionadas, o código que trata a requisição vira um emaranhado de condicionais aninhadas, difícil de entender e duplicado em vários pontos do sistema.

A Cadeia de Responsabilidade sugere transformar cada verificação ou comportamento em um objeto independente chamado handler. Cada handler tem um único método para processar a requisição e um campo que referencia o próximo handler da cadeia. Ao receber uma requisição, o handler decide se a processa e/ou se a repassa adiante para o próximo elo.

Dessa forma a requisição "viaja" pela cadeia até que um handler a trate ou até o fim da cadeia. Um handler pode interromper o fluxo (por exemplo, barrando uma requisição inválida) ou deixar passar. A ordem dos handlers e a composição da cadeia podem ser montadas dinamicamente em tempo de execução.

A ideia central é desacoplar o emissor da requisição dos seus receptores: o emissor apenas dispara a requisição no início da cadeia, sem precisar saber qual handler — ou quantos — vão de fato tratá-la.

## Estrutura (o padrão)
Participantes:
1. **Handler (Manipulador)** — interface comum a todos os handlers concretos; declara o método de tratamento da requisição e, geralmente, um método para definir o próximo handler.
2. **BaseHandler (Manipulador Base)** — classe opcional que implementa o código comum: armazena a referência ao próximo handler e fornece o comportamento padrão de repassar a requisição.
3. **ConcreteHandler (Manipulador Concreto)** — contém o código real de processamento; decide se trata a requisição e se a repassa adiante.
4. **Client (Cliente)** — monta a cadeia (uma vez ou dinamicamente) e dispara a requisição no primeiro handler.

Como funciona: o cliente envia a requisição ao primeiro handler. Cada handler decide processá-la e/ou chamar o próximo handler. A requisição percorre a cadeia até ser tratada ou alcançar o fim.

## Quando aplicar
- Use quando o programa precisa processar diferentes tipos de requisições de várias maneiras, mas os tipos exatos e a sequência não são conhecidos de antemão.
- Use quando for essencial executar vários handlers em uma ordem específica, encadeando-os para que rodem na sequência desejada.
- Use quando o conjunto de handlers e sua ordem devem mudar em tempo de execução, permitindo adicionar, remover ou reordenar elos da cadeia dinamicamente.

## Prós e contras
**Prós:**
- Controle sobre a ordem de tratamento das requisições.
- Princípio da Responsabilidade Única: desacopla as classes que invocam operações das que as executam.
- Princípio Aberto/Fechado: novos handlers podem ser introduzidos sem quebrar o código cliente existente.

**Contras:**
- Algumas requisições podem ficar sem tratamento caso nenhum handler na cadeia as processe.

## Exemplo conceitual (TypeScript)
Demonstra os participantes genéricos do padrão: uma interface `Handler`, um `BaseHandler` que repassa a requisição, dois `ConcreteHandler` encadeados e um cliente que dispara a requisição no início da cadeia.

```typescript
// Handler: declara o método de tratamento e o de encadeamento.
interface Handler {
  setNext(handler: Handler): Handler;
  handle(request: string): string | null;
}

// BaseHandler: implementa o comportamento padrão de repassar adiante.
abstract class BaseHandler implements Handler {
  private next: Handler | null = null;

  public setNext(handler: Handler): Handler {
    this.next = handler;
    return handler; // permite encadear: a.setNext(b).setNext(c)
  }

  public handle(request: string): string | null {
    return this.next ? this.next.handle(request) : null;
  }
}

// ConcreteHandlers: decidem tratar ou repassar.
class HandlerA extends BaseHandler {
  public handle(request: string): string | null {
    if (request === 'A') return 'HandlerA tratou a requisição';
    return super.handle(request);
  }
}

class HandlerB extends BaseHandler {
  public handle(request: string): string | null {
    if (request === 'B') return 'HandlerB tratou a requisição';
    return super.handle(request);
  }
}

// Cliente: monta a cadeia e dispara no primeiro elo.
const a = new HandlerA();
const b = new HandlerB();
a.setNext(b);

console.log(a.handle('B')); // HandlerB tratou a requisição
console.log(a.handle('Z')); // null (ninguém tratou)
```

## Exemplo no mundo real (TypeScript)
Um pipeline de middlewares para tratar uma requisição HTTP: cada elo (autenticação, limite de taxa, validação) decide barrar a requisição ou repassá-la ao próximo.

```typescript
interface Request {
  user?: string;
  body: unknown;
}

abstract class Middleware {
  private next: Middleware | null = null;

  public linkWith(next: Middleware): Middleware {
    this.next = next;
    return next;
  }

  public check(req: Request): boolean {
    return this.next ? this.next.check(req) : true;
  }
}

class AuthMiddleware extends Middleware {
  public check(req: Request): boolean {
    if (!req.user) {
      console.log('Bloqueado: usuário não autenticado');
      return false;
    }
    return super.check(req);
  }
}

class ThrottlingMiddleware extends Middleware {
  constructor(private requestPerMinute: number, private count = 0) {
    super();
  }

  public check(req: Request): boolean {
    if (++this.count > this.requestPerMinute) {
      console.log('Bloqueado: limite de requisições excedido');
      return false;
    }
    return super.check(req);
  }
}

class ValidationMiddleware extends Middleware {
  public check(req: Request): boolean {
    if (!req.body) {
      console.log('Bloqueado: corpo da requisição vazio');
      return false;
    }
    return super.check(req);
  }
}

// Monta a cadeia: auth -> throttling -> validação.
const auth = new AuthMiddleware();
auth.linkWith(new ThrottlingMiddleware(60)).linkWith(new ValidationMiddleware());

auth.check({ user: 'ana', body: { ok: true } }); // passa por toda a cadeia
auth.check({ body: {} }); // Bloqueado: usuário não autenticado
```

## Relações com outros patterns
- Difere do **Decorator** porque, embora ambos usem composição recursiva, um handler da cadeia pode interromper o fluxo, enquanto decorators sempre executam todas as operações; além disso, handlers tratam requisições arbitrárias de forma independente.
- Costuma ser usado junto com **Composite**: a requisição de um componente filho pode subir pela hierarquia de pais, que funciona como uma cadeia.
- **Command** desacopla emissores de receptores de outra forma — encapsulando a requisição como objeto; já a Cadeia conecta receptores em sequência.
