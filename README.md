# Design-patterns - como skills de IA

Catálogo dos **22 padrões de projeto** do clássico GoF (na seleção do
[refactoring.guru](https://refactoring.guru/pt-br/design-patterns/catalog), exceto o *Interpreter*),
escrito em **português (pt-BR)** no formato de **skills do Claude Code**. Cada
padrão é uma skill autônoma com **explicação**, **estrutura (participantes)**,
**quando aplicar** e **prós e contras**.

O objetivo é servir de **referência acionável** para humanos e, principalmente,
para agentes de IA (Claude Code e similares): dado um problema de design, escolher
o padrão certo e abrir a skill correspondente para o detalhe.

> 📖 Projeto **open source, não comercial** — use, copie, adapte e contribua à
> vontade, **desde que não seja para fins comerciais**. Veja [Licença](#licença).

## Para agentes de IA — comece por aqui

1. **`rules.md`** é o guia de seleção. Use as tabelas (criacionais / estruturais /
   comportamentais) e a seção *"Confusões comuns"* para **escolher** o padrão a
   partir da intenção do problema.
2. Abra a skill `skills/pattern-<slug>/SKILL.md` do padrão escolhido para o
   conteúdo completo.
3. O `description` no frontmatter de cada `SKILL.md` é o **gatilho**: descreve
   *quando* aquele padrão se aplica. Use-o para casar o problema do usuário com
   o padrão certo antes de recomendar uma solução.

Não invente padrões nem misture conceitos — em caso de dúvida entre dois padrões
parecidos (ex.: Strategy × State, Adapter × Decorator × Proxy), consulte a seção
*"Confusões comuns (desambiguação rápida)"* em `rules.md`.

## Estrutura do repositório

```
design-patterns/
├── README.md          ← este arquivo
├── rules.md           ← guia de seleção (escolha o padrão por intenção)
└── skills/
    └── pattern-<slug>/
        └── SKILL.md   ← uma skill por padrão (frontmatter name + description)
```

Cada `SKILL.md` segue o mesmo esqueleto:

```markdown
---
name: pattern-<slug>
description: Use ao… (gatilho — quando aplicar) + definição do padrão.
---

# Nome / Name (Categoria)
## Explicação
## Estrutura (o padrão)
## Quando aplicar
## Prós e contras
```

## Os 22 padrões

### Criacionais — *como objetos são criados*

| Padrão | Quando usar | Skill |
|---|---|---|
| Factory Method | Criar objetos sem acoplar a classes concretas; subclasses decidem o que instanciar. | `pattern-factory-method` |
| Abstract Factory | Criar **famílias** de objetos relacionados garantindo compatibilidade. | `pattern-abstract-factory` |
| Builder | Construir objetos complexos **passo a passo**, evitando construtores telescópicos. | `pattern-builder` |
| Prototype | Copiar/clonar objetos existentes sem depender das classes concretas. | `pattern-prototype` |
| Singleton | Garantir **uma única instância** com ponto de acesso global. | `pattern-singleton` |

### Estruturais — *como classes e objetos se compõem*

| Padrão | Quando usar | Skill |
|---|---|---|
| Adapter | Fazer interfaces **incompatíveis** colaborarem sem alterar o código original. | `pattern-adapter` |
| Bridge | Separar duas dimensões independentes que causam **explosão de subclasses**. | `pattern-bridge` |
| Composite | Tratar objetos individuais e grupos de forma **uniforme** em árvores. | `pattern-composite` |
| Decorator | Adicionar comportamentos em **tempo de execução**, combináveis, sem subclasses. | `pattern-decorator` |
| Facade | Oferecer interface **simples e única** para um subsistema complexo. | `pattern-facade` |
| Flyweight | Economizar **RAM** compartilhando estado comum entre muitos objetos. | `pattern-flyweight` |
| Proxy | **Controlar o acesso** a um objeto (lazy, cache, log, permissão, remoto). | `pattern-proxy` |

### Comportamentais — *como objetos interagem e distribuem responsabilidades*

| Padrão | Quando usar | Skill |
|---|---|---|
| Chain of Responsibility | Passar uma requisição por uma **cadeia de handlers**. | `pattern-chain-of-responsibility` |
| Command | Transformar uma operação em **objeto** (enfileirar, agendar, desfazer). | `pattern-command` |
| Iterator | Percorrer uma coleção **sem expor** sua representação interna. | `pattern-iterator` |
| Mediator | **Centralizar** a comunicação entre componentes, reduzindo acoplamento. | `pattern-mediator` |
| Memento | Salvar/restaurar **snapshots** de estado sem violar encapsulamento. | `pattern-memento` |
| Observer | **Notificar** vários objetos quando outro muda de estado. | `pattern-observer` |
| State | Mudar o comportamento conforme o **estado interno**. | `pattern-state` |
| Strategy | Trocar entre **variantes de um algoritmo** em tempo de execução. | `pattern-strategy` |
| Template Method | Fixar o **esqueleto** de um algoritmo e variar etapas nas subclasses. | `pattern-template-method` |
| Visitor | Adicionar **novas operações** a uma hierarquia sem alterar suas classes. | `pattern-visitor` |

## Instalação

Clone o repositório:

```bash
git clone https://github.com/eduardojfronza/design-patterns.git
```

### Usar como skills do Claude Code

O Claude Code carrega skills de `~/.claude/skills/` (global, para todos os
projetos) ou de `.claude/skills/` na raiz do projeto aberto — sempre com a pasta
`skills/` plana. Copie as skills para um desses locais:

**Linux / macOS**
```bash
cp -r skills/pattern-* ~/.claude/skills/
```

**Windows (PowerShell)**
```powershell
Copy-Item skills\pattern-* "$env:USERPROFILE\.claude\skills\" -Recurse
```

Depois disso, basta pedir ao Claude para aplicar um padrão (ex.: *"use o padrão
Strategy aqui"*) que a skill correspondente é acionada.

### Usar como referência (sem IA)

Os arquivos são Markdown puro: leia `rules.md` para escolher o padrão e abra o
`SKILL.md` correspondente. Funciona em qualquer editor, no GitHub ou em outro
assistente de IA que aceite contexto em texto.

## Contribuindo

Contribuições são bem-vindas! Para manter a consistência:

- Mantenha o formato de cada `SKILL.md` (frontmatter `name` + `description`, e as
  seções *Explicação*, *Estrutura*, *Quando aplicar*, *Prós e contras*).
- O `description` é o gatilho — descreva claramente *quando* usar o padrão.
- Ao adicionar/renomear um padrão, atualize também `rules.md` e as tabelas deste
  README.
- Correções de tradução, exemplos mais claros e desambiguações são especialmente
  úteis.

Abra uma *issue* ou um *pull request* com sua sugestão.

## Versionamento e releases

Releases são automatizados via GitHub Actions (`.github/workflows/release.yml`).
Para publicar uma nova versão, crie e envie uma tag no formato `v*`:

```bash
git tag v1.0.0
git push origin v1.0.0
```

O workflow gera a **GitHub Release** com notas automáticas (a partir dos commits
e PRs desde a última tag) e anexa um `.zip` com o catálogo (`skills/`, `rules.md`,
`README.md`, `LICENSE`). Usa-se [versionamento semântico](https://semver.org/lang/pt-BR/).

## Crédito

Conteúdo baseado no catálogo de design patterns do
[refactoring.guru](https://refactoring.guru/pt-br/design-patterns) (GoF), adaptado
para o formato de skills.

## Licença

Distribuído sob a licença **Creative Commons Atribuição-NãoComercial 4.0
Internacional (CC BY-NC 4.0)** — veja o arquivo [`LICENSE`](LICENSE).

Você **pode** copiar, distribuir, adaptar e criar a partir deste material,
desde que **dê o crédito apropriado**. Você **NÃO pode** usá-lo para **fins
comerciais** — incluindo vender, cobrar pelo material ou redistribuí-lo de forma
destinada a obter vantagem comercial ou compensação monetária.

Resumo oficial: <https://creativecommons.org/licenses/by-nc/4.0/deed.pt_BR>
