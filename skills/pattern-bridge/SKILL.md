---
name: pattern-bridge
description: Use ao perceber que uma hierarquia de classes está explodindo combinatoriamente porque mistura duas dimensões independentes (por exemplo, tipo e plataforma). Bridge (Ponte) é um padrão de projeto estrutural que divide uma classe grande ou um conjunto de classes intimamente ligadas em duas hierarquias separadas — abstração e implementação — que podem evoluir independentemente.
---

# Ponte / Bridge (Estrutural)

## Explicação
Suponha que você tenha uma classe geométrica `Forma` com duas subclasses, `Círculo` e `Quadrado`. Agora você quer adicionar cores e cria as subclasses `CírculoVermelho`, `CírculoAzul`, `QuadradoVermelho` e `QuadradoAzul`. Ao adicionar uma nova forma e uma nova cor, o número de combinações cresce de forma exponencial. Adicionar um triângulo exige criar duas subclasses (uma por cor); adicionar uma nova cor exige criar três subclasses (uma por forma). O problema só piora.

Esse crescimento acontece porque tentamos estender a classe `Forma` em duas dimensões independentes: forma e cor. O Bridge resolve isso trocando a herança pela composição. A ideia é extrair uma das dimensões para uma hierarquia de classes separada, de modo que as classes originais referenciem um objeto da nova hierarquia, em vez de manter todo o estado e comportamento dentro de uma única classe.

Seguindo essa abordagem, podemos extrair o código relacionado a cor para sua própria classe, com duas subclasses (`Vermelho` e `Azul`). A classe `Forma` então ganha um campo de referência apontando para um objeto de cor e delega qualquer trabalho relacionado a cor a esse objeto. Essa referência funciona como uma ponte entre as classes `Forma` e `Cor`. A partir daí, adicionar novas cores não exige mexer na hierarquia de formas, e vice-versa.

A terminologia do padrão é importante: a **Abstração** é a camada de controle de alto nível que não faz o trabalho real, mas delega para a camada de **Implementação** (também chamada de plataforma). Não confunda com interfaces e classes abstratas da linguagem — a Abstração e a Implementação aqui são duas hierarquias distintas.

## Estrutura (o padrão)
Participantes:
1. **Abstração** — fornece lógica de controle de alto nível e mantém uma referência a um objeto de Implementação, ao qual delega o trabalho de baixo nível.
2. **Implementação (Implementor)** — interface comum a todas as implementações concretas; define operações primitivas que a Abstração usa.
3. **Implementações Concretas** — código específico de plataforma que implementa a interface de Implementação.
4. **Abstrações Refinadas** — variantes da lógica de controle; assim como a Abstração, trabalham com diferentes implementações através da interface geral.

Como funciona: o cliente cria uma Abstração e a vincula a uma Implementação Concreta; as chamadas do cliente vão para a Abstração, que delega as partes de baixo nível ao objeto de implementação. O cliente só interage com a Abstração.

## Quando aplicar
- Use o Bridge quando quiser dividir e organizar uma classe monolítica que possui diversas variantes de alguma funcionalidade (por exemplo, se a classe trabalha com vários servidores de banco de dados).
- Use o Bridge quando precisar estender uma classe em várias dimensões ortogonais (independentes).
- Use o Bridge quando precisar trocar implementações em tempo de execução.

## Prós e contras
**Prós:**
- Você pode criar classes e aplicações independentes de plataforma.
- O código cliente trabalha com abstrações de alto nível e não fica exposto aos detalhes de plataforma.
- Princípio Aberto/Fechado: você pode introduzir novas abstrações e implementações independentemente umas das outras.
- Princípio da Responsabilidade Única: você foca a lógica de alto nível na abstração e os detalhes de plataforma na implementação.

**Contras:**
- O código pode ficar mais complicado ao aplicar o padrão a uma classe altamente coesa.

## Exemplo conceitual (TypeScript)
O exemplo demonstra os participantes do padrão: uma `Abstraction` que delega o trabalho de baixo nível a um `Implementation`, permitindo que as duas hierarquias evoluam de forma independente.

```typescript
// Implementation: interface comum às implementações concretas (plataforma).
interface Implementation {
  operationImpl(): string;
}

class ConcreteImplementationA implements Implementation {
  operationImpl(): string {
    return "ConcreteImplementationA";
  }
}

class ConcreteImplementationB implements Implementation {
  operationImpl(): string {
    return "ConcreteImplementationB";
  }
}

// Abstraction: controle de alto nível que delega à implementação.
class Abstraction {
  constructor(protected implementation: Implementation) {}

  operation(): string {
    return `Abstraction sobre: ${this.implementation.operationImpl()}`;
  }
}

// Abstração refinada: estende o controle sem tocar na implementação.
class ExtendedAbstraction extends Abstraction {
  override operation(): string {
    return `ExtendedAbstraction sobre: ${this.implementation.operationImpl()}`;
  }
}

const ab = new Abstraction(new ConcreteImplementationA());
console.log(ab.operation());
const ext = new ExtendedAbstraction(new ConcreteImplementationB());
console.log(ext.operation());
```

## Exemplo no mundo real (TypeScript)
Um sistema de notificações tem duas dimensões independentes: o tipo de mensagem (alerta, urgente) e o canal de envio (e-mail, SMS). O Bridge separa essas hierarquias.

```typescript
// Implementação: o canal de envio (plataforma de baixo nível).
interface MessageSender {
  send(text: string): void;
}

class EmailSender implements MessageSender {
  send(text: string): void {
    console.log(`E-mail enviado: ${text}`);
  }
}

class SmsSender implements MessageSender {
  send(text: string): void {
    console.log(`SMS enviado: ${text}`);
  }
}

// Abstração: o tipo de notificação (controle de alto nível).
abstract class Notification {
  constructor(protected sender: MessageSender) {}
  abstract notify(message: string): void;
}

class AlertNotification extends Notification {
  notify(message: string): void {
    this.sender.send(`[Alerta] ${message}`);
  }
}

class UrgentNotification extends Notification {
  notify(message: string): void {
    this.sender.send(`[URGENTE!!!] ${message}`);
  }
}

// Qualquer tipo combina livremente com qualquer canal.
new AlertNotification(new EmailSender()).notify("Servidor reiniciado");
new UrgentNotification(new SmsSender()).notify("Falha crítica no banco");
```

## Relações com outros patterns
- O **Bridge** costuma ser projetado antecipadamente, permitindo desenvolver partes de uma aplicação de forma independente; o **Adapter** é geralmente usado com sistemas existentes para fazê-los colaborar.
- O **Bridge**, o **State**, o **Strategy** (e até certo ponto o **Adapter**) têm estruturas muito parecidas, todas baseadas em composição e delegação a outros objetos, mas resolvem problemas diferentes.
- Você pode combinar o **Abstract Factory** com o **Bridge** quando algumas abstrações só funcionam com certas implementações: a fábrica encapsula essas relações.
