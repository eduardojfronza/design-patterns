---
name: pattern-memento
description: Use ao precisar salvar e restaurar o estado anterior de um objeto (snapshots) sem violar seu encapsulamento, por exemplo para implementar desfazer/refazer ou pontos de restauração. Memento (Lembrança) é um padrão de projeto comportamental que permite capturar e externalizar o estado interno de um objeto para restaurá-lo depois, sem expor seus detalhes internos.
---

# Lembrança / Memento (Comportamental)

## Explicação
Suponha um editor de texto que precisa oferecer a função desfazer. Antes de executar qualquer operação, ele guarda um instantâneo (snapshot) do estado de todos os objetos e o armazena em algum lugar; mais tarde, quando o usuário decide reverter uma ação, o editor recupera o último instantâneo e o usa para restaurar o estado. O problema é: como tirar esse snapshot? Provavelmente seria preciso percorrer todos os campos de um objeto e copiar seus valores.

Mas a maioria dos objetos não permite acesso livre ao seu conteúdo, mantendo dados importantes escondidos atrás de campos privados. Mesmo que fosse possível bisbilhotar esses campos, copiar o estado por fora acoplaria a classe que faz o snapshot aos detalhes internos do objeto-alvo. Qualquer mudança nesses campos quebraria as classes que dependem deles. Em resumo, expor todo o estado violaria o encapsulamento.

O Memento delega a criação do instantâneo ao próprio dono dos dados, o objeto originador. Em vez de outro objeto tentar copiar o estado de fora, o originador — que tem acesso total ao próprio estado — produz o snapshot e o armazena em um objeto especial chamado lembrança (memento). O conteúdo da lembrança fica acessível apenas ao originador que a criou.

As lembranças são guardadas por um objeto chamado zelador (caretaker), que mantém o histórico de snapshots, mas trabalha com elas apenas por uma interface limitada, sem conseguir ler ou alterar o estado armazenado. O originador, por sua vez, tem acesso pleno à lembrança e pode usá-la para restaurar seu estado quando necessário. Assim o estado é salvo e restaurado sem jamais quebrar o encapsulamento.

## Estrutura (o padrão)
Participantes:
1. **Originator (Originador)** — objeto cujo estado precisa ser salvo; sabe criar lembranças com instantâneos do seu estado e restaurar-se a partir de uma lembrança.
2. **Memento (Lembrança)** — objeto de valor que atua como um instantâneo do estado do originador; geralmente imutável e recebe os dados pelo construtor.
3. **Caretaker (Zelador)** — sabe quando e por que capturar o estado do originador e quando restaurá-lo; mantém o histórico de lembranças, mas só interage com elas por uma interface restrita, sem acessar seu conteúdo.

Como funciona: antes de uma operação, o zelador pede ao originador que crie uma lembrança e a armazena. Para desfazer, o zelador devolve a lembrança ao originador, que restaura seu estado a partir dela. O zelador nunca lê o conteúdo da lembrança.

## Quando aplicar
- Use quando quiser produzir instantâneos do estado de um objeto para poder restaurá-lo posteriormente (desfazer, histórico, pontos de restauração).
- Use quando o acesso direto aos campos, getters ou setters do objeto violar seu encapsulamento, exigindo uma forma segura de salvar e restaurar o estado.

## Prós e contras
**Prós:**
- Permite produzir instantâneos do estado de um objeto sem violar seu encapsulamento.
- Simplifica o código do originador ao deixar que o zelador mantenha o histórico de estados.

**Contras:**
- A aplicação pode consumir muita memória se os clientes criarem lembranças com frequência.
- Os zeladores devem acompanhar o ciclo de vida do originador para descartar lembranças obsoletas.
- Em linguagens dinâmicas (como PHP, Python ou JavaScript), é difícil garantir que o estado dentro da lembrança permaneça intocado por terceiros.

## Exemplo conceitual (TypeScript)
Mostra os participantes do padrão: o `Originator` que cria e restaura a partir de um `Memento` imutável, e o `Caretaker` que guarda o histórico sem ler o conteúdo das lembranças.

```typescript
// Memento: instantâneo imutável do estado.
class Memento {
  constructor(private readonly state: string) {}

  // Apenas o originador deve usar este acesso.
  public getState(): string {
    return this.state;
  }
}

// Originator: cria e restaura snapshots do próprio estado.
class Originator {
  private state = '';

  public setState(state: string): void {
    this.state = state;
  }

  public save(): Memento {
    return new Memento(this.state);
  }

  public restore(memento: Memento): void {
    this.state = memento.getState();
  }

  public getState(): string {
    return this.state;
  }
}

// Caretaker: mantém o histórico, mas não lê o conteúdo das lembranças.
class Caretaker {
  private history: Memento[] = [];

  public backup(originator: Originator): void {
    this.history.push(originator.save());
  }

  public undo(originator: Originator): void {
    const memento = this.history.pop();
    if (memento) originator.restore(memento);
  }
}

const originator = new Originator();
const caretaker = new Caretaker();

originator.setState('estado 1');
caretaker.backup(originator);

originator.setState('estado 2');
console.log(originator.getState()); // estado 2

caretaker.undo(originator);
console.log(originator.getState()); // estado 1
```

## Exemplo no mundo real (TypeScript)
Um editor de texto que oferece desfazer: o editor (originador) salva snapshots do conteúdo e do cursor em lembranças, e um gerenciador de histórico (zelador) os restaura quando necessário.

```typescript
// Memento: snapshot do estado do editor.
class EditorState {
  constructor(
    public readonly content: string,
    public readonly cursor: number,
  ) {}
}

// Originator: o editor de texto.
class TextEditor {
  private content = '';
  private cursor = 0;

  public type(text: string): void {
    this.content += text;
    this.cursor = this.content.length;
  }

  public save(): EditorState {
    return new EditorState(this.content, this.cursor);
  }

  public restore(state: EditorState): void {
    this.content = state.content;
    this.cursor = state.cursor;
  }

  public toString(): string {
    return `"${this.content}" (cursor: ${this.cursor})`;
  }
}

// Caretaker: pilha de histórico para o desfazer.
class History {
  private states: EditorState[] = [];

  public push(state: EditorState): void {
    this.states.push(state);
  }

  public pop(): EditorState | undefined {
    return this.states.pop();
  }
}

const editor = new TextEditor();
const history = new History();

history.push(editor.save());
editor.type('Olá');

history.push(editor.save());
editor.type(', mundo!');
console.log(editor.toString()); // "Olá, mundo!" (cursor: 11)

const previous = history.pop();
if (previous) editor.restore(previous);
console.log(editor.toString()); // "Olá" (cursor: 3)
```

## Relações com outros patterns
- **Command** e **Memento** podem ser usados juntos para implementar desfazer: os comandos realizam as operações sobre um objeto, enquanto as lembranças guardam o estado anterior desse objeto antes da execução do comando.
- **Memento** e **Iterator** podem ser combinados para capturar o estado atual de uma travessia e retomá-la mais tarde, se necessário.
- Às vezes o **Prototype** é uma alternativa mais simples ao Memento quando o objeto a salvar é direto e não mantém referências externas, podendo apenas ser clonado.
