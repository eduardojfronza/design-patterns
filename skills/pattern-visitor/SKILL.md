---
name: pattern-visitor
description: Use ao precisar adicionar novas operações a uma hierarquia de objetos sem alterar suas classes, especialmente percorrendo estruturas complexas como árvores. Visitor (Visitante) é um padrão de projeto comportamental que separa algoritmos dos objetos sobre os quais eles operam, permitindo definir novas operações fora das classes existentes.
---

# Visitante / Visitor (Comportamental)

## Explicação
Imagine que sua equipe desenvolve uma aplicação que trabalha com informações geográficas estruturadas como um enorme grafo. Cada nó do grafo pode representar uma entidade complexa, como uma cidade, ou algo mais granular, como indústrias e áreas turísticas. Os nós se conectam a outros se houver uma estrada entre os objetos reais. Internamente, cada tipo de nó é representado por sua própria classe, e cada nó específico é um objeto dessas classes. Em algum momento surge a tarefa de exportar o grafo para XML. Inicialmente, parecia razoável adicionar um método de exportação a cada classe de nó e usar recursão sobre cada nó do grafo — mas isso poluiria as classes de nó com código que não pertence a elas, e o pior: provavelmente haveria novas tarefas de exportação no futuro, forçando mais mudanças nas mesmas classes que já estão em produção.

O padrão Visitor sugere colocar o novo comportamento em uma classe separada chamada **visitante**, em vez de tentar integrá-lo às classes existentes. O objeto que originalmente teria de executar o comportamento agora é passado como argumento para um dos métodos do visitante, dando a esse método acesso a todos os dados necessários contidos no objeto.

Mas como o visitante sabe qual método executar para um determinado tipo de objeto? A solução é a técnica chamada **despacho duplo** (double dispatch). Em vez de o cliente escolher o método adequado do visitante (o que exigiria condicionais), delegamos essa escolha aos próprios objetos da estrutura: cada classe de elemento implementa um método `aceitar(visitante)` que chama de volta o método do visitante correspondente ao seu tipo. Assim, o objeto "diz" ao visitante qual de seus métodos deve ser executado.

Com isso, podemos introduzir novos comportamentos sobre toda a hierarquia de objetos criando apenas uma nova classe visitante, sem tocar nas classes dos elementos. Cada visitante concreto agrupa um conjunto coeso de operações relacionadas que antes ficariam espalhadas pelas classes dos elementos.

## Estrutura (o padrão)
Participantes:
1. **Interface Visitante (Visitor)** — declara um conjunto de métodos de visita, um para cada classe concreta de elemento, recebendo o elemento como parâmetro.
2. **Visitantes Concretos** — implementam várias versões dos comportamentos, personalizadas para cada classe de elemento.
3. **Interface Elemento (Element)** — declara o método `aceitar`, que recebe um visitante como argumento.
4. **Elementos Concretos** — implementam o método `aceitar`, redirecionando a chamada para o método de visita do visitante adequado ao seu tipo (despacho duplo).
5. **Cliente** — geralmente representa uma coleção/estrutura de objetos; cria os visitantes e os aplica aos elementos.

Como funciona: o cliente percorre a estrutura e chama `aceitar(visitante)` em cada elemento; o elemento chama de volta o método de visita correspondente ao seu tipo no visitante, que então executa o comportamento usando os dados do elemento.

## Quando aplicar
- Use o Visitor quando precisa executar uma operação sobre todos os elementos de uma estrutura de objetos complexa (por exemplo, uma árvore de objetos).
- Use para limpar a lógica de negócio de comportamentos auxiliares que não fazem parte do papel principal das classes de elementos.
- Use quando um comportamento faz sentido apenas para algumas classes de uma hierarquia, mas não para outras; você o extrai para um visitante e implementa os métodos relevantes, deixando os demais vazios.

## Prós e contras
**Prós:**
- Princípio aberto/fechado: introduz novos comportamentos que funcionam com objetos de classes diferentes sem mudar essas classes.
- Princípio da responsabilidade única: agrupa várias versões de um mesmo comportamento na mesma classe visitante.
- Um visitante pode acumular informações úteis enquanto percorre a estrutura de objetos.

**Contras:**
- É preciso atualizar todos os visitantes sempre que uma classe é adicionada ou removida da hierarquia de elementos.
- Os visitantes podem não ter acesso a campos e métodos privados dos elementos que devem operar.

## Exemplo conceitual (TypeScript)
O exemplo mostra os participantes do Visitor: elementos que implementam `aceitar` (despacho duplo) e um visitante concreto que define um novo comportamento sobre toda a hierarquia.

```typescript
// Interface dos elementos
interface Element {
  aceitar(visitor: Visitor): void;
}

// Interface do visitante: um método por tipo de elemento
interface Visitor {
  visitarA(elemento: ConcreteA): void;
  visitarB(elemento: ConcreteB): void;
}

class ConcreteA implements Element {
  aceitar(visitor: Visitor): void {
    visitor.visitarA(this); // despacho duplo
  }
  recursoExclusivoA(): string {
    return "A";
  }
}

class ConcreteB implements Element {
  aceitar(visitor: Visitor): void {
    visitor.visitarB(this);
  }
  recursoExclusivoB(): string {
    return "B";
  }
}

// Visitante concreto: novo comportamento sem tocar nos elementos
class ConcreteVisitor implements Visitor {
  visitarA(elemento: ConcreteA): void {
    console.log(`Visitando ${elemento.recursoExclusivoA()}`);
  }
  visitarB(elemento: ConcreteB): void {
    console.log(`Visitando ${elemento.recursoExclusivoB()}`);
  }
}

// Cliente
const elementos: Element[] = [new ConcreteA(), new ConcreteB()];
const visitor = new ConcreteVisitor();
for (const e of elementos) e.aceitar(visitor);
```

## Exemplo no mundo real (TypeScript)
Uma hierarquia de formas geométricas recebe novos comportamentos (exportar para XML, calcular área) sem alterar as classes das formas, criando apenas visitantes.

```typescript
interface Forma {
  aceitar(visitor: VisitanteForma): void;
}

interface VisitanteForma {
  visitarCirculo(c: Circulo): void;
  visitarRetangulo(r: Retangulo): void;
}

class Circulo implements Forma {
  constructor(public raio: number) {}
  aceitar(visitor: VisitanteForma): void {
    visitor.visitarCirculo(this);
  }
}

class Retangulo implements Forma {
  constructor(public largura: number, public altura: number) {}
  aceitar(visitor: VisitanteForma): void {
    visitor.visitarRetangulo(this);
  }
}

// Novo comportamento: exportar para XML
class ExportadorXML implements VisitanteForma {
  visitarCirculo(c: Circulo): void {
    console.log(`<circulo raio="${c.raio}" />`);
  }
  visitarRetangulo(r: Retangulo): void {
    console.log(`<retangulo largura="${r.largura}" altura="${r.altura}" />`);
  }
}

// Outro comportamento: calcular área
class CalculadorArea implements VisitanteForma {
  visitarCirculo(c: Circulo): void {
    console.log(`Área círculo: ${Math.PI * c.raio ** 2}`);
  }
  visitarRetangulo(r: Retangulo): void {
    console.log(`Área retângulo: ${r.largura * r.altura}`);
  }
}

const formas: Forma[] = [new Circulo(2), new Retangulo(3, 4)];
const xml = new ExportadorXML();
const area = new CalculadorArea();
for (const f of formas) f.aceitar(xml);
for (const f of formas) f.aceitar(area);
```

## Relações com outros patterns
- O **Visitor** pode ser visto como uma versão poderosa do **Command**: seus objetos executam operações sobre vários objetos de classes diferentes.
- Use o **Visitor** para executar uma operação sobre toda uma árvore do **Composite**.
- Você pode combinar **Visitor** com **Iterator** para percorrer uma estrutura de dados complexa e executar alguma operação sobre seus elementos, mesmo que tenham classes distintas.
