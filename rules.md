# Design Patterns (GoF / refactoring.guru) — guia de seleção

Catálogo dos 22 padrões de projeto do [refactoring.guru](https://refactoring.guru/pt-br/design-patterns/catalog)
(o GoF clássico, exceto o *Interpreter*). Cada pattern tem um skill próprio
`pattern-<nome>` com **explicação**, **estrutura** e **quando aplicar**.

Use esta tabela para **escolher** o pattern; abra o skill correspondente para o
detalhe. O nome do skill é o `pattern-<slug>` da última coluna.

## Como escolher (atalhos por intenção)

- **Criar objetos** sem acoplar a classes concretas → patterns **criacionais**.
- **Montar/compor estruturas** de classes e objetos → patterns **estruturais**.
- **Distribuir responsabilidades e comunicação** entre objetos → patterns **comportamentais**.

## Criacionais — *como objetos são criados*

| Pattern | Resolve / quando usar | Skill |
|---|---|---|
| **Factory Method** | Criar objetos sem acoplar o código às classes concretas; subclasses decidem o que instanciar. | `pattern-factory-method` |
| **Abstract Factory** | Criar **famílias** de objetos relacionados (usados em conjunto) garantindo compatibilidade. | `pattern-abstract-factory` |
| **Builder** | Construir objetos complexos **passo a passo**, evitando construtores telescópicos. | `pattern-builder` |
| **Prototype** | Copiar/clonar objetos existentes sem depender de suas classes concretas. | `pattern-prototype` |
| **Singleton** | Garantir **uma única instância** com ponto de acesso global (conexão, config, cache). | `pattern-singleton` |

## Estruturais — *como classes e objetos se compõem*

| Pattern | Resolve / quando usar | Skill |
|---|---|---|
| **Adapter** | Fazer interfaces **incompatíveis** colaborarem, sem alterar o código original. | `pattern-adapter` |
| **Bridge** | Separar duas dimensões independentes que estão causando **explosão combinatória** de subclasses. | `pattern-bridge` |
| **Composite** | Tratar objetos individuais e grupos de forma **uniforme** em estruturas de árvore. | `pattern-composite` |
| **Decorator** | Adicionar comportamentos a objetos em **tempo de execução**, de forma combinável, sem subclasses. | `pattern-decorator` |
| **Facade** | Oferecer uma interface **simples e única** para um subsistema complexo. | `pattern-facade` |
| **Flyweight** | Economizar **RAM** compartilhando estado comum entre muitos objetos semelhantes. | `pattern-flyweight` |
| **Proxy** | **Controlar o acesso** a um objeto (lazy, cache, log, permissão, remoto) de forma transparente. | `pattern-proxy` |

## Comportamentais — *como objetos interagem e distribuem responsabilidades*

| Pattern | Resolve / quando usar | Skill |
|---|---|---|
| **Chain of Responsibility** | Passar uma requisição por uma **cadeia de handlers** até algum tratá-la. | `pattern-chain-of-responsibility` |
| **Command** | Transformar uma operação em **objeto** (enfileirar, agendar, desfazer/refazer). | `pattern-command` |
| **Iterator** | Percorrer uma coleção **sem expor** sua representação interna. | `pattern-iterator` |
| **Mediator** | **Centralizar** a comunicação entre muitos componentes, reduzindo acoplamento. | `pattern-mediator` |
| **Memento** | Salvar e restaurar **snapshots** de estado sem violar encapsulamento (undo). | `pattern-memento` |
| **Observer** | **Notificar** vários objetos automaticamente quando outro muda de estado. | `pattern-observer` |
| **State** | Mudar o comportamento conforme o **estado interno**, eliminando grandes condicionais. | `pattern-state` |
| **Strategy** | Trocar entre **variantes de um algoritmo** em tempo de execução. | `pattern-strategy` |
| **Template Method** | Fixar o **esqueleto** de um algoritmo na superclasse e variar etapas nas subclasses. | `pattern-template-method` |
| **Visitor** | Adicionar **novas operações** a uma hierarquia sem alterar suas classes. | `pattern-visitor` |

## Confusões comuns (desambiguação rápida)

- **Strategy × State:** Strategy troca *como* fazer algo (algoritmos independentes); State troca o comportamento conforme o *estado* (estados podem se conhecer e transicionar entre si).
- **Adapter × Decorator × Proxy:** Adapter *muda a interface*; Decorator *adiciona comportamento* mantendo a interface; Proxy *controla o acesso* mantendo a interface.
- **Factory Method × Abstract Factory:** Factory Method cria **um** produto via herança; Abstract Factory cria **famílias** de produtos via composição.
- **Composite × Decorator:** ambos têm estrutura recursiva, mas Composite *agrega* filhos (todo/parte) e Decorator *envolve* um único objeto para estender.
- **Command × Strategy:** Command encapsula uma *requisição/ação* (com undo, fila); Strategy encapsula *formas diferentes de fazer a mesma coisa*.
