---
name: pattern-abstract-factory
description: Use ao precisar criar famílias de objetos relacionados (que devem ser usados em conjunto) sem acoplar o código às suas classes concretas e garantindo compatibilidade entre eles. Abstract Factory (Abstract Factory) é um padrão de projeto criacional que permite produzir famílias de objetos relacionados sem especificar suas classes concretas.
---

# Abstract Factory / Abstract Factory (Criacional)

## Explicação
Imagine que você cria uma loja de móveis. Seu catálogo tem famílias de produtos relacionados — como `Cadeira`, `Sofá` e `MesaDeCentro` — e cada família existe em variantes de estilo, como Moderno, Vitoriano e ArtDéco. Você precisa que produtos individuais combinem com os outros da mesma família: uma cadeira moderna não deve ser entregue junto de um sofá vitoriano. Além disso, novos produtos e variantes devem entrar no sistema sem alterar o código existente.

O Abstract Factory começa declarando, explicitamente, interfaces para cada produto distinto da família (por exemplo, `Cadeira`, `Sofá`, `MesaDeCentro`). Então, todas as variantes desses produtos passam a seguir essas interfaces (`CadeiraModerna` e `CadeiraVitoriana` implementam `Cadeira`).

O próximo passo é declarar a Fábrica Abstrata — uma interface com um conjunto de métodos de criação para todos os produtos da família (`criarCadeira`, `criarSofá`, `criarMesaDeCentro`). Para cada variante da família de produtos, criamos uma fábrica concreta separada que implementa essa interface e produz apenas produtos de uma única variante.

O código cliente trabalha com fábricas e produtos via suas interfaces abstratas. Isso permite mudar a fábrica concreta passada ao cliente — e, consequentemente, toda a variante de produtos — sem quebrar o código cliente.

## Estrutura (o padrão)
Participantes:
1. **Produtos Abstratos (Abstract Products)** — interfaces para cada produto distinto que compõe uma família.
2. **Produtos Concretos (Concrete Products)** — implementações dos produtos abstratos, agrupadas por variante.
3. **Fábrica Abstrata (Abstract Factory)** — interface com um conjunto de métodos para criar cada um dos produtos abstratos.
4. **Fábricas Concretas (Concrete Factories)** — implementam os métodos de criação da fábrica abstrata; cada uma corresponde a uma variante específica e cria somente produtos daquela variante.

Como funciona: o cliente recebe uma fábrica concreta (geralmente na inicialização) mas a manipula via interface abstrata; ao chamar os métodos de criação, recebe produtos consistentes da mesma variante, sem conhecer as classes concretas.

## Quando aplicar
- Use o Abstract Factory quando seu código precisar trabalhar com diversas famílias de produtos relacionados, mas você não quer depender das classes concretas desses produtos.
- Use quando você tem uma classe com um conjunto de Factory Methods que ofusca sua responsabilidade principal.
- Use quando precisar garantir que produtos criados sejam compatíveis entre si.

## Prós e contras
**Prós:**
- Garante a compatibilidade entre os produtos que você obtém de uma fábrica.
- Evita o acoplamento forte entre produtos concretos e o código cliente.
- Princípio de responsabilidade única: você concentra o código de criação de produtos num só lugar.
- Princípio aberto/fechado: você pode introduzir novas variantes de produtos sem quebrar o código cliente.

**Contras:**
- O código pode ficar mais complicado do que deveria, pois muitas interfaces e classes novas são introduzidas junto com o padrão.

## Exemplo conceitual (TypeScript)
O exemplo mostra os participantes genéricos: produtos abstratos (`AbstractProductA`, `AbstractProductB`), uma `AbstractFactory` com métodos de criação, e fábricas concretas que produzem famílias de produtos compatíveis entre si.

```typescript
// Produtos abstratos: interfaces de cada produto da família.
interface AbstractProductA {
  usefulFunctionA(): string;
}

interface AbstractProductB {
  usefulFunctionB(): string;
  // Produto B colabora com o produto A da mesma família.
  collaborate(a: AbstractProductA): string;
}

// Fábrica abstrata: cria todos os produtos da família.
interface AbstractFactory {
  createProductA(): AbstractProductA;
  createProductB(): AbstractProductB;
}

// Variante 1.
class ConcreteProductA1 implements AbstractProductA {
  usefulFunctionA(): string {
    return 'Produto A1';
  }
}
class ConcreteProductB1 implements AbstractProductB {
  usefulFunctionB(): string {
    return 'Produto B1';
  }
  collaborate(a: AbstractProductA): string {
    return `B1 colaborando com (${a.usefulFunctionA()})`;
  }
}
class ConcreteFactory1 implements AbstractFactory {
  createProductA(): AbstractProductA {
    return new ConcreteProductA1();
  }
  createProductB(): AbstractProductB {
    return new ConcreteProductB1();
  }
}

// Variante 2.
class ConcreteProductA2 implements AbstractProductA {
  usefulFunctionA(): string {
    return 'Produto A2';
  }
}
class ConcreteProductB2 implements AbstractProductB {
  usefulFunctionB(): string {
    return 'Produto B2';
  }
  collaborate(a: AbstractProductA): string {
    return `B2 colaborando com (${a.usefulFunctionA()})`;
  }
}
class ConcreteFactory2 implements AbstractFactory {
  createProductA(): AbstractProductA {
    return new ConcreteProductA2();
  }
  createProductB(): AbstractProductB {
    return new ConcreteProductB2();
  }
}

// Cliente: usa apenas as interfaces abstratas, então funciona com qualquer variante.
function clientCode(factory: AbstractFactory): void {
  const productA = factory.createProductA();
  const productB = factory.createProductB();
  console.log(productB.collaborate(productA));
}

clientCode(new ConcreteFactory1());
clientCode(new ConcreteFactory2());
```

## Exemplo no mundo real (TypeScript)
Uma biblioteca de UI multiplataforma: cada sistema operacional fornece uma fábrica que cria botões e checkboxes com a mesma aparência, garantindo que os componentes sempre combinem.

```typescript
// Produtos abstratos da família de UI.
interface Button {
  render(): string;
}
interface Checkbox {
  render(): string;
}

// Fábrica abstrata de componentes de UI.
interface GUIFactory {
  createButton(): Button;
  createCheckbox(): Checkbox;
}

// Família Windows.
class WindowsButton implements Button {
  render(): string {
    return '[ Botão estilo Windows ]';
  }
}
class WindowsCheckbox implements Checkbox {
  render(): string {
    return '[x] Checkbox estilo Windows';
  }
}
class WindowsFactory implements GUIFactory {
  createButton(): Button {
    return new WindowsButton();
  }
  createCheckbox(): Checkbox {
    return new WindowsCheckbox();
  }
}

// Família macOS.
class MacButton implements Button {
  render(): string {
    return '( Botão estilo macOS )';
  }
}
class MacCheckbox implements Checkbox {
  render(): string {
    return '(✓) Checkbox estilo macOS';
  }
}
class MacFactory implements GUIFactory {
  createButton(): Button {
    return new MacButton();
  }
  createCheckbox(): Checkbox {
    return new MacCheckbox();
  }
}

// A aplicação só conhece a interface da fábrica; os componentes sempre combinam.
class Application {
  private readonly button: Button;
  private readonly checkbox: Checkbox;

  constructor(factory: GUIFactory) {
    this.button = factory.createButton();
    this.checkbox = factory.createCheckbox();
  }

  render(): void {
    console.log(this.button.render());
    console.log(this.checkbox.render());
  }
}

// Escolhe a fábrica conforme o sistema operacional detectado.
const factory: GUIFactory =
  process.platform === 'win32' ? new WindowsFactory() : new MacFactory();
new Application(factory).render();
```

## Relações com outros patterns
- O Abstract Factory frequentemente nasce de um conjunto de Factory Methods, mas também pode usar Prototype para compor os métodos das fábricas.
- Pode servir como alternativa ao Facade quando você quer esconder apenas a forma de criar os objetos de subsistema do código cliente.
- Uma fábrica concreta costuma ser implementada como um Singleton, pois geralmente só se precisa de uma instância.
