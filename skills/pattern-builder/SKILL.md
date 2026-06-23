---
name: pattern-builder
description: Use ao precisar construir objetos complexos passo a passo, evitando construtores com muitos parâmetros, e permitir produzir diferentes representações com o mesmo processo de construção. Builder (Builder) é um padrão de projeto criacional que permite construir objetos complexos passo a passo, produzindo diferentes tipos e representações de um objeto usando o mesmo código de construção.
---

# Builder / Builder (Criacional)

## Explicação
Imagine um objeto complexo que exige a inicialização trabalhosa e passo a passo de muitos campos e objetos aninhados. Esse código de inicialização costuma ficar enterrado dentro de um construtor monstruoso com dezenas de parâmetros, ou — pior — espalhado pelo código cliente. Considere construir uma `Casa`: ela pode ter quatro paredes e uma porta, mas também pode precisar de jardim, piscina, aquecimento, encanamento e fiação elétrica. A solução mais simples seria estender a classe base `Casa` para cada combinação possível de partes, gerando uma explosão de subclasses, ou criar um construtor gigante com muitos parâmetros — a maioria dos quais ficaria sem uso na maior parte das vezes.

O Builder sugere que você extraia o código de construção do objeto da sua própria classe e o mova para objetos separados chamados construtores (builders). O padrão organiza a construção em uma série de passos (`construirParedes`, `construirPorta`, etc.). Para criar um objeto, você executa uma sequência desses passos num objeto construtor — e o ponto importante é que você não precisa chamar todos os passos, apenas os necessários para produzir a configuração desejada.

Alguns passos de construção podem exigir implementações diferentes para produzir representações distintas do produto. Por exemplo, paredes de uma cabana podem ser de madeira, enquanto as de um castelo são de pedra. Nesse caso, você cria vários construtores concretos diferentes que implementam o mesmo conjunto de passos, mas de maneiras diferentes, e o código cliente usa-os para produzir variações do produto.

Você pode ir além e extrair uma série de chamadas aos passos do construtor que você usa para construir um produto numa classe separada chamada diretor (director). A classe diretor define a ordem em que os passos são executados, enquanto o construtor fornece as implementações. Ter uma classe diretor não é estritamente necessário, mas ela esconde os detalhes da construção do produto do código cliente.

## Estrutura (o padrão)
Participantes:
1. **Construtor (Builder)** — interface que declara os passos de construção comuns a todos os tipos de construtores.
2. **Construtores Concretos (Concrete Builders)** — fornecem diferentes implementações dos passos de construção e podem produzir produtos que não seguem uma interface comum.
3. **Produtos (Products)** — os objetos resultantes; produtos de construtores diferentes não precisam pertencer à mesma hierarquia ou interface.
4. **Diretor (Director)** — define a ordem em que os passos de construção são chamados, possibilitando criar e reutilizar configurações específicas de produtos.
5. **Cliente (Client)** — associa um objeto construtor ao diretor; normalmente isso é feito uma vez, via parâmetros do construtor do diretor.

Como funciona: o cliente fornece um construtor concreto ao diretor; o diretor executa os passos de construção numa ordem definida, e ao final o cliente obtém o resultado diretamente do construtor (já que produtos podem não compartilhar interface comum).

## Quando aplicar
- Use o Builder para se livrar de um construtor telescópico (com muitos parâmetros opcionais).
- Use quando quiser que seu código seja capaz de criar diferentes representações de um mesmo produto (por exemplo, casas de pedra e de madeira).
- Use o Builder para construir árvores Composite ou outros objetos complexos passo a passo.

## Prós e contras
**Prós:**
- Você pode construir objetos passo a passo, adiar etapas de construção ou executá-las recursivamente.
- Você pode reutilizar o mesmo código de construção para criar várias representações de produtos.
- Princípio de responsabilidade única: você isola o código de construção complexo da lógica de negócio do produto.

**Contras:**
- A complexidade geral do código aumenta, pois o padrão exige a criação de várias classes novas.

## Exemplo conceitual (TypeScript)
O exemplo mostra os participantes genéricos: uma interface `Builder` com passos de construção, um `ConcreteBuilder` que monta o `Product`, e um `Director` que define a ordem dos passos.

```typescript
// Produto: o objeto complexo sendo construído.
class Product {
  public parts: string[] = [];
  listParts(): string {
    return `Partes: ${this.parts.join(', ')}`;
  }
}

// Construtor: declara os passos comuns de construção.
interface Builder {
  reset(): void;
  buildStepA(): void;
  buildStepB(): void;
  buildStepC(): void;
}

// Construtor concreto: implementa os passos e mantém o produto em construção.
class ConcreteBuilder implements Builder {
  private product!: Product;

  constructor() {
    this.reset();
  }
  reset(): void {
    this.product = new Product();
  }
  buildStepA(): void {
    this.product.parts.push('ParteA');
  }
  buildStepB(): void {
    this.product.parts.push('ParteB');
  }
  buildStepC(): void {
    this.product.parts.push('ParteC');
  }
  // O resultado é obtido do próprio construtor (produtos podem não ter interface comum).
  getProduct(): Product {
    const result = this.product;
    this.reset();
    return result;
  }
}

// Diretor: define a ordem dos passos para configurações reutilizáveis.
class Director {
  constructor(private builder: Builder) {}

  buildMinimal(): void {
    this.builder.buildStepA();
  }
  buildFull(): void {
    this.builder.buildStepA();
    this.builder.buildStepB();
    this.builder.buildStepC();
  }
}

// Cliente: associa o construtor ao diretor e obtém o resultado do construtor.
const builder = new ConcreteBuilder();
const director = new Director(builder);

director.buildMinimal();
console.log(builder.getProduct().listParts()); // Partes: ParteA

director.buildFull();
console.log(builder.getProduct().listParts()); // Partes: ParteA, ParteB, ParteC
```

## Exemplo no mundo real (TypeScript)
Construção de uma query SQL passo a passo, evitando um construtor telescópico. A API fluente permite montar apenas as cláusulas necessárias.

```typescript
// Produto final: a string de SQL montada.
class SqlQueryBuilder {
  private table = '';
  private columns: string[] = ['*'];
  private conditions: string[] = [];
  private limitValue?: number;

  select(...columns: string[]): this {
    if (columns.length > 0) this.columns = columns;
    return this;
  }
  from(table: string): this {
    this.table = table;
    return this;
  }
  where(condition: string): this {
    this.conditions.push(condition);
    return this;
  }
  limit(value: number): this {
    this.limitValue = value;
    return this;
  }
  build(): string {
    let query = `SELECT ${this.columns.join(', ')} FROM ${this.table}`;
    if (this.conditions.length > 0) {
      query += ` WHERE ${this.conditions.join(' AND ')}`;
    }
    if (this.limitValue !== undefined) {
      query += ` LIMIT ${this.limitValue}`;
    }
    return query + ';';
  }
}

// Cliente: monta passo a passo apenas as cláusulas necessárias.
const query = new SqlQueryBuilder()
  .select('id', 'nome', 'email')
  .from('clientes')
  .where('ativo = 1')
  .where('idade >= 18')
  .limit(10)
  .build();

console.log(query);
// SELECT id, nome, email FROM clientes WHERE ativo = 1 AND idade >= 18 LIMIT 10;
```

## Relações com outros patterns
- Muitos projetos começam usando Factory Method e evoluem para Builder quando a criação se torna mais complexa e configurável.
- O Builder foca em construir objetos complexos passo a passo; o Abstract Factory se especializa em criar famílias de objetos relacionados, retornando o produto imediatamente.
- Você pode combinar Builder com Bridge: a classe diretor faz o papel de abstração, e os construtores concretos atuam como implementações.
- Builders, ao construir árvores complexas, costumam aplicar o Composite.
