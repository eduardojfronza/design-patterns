---
name: pattern-decorator
description: Use ao precisar adicionar comportamentos ou responsabilidades a objetos individuais em tempo de execução, de forma combinável, sem criar uma explosão de subclasses para cada combinação. Decorator (Decorador) é um padrão de projeto estrutural que permite acoplar novos comportamentos a objetos ao colocá-los dentro de objetos invólucros (wrappers) que contêm esses comportamentos.
---

# Decorador / Decorator (Estrutural)

## Explicação
Imagine uma biblioteca de notificações que, no início, possui apenas uma classe `Notificador` capaz de enviar e-mails. Com o tempo, os usuários pedem notificações por SMS, Facebook, Slack, etc. Cada nova necessidade gera uma subclasse, e logo aparece o pedido inevitável: combinar vários tipos ao mesmo tempo (por exemplo, e-mail + SMS + Slack). Tentar resolver isso por herança leva a uma explosão combinatória de subclasses, uma para cada combinação possível, tornando o código impraticável.

A herança tem limitações importantes: ela é estática (você não pode alterar o comportamento de um objeto em tempo de execução, apenas substituir o objeto inteiro) e uma classe normalmente só pode ter uma superclasse na maioria das linguagens. Uma alternativa é a agregação/composição: em vez de o objeto *ser* um comportamento, ele *tem* uma referência a outro objeto e delega trabalho a ele. É exatamente essa ideia que está por trás do Decorator.

Um "wrapper" (invólucro) é um objeto que pode ser ligado a algum objeto-alvo. O wrapper contém o mesmo conjunto de métodos que o alvo e delega a ele todas as requisições que recebe. Mas o wrapper pode alterar o resultado fazendo algo antes ou depois de repassar a requisição. Como o wrapper implementa a mesma interface do objeto envolvido, do ponto de vista do cliente ele é intercambiável com o objeto real. Isso permite empilhar vários wrappers, cada um adicionando um comportamento, formando uma pilha de decoradores que combina funcionalidades de maneira flexível em tempo de execução.

## Estrutura (o padrão)
Participantes:
1. **Componente** — interface comum tanto para os objetos envolvidos quanto para os decoradores.
2. **Componente Concreto** — classe dos objetos sendo envolvidos; define o comportamento básico, que os decoradores podem alterar.
3. **Decorador Base** — classe que tem um campo de referência para um objeto envolvido, do tipo Componente; delega todas as operações ao objeto envolvido.
4. **Decoradores Concretos** — definem comportamentos extras que podem ser adicionados dinamicamente; sobrescrevem métodos do decorador base e executam seu comportamento antes ou depois de chamar o método pai.
5. **Cliente** — pode envolver componentes em múltiplas camadas de decoradores, desde que trabalhe com todos eles através da interface Componente.

Como funciona: o cliente chama um método pela interface Componente; cada decorador na pilha adiciona sua parte do comportamento e delega para o objeto que envolve, até chegar ao componente concreto.

## Quando aplicar
- Use o Decorator quando precisar atribuir comportamentos extras a objetos em tempo de execução sem quebrar o código que usa esses objetos.
- Use o Decorator quando for difícil ou impossível estender o comportamento de um objeto usando herança (por exemplo, classes `final` ou explosão combinatória de subclasses).

## Prós e contras
**Prós:**
- Você pode estender o comportamento de um objeto sem criar uma nova subclasse.
- Você pode adicionar ou remover responsabilidades de um objeto em tempo de execução.
- Você pode combinar vários comportamentos envolvendo um objeto em múltiplos decoradores.
- Princípio da Responsabilidade Única: você pode dividir uma classe monolítica, que implementa muitas variantes de comportamento, em várias classes menores.

**Contras:**
- É difícil remover um wrapper específico do meio da pilha de wrappers.
- É difícil implementar um decorador de forma que seu comportamento não dependa da ordem na pilha de decoradores.
- O código de configuração inicial das camadas pode ficar feio.

## Exemplo conceitual (TypeScript)
O exemplo demonstra os participantes do padrão: o `Component`, um `ConcreteComponent` e os decoradores (`BaseDecorator` e `ConcreteDecorator`) que se empilham, envolvendo o objeto e estendendo seu comportamento.

```typescript
// Component: interface comum a objetos e decoradores.
interface Component {
  operation(): string;
}

// Componente concreto: comportamento básico.
class ConcreteComponent implements Component {
  operation(): string {
    return "ConcreteComponent";
  }
}

// Decorador base: mantém referência ao componente e delega.
abstract class BaseDecorator implements Component {
  constructor(protected component: Component) {}
  operation(): string {
    return this.component.operation();
  }
}

// Decoradores concretos: fazem algo antes/depois de delegar.
class ConcreteDecoratorA extends BaseDecorator {
  override operation(): string {
    return `DecoratorA(${super.operation()})`;
  }
}

class ConcreteDecoratorB extends BaseDecorator {
  override operation(): string {
    return `DecoratorB(${super.operation()})`;
  }
}

// Cliente empilha decoradores via a interface Component.
const decorated = new ConcreteDecoratorB(
  new ConcreteDecoratorA(new ConcreteComponent()),
);
console.log(decorated.operation()); // DecoratorB(DecoratorA(ConcreteComponent))
```

## Exemplo no mundo real (TypeScript)
Um fluxo de dados é gravado em arquivo; decoradores adicionam compressão e criptografia de forma combinável, sem alterar a classe original.

```typescript
// Component: a fonte de dados.
interface DataSource {
  writeData(data: string): string;
}

// Componente concreto.
class FileDataSource implements DataSource {
  writeData(data: string): string {
    return data; // gravação básica
  }
}

// Decorador base.
abstract class DataSourceDecorator implements DataSource {
  constructor(protected wrappee: DataSource) {}
  writeData(data: string): string {
    return this.wrappee.writeData(data);
  }
}

// Decoradores concretos.
class CompressionDecorator extends DataSourceDecorator {
  override writeData(data: string): string {
    return super.writeData(`[comprimido:${data}]`);
  }
}

class EncryptionDecorator extends DataSourceDecorator {
  override writeData(data: string): string {
    return super.writeData(`[cripto:${data}]`);
  }
}

// Combina compressão + criptografia em tempo de execução.
const source: DataSource = new CompressionDecorator(
  new EncryptionDecorator(new FileDataSource()),
);
console.log(source.writeData("dados sensíveis"));
// [comprimido:[cripto:dados sensíveis]]
```

## Relações com outros patterns
- O **Adapter** muda a interface de um objeto; o **Decorator** a aprimora sem mudá-la; o **Proxy** também mantém a interface, mas controla o acesso ao objeto.
- O **Decorator** e o **Composite** têm estruturas recursivas parecidas baseadas em composição. Você pode usar o Decorator para estender o comportamento de um objeto específico em uma árvore Composite.
- Diferente do **Chain of Responsibility**, em que cada handler pode interromper a passagem da requisição, os decoradores podem estender o processamento sem quebrar o fluxo; além disso, decoradores não podem alterar arbitrariamente o tipo da requisição.
