---
name: pattern-command
description: Use ao precisar transformar uma requisição ou operação em um objeto autônomo, parametrizando componentes com diferentes ações, enfileirando ou agendando execuções, ou implementando desfazer/refazer. Command (Comando) é um padrão de projeto comportamental que encapsula uma requisição como um objeto, com todas as informações necessárias para executá-la.
---

# Comando / Command (Comportamental)

## Explicação
Considere um editor de texto com uma barra de ferramentas cheia de botões. Cada botão dispara uma operação diferente, mas todos compartilham aparência e comportamento básico. Criar uma subclasse de botão para cada operação leva a uma explosão de subclasses frágeis, e colocar a lógica de negócio diretamente nos elementos de interface acopla fortemente a GUI à camada de domínio.

O padrão Command sugere que objetos de interface não devem enviar requisições diretamente. Em vez disso, toda a informação da requisição — qual método chamar, em qual objeto e com quais argumentos — é extraída para uma classe Command separada, com um único método de execução. Os objetos de GUI passam a ser parametrizados com comandos, disparando-os sem conhecer os detalhes da operação.

Os comandos funcionam como uma camada intermediária que reduz o acoplamento entre a interface e a lógica de negócio. A GUI só precisa acionar o comando; o comando sabe qual receptor (a classe que realiza o trabalho real) invocar. Isso permite reaproveitar o mesmo comando em botões, atalhos de teclado e menus de contexto.

Por encapsular operações em objetos, o Command abre caminho para recursos poderosos: enfileirar comandos, agendá-los, transmiti-los pela rede, registrá-los em log e — guardando o histórico de comandos executados — implementar desfazer/refazer (undo/redo).

## Estrutura (o padrão)
Participantes:
1. **Command (Comando)** — interface que declara normalmente um único método de execução.
2. **ConcreteCommand (Comando Concreto)** — implementa a interface; não faz o trabalho sozinho, mas delega a chamada ao receptor, armazenando os parâmetros necessários.
3. **Receiver (Receptor)** — contém a lógica de negócio real; quase qualquer objeto pode ser receptor.
4. **Invoker (Invocador/Emissor)** — guarda uma referência a um comando e dispara sua execução, sem conhecer a classe concreta do comando nem o receptor.
5. **Client (Cliente)** — cria os comandos concretos, configura-os com o receptor e os parâmetros, e os associa aos invocadores.

Como funciona: o cliente configura o invocador com um comando concreto; o invocador chama o método de execução do comando, que por sua vez delega o trabalho ao receptor.

## Quando aplicar
- Use quando quiser parametrizar objetos com operações, tratando requisições como objetos que podem ser passados como argumentos.
- Use quando precisar enfileirar operações, agendar sua execução ou executá-las remotamente.
- Use quando quiser implementar operações reversíveis (desfazer/refazer), mantendo um histórico de comandos executados e seu estado.

## Prós e contras
**Prós:**
- Princípio da Responsabilidade Única: desacopla as classes que invocam operações das que as executam.
- Princípio Aberto/Fechado: novos comandos podem ser introduzidos sem alterar o código cliente existente.
- Permite implementar desfazer/refazer, execução adiada e enfileiramento de operações.
- Permite montar comandos complexos a partir de comandos simples (macros).

**Contras:**
- O código pode ficar mais complicado, pois se introduz uma nova camada entre emissores e receptores.

## Exemplo conceitual (TypeScript)
Mostra os participantes do padrão: a interface `Command`, um `ConcreteCommand` que delega ao `Receiver`, um `Invoker` que dispara o comando sem conhecer seus detalhes, e o cliente que faz a montagem.

```typescript
// Command: declara o método de execução.
interface Command {
  execute(): void;
}

// Receiver: contém a lógica de negócio real.
class Receiver {
  public doWork(payload: string): void {
    console.log(`Receiver executando: ${payload}`);
  }
}

// ConcreteCommand: delega a chamada ao receptor, guardando os parâmetros.
class ConcreteCommand implements Command {
  constructor(private receiver: Receiver, private payload: string) {}

  public execute(): void {
    this.receiver.doWork(this.payload);
  }
}

// Invoker: dispara o comando sem saber qual é.
class Invoker {
  private command: Command | null = null;

  public setCommand(command: Command): void {
    this.command = command;
  }

  public run(): void {
    this.command?.execute();
  }
}

// Client: cria o comando, configura o invocador e dispara.
const receiver = new Receiver();
const invoker = new Invoker();
invoker.setCommand(new ConcreteCommand(receiver, 'salvar documento'));
invoker.run(); // Receiver executando: salvar documento
```

## Exemplo no mundo real (TypeScript)
Um editor de texto com histórico de desfazer (undo): cada operação é um comando que sabe se executar e se reverter, e uma pilha guarda os comandos executados.

```typescript
interface Command {
  execute(): void;
  undo(): void;
}

// Receiver: o documento sendo editado.
class Document {
  public text = '';
}

class AppendTextCommand implements Command {
  constructor(private doc: Document, private text: string) {}

  public execute(): void {
    this.doc.text += this.text;
  }

  public undo(): void {
    this.doc.text = this.doc.text.slice(0, -this.text.length);
  }
}

// Invoker: mantém o histórico para permitir desfazer.
class Editor {
  private history: Command[] = [];

  public run(command: Command): void {
    command.execute();
    this.history.push(command);
  }

  public undo(): void {
    const command = this.history.pop();
    command?.undo();
  }
}

const doc = new Document();
const editor = new Editor();

editor.run(new AppendTextCommand(doc, 'Olá'));
editor.run(new AppendTextCommand(doc, ', mundo!'));
console.log(doc.text); // Olá, mundo!

editor.undo();
console.log(doc.text); // Olá
```

## Relações com outros patterns
- A **Cadeia de Responsabilidade**, o **Command**, o **Mediator** e o **Observer** abordam, de formas diferentes, as conexões entre emissores e receptores de requisições.
- **Command** e **Memento** podem ser usados juntos para implementar desfazer: os comandos executam operações e mementos guardam o estado anterior do receptor para restaurá-lo.
- **Command** e **Strategy** são parecidos na estrutura, mas têm intenções distintas: Command transforma qualquer operação em objeto; Strategy descreve maneiras diferentes de fazer a mesma coisa.
- O **Prototype** ajuda quando é preciso guardar cópias de comandos no histórico.
