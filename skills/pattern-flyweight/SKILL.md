---
name: pattern-flyweight
description: Use ao precisar manter um número enorme de objetos semelhantes em memória e o consumo de RAM se tornar um gargalo, quando muitos desses objetos compartilham partes idênticas de estado. Flyweight (Peso Mosca) é um padrão de projeto estrutural que permite manter mais objetos na quantidade disponível de RAM ao compartilhar partes comuns de estado entre múltiplos objetos, em vez de manter todos os dados em cada objeto.
---

# Peso Mosca / Flyweight (Estrutural)

## Explicação
Imagine um jogo de tiro em que cada partícula (balas, mísseis, fragmentos de explosão) é representada por um objeto separado contendo muitos dados: coordenadas, vetor de movimento, velocidade, cor e, especialmente, uma textura/sprite gráfica de tamanho considerável. Em um certo momento do jogo, milhares dessas partículas existem ao mesmo tempo. Como os novos objetos não cabem mais na RAM disponível, o programa trava.

Ao inspecionar de perto a classe de partícula, percebe-se que os campos de cor e sprite consomem muito mais memória que os outros e, pior, esses dados são quase idênticos entre todas as partículas: todas as balas têm a mesma cor e a mesma textura. Outros estados, como coordenadas, vetor e velocidade, são únicos de cada partícula e mudam constantemente.

O Flyweight separa esses dois tipos de estado. O estado intrínseco é a parte constante, que vive dentro do objeto e pode ser compartilhada por muitos objetos (a cor e o sprite). O estado extrínseco é a parte que varia, alterada de fora pelos demais objetos (coordenadas, vetor, velocidade). A ideia central do padrão é parar de armazenar o estado extrínseco dentro do objeto e, em vez disso, passá-lo para os métodos específicos que dependem dele. Apenas o estado intrínseco permanece no objeto, permitindo reutilizar o mesmo objeto em contextos diferentes. Como consequência, você precisa de muito menos objetos, pois eles passam a diferir apenas no estado intrínseco, que tem muito menos variações.

Um objeto que armazena apenas a parte intrínseca do estado é chamado de flyweight. Por terem que conviver com estado extrínseco vindo de fora, os flyweights devem ser imutáveis. Uma Fábrica de Flyweights costuma gerenciar um pool de flyweights existentes, retornando um já criado quando ele combina ou criando um novo quando necessário.

## Estrutura (o padrão)
Participantes:
1. **Flyweight** — contém a porção do estado original do objeto que pode ser compartilhada entre vários objetos (estado intrínseco); deve ser imutável.
2. **Contexto** — contém o estado extrínseco, único para cada objeto original; combinado com um flyweight, representa o estado completo do objeto original.
3. **Fábrica de Flyweights (Flyweight Factory)** — gerencia um pool de flyweights existentes; o cliente solicita um flyweight à fábrica, que retorna um existente correspondente ou cria um novo.
4. **Cliente** — calcula ou armazena o estado extrínseco dos flyweights; do ponto de vista do cliente, um flyweight é um objeto-modelo configurável em tempo de execução ao passar dados de contexto via parâmetros dos métodos.

Como funciona: o cliente, em vez de criar objetos completos, mantém o estado extrínseco e obtém o estado intrínseco compartilhado pela fábrica; os métodos do flyweight recebem o estado extrínseco como argumento para executar o trabalho.

## Quando aplicar
- Use o Flyweight apenas quando seu programa precisar suportar um número enorme de objetos que mal cabem na RAM disponível.
- O benefício do padrão depende muito de como e onde ele é usado; é mais útil quando há muitos objetos com grande número de instâncias duplicadas de estado, e esse estado pode ser extraído e compartilhado.

## Prós e contras
**Prós:**
- Você pode economizar muita RAM, supondo que seu programa tenha toneladas de objetos similares.

**Contras:**
- Você pode estar trocando RAM por ciclos de CPU quando parte do estado de contexto precisa ser recalculada a cada chamada de um método do flyweight.
- O código fica muito mais complicado; novos membros da equipe ficam confusos com a separação entre estado intrínseco e extrínseco de uma entidade.

## Exemplo conceitual (TypeScript)
O exemplo demonstra os participantes do padrão: o `Flyweight` (estado intrínseco compartilhado e imutável), a `FlyweightFactory` (pool reutilizável) e o cliente, que passa o estado extrínseco por parâmetro.

```typescript
// Flyweight: armazena apenas o estado intrínseco compartilhado (imutável).
class Flyweight {
  constructor(private readonly sharedState: string) {}

  operation(uniqueState: string): void {
    console.log(`Intrínseco: ${this.sharedState} | Extrínseco: ${uniqueState}`);
  }
}

// Factory: reaproveita flyweights existentes a partir de uma chave.
class FlyweightFactory {
  private flyweights = new Map<string, Flyweight>();

  getFlyweight(sharedState: string): Flyweight {
    if (!this.flyweights.has(sharedState)) {
      this.flyweights.set(sharedState, new Flyweight(sharedState));
    }
    return this.flyweights.get(sharedState)!;
  }

  get size(): number {
    return this.flyweights.size;
  }
}

const factory = new FlyweightFactory();
// Mesmo estado intrínseco -> mesma instância reutilizada.
factory.getFlyweight("vermelho").operation("(10, 20)");
factory.getFlyweight("vermelho").operation("(30, 40)");
console.log(`Flyweights criados: ${factory.size}`); // 1
```

## Exemplo no mundo real (TypeScript)
Uma floresta com milhares de árvores compartilha o estado intrínseco (nome, cor, textura) num `TreeType`, enquanto cada árvore guarda apenas suas coordenadas.

```typescript
// Flyweight: dados pesados e repetidos das árvores.
class TreeType {
  constructor(
    public readonly name: string,
    public readonly color: string,
    public readonly texture: string,
  ) {}

  draw(x: number, y: number): void {
    console.log(`Desenha ${this.name} (${this.color}) em (${x}, ${y})`);
  }
}

// Factory: pool de tipos de árvore.
class TreeTypeFactory {
  private static types = new Map<string, TreeType>();

  static getTreeType(name: string, color: string, texture: string): TreeType {
    const key = `${name}_${color}_${texture}`;
    if (!this.types.has(key)) {
      this.types.set(key, new TreeType(name, color, texture));
    }
    return this.types.get(key)!;
  }
}

// Contexto: estado extrínseco (posição) + referência ao flyweight.
class Tree {
  constructor(
    private x: number,
    private y: number,
    private type: TreeType,
  ) {}
  draw(): void {
    this.type.draw(this.x, this.y);
  }
}

const forest: Tree[] = [];
const carvalho = TreeTypeFactory.getTreeType("Carvalho", "verde", "textura1");
for (let i = 0; i < 1000; i++) {
  // Mil árvores, mas um único TreeType na memória.
  forest.push(new Tree(i, i * 2, carvalho));
}
forest[0].draw();
```

## Relações com outros patterns
- Você pode implementar nós-folha compartilhados de uma árvore **Composite** como **Flyweights** para economizar RAM.
- O **Flyweight** mostra como criar muitos objetos pequenos, enquanto o **Facade** mostra como criar um único objeto que representa um subsistema inteiro.
- O **Flyweight** se parece com o **Singleton** se você reduzir todos os estados compartilhados a apenas um objeto flyweight, mas há duas diferenças fundamentais: deve haver apenas uma instância de Singleton, enquanto pode haver múltiplos flyweights com estados intrínsecos diferentes; e o objeto Singleton pode ser mutável, enquanto flyweights são imutáveis.
