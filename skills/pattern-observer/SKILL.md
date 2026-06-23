---
name: pattern-observer
description: Use ao precisar notificar automaticamente vários objetos sempre que outro objeto mudar de estado, sem acoplar o emissor aos receptores. Observer (Observador) é um padrão de projeto comportamental que define um mecanismo de assinatura para que múltiplos objetos sejam avisados de eventos que ocorrem no objeto que observam.
---

# Observador / Observer (Comportamental)

## Explicação
Imagine dois tipos de objetos: um Cliente e uma Loja. O cliente está muito interessado em uma marca específica de produto que está prestes a chegar à loja. O cliente poderia visitar a loja todos os dias para checar a disponibilidade, mas a maioria dessas viagens seria inútil enquanto o produto não chegasse. Por outro lado, a loja poderia enviar avisos a todos os clientes sempre que recebe um produto novo — mas isso incomodaria os clientes que não têm interesse naquele item.

O padrão Observer resolve esse conflito propondo um mecanismo de assinatura. O objeto que possui um estado interessante é chamado de **publicador** (subject); os objetos que querem acompanhar suas mudanças são os **assinantes** (observers). Em vez de os assinantes ficarem consultando o publicador, o próprio publicador notifica todos os assinantes registrados quando um evento relevante acontece.

A ideia central é manter no publicador uma lista de referências para objetos assinantes, junto com métodos para adicionar e remover assinantes dessa lista. Quando ocorre um evento, o publicador percorre a lista e chama um método de notificação específico em cada assinante. Para que isso funcione sem acoplar o publicador a classes concretas, todos os assinantes implementam a mesma interface, e o publicador comunica-se com eles apenas por meio dela.

Assim, o publicador depende apenas de uma abstração e não precisa conhecer as classes concretas dos assinantes, o que permite adicionar novos tipos de assinantes sem alterar o código do publicador.

## Estrutura (o padrão)
Participantes:
1. **Publicador (Subject)** — emite eventos de interesse; mantém a lista de assinantes e oferece métodos `inscrever`, `desinscrever` e `notificar`.
2. **Interface Assinante (Observer)** — declara a interface de notificação, geralmente um único método `atualizar`.
3. **Assinantes Concretos** — implementam a interface do assinante e executam alguma ação em resposta às notificações; podem precisar de dados de contexto passados pelo publicador.
4. **Cliente** — cria objetos publicadores e assinantes e registra os assinantes nos publicadores.

Como funciona: ao ocorrer um evento, o publicador percorre sua lista de assinantes e invoca o método de atualização declarado na interface comum, opcionalmente passando dados de contexto. Cada assinante reage à sua maneira.

## Quando aplicar
- Use o Observer quando mudanças no estado de um objeto exigirem alterar outros objetos, mas você não sabe de antemão quais nem quantos objetos precisam mudar.
- Use quando alguns objetos do sistema precisam observar outros, mas apenas por tempo limitado ou sob condições específicas, exigindo assinatura e cancelamento dinâmicos.

## Prós e contras
**Prós:**
- Princípio aberto/fechado: novas classes de assinantes podem ser introduzidas sem mudar o código do publicador (e vice-versa, se houver interface de publicador).
- Permite estabelecer relações entre objetos em tempo de execução.

**Contras:**
- Os assinantes são notificados em ordem aleatória/não garantida.

## Exemplo conceitual (TypeScript)
O exemplo mostra os participantes do Observer: um publicador (Subject) que mantém uma lista de assinantes (Observer) e os notifica quando seu estado muda.

```typescript
// Interface comum dos assinantes
interface Observer {
  atualizar(estado: number): void;
}

// Publicador: mantém a lista e notifica
class Subject {
  private observers: Observer[] = [];
  private estado = 0;

  inscrever(o: Observer): void {
    this.observers.push(o);
  }

  desinscrever(o: Observer): void {
    this.observers = this.observers.filter((obs) => obs !== o);
  }

  private notificar(): void {
    for (const o of this.observers) o.atualizar(this.estado);
  }

  mudarEstado(valor: number): void {
    this.estado = valor;
    this.notificar();
  }
}

// Assinantes concretos
class ObservadorA implements Observer {
  atualizar(estado: number): void {
    console.log(`A reagiu ao estado ${estado}`);
  }
}

class ObservadorB implements Observer {
  atualizar(estado: number): void {
    console.log(`B reagiu ao estado ${estado}`);
  }
}

// Cliente
const subject = new Subject();
subject.inscrever(new ObservadorA());
subject.inscrever(new ObservadorB());
subject.mudarEstado(42); // notifica A e B
```

## Exemplo no mundo real (TypeScript)
Uma loja (publicador) notifica clientes inscritos (assinantes) sempre que um produto chega ao estoque, sem precisar conhecer as classes concretas dos clientes.

```typescript
interface Cliente {
  notificarChegada(produto: string): void;
}

class Loja {
  private inscritos = new Map<string, Cliente[]>();

  inscrever(produto: string, cliente: Cliente): void {
    const lista = this.inscritos.get(produto) ?? [];
    lista.push(cliente);
    this.inscritos.set(produto, lista);
  }

  receberEstoque(produto: string): void {
    console.log(`Loja: "${produto}" chegou ao estoque.`);
    for (const cliente of this.inscritos.get(produto) ?? []) {
      cliente.notificarChegada(produto);
    }
  }
}

class ClientePorEmail implements Cliente {
  constructor(private email: string) {}
  notificarChegada(produto: string): void {
    console.log(`E-mail para ${this.email}: "${produto}" disponível!`);
  }
}

class ClientePorSMS implements Cliente {
  constructor(private telefone: string) {}
  notificarChegada(produto: string): void {
    console.log(`SMS para ${this.telefone}: "${produto}" disponível!`);
  }
}

const loja = new Loja();
loja.inscrever("PlayStation 6", new ClientePorEmail("ana@exemplo.com"));
loja.inscrever("PlayStation 6", new ClientePorSMS("+55 11 99999-0000"));
loja.receberEstoque("PlayStation 6");
```

## Relações com outros patterns
- **Mediator** também elimina conexões diretas entre componentes; o Observer estabelece conexões dinâmicas unidirecionais onde objetos passam a depender uns dos outros via assinatura.
- **Chain of Responsibility**, **Command**, **Mediator** e **Observer** tratam de diferentes formas de conectar emissores e receptores de requisições.
- A diferença entre Mediator e Observer costuma ser sutil; um Mediator pode até ser implementado usando o Observer.
