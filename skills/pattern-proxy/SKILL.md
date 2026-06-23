---
name: pattern-proxy
description: Use ao precisar controlar o acesso a um objeto — adiando sua criação custosa, fazendo cache, registrando logs, checando permissões ou gerenciando o acesso a um objeto remoto — sem que o cliente perceba a diferença. Proxy é um padrão de projeto estrutural que permite que você forneça um substituto ou um espaço reservado para outro objeto, controlando o acesso ao objeto original e permitindo executar algo antes ou depois da requisição chegar a ele.
---

# Proxy / Proxy (Estrutural)

## Explicação
Por que controlar o acesso a um objeto? Imagine um objeto de banco de dados massivo que consome muitos recursos do sistema. Você precisa dele de vez em quando, mas nem sempre. Você poderia implementar a inicialização tardia (criar o objeto apenas quando ele for realmente necessário), mas isso exigiria colocar esse código em todos os clientes que usam o objeto, resultando em muita duplicação de código.

O Proxy sugere criar uma nova classe proxy com a mesma interface do objeto de serviço original. Você então atualiza sua aplicação para que ela passe o objeto proxy a todos os clientes do objeto original. Ao receber uma requisição de um cliente, o proxy cria o objeto de serviço real e delega todo o trabalho a ele. Como o proxy implementa a mesma interface do serviço, ele pode ser passado para qualquer cliente que espere um objeto de serviço real.

O benefício é que, se você precisar executar algo antes ou depois da lógica principal da classe, o proxy permite fazer isso sem mudar essa classe. Como o proxy implementa a mesma interface do objeto original, ele é intercambiável com o objeto real perante qualquer cliente que dependa dessa interface.

Há diversas variações de uso: inicialização tardia (proxy virtual), controle de acesso (proxy de proteção), execução local de um serviço remoto (proxy remoto), registro de requisições (proxy de logging), cache de resultados de requisições (proxy de cache) e referência inteligente (smart reference), em que o proxy pode liberar o objeto pesado quando não há mais clientes ativos.

## Estrutura (o padrão)
Participantes:
1. **Interface do Serviço** — declara a interface do Serviço; o proxy deve seguir essa interface para conseguir se disfarçar como o objeto de serviço.
2. **Serviço** — classe que fornece a lógica de negócio real e útil.
3. **Proxy** — tem um campo de referência que aponta para um objeto de serviço; após terminar seu processamento (por exemplo, inicialização tardia, logging, controle de acesso, cache), passa a requisição ao objeto de serviço.
4. **Cliente** — deveria trabalhar tanto com serviços quanto com proxies através da mesma interface; assim, você pode passar um proxy para qualquer código que espere um objeto de serviço.

Como funciona: o cliente chama o proxy acreditando estar falando com o serviço; o proxy executa o trabalho adicional (criar o serviço sob demanda, checar acesso, consultar cache) e, quando apropriado, delega ao serviço real e devolve o resultado.

## Quando aplicar
- Inicialização tardia (proxy virtual): quando você tem um objeto de serviço pesado que desperdiça recursos do sistema por estar sempre ativo, embora você só precise dele de vez em quando.
- Controle de acesso (proxy de proteção): quando você quer que somente clientes específicos possam usar o objeto de serviço, por exemplo quando os objetos são partes cruciais de um sistema operacional e os clientes são aplicações lançadas (possivelmente maliciosas).
- Execução local de um serviço remoto (proxy remoto): quando o objeto de serviço está localizado em um servidor remoto.
- Registro de requisições (proxy de logging): quando você quer manter um histórico de requisições ao objeto de serviço.
- Cache de resultados (proxy de cache): quando você precisa fazer cache de resultados de requisições de clientes e gerenciar o ciclo de vida desse cache.
- Referência inteligente: quando você precisa descartar um objeto pesado uma vez que não haja mais clientes que o utilizem.

## Prós e contras
**Prós:**
- Você pode controlar o objeto de serviço sem que os clientes saibam.
- Você pode gerenciar o ciclo de vida do objeto de serviço quando os clientes não se importam com isso.
- O proxy funciona mesmo que o objeto de serviço não esteja pronto ou não esteja disponível.
- Princípio Aberto/Fechado: você pode introduzir novos proxies sem alterar o serviço ou os clientes.

**Contras:**
- O código pode ficar mais complicado, já que você precisa introduzir muitas classes novas.
- A resposta do serviço pode ter atraso.

## Exemplo conceitual (TypeScript)
O exemplo demonstra os participantes do padrão: a `Subject` (interface comum), o `RealSubject` (serviço real) e o `Proxy`, que controla o acesso executando algo antes de delegar ao serviço.

```typescript
// Interface do serviço: proxy e serviço real a compartilham.
interface Subject {
  request(): void;
}

// Serviço real: a lógica de negócio útil.
class RealSubject implements Subject {
  request(): void {
    console.log("RealSubject: processando a requisição.");
  }
}

// Proxy: controla o acesso ao serviço real.
class ProxySubject implements Subject {
  constructor(private realSubject: RealSubject) {}

  request(): void {
    if (this.checkAccess()) {
      this.realSubject.request();
      this.logAccess();
    }
  }

  private checkAccess(): boolean {
    console.log("Proxy: verificando acesso antes de delegar.");
    return true;
  }

  private logAccess(): void {
    console.log("Proxy: registrando a requisição.");
  }
}

// Cliente trabalha com a mesma interface.
function clientCode(subject: Subject): void {
  subject.request();
}

clientCode(new ProxySubject(new RealSubject()));
```

## Exemplo no mundo real (TypeScript)
Um proxy de cache evita chamadas repetidas a uma API de vídeos cara, guardando resultados já obtidos e delegando ao serviço real apenas quando necessário.

```typescript
// Interface comum.
interface VideoDownloader {
  download(videoId: string): string;
}

// Serviço real: faz a requisição cara.
class RealVideoDownloader implements VideoDownloader {
  download(videoId: string): string {
    console.log(`Baixando vídeo ${videoId} da rede...`);
    return `conteúdo-de-${videoId}`;
  }
}

// Proxy de cache: mesma interface, controla o acesso ao serviço.
class CachedVideoDownloader implements VideoDownloader {
  private cache = new Map<string, string>();

  constructor(private downloader: VideoDownloader) {}

  download(videoId: string): string {
    if (!this.cache.has(videoId)) {
      this.cache.set(videoId, this.downloader.download(videoId));
    } else {
      console.log(`Retornando ${videoId} do cache.`);
    }
    return this.cache.get(videoId)!;
  }
}

const downloader: VideoDownloader = new CachedVideoDownloader(
  new RealVideoDownloader(),
);
downloader.download("abc"); // baixa da rede
downloader.download("abc"); // vem do cache
```

## Relações com outros patterns
- O **Adapter** fornece uma interface diferente para o objeto envolvido, o **Proxy** fornece a mesma interface, e o **Decorator** fornece uma interface aprimorada.
- O **Decorator** e o **Proxy** têm estruturas similares, mas propósitos diferentes: ambos são construídos com composição e delegam trabalho a outro objeto, mas o Proxy normalmente gerencia o ciclo de vida do seu objeto de serviço por conta própria, enquanto a composição de Decoradores é sempre controlada pelo cliente.
- A **Facade** é semelhante ao Proxy por armazenar em buffer uma entidade complexa, mas, diferentemente do Proxy, a Facade tem uma interface distinta da do objeto de serviço.
