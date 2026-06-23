---
name: pattern-state
description: Use ao um objeto precisar mudar seu comportamento conforme seu estado interno, eliminando grandes condicionais que verificam o estado atual. State (Estado) é um padrão de projeto comportamental que permite que um objeto altere seu comportamento quando seu estado interno muda, como se mudasse de classe.
---

# Estado / State (Comportamental)

## Explicação
O padrão State está intimamente relacionado ao conceito de máquina de estados finitos. A ideia principal é que, a qualquer momento, um programa pode estar em um número finito de estados. Em cada estado distinto, o programa se comporta de maneira diferente, e pode-se transitar instantaneamente de um estado para outro. Dependendo do estado atual, porém, certas transições podem ser permitidas e outras não.

Na prática, implementações ingênuas de máquinas de estado dependem fortemente de condicionais (`if`/`switch`) que verificam o estado atual e escolhem o comportamento adequado. O grande problema dessa abordagem aparece quando começamos a adicionar mais e mais estados e comportamentos dependentes de estado: a maioria dos métodos passa a conter condicionais monstruosos que escolhem o comportamento conforme o estado, tornando o código difícil de manter, pois qualquer mudança na lógica de transição exige alterar essas condicionais espalhadas por toda a classe.

O padrão State sugere criar novas classes para todos os estados possíveis de um objeto e extrair os comportamentos específicos de cada estado para dentro dessas classes. O objeto original, chamado de **contexto**, não implementa mais o comportamento por conta própria: ele armazena uma referência para um dos objetos de estado que representa seu estado atual e delega todo o trabalho relacionado ao estado para esse objeto.

Para mudar de estado, o contexto substitui o objeto de estado ativo por outro que representa o novo estado. Isso só é possível porque todas as classes de estado seguem a mesma interface, e o contexto interage com elas através dessa interface. Essa estrutura pode parecer com a do Strategy, mas no State os estados frequentemente conhecem uns aos outros e iniciam as transições entre si.

## Estrutura (o padrão)
Participantes:
1. **Contexto (Context)** — mantém uma referência para um objeto de estado concreto e delega a ele o trabalho dependente de estado; fornece um setter para trocar o estado atual.
2. **Interface Estado (State)** — declara os métodos específicos de estado que devem fazer sentido para todos os estados concretos.
3. **Estados Concretos** — implementam os comportamentos associados a um estado específico; podem ter uma referência de volta ao contexto para ler dados e disparar transições.

Como funciona: o contexto delega chamadas ao objeto de estado atual. Os estados concretos executam o comportamento adequado e, quando necessário, dizem ao contexto para trocar o estado ativo por outro objeto de estado.

## Quando aplicar
- Use o State quando você tem um objeto que se comporta de forma diferente dependendo de seu estado atual, o número de estados é grande e o código específico de estado muda com frequência.
- Use quando uma classe está poluída com condicionais enormes que alteram o comportamento conforme os valores atuais dos campos da própria classe.
- Use quando há muito código duplicado entre estados semelhantes e transições de uma máquina de estados baseada em condições.

## Prós e contras
**Prós:**
- Princípio da responsabilidade única: organiza o código relacionado a estados específicos em classes separadas.
- Princípio aberto/fechado: introduz novos estados sem mudar classes de estado existentes nem o contexto.
- Simplifica o código do contexto eliminando condicionais volumosos da máquina de estados.

**Contras:**
- Pode ser exagerado se a máquina de estados tem poucos estados ou muda raramente.

## Exemplo conceitual (TypeScript)
O exemplo mostra os participantes do State: um contexto que delega o trabalho ao objeto de estado atual e estados concretos que disparam as transições entre si.

```typescript
// Interface comum dos estados
interface State {
  manipular(): void;
}

// Contexto: delega ao estado atual
class Context {
  private state!: State;

  constructor(state: State) {
    this.transicionarPara(state);
  }

  transicionarPara(state: State): void {
    this.state = state;
    (state as EstadoBase).setContext(this);
  }

  pedir(): void {
    this.state.manipular();
  }
}

// Base que guarda a referência de volta ao contexto
abstract class EstadoBase implements State {
  protected context!: Context;
  setContext(context: Context): void {
    this.context = context;
  }
  abstract manipular(): void;
}

class EstadoA extends EstadoBase {
  manipular(): void {
    console.log("Estado A agindo; transita para B");
    this.context.transicionarPara(new EstadoB());
  }
}

class EstadoB extends EstadoBase {
  manipular(): void {
    console.log("Estado B agindo; transita para A");
    this.context.transicionarPara(new EstadoA());
  }
}

// Cliente
const context = new Context(new EstadoA());
context.pedir(); // A age e vira B
context.pedir(); // B age e vira A
```

## Exemplo no mundo real (TypeScript)
Um pedido de e-commerce muda seu comportamento conforme o estado (novo, pago, enviado), eliminando condicionais espalhados pela classe do pedido.

```typescript
interface EstadoPedido {
  pagar(): void;
  enviar(): void;
}

class Pedido {
  private estado: EstadoPedido;
  constructor() {
    this.estado = new Novo(this);
  }
  setEstado(estado: EstadoPedido): void {
    this.estado = estado;
  }
  pagar(): void {
    this.estado.pagar();
  }
  enviar(): void {
    this.estado.enviar();
  }
}

class Novo implements EstadoPedido {
  constructor(private pedido: Pedido) {}
  pagar(): void {
    console.log("Pagamento confirmado.");
    this.pedido.setEstado(new Pago(this.pedido));
  }
  enviar(): void {
    console.log("Não é possível enviar: pedido não pago.");
  }
}

class Pago implements EstadoPedido {
  constructor(private pedido: Pedido) {}
  pagar(): void {
    console.log("Pedido já está pago.");
  }
  enviar(): void {
    console.log("Pedido despachado.");
    this.pedido.setEstado(new Enviado());
  }
}

class Enviado implements EstadoPedido {
  pagar(): void {
    console.log("Pedido já enviado.");
  }
  enviar(): void {
    console.log("Pedido já foi enviado.");
  }
}

const pedido = new Pedido();
pedido.enviar(); // bloqueado: não pago
pedido.pagar(); // vira Pago
pedido.enviar(); // despacha
```

## Relações com outros patterns
- O **State** pode ser visto como uma extensão do **Strategy**: ambos baseiam-se em composição e delegam parte do trabalho a objetos auxiliares; no Strategy os objetos são independentes, no State eles podem depender e modificar uns aos outros.
- O padrão pode ser implementado com **Singleton** ou **Flyweight** para reaproveitar objetos de estado quando estes não guardam contexto próprio.
