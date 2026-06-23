---
name: pattern-facade
description: Use ao precisar fornecer uma interface simples e única para um subsistema complexo, um conjunto de classes ou uma biblioteca sofisticada, escondendo seus detalhes do código cliente. Facade (Fachada) é um padrão de projeto estrutural que fornece uma interface simplificada para uma biblioteca, um framework ou qualquer outro conjunto complexo de classes.
---

# Fachada / Facade (Estrutural)

## Explicação
Quando você precisa fazer seu código trabalhar com uma biblioteca ou framework amplo e sofisticado, normalmente precisa inicializar uma porção de objetos, acompanhar dependências, executar métodos na ordem correta e lidar com muitos detalhes de baixo nível. Como resultado, a lógica de negócio das suas classes fica fortemente acoplada aos detalhes de implementação das classes de terceiros, o que torna o código difícil de entender e de manter.

Uma fachada é uma classe que fornece uma interface simples para um subsistema complexo, contendo muitas partes móveis. A fachada pode oferecer funcionalidade limitada em comparação com trabalhar diretamente com o subsistema, mas inclui exatamente os recursos de que os clientes realmente precisam, escondendo o resto.

Ter uma fachada é conveniente quando você precisa integrar sua aplicação a uma biblioteca cheia de recursos, mas usa apenas uma fração deles. Por exemplo, um aplicativo que faz upload de vídeos curtos engraçados de gatos para as redes sociais poderia usar uma biblioteca de conversão de vídeo profissional. Mas tudo o que ele realmente precisa é de um método como `codificar(arquivo, formato)`. Depois de criar tal método e conectá-lo à biblioteca de conversão, você terá sua primeira fachada.

Importante: a fachada não impede o acesso direto ao subsistema quando isso for necessário. Ela apenas oferece um caminho conveniente e simplificado para os casos de uso mais comuns.

## Estrutura (o padrão)
Participantes:
1. **Fachada (Facade)** — fornece acesso conveniente a uma parte específica da funcionalidade do subsistema; sabe para onde direcionar a requisição do cliente e como operar todas as partes móveis envolvidas.
2. **Fachada Adicional** — pode ser criada para evitar poluir uma única fachada com recursos não relacionados, transformando-a em outra estrutura complexa; fachadas adicionais podem ser usadas tanto por clientes quanto por outras fachadas.
3. **Subsistema Complexo** — dezenas de objetos diversos; não têm conhecimento da existência da fachada e operam entre si diretamente.
4. **Cliente** — usa a fachada em vez de chamar os objetos do subsistema diretamente.

Como funciona: o cliente faz uma chamada simples à fachada; a fachada traduz essa chamada nas múltiplas chamadas necessárias aos objetos do subsistema, na ordem correta, e devolve o resultado.

## Quando aplicar
- Use a Facade quando precisar de uma interface limitada, porém direta, para um subsistema complexo.
- Use a Facade quando quiser estruturar um subsistema em camadas; use fachadas para definir pontos de entrada para cada nível do subsistema e reduzir o acoplamento entre múltiplos subsistemas, fazendo-os se comunicar apenas através de fachadas.

## Prós e contras
**Prós:**
- Você pode isolar seu código da complexidade de um subsistema.

**Contras:**
- Uma fachada pode se tornar um objeto-deus (god object) acoplado a todas as classes de uma aplicação se for usada sem critério.

## Exemplo conceitual (TypeScript)
O exemplo demonstra os participantes do padrão: um `Subsystem` com várias classes complexas e uma `Facade` que orquestra essas chamadas por trás de uma interface simples para o cliente.

```typescript
// Subsistema: classes complexas que o cliente não quer operar diretamente.
class Subsystem1 {
  operation1(): string {
    return "Subsystem1: pronto!";
  }
  operationN(): string {
    return "Subsystem1: vai!";
  }
}

class Subsystem2 {
  operation1(): string {
    return "Subsystem2: preparando...";
  }
  operationZ(): string {
    return "Subsystem2: fogo!";
  }
}

// Facade: esconde a complexidade e a ordem correta das chamadas.
class Facade {
  constructor(
    private s1 = new Subsystem1(),
    private s2 = new Subsystem2(),
  ) {}

  operation(): string {
    const steps = [
      this.s2.operation1(),
      this.s1.operation1(),
      this.s1.operationN(),
      this.s2.operationZ(),
    ];
    return steps.join("\n");
  }
}

// Cliente usa apenas a fachada.
console.log(new Facade().operation());
```

## Exemplo no mundo real (TypeScript)
Converter um vídeo exige coordenar codecs, leitura de arquivo e compressão de áudio. A fachada expõe um único método `convert(arquivo, formato)`.

```typescript
// Subsistema complexo de uma biblioteca de conversão.
class VideoFile {
  constructor(public name: string) {}
}
class CodecFactory {
  extract(file: VideoFile): string {
    return file.name.endsWith(".mp4") ? "mpeg" : "ogg";
  }
}
class BitrateReader {
  read(file: VideoFile, codec: string): string {
    return `buffer(${file.name}, ${codec})`;
  }
}
class AudioMixer {
  fix(buffer: string): string {
    return `audio_ok(${buffer})`;
  }
}

// Facade: tudo o que o cliente precisa é de um método.
class VideoConverter {
  convert(filename: string, format: string): string {
    const file = new VideoFile(filename);
    const sourceCodec = new CodecFactory().extract(file);
    const buffer = new BitrateReader().read(file, sourceCodec);
    const result = new AudioMixer().fix(buffer);
    return `${result} -> ${format}`;
  }
}

const converter = new VideoConverter();
console.log(converter.convert("gatinho.mp4", "ogg"));
```

## Relações com outros patterns
- O **Facade** define uma nova interface para objetos existentes, enquanto o **Adapter** torna uma interface existente utilizável. O Adapter normalmente envolve apenas um objeto; a Facade trabalha com um subsistema inteiro.
- O **Abstract Factory** pode servir como alternativa ao Facade quando você só precisa esconder a forma como os objetos do subsistema são criados.
- O **Mediator** centraliza a comunicação entre componentes que normalmente se comunicariam diretamente; já a Facade apenas simplifica a interface, sem introduzir nova funcionalidade — o subsistema não conhece a Facade, mas os componentes conhecem o Mediator.
- Uma Facade frequentemente pode ser transformada em um **Singleton**, pois um único objeto de fachada costuma ser suficiente.
