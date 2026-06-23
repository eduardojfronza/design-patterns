---
name: pattern-mediator
description: Use ao precisar reduzir o acoplamento caótico entre muitos componentes que se comunicam diretamente entre si, centralizando essas interações em um único objeto. Mediator (Mediador) é um padrão de projeto comportamental que faz os componentes se comunicarem indiretamente, por meio de um objeto mediador, em vez de referenciarem uns aos outros.
---

# Mediador / Mediator (Comportamental)

## Explicação
Imagine um formulário de cadastro com vários elementos: campos de texto, checkboxes, botões. Alguns elementos precisam interagir com outros — marcar um checkbox "sou pessoa jurídica" pode revelar um campo de CNPJ, e clicar em "enviar" precisa validar todos os campos antes de prosseguir. Se cada elemento conversa diretamente com os demais, eles ficam fortemente acoplados, difíceis de reutilizar em outro formulário e propensos a quebrar quando algo muda.

O Mediator propõe interromper todas as comunicações diretas entre os componentes que você quer tornar independentes. Em vez disso, esses componentes passam a colaborar indiretamente, chamando um objeto mediador especial que redireciona as chamadas aos componentes apropriados. Assim, cada componente depende apenas de uma única classe mediadora, em vez de estar acoplado a dezenas de colegas.

No exemplo do formulário, a própria caixa de diálogo pode atuar como mediadora: ela conhece todos os seus elementos e coordena a interação entre eles. Quando um elemento sofre um evento, ele apenas notifica o mediador, que decide quais outros elementos devem reagir. Os elementos não sabem mais uns dos outros.

O resultado é que as dependências antes emaranhadas, em formato de "todos com todos", são substituídas por uma estrela com o mediador no centro. Os componentes ficam mais simples, reutilizáveis e fáceis de manter, pois toda a lógica de coordenação fica isolada em um lugar só.

## Estrutura (o padrão)
Participantes:
1. **Mediator (Mediador)** — interface que declara os métodos de comunicação com os componentes, normalmente um único método de notificação que os componentes usam para avisar de eventos.
2. **ConcreteMediator (Mediador Concreto)** — encapsula as relações entre os componentes; geralmente mantém referências a todos eles e gerencia seu ciclo de vida.
3. **Component (Componente)** — classe que contém alguma lógica de negócio; cada componente tem uma referência ao mediador, declarada pela interface, e não conhece os outros componentes.

Como funciona: quando um componente sofre um evento que poderia afetar outros, ele apenas notifica o mediador. O mediador identifica o evento e aciona os componentes que devem responder, sem que o emissor saiba quem são.

## Quando aplicar
- Use quando for difícil alterar algumas classes porque elas estão fortemente acopladas a muitas outras.
- Use quando não conseguir reutilizar um componente em outro programa porque ele depende demais de outros componentes.
- Use quando perceber que está criando inúmeras subclasses de componentes apenas para reaproveitar um comportamento de coordenação em contextos diferentes.

## Prós e contras
**Prós:**
- Princípio da Responsabilidade Única: concentra em um só lugar as comunicações entre vários componentes.
- Princípio Aberto/Fechado: novos mediadores podem ser introduzidos sem alterar os componentes existentes.
- Reduz o acoplamento entre os componentes do programa.
- Facilita a reutilização individual dos componentes.

**Contras:**
- Com o tempo, o mediador pode evoluir para um Objeto Deus (God Object), concentrando lógica demais.

## Exemplo conceitual (TypeScript)
Mostra os participantes do padrão: a interface `Mediator`, um `ConcreteMediator` que coordena os `Component`s, e componentes que apenas notificam o mediador, sem conhecer uns aos outros.

```typescript
// Mediator: declara o método de notificação de eventos.
interface Mediator {
  notify(sender: Component, event: string): void;
}

// Component: conhece apenas o mediador, nunca os outros componentes.
abstract class Component {
  constructor(protected mediator: Mediator) {}
}

class ComponentA extends Component {
  public doA(): void {
    console.log('A faz sua parte');
    this.mediator.notify(this, 'A');
  }
}

class ComponentB extends Component {
  public doB(): void {
    console.log('B faz sua parte');
  }
}

// ConcreteMediator: centraliza e coordena as reações.
class ConcreteMediator implements Mediator {
  private a!: ComponentA;
  private b!: ComponentB;

  public register(a: ComponentA, b: ComponentB): void {
    this.a = a;
    this.b = b;
  }

  public notify(_sender: Component, event: string): void {
    if (event === 'A') {
      console.log('Mediador reage ao evento A acionando B');
      this.b.doB();
    }
  }
}

const mediator = new ConcreteMediator();
const a = new ComponentA(mediator);
const b = new ComponentB(mediator);
mediator.register(a, b);

a.doA(); // A faz sua parte -> Mediador reage -> B faz sua parte
```

## Exemplo no mundo real (TypeScript)
Uma caixa de diálogo de cadastro atua como mediadora entre seus elementos: marcar o checkbox "pessoa jurídica" revela o campo de CNPJ, sem que os componentes se conheçam diretamente.

```typescript
interface Mediator {
  notify(sender: object, event: string): void;
}

class Component {
  constructor(protected mediator: Mediator) {}
}

class Checkbox extends Component {
  public checked = false;

  public toggle(): void {
    this.checked = !this.checked;
    this.mediator.notify(this, 'toggle');
  }
}

class TextField extends Component {
  public visible = false;
  public value = '';
}

class Button extends Component {
  public click(): void {
    this.mediator.notify(this, 'click');
  }
}

// O diálogo concentra a lógica de coordenação.
class RegistrationDialog implements Mediator {
  public isCompany: Checkbox;
  public cnpjField: TextField;
  public submit: Button;

  constructor() {
    this.isCompany = new Checkbox(this);
    this.cnpjField = new TextField(this);
    this.submit = new Button(this);
  }

  public notify(sender: object, event: string): void {
    if (sender === this.isCompany && event === 'toggle') {
      // mostra o campo de CNPJ apenas para pessoa jurídica
      this.cnpjField.visible = this.isCompany.checked;
      console.log(`Campo CNPJ visível: ${this.cnpjField.visible}`);
    }
    if (sender === this.submit && event === 'click') {
      console.log('Validando e enviando o formulário...');
    }
  }
}

const dialog = new RegistrationDialog();
dialog.isCompany.toggle(); // Campo CNPJ visível: true
dialog.submit.click();     // Validando e enviando o formulário...
```

## Relações com outros patterns
- **Facade** e **Mediator** organizam a colaboração entre classes acopladas, mas a Facade define uma interface simplificada para um subsistema sem introduzir novas funcionalidades, enquanto o Mediator centraliza e altera a forma como os componentes se comunicam.
- A diferença para o **Observer** é sutil: o Mediator elimina as dependências mútuas centralizando a comunicação; o Observer estabelece conexões dinâmicas e unidirecionais em que alguns objetos atuam como subordinados de outros. Frequentemente os dois são combinados.
- A **Cadeia de Responsabilidade**, o **Command**, o **Mediator** e o **Observer** tratam, de formas diferentes, das conexões entre emissores e receptores de requisições.
