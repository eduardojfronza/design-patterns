---
name: pattern-composite
description: Use ao modelar uma estrutura em árvore na qual objetos individuais e grupos de objetos devem ser tratados da mesma forma (por exemplo, arquivos e pastas, itens e caixas, nós e subárvores). Composite (Composto) é um padrão de projeto estrutural que permite compor objetos em estruturas de árvore e então trabalhar com essas estruturas como se fossem objetos individuais.
---

# Composto / Composite (Estrutural)

## Explicação
O Composite faz sentido apenas quando o modelo principal da sua aplicação pode ser representado como uma árvore. Imagine que você tenha dois tipos de objetos: `Produtos` e `Caixas`. Uma caixa pode conter vários produtos e também várias caixas menores, que por sua vez podem conter mais produtos ou ainda mais caixas, e assim por diante. Suponha que você queira calcular o preço total de um pedido. Fazer isso diretamente exigiria desembrulhar todas as caixas, somar os preços e lidar com o aninhamento — algo trabalhoso e cheio de condicionais, ainda mais porque os níveis de aninhamento podem ser desconhecidos de antemão.

O Composite resolve isso trabalhando com `Produtos` e `Caixas` através de uma interface comum que declara um método para calcular o preço total. Para um produto, o método simplesmente devolve o preço do produto. Para uma caixa, ele percorre cada item que a caixa contém, pergunta o preço de cada um e devolve a soma. Se um desses itens for outra caixa, ela também percorrerá seu conteúdo, e assim recursivamente, até que os preços de todos os componentes internos sejam calculados.

A grande vantagem dessa abordagem é que você não precisa se preocupar com as classes concretas dos objetos que compõem a árvore. Você não precisa saber se um objeto é um produto simples ou uma caixa sofisticada: basta tratá-los igualmente através da interface comum. Quando você chama um método, os próprios objetos passam a requisição árvore abaixo.

## Estrutura (o padrão)
Participantes:
1. **Componente** — interface comum que descreve as operações comuns tanto a elementos simples quanto complexos da árvore.
2. **Folha (Leaf)** — elemento básico da árvore que não tem subelementos; geralmente faz a maior parte do trabalho real, pois não tem para quem delegar.
3. **Composto (Container/Composite)** — elemento que tem subelementos (folhas ou outros compostos); não conhece as classes concretas de seus filhos, trabalhando com eles apenas pela interface Componente. Ao receber uma requisição, delega o trabalho aos filhos, agrega os resultados e devolve ao cliente.
4. **Cliente** — trabalha com todos os elementos através da interface Componente, podendo tratar de forma idêntica tanto elementos simples quanto complexos.

Como funciona: o cliente chama um método na raiz da árvore via interface Componente; cada composto repassa a chamada para seus filhos e combina os resultados, enquanto cada folha executa diretamente.

## Quando aplicar
- Use o Composite quando precisar implementar uma estrutura de objetos em forma de árvore.
- Use o Composite quando quiser que o código cliente trate tanto elementos simples quanto complexos de maneira uniforme.

## Prós e contras
**Prós:**
- Você pode trabalhar com estruturas de árvore complexas de forma mais conveniente, usando polimorfismo e recursão a seu favor.
- Princípio Aberto/Fechado: você pode introduzir novos tipos de elementos na aplicação sem quebrar o código existente.

**Contras:**
- Pode ser difícil fornecer uma interface comum para classes cuja funcionalidade difere demais. Em certos casos, você teria que generalizar a interface Componente excessivamente, tornando-a mais difícil de compreender.

## Exemplo conceitual (TypeScript)
O exemplo demonstra os participantes do padrão: a interface `Component`, as folhas (`Leaf`) e os compostos (`Composite`) que delegam o trabalho recursivamente aos filhos.

```typescript
// Component: interface comum a folhas e compostos.
abstract class Component {
  abstract operation(): number;
}

// Leaf: elemento básico, sem filhos; faz o trabalho real.
class Leaf extends Component {
  constructor(private value: number) {
    super();
  }
  operation(): number {
    return this.value;
  }
}

// Composite: contém filhos e agrega seus resultados.
class Composite extends Component {
  private children: Component[] = [];

  add(child: Component): void {
    this.children.push(child);
  }

  operation(): number {
    return this.children.reduce((sum, child) => sum + child.operation(), 0);
  }
}

// Cliente: trata folha e composto de forma uniforme.
const tree = new Composite();
tree.add(new Leaf(10));
const branch = new Composite();
branch.add(new Leaf(5));
branch.add(new Leaf(3));
tree.add(branch);
console.log(tree.operation()); // 18
```

## Exemplo no mundo real (TypeScript)
Um pedido contém produtos e caixas; caixas podem conter outros produtos e caixas. O preço total é calculado de forma recursiva pela interface comum.

```typescript
// Component: tudo que pode ter um preço.
interface OrderItem {
  getPrice(): number;
}

// Leaf: produto individual.
class Product implements OrderItem {
  constructor(private name: string, private price: number) {}
  getPrice(): number {
    return this.price;
  }
}

// Composite: caixa que agrupa outros itens (produtos ou caixas).
class Box implements OrderItem {
  private items: OrderItem[] = [];

  add(...items: OrderItem[]): void {
    this.items.push(...items);
  }

  getPrice(): number {
    return this.items.reduce((total, item) => total + item.getPrice(), 0);
  }
}

const caixaInterna = new Box();
caixaInterna.add(new Product("Mouse", 80), new Product("Teclado", 120));

const caixaPrincipal = new Box();
caixaPrincipal.add(new Product("Notebook", 4000), caixaInterna);

console.log(caixaPrincipal.getPrice()); // 4200
```

## Relações com outros patterns
- Você pode usar o **Builder** ao criar árvores Composite complexas, pois pode programar suas etapas de construção para funcionarem recursivamente.
- O **Iterator** pode ser usado para percorrer árvores Composite.
- O **Visitor** pode executar uma operação sobre toda a árvore Composite.
- Você pode combinar o Composite com o **Decorator** se precisar que partes compartilhadas da árvore tenham comportamento estendido; ambos têm estruturas recursivas parecidas baseadas em composição.
- Um Composite extensivamente compartilhado pode usar o **Flyweight** para economizar memória ao reutilizar nós-folha.
