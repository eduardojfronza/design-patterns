---
name: pattern-prototype
description: Use ao precisar copiar objetos existentes sem acoplar o código às suas classes concretas, especialmente quando criar a cópia do zero é caro ou os detalhes internos do objeto são privados. Prototype (Protótipo) é um padrão de projeto criacional que permite copiar objetos existentes sem fazer seu código depender de suas classes.
---

# Prototype (Protótipo) / Prototype (Criacional)

## Explicação
Digamos que você tem um objeto e quer criar uma cópia exata dele. Como faria? Primeiro, você teria que criar um novo objeto da mesma classe. Depois, percorreria todos os campos do objeto original e copiaria seus valores para o novo objeto. Porém, nem todos os objetos podem ser copiados dessa forma: alguns campos podem ser privados e invisíveis fora do próprio objeto.

Há ainda outro problema com a abordagem direta. Como você precisa conhecer a classe do objeto para criar uma cópia, seu código passa a depender daquela classe. E, às vezes, você só conhece a interface que o objeto segue, mas não sua classe concreta — por exemplo, quando um parâmetro de método aceita qualquer objeto que implemente uma interface.

O padrão Prototype delega o processo de clonagem aos próprios objetos que estão sendo clonados. O padrão declara uma interface comum para todos os objetos que suportam clonagem, geralmente contendo um único método `clonar`. Esse método cria um objeto da classe atual e copia para ele os valores de todos os campos do objeto antigo — inclusive os campos privados, já que a maioria das linguagens permite que um objeto acesse os campos privados de outro objeto da mesma classe.

Um objeto que suporta clonagem é chamado de protótipo. Quando seus objetos têm dezenas de campos e centenas de configurações possíveis, cloná-los pode servir como alternativa à subclasse. Você pode até criar um conjunto de objetos pré-construídos, configurados de várias maneiras, e armazená-los num catálogo de protótipos; quando precisar de um objeto semelhante a um deles, basta clonar o protótipo em vez de construir tudo do zero.

## Estrutura (o padrão)
Participantes:
1. **Protótipo (Prototype)** — interface que declara o método de clonagem (`clonar`).
2. **Protótipo Concreto (Concrete Prototype)** — implementa o método de clonagem; além de copiar os dados do objeto original, pode tratar casos especiais, como clonar objetos referenciados ou resolver dependências recursivas.
3. **Cliente (Client)** — produz uma cópia de qualquer objeto que siga a interface de protótipo, chamando o método de clonagem.
4. **(Opcional) Registro de Protótipos (Prototype Registry)** — oferece uma forma fácil de acessar protótipos usados com frequência, armazenando um conjunto de objetos pré-construídos prontos para serem copiados.

Como funciona: o cliente chama `clonar` num objeto através da interface de protótipo; o objeto se duplica, e o cliente recebe a cópia sem conhecer a classe concreta ou acessar campos privados manualmente.

## Quando aplicar
- Use o Prototype quando seu código não deve depender das classes concretas dos objetos que você precisa copiar.
- Use quando quiser reduzir o número de subclasses que existem apenas para criar objetos em configurações específicas. Em vez de subclasses, você guarda protótipos pré-configurados e os clona.

## Prós e contras
**Prós:**
- Você pode clonar objetos sem acoplar o código às suas classes concretas.
- Você pode se livrar de código de inicialização repetido em troca de clonar protótipos pré-construídos.
- Você produz objetos complexos de forma mais conveniente.
- Você obtém uma alternativa à herança ao lidar com pré-configurações de objetos complexos.

**Contras:**
- Clonar objetos complexos que têm referências circulares pode ser bastante complicado.

## Exemplo conceitual (TypeScript)
O exemplo mostra os participantes genéricos: uma interface `Prototype` com o método `clone`, e protótipos concretos que sabem se duplicar — inclusive copiando campos privados e objetos referenciados.

```typescript
// Protótipo: declara o método de clonagem.
interface Prototype {
  clone(): Prototype;
}

// Objeto referenciado, para demonstrar cópia profunda.
class ComponentWithBackReference {
  constructor(public prototype: ConcretePrototype) {}
}

// Protótipo concreto: implementa a clonagem copiando os próprios campos.
class ConcretePrototype implements Prototype {
  public primitiveField = 0;
  public referenceField!: ComponentWithBackReference;

  clone(): ConcretePrototype {
    // Copia os valores primitivos.
    const cloneObj = Object.create(ConcretePrototype.prototype) as ConcretePrototype;
    cloneObj.primitiveField = this.primitiveField;
    // Clona o objeto referenciado (cópia profunda) e ajusta a referência de volta.
    cloneObj.referenceField = new ComponentWithBackReference(cloneObj);
    return cloneObj;
  }
}

// Cliente: clona sem conhecer detalhes internos nem a classe concreta.
const original = new ConcretePrototype();
original.primitiveField = 42;
original.referenceField = new ComponentWithBackReference(original);

const copy = original.clone();
console.log(copy.primitiveField); // 42
console.log(copy !== original); // true
console.log(copy.referenceField.prototype === copy); // true (referência reapontada)
```

## Exemplo no mundo real (TypeScript)
Um registro de protótipos de formas geométricas pré-configuradas. Em vez de reconstruir cada forma do zero, o cliente clona um protótipo do catálogo e ajusta apenas o que precisa.

```typescript
interface Shape {
  clone(): Shape;
  describe(): string;
}

class Circle implements Shape {
  constructor(public x = 0, public y = 0, public radius = 1, public color = 'preto') {}

  clone(): Circle {
    return new Circle(this.x, this.y, this.radius, this.color);
  }
  describe(): string {
    return `Círculo ${this.color} r=${this.radius} em (${this.x}, ${this.y})`;
  }
}

// Registro de protótipos: catálogo de objetos pré-construídos.
class ShapeRegistry {
  private prototypes = new Map<string, Shape>();

  register(key: string, prototype: Shape): void {
    this.prototypes.set(key, prototype);
  }
  create(key: string): Shape {
    const prototype = this.prototypes.get(key);
    if (!prototype) throw new Error(`Protótipo "${key}" não encontrado.`);
    return prototype.clone();
  }
}

// Configuração: registra protótipos caros de montar uma única vez.
const registry = new ShapeRegistry();
registry.register('botao-grande', new Circle(0, 0, 50, 'azul'));

// Cliente: clona e ajusta apenas o necessário.
const botao = registry.create('botao-grande') as Circle;
botao.x = 100;
console.log(botao.describe()); // Círculo azul r=50 em (100, 0)
```

## Relações com outros patterns
- Muitos projetos começam com Factory Method (mais simples) e evoluem para Prototype, Abstract Factory ou Builder à medida que ganham flexibilidade.
- O Abstract Factory pode usar Prototype para evitar a criação de muitas classes de fábrica.
- Designs que fazem uso intenso de Composite e Decorator frequentemente se beneficiam do Prototype para copiar estruturas complexas em vez de reconstruí-las.
- O Prototype pode ser uma alternativa mais leve ao Memento quando o objeto cujo estado você quer guardar é simples e não tem referências externas.
