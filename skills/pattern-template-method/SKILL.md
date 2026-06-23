---
name: pattern-template-method
description: Use ao ter vários algoritmos com a mesma sequência de passos, mas com etapas que variam, e quiser eliminar a duplicação fixando o esqueleto numa superclasse. Template Method (Método Template) é um padrão de projeto comportamental que define o esqueleto de um algoritmo na superclasse e permite que as subclasses sobrescrevam etapas específicas sem mudar sua estrutura.
---

# Método Template / Template Method (Comportamental)

## Explicação
Imagine que você está criando uma aplicação de mineração de dados que analisa documentos corporativos. Os usuários enviam arquivos em vários formatos (PDF, DOC, CSV) e a aplicação tenta extrair dados significativos deles num formato uniforme. As primeiras versões suportavam só CSV; depois vieram classes para DOC e PDF. Em algum momento percebe-se que as três classes têm muito código semelhante: enquanto o código de lidar com cada formato de arquivo era diferente, o código de processamento e análise dos dados extraídos era quase idêntico. Seria ótimo eliminar essa duplicação mantendo a estrutura do algoritmo intacta.

O padrão Template Method sugere quebrar um algoritmo em uma série de passos, transformar esses passos em métodos e colocar uma sequência de chamadas a esses métodos dentro de um único **método template**. Os passos podem ser abstratos (obrigando as subclasses a implementá-los) ou ter uma implementação padrão. Para usar o algoritmo, o cliente fornece sua própria subclasse, implementa todos os passos abstratos e, se necessário, sobrescreve alguns dos passos opcionais — mas nunca o próprio método template.

Existe um tipo especial de passo chamado **hook** (gancho). Um hook é um passo com corpo vazio (ou padrão). O método template funciona mesmo que um hook não seja sobrescrito. Geralmente os hooks ficam antes e depois de etapas cruciais do algoritmo, oferecendo às subclasses pontos de extensão adicionais.

A grande ideia é que a estrutura geral do algoritmo — sua ordem de passos — fica fixada na superclasse, num único lugar, enquanto os detalhes que variam ficam nas subclasses. Isso evita a duplicação de código e mantém o controle do algoritmo concentrado, ao custo de impor a estrutura via herança.

## Estrutura (o padrão)
Participantes:
1. **Classe Abstrata (AbstractClass)** — declara os métodos que funcionam como passos do algoritmo e o método template propriamente dito, que chama esses passos numa ordem específica.
2. **Classes Concretas (ConcreteClass)** — sobrescrevem os passos do algoritmo (abstratos ou hooks), mas não o método template.

Como funciona: o método template, definido na classe abstrata, invoca os passos numa ordem fixa. Cada subclasse fornece sua própria implementação dos passos variáveis, alterando o comportamento de partes do algoritmo sem mudar sua estrutura geral.

## Quando aplicar
- Use o Template Method quando você quer permitir que clientes estendam apenas etapas específicas de um algoritmo, mas não toda a estrutura ou a ordem das etapas.
- Use quando você tem várias classes que contêm algoritmos quase idênticos, com pequenas diferenças; alterar os algoritmos exigiria modificar todas as classes ao mesmo tempo.

## Prós e contras
**Prós:**
- Permite que os clientes sobrescrevam apenas certas partes de um algoritmo grande, tornando-os menos afetados por mudanças em outras partes.
- Reduz a duplicação ao concentrar o código comum em uma superclasse.

**Contras:**
- Alguns clientes podem ficar limitados pelo esqueleto fornecido do algoritmo.
- Pode violar o princípio de substituição de Liskov ao suprimir um passo padrão por meio de uma subclasse.
- Métodos template tendem a ficar mais difíceis de manter quanto mais passos eles têm.

## Exemplo conceitual (TypeScript)
O exemplo mostra os participantes do Template Method: uma classe abstrata que fixa o esqueleto do algoritmo e subclasses que sobrescrevem apenas os passos variáveis (incluindo um hook).

```typescript
// Classe abstrata: define o método template e os passos
abstract class AbstractClass {
  // Método template: ordem fixa dos passos
  public templateMethod(): void {
    this.passo1();
    this.passoObrigatorio();
    this.hook(); // gancho opcional
    this.passoFinal();
  }

  protected passo1(): void {
    console.log("Passo 1 (padrão na superclasse)");
  }

  protected abstract passoObrigatorio(): void;

  // Hook: corpo vazio por padrão
  protected hook(): void {}

  protected passoFinal(): void {
    console.log("Passo final (padrão na superclasse)");
  }
}

class ConcreteA extends AbstractClass {
  protected passoObrigatorio(): void {
    console.log("A: passo obrigatório implementado");
  }
}

class ConcreteB extends AbstractClass {
  protected passoObrigatorio(): void {
    console.log("B: passo obrigatório implementado");
  }
  protected hook(): void {
    console.log("B: hook sobrescrito");
  }
}

// Cliente
new ConcreteA().templateMethod();
new ConcreteB().templateMethod();
```

## Exemplo no mundo real (TypeScript)
Um minerador de dados define o esqueleto "abrir, extrair, analisar, fechar" e cada subclasse implementa apenas a extração específica de seu formato de arquivo.

```typescript
abstract class DataMiner {
  // Esqueleto fixo do algoritmo
  public minerar(caminho: string): void {
    const arquivo = this.abrir(caminho);
    const dados = this.extrair(arquivo);
    this.analisar(dados);
    this.fechar(arquivo);
  }

  protected abrir(caminho: string): string {
    return `<conteúdo de ${caminho}>`;
  }

  // Passo que varia por formato
  protected abstract extrair(arquivo: string): string[];

  protected analisar(dados: string[]): void {
    console.log(`Analisando ${dados.length} registros...`);
  }

  protected fechar(_arquivo: string): void {
    console.log("Arquivo fechado.");
  }
}

class PDFMiner extends DataMiner {
  protected extrair(_arquivo: string): string[] {
    console.log("Extraindo texto de PDF");
    return ["a", "b"];
  }
}

class CSVMiner extends DataMiner {
  protected extrair(_arquivo: string): string[] {
    console.log("Lendo linhas de CSV");
    return ["x", "y", "z"];
  }
}

new PDFMiner().minerar("relatorio.pdf");
new CSVMiner().minerar("vendas.csv");
```

## Relações com outros patterns
- O **Factory Method** é uma especialização do **Template Method**; ao mesmo tempo, um Factory Method pode servir como um dos passos de um Template Method maior.
- O **Template Method** baseia-se em herança: deixa você alterar partes de um algoritmo estendendo subclasses. O **Strategy** baseia-se em composição: você altera o comportamento do objeto fornecendo estratégias diferentes em tempo de execução. O Template Method funciona em nível de classe (estático); o Strategy, em nível de objeto (dinâmico).
