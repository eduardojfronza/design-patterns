---
name: pattern-iterator
description: Use ao precisar percorrer os elementos de uma coleção sem expor sua representação interna (lista, pilha, árvore etc.), ou oferecer várias formas de travessia sobre a mesma estrutura. Iterator (Iterador) é um padrão de projeto comportamental que extrai o comportamento de travessia de uma coleção para um objeto separado chamado iterador.
---

# Iterador / Iterator (Comportamental)

## Explicação
Coleções estão entre os tipos de dados mais usados em programação — listas, pilhas, árvores, grafos. Independentemente de como uma coleção é armazenada internamente, ela precisa oferecer uma forma de acessar seus elementos para que outro código possa usá-los. O desafio é permitir percorrer os elementos sem acessar os mesmos elementos repetidamente e sem expor a estrutura interna da coleção.

Além disso, uma mesma coleção pode admitir diferentes formas de travessia: uma árvore pode ser percorrida em profundidade ou em largura, por exemplo. Acumular todos esses algoritmos de percurso dentro da própria coleção a sobrecarrega de responsabilidades e dilui seu propósito principal, que é armazenar dados de forma eficiente.

A ideia central do Iterator é extrair o comportamento de travessia de uma coleção para um objeto separado, o iterador. Além de implementar o algoritmo de percurso, o iterador encapsula todos os detalhes da travessia, como a posição atual e quantos elementos ainda faltam. Por isso, vários iteradores podem percorrer a mesma coleção ao mesmo tempo, de forma independente.

Todos os iteradores devem implementar a mesma interface, o que torna o código cliente compatível com qualquer tipo de coleção ou algoritmo de travessia, desde que exista um iterador apropriado. Se for preciso uma nova forma de percorrer a coleção, basta criar uma nova classe de iterador, sem alterar a coleção nem o cliente.

## Estrutura (o padrão)
Participantes:
1. **Iterator (Iterador)** — interface que declara as operações necessárias para percorrer a coleção: obter o próximo elemento, verificar a posição atual, saber se a travessia terminou etc.
2. **ConcreteIterator (Iterador Concreto)** — implementa o algoritmo específico de travessia e controla o progresso atual do percurso.
3. **IterableCollection (Coleção Iterável)** — interface que declara um ou mais métodos para obter iteradores compatíveis com a coleção.
4. **ConcreteCollection (Coleção Concreta)** — devolve instâncias novas de um iterador concreto sempre que o cliente solicita.
5. **Client (Cliente)** — trabalha tanto com coleções quanto com iteradores por meio de suas interfaces, sem se acoplar a classes concretas.

Como funciona: o cliente pede um iterador à coleção e o usa para percorrer os elementos, chamando seus métodos até o fim do percurso, sem conhecer a estrutura interna da coleção.

## Quando aplicar
- Use quando a coleção tem uma estrutura de dados interna complexa que você quer esconder dos clientes, por conveniência ou por segurança.
- Use para reduzir a duplicação de código de travessia espalhado pela aplicação, centralizando-o em iteradores.
- Use quando quiser que o código consiga percorrer diferentes estruturas de dados, ou quando os tipos dessas estruturas não são conhecidos de antemão.

## Prós e contras
**Prós:**
- Princípio da Responsabilidade Única: separa os algoritmos de travessia em classes próprias, limpando o código do cliente e das coleções.
- Princípio Aberto/Fechado: novos tipos de coleção e de iterador podem ser adicionados sem quebrar o código existente.
- Permite percorrer a mesma coleção em paralelo, pois cada iterador mantém seu próprio estado.
- Pela mesma razão, é possível pausar e retomar uma travessia.

**Contras:**
- Aplicar o padrão pode ser exagero se a aplicação só trabalha com coleções simples.
- Usar um iterador pode ser menos eficiente do que percorrer diretamente os elementos de algumas coleções especializadas.

## Exemplo conceitual (TypeScript)
Demonstra os participantes do padrão: uma `IterableCollection` que produz iteradores, um `ConcreteIterator` que controla a posição da travessia, e um cliente que percorre a coleção sem conhecer sua estrutura interna.

```typescript
// Iterator: declara as operações de travessia.
interface Iterator<T> {
  hasNext(): boolean;
  next(): T;
}

// IterableCollection: produz iteradores compatíveis.
interface IterableCollection<T> {
  createIterator(): Iterator<T>;
}

// ConcreteIterator: mantém a posição atual do percurso.
class ArrayIterator<T> implements Iterator<T> {
  private position = 0;

  constructor(private items: T[]) {}

  public hasNext(): boolean {
    return this.position < this.items.length;
  }

  public next(): T {
    return this.items[this.position++];
  }
}

// ConcreteCollection: devolve um novo iterador a cada chamada.
class NumberCollection implements IterableCollection<number> {
  private items: number[] = [];

  public add(item: number): void {
    this.items.push(item);
  }

  public createIterator(): Iterator<number> {
    return new ArrayIterator(this.items);
  }
}

// Client: percorre via interface, sem acoplar-se à coleção concreta.
const collection = new NumberCollection();
collection.add(10);
collection.add(20);

const iterator = collection.createIterator();
while (iterator.hasNext()) {
  console.log(iterator.next()); // 10, 20
}
```

## Exemplo no mundo real (TypeScript)
Uma árvore de funcionários percorrida em profundidade. O iterador encapsula o algoritmo de travessia e implementa o protocolo iterável nativo do TypeScript, permitindo usar `for...of`.

```typescript
class Employee {
  public subordinates: Employee[] = [];
  constructor(public name: string) {}
}

// Coleção iterável: oferece travessia em profundidade (DFS).
class OrgChart implements Iterable<Employee> {
  constructor(private root: Employee) {}

  // O iterador encapsula a posição e a lógica de percurso.
  public [Symbol.iterator](): Iterator<Employee> {
    const stack: Employee[] = [this.root];

    return {
      next(): IteratorResult<Employee> {
        const current = stack.pop();
        if (!current) return { value: undefined, done: true };
        // empilha subordinados na ordem reversa para visitar em ordem
        stack.push(...[...current.subordinates].reverse());
        return { value: current, done: false };
      },
    };
  }
}

const ceo = new Employee('CEO');
const cto = new Employee('CTO');
const dev = new Employee('Dev');
ceo.subordinates.push(cto);
cto.subordinates.push(dev);

// O cliente percorre sem conhecer a estrutura interna da árvore.
for (const employee of new OrgChart(ceo)) {
  console.log(employee.name); // CEO, CTO, Dev
}
```

## Relações com outros patterns
- Pode-se usar **Iteradores** para percorrer estruturas montadas com **Composite** (árvores).
- O **Factory Method** costuma ser usado junto com o Iterator para que coleções concretas devolvam iteradores compatíveis.
- O **Memento** pode ser usado em conjunto com o Iterator para capturar e restaurar o estado atual da travessia, permitindo retomar de onde parou.
- **Visitor** pode ser combinado com Iterator para percorrer uma estrutura de dados complexa e executar uma operação sobre seus elementos.
