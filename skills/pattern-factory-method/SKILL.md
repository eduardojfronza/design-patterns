---
name: pattern-factory-method
description: Use ao precisar criar objetos sem acoplar o código às classes concretas, deixando que subclasses decidam qual produto instanciar. Factory Method (Factory Method) é um padrão de projeto criacional que fornece uma interface para criar objetos numa superclasse, mas permite que as subclasses alterem o tipo de objetos que serão criados.
---

# Factory Method / Factory Method (Criacional)

## Explicação
Imagine que você desenvolve um aplicativo de logística cujo código depende fortemente da classe `Caminhão`. Quando surge a necessidade de adicionar transporte marítimo, espalhar condicionais como "se caminhão... senão navio..." por todo o código se torna inviável, pois cada novo meio de transporte exigiria mudanças em muitos lugares.

O Factory Method sugere que você substitua chamadas diretas de construção de objetos (usando o operador `new`) por chamadas a um método fábrica especial. Os objetos ainda são criados com `new`, mas isso passa a acontecer dentro do método fábrica. Os objetos retornados por esse método são frequentemente chamados de produtos.

À primeira vista, isso pode parecer apenas mover a chamada do construtor para outro lugar. Mas há um detalhe importante: as subclasses podem sobrescrever o método fábrica e mudar a classe dos produtos criados. A restrição é que todos os produtos devem implementar uma interface comum, e o código que usa o método fábrica trabalha com essa interface, sem se importar com a classe concreta retornada.

Assim, o código cliente trata todos os produtos como uma abstração comum, sabendo que todos têm um conjunto de métodos definido, sem precisar conhecer suas implementações concretas.

## Estrutura (o padrão)
Participantes:
1. **Produto (Product)** — declara a interface comum a todos os objetos que o criador e suas subclasses podem produzir.
2. **Produtos Concretos (Concrete Products)** — diferentes implementações da interface do produto.
3. **Criador (Creator)** — declara o método fábrica que retorna novos objetos do tipo produto; pode conter também lógica de negócio central que usa os produtos. Pode oferecer uma implementação padrão do método fábrica.
4. **Criadores Concretos (Concrete Creators)** — sobrescrevem o método fábrica base para retornar um tipo diferente de produto.

Como funciona: o código cliente chama o método fábrica do criador, que delega a criação às subclasses; cada criador concreto retorna seu próprio tipo de produto, mas todos compartilham a interface de produto, mantendo o resto do criador desacoplado da classe concreta.

## Quando aplicar
- Use o Factory Method quando você não souber de antemão os tipos e dependências exatas dos objetos com os quais seu código deverá trabalhar.
- Use quando quiser fornecer aos usuários da sua biblioteca ou framework uma forma de estender seus componentes internos.
- Use quando quiser economizar recursos do sistema reutilizando objetos existentes em vez de recriá-los a cada vez.

## Prós e contras
**Prós:**
- Evita o acoplamento forte entre o criador e os produtos concretos.
- Princípio de responsabilidade única: você pode mover o código de criação de produtos para um único lugar, facilitando a manutenção.
- Princípio aberto/fechado: você pode introduzir novos tipos de produtos sem quebrar o código cliente existente.

**Contras:**
- O código pode ficar mais complicado, pois é necessário introduzir muitas subclasses novas para implementar o padrão. O cenário ideal é quando você já tem uma hierarquia de classes.

## Exemplo conceitual (TypeScript)
O exemplo mostra os participantes genéricos do padrão: um `Creator` que declara o método fábrica, `ConcreteCreator`s que decidem qual `Product` instanciar, e o cliente que trabalha apenas com a interface `Product`.

```typescript
// Produto: interface comum a todos os objetos produzidos pelo criador.
interface Product {
  operation(): string;
}

class ConcreteProductA implements Product {
  operation(): string {
    return 'Resultado do ConcreteProductA';
  }
}

class ConcreteProductB implements Product {
  operation(): string {
    return 'Resultado do ConcreteProductB';
  }
}

// Criador: declara o método fábrica e contém lógica de negócio que usa o produto.
abstract class Creator {
  // O método fábrica que as subclasses devem sobrescrever.
  abstract factoryMethod(): Product;

  // Lógica central do criador, desacoplada da classe concreta do produto.
  someOperation(): string {
    const product = this.factoryMethod();
    return `Criador trabalhando com: ${product.operation()}`;
  }
}

class ConcreteCreatorA extends Creator {
  factoryMethod(): Product {
    return new ConcreteProductA();
  }
}

class ConcreteCreatorB extends Creator {
  factoryMethod(): Product {
    return new ConcreteProductB();
  }
}

// Cliente: opera sobre a abstração Creator, sem conhecer as classes concretas.
function clientCode(creator: Creator): void {
  console.log(creator.someOperation());
}

clientCode(new ConcreteCreatorA());
clientCode(new ConcreteCreatorB());
```

## Exemplo no mundo real (TypeScript)
Um sistema de notificações em que cada canal (e-mail, SMS) é um produto. O serviço escolhe o criador concreto conforme a preferência do usuário, sem acoplar-se às classes de notificação concretas.

```typescript
// Produto: toda notificação sabe se enviar.
interface Notification {
  send(message: string): void;
}

class EmailNotification implements Notification {
  constructor(private readonly address: string) {}
  send(message: string): void {
    console.log(`E-mail para ${this.address}: ${message}`);
  }
}

class SmsNotification implements Notification {
  constructor(private readonly phone: string) {}
  send(message: string): void {
    console.log(`SMS para ${this.phone}: ${message}`);
  }
}

// Criador: declara o método fábrica e a lógica de envio reaproveitável.
abstract class NotificationService {
  protected abstract createNotification(): Notification;

  notify(message: string): void {
    const notification = this.createNotification();
    notification.send(message);
  }
}

class EmailService extends NotificationService {
  constructor(private readonly address: string) {
    super();
  }
  protected createNotification(): Notification {
    return new EmailNotification(this.address);
  }
}

class SmsService extends NotificationService {
  constructor(private readonly phone: string) {
    super();
  }
  protected createNotification(): Notification {
    return new SmsNotification(this.phone);
  }
}

// Cliente: escolhe o serviço sem conhecer a classe concreta da notificação.
function alertarUsuario(service: NotificationService): void {
  service.notify('Seu pedido foi aprovado!');
}

alertarUsuario(new EmailService('cliente@empresa.com'));
alertarUsuario(new SmsService('+5511999999999'));
```

## Relações com outros patterns
- Muitos projetos começam usando Factory Method (mais simples e customizável via subclasses) e evoluem para Abstract Factory, Prototype ou Builder (mais flexíveis, porém mais complexos).
- O Abstract Factory é frequentemente baseado num conjunto de Factory Methods.
- O Factory Method é uma especialização do Template Method e pode servir como um passo dentro de um Template Method maior.
