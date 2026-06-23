---
name: pattern-adapter
description: Use ao integrar uma classe ou biblioteca cuja interface é incompatível com o código que precisa consumi-la, sem poder alterar o código original. Adapter (Adaptador) é um padrão de projeto estrutural que permite que objetos com interfaces incompatíveis colaborem entre si.
---

# Adaptador / Adapter (Estrutural)

## Explicação
Imagine que você desenvolveu uma aplicação que processa dados em XML, e agora precisa integrar uma biblioteca de análise de terceiros que trabalha exclusivamente com JSON. Você não pode usar a biblioteca diretamente, porque ela espera dados em um formato que seu código não fornece. Alterar a biblioteca não é uma opção (você pode nem ter acesso ao código-fonte), e reescrever toda a sua aplicação para usar JSON pode quebrar partes que dependem do XML.

O Adapter resolve isso criando um objeto intermediário, o adaptador, que converte a interface de um objeto para que outro objeto consiga entendê-la. O adaptador envolve (wraps) um dos objetos para esconder a complexidade da conversão que acontece nos bastidores. O objeto envolvido nem fica ciente do adaptador.

Um adaptador implementa a interface esperada pelo cliente e, internamente, delega as chamadas para o objeto adaptado (o serviço), traduzindo dados e formatos quando necessário. Assim, o cliente conversa com o adaptador usando a interface que ele já conhece, enquanto o serviço continua funcionando da forma que sempre funcionou.

É um padrão muito comum em código que precisa conviver com classes legadas, bibliotecas externas ou APIs que não foram projetadas para trabalhar juntas.

## Estrutura (o padrão)
Participantes:
1. **Cliente** — classe que contém a lógica de negócio existente do programa.
2. **Interface do Cliente** — protocolo que outras classes devem seguir para colaborar com o código do cliente.
3. **Serviço (Adaptee)** — classe útil, normalmente de terceiros ou legada, com interface incompatível que o cliente não consegue usar diretamente.
4. **Adaptador (Adapter)** — classe que implementa a Interface do Cliente e, ao mesmo tempo, envolve o Serviço; recebe chamadas do cliente e as traduz em chamadas que o serviço entende.

Como funciona: o cliente chama métodos do adaptador através da interface do cliente; o adaptador converte os argumentos para o formato esperado, delega a chamada ao serviço e converte o resultado de volta para o cliente.

## Quando aplicar
- Use o Adapter quando quiser usar uma classe existente, mas sua interface não for compatível com o resto do seu código.
- Use o Adapter quando precisar reutilizar várias subclasses existentes que não têm uma funcionalidade comum que não pode ser adicionada à superclasse (nesse caso, um adaptador encapsula essa funcionalidade).
- Use ao integrar bibliotecas de terceiros, sistemas legados ou APIs externas cuja assinatura você não pode (ou não quer) modificar.

## Prós e contras
**Prós:**
- Princípio da Responsabilidade Única: separa a conversão de interface ou de dados da lógica de negócio principal.
- Princípio Aberto/Fechado: você pode introduzir novos tipos de adaptadores sem quebrar o código cliente existente, desde que ele trabalhe com a interface do cliente.

**Contras:**
- A complexidade geral do código aumenta, pois você precisa introduzir novas interfaces e classes. Às vezes é mais simples apenas alterar a classe de serviço para que ela combine com o resto do código.

## Exemplo conceitual (TypeScript)
O exemplo demonstra os participantes do padrão: o `Target` (interface do cliente), um `Adaptee` com interface incompatível e o `Adapter` que faz a ponte entre eles.

```typescript
// Target: a interface que o código cliente já sabe consumir.
interface Target {
  request(): string;
}

// Adaptee: serviço útil com interface incompatível (não pode ser alterado).
class Adaptee {
  specificRequest(): string {
    return ".otidep oãçatpada";
  }
}

// Adapter: implementa o Target e envolve o Adaptee, traduzindo a chamada.
class Adapter implements Target {
  constructor(private adaptee: Adaptee) {}

  request(): string {
    const result = this.adaptee.specificRequest().split("").reverse().join("");
    return `Adapter: (TRADUZIDO) ${result}`;
  }
}

// Cliente: trabalha apenas com a interface Target.
function clientCode(target: Target): void {
  console.log(target.request());
}

clientCode(new Adapter(new Adaptee()));
```

## Exemplo no mundo real (TypeScript)
Uma aplicação consome dados em XML, mas precisa integrar uma biblioteca de análise que só entende JSON. O adaptador converte o XML para JSON antes de delegar à biblioteca.

```typescript
// Interface esperada pela aplicação.
interface DataAnalyzer {
  analyze(xml: string): number;
}

// Serviço de terceiros: só sabe trabalhar com JSON.
class JsonAnalyticsLib {
  process(json: Record<string, unknown>): number {
    return Object.keys(json).length;
  }
}

// Adapter: recebe XML, converte para JSON e delega à lib.
class XmlToJsonAdapter implements DataAnalyzer {
  constructor(private lib: JsonAnalyticsLib) {}

  analyze(xml: string): number {
    const json = this.parseXml(xml); // conversão de formato
    return this.lib.process(json);
  }

  private parseXml(xml: string): Record<string, unknown> {
    const matches = [...xml.matchAll(/<(\w+)>(.*?)<\/\1>/g)];
    return Object.fromEntries(matches.map((m) => [m[1], m[2]]));
  }
}

const analyzer: DataAnalyzer = new XmlToJsonAdapter(new JsonAnalyticsLib());
console.log(analyzer.analyze("<nome>Ana</nome><idade>30</idade>")); // 2
```

## Relações com outros patterns
- O **Bridge** geralmente é projetado desde o início, separando abstração de implementação; o Adapter costuma ser aplicado depois, sobre código existente, para fazer classes incompatíveis trabalharem juntas.
- O **Decorator** também envolve um objeto, mas sem mudar sua interface — ele adiciona responsabilidades. O Adapter muda a interface; o **Proxy** mantém a mesma interface.
- O **Facade** define uma nova interface simplificada para um subsistema inteiro, enquanto o Adapter torna utilizável uma interface existente de um único objeto.
