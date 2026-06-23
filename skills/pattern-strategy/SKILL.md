---
name: pattern-strategy
description: Use ao precisar trocar entre variantes de um mesmo algoritmo em tempo de execução, isolando cada variante em sua própria classe. Strategy (Estratégia) é um padrão de projeto comportamental que define uma família de algoritmos, coloca cada um em uma classe separada e torna seus objetos intercambiáveis.
---

# Estratégia / Strategy (Comportamental)

## Explicação
Suponha que você tenha uma classe que faz algo importante de várias maneiras diferentes — por exemplo, uma aplicação de navegação que precisa construir rotas por carro, a pé, de transporte público e de bicicleta. Cada vez que um novo algoritmo de roteamento é adicionado, a classe principal cresce e se torna mais difícil de manter. Qualquer mudança em um dos algoritmos afeta toda a classe, aumentando o risco de introduzir erros no código que já funcionava, e o trabalho em equipe fica complicado porque todos mexem na mesma classe.

O padrão Strategy sugere pegar uma classe que faz algo específico de muitas formas diferentes e extrair todos esses algoritmos para classes separadas chamadas **estratégias**. A classe original, chamada de **contexto**, passa a manter uma referência para uma das estratégias e delega a ela o trabalho, em vez de executar o algoritmo por conta própria.

O contexto não é responsável por escolher o algoritmo apropriado: o cliente passa a estratégia desejada para o contexto. Na verdade, o contexto não sabe muito sobre as estratégias — ele trabalha com todas elas através de uma mesma interface genérica, que expõe apenas um método para disparar o algoritmo encapsulado na estratégia selecionada.

Dessa forma, o contexto fica independente das estratégias concretas, e você pode adicionar novos algoritmos ou modificar os existentes sem alterar o código do contexto nem das outras estratégias. As estratégias podem ser trocadas em tempo de execução, simplesmente substituindo o objeto de estratégia associado ao contexto.

## Estrutura (o padrão)
Participantes:
1. **Contexto (Context)** — mantém uma referência para uma estratégia concreta e comunica-se com ela apenas pela interface de estratégia; expõe um setter para trocar a estratégia.
2. **Interface Estratégia (Strategy)** — comum a todas as estratégias concretas, declara o método que o contexto usa para executar o algoritmo.
3. **Estratégias Concretas** — implementam variações diferentes do mesmo algoritmo seguindo a interface comum.
4. **Cliente** — cria um objeto de estratégia específico e o passa ao contexto, podendo substituí-lo em tempo de execução.

Como funciona: o contexto delega a execução ao objeto de estratégia em vez de implementar várias versões do algoritmo. Ele não escolhe o algoritmo — quem decide é o cliente.

## Quando aplicar
- Use o Strategy quando você quer usar diferentes variantes de um algoritmo dentro de um objeto e poder trocar de um algoritmo para outro em tempo de execução.
- Use quando você tem muitas classes semelhantes que diferem apenas na forma como executam algum comportamento.
- Use para isolar a lógica de negócio de uma classe dos detalhes de implementação de algoritmos que não são tão importantes no contexto da lógica.
- Use quando sua classe tem um condicional grande que alterna entre diferentes variantes do mesmo algoritmo.

## Prós e contras
**Prós:**
- Permite trocar os algoritmos usados dentro de um objeto em tempo de execução.
- Isola os detalhes de implementação de um algoritmo do código que o usa.
- Substitui herança por composição.
- Princípio aberto/fechado: introduz novas estratégias sem mudar o contexto.

**Contras:**
- Se você só tem poucos algoritmos que raramente mudam, o padrão pode complicar o programa desnecessariamente.
- Os clientes precisam conhecer as diferenças entre as estratégias para escolher a adequada.
- Muitas linguagens modernas oferecem funções anônimas/lambdas que permitem implementar variantes de algoritmos sem inflar o código com classes extras.

## Exemplo conceitual (TypeScript)
O exemplo mostra os participantes do Strategy: um contexto que delega o trabalho a uma estratégia intercambiável, escolhida pelo cliente em tempo de execução.

```typescript
// Interface comum das estratégias
interface Strategy {
  executar(a: number, b: number): number;
}

// Contexto: delega à estratégia
class Context {
  constructor(private strategy: Strategy) {}

  setStrategy(strategy: Strategy): void {
    this.strategy = strategy;
  }

  executarLogica(a: number, b: number): number {
    return this.strategy.executar(a, b);
  }
}

// Estratégias concretas
class Soma implements Strategy {
  executar(a: number, b: number): number {
    return a + b;
  }
}

class Subtracao implements Strategy {
  executar(a: number, b: number): number {
    return a - b;
  }
}

// Cliente
const context = new Context(new Soma());
console.log(context.executarLogica(3, 4)); // 7
context.setStrategy(new Subtracao());
console.log(context.executarLogica(3, 4)); // -1
```

## Exemplo no mundo real (TypeScript)
Um carrinho calcula o frete usando estratégias intercambiáveis (correios, transportadora, retirada), trocadas conforme a escolha do usuário.

```typescript
interface EstrategiaFrete {
  calcular(pesoKg: number): number;
}

class Correios implements EstrategiaFrete {
  calcular(pesoKg: number): number {
    return 12 + pesoKg * 2.5;
  }
}

class Transportadora implements EstrategiaFrete {
  calcular(pesoKg: number): number {
    return 25 + pesoKg * 1.2;
  }
}

class RetiradaNaLoja implements EstrategiaFrete {
  calcular(): number {
    return 0;
  }
}

class Carrinho {
  constructor(private frete: EstrategiaFrete) {}

  escolherFrete(frete: EstrategiaFrete): void {
    this.frete = frete;
  }

  total(subtotal: number, pesoKg: number): number {
    return subtotal + this.frete.calcular(pesoKg);
  }
}

const carrinho = new Carrinho(new Correios());
console.log(carrinho.total(100, 3)); // 100 + 19.5
carrinho.escolherFrete(new RetiradaNaLoja());
console.log(carrinho.total(100, 3)); // 100
```

## Relações com outros patterns
- **State** pode ser considerado uma extensão do **Strategy**; ambos usam composição, mas no State os objetos podem conhecer e modificar uns aos outros, enquanto as estratégias são quase sempre independentes.
- **Command** e **Strategy** podem parecer semelhantes; o Command converte qualquer operação em objeto (parâmetros viram campos), enquanto o Strategy descreve maneiras diferentes de fazer a mesma coisa.
- **Decorator** muda a aparência/comportamento externo de um objeto; o Strategy muda suas entranhas (o algoritmo interno).
