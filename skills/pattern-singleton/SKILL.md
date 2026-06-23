---
name: pattern-singleton
description: Use ao precisar garantir que uma classe tenha apenas uma única instância e fornecer um ponto de acesso global a ela — por exemplo, para um objeto compartilhado como conexão de banco, configuração ou cache. Singleton (Singleton) é um padrão de projeto criacional que garante que uma classe tenha apenas uma instância, enquanto provê um ponto de acesso global para essa instância.
---

# Singleton / Singleton (Criacional)

## Explicação
O Singleton resolve dois problemas ao mesmo tempo, o que viola o princípio de responsabilidade única. O primeiro problema é garantir que uma classe tenha apenas uma instância. Por que alguém iria querer controlar quantas instâncias uma classe tem? O motivo mais comum é controlar o acesso a algum recurso compartilhado — por exemplo, um banco de dados ou um arquivo. Em vez de criar um novo objeto a cada vez, você quer reutilizar o mesmo objeto já criado, por qualquer parte do código.

O segundo problema é prover um ponto de acesso global a essa instância. Lembra daquelas variáveis globais que você (espera-se que) usou para armazenar objetos essenciais? Embora muito úteis, elas também são muito inseguras, pois qualquer código pode potencialmente sobrescrever o conteúdo dessas variáveis e quebrar a aplicação. Assim como uma variável global, o padrão Singleton permite acessar algum objeto de qualquer lugar do programa, mas também protege essa instância de ser sobrescrita por outro código.

Todas as implementações do Singleton têm dois passos em comum: tornar o construtor padrão privado, para impedir que outros objetos usem o operador `new` com a classe Singleton; e criar um método estático de criação que age como construtor. Por baixo dos panos, esse método chama o construtor privado para criar o objeto e o salva num campo estático. Todas as chamadas seguintes a esse método retornam o objeto que já está em cache.

Se o seu código tem acesso à classe Singleton, então ele consegue chamar o método estático dela. Assim, sempre que esse método é chamado, o mesmo objeto é retornado.

## Estrutura (o padrão)
Participantes:
1. **Singleton** — declara o método estático `obterInstancia` (ou equivalente) que retorna sempre a mesma instância da sua própria classe. O construtor do Singleton deve ser escondido do código cliente (tornado privado). A chamada ao método estático deve ser a única forma de obter o objeto Singleton.

Como funciona: na primeira chamada ao método estático de acesso, a instância é criada e armazenada num campo estático; nas chamadas seguintes, a instância já armazenada em cache é retornada, garantindo unicidade e acesso global.

## Quando aplicar
- Use o Singleton quando uma classe do seu programa deve ter apenas uma única instância disponível para todos os clientes (por exemplo, um único objeto de banco de dados compartilhado por diferentes partes do programa).
- Use quando você precisar de um controle mais rígido sobre variáveis globais. Diferente de variáveis globais, o Singleton garante que só exista uma instância da classe, e ninguém além da própria classe consegue substituí-la.

## Prós e contras
**Prós:**
- Você tem certeza de que uma classe tem apenas uma única instância.
- Você ganha um ponto de acesso global para essa instância.
- O objeto Singleton é inicializado apenas quando é requisitado pela primeira vez (inicialização preguiçosa).

**Contras:**
- Viola o princípio de responsabilidade única, pois resolve dois problemas de uma só vez.
- Pode mascarar um mau design, por exemplo, quando componentes do programa sabem demais uns sobre os outros.
- Requer tratamento especial em ambientes multithread, para que múltiplas threads não criem várias instâncias.
- Pode ser difícil escrever testes unitários do código cliente, pois muitos frameworks de teste dependem de herança ao produzir objetos mock; como o construtor é privado e não é possível sobrescrever métodos estáticos na maioria das linguagens, será preciso uma forma criativa de fazer o mock do Singleton.

## Exemplo conceitual (TypeScript)
O exemplo mostra o participante único do padrão: uma classe `Singleton` com construtor privado e um método estático `getInstance` que sempre retorna a mesma instância em cache.

```typescript
class Singleton {
  private static instance: Singleton;

  // Construtor privado impede o uso de `new` fora da classe.
  private constructor() {}

  // Ponto de acesso global: cria na primeira chamada e reusa nas seguintes.
  static getInstance(): Singleton {
    if (!Singleton.instance) {
      Singleton.instance = new Singleton();
    }
    return Singleton.instance;
  }

  someBusinessLogic(): string {
    return 'Executando lógica no Singleton';
  }
}

// Cliente: todas as chamadas retornam o mesmo objeto.
const s1 = Singleton.getInstance();
const s2 = Singleton.getInstance();
console.log(s1 === s2); // true — instância única
console.log(s1.someBusinessLogic());
```

## Exemplo no mundo real (TypeScript)
Um pool de conexão de banco de dados compartilhado por toda a aplicação. A configuração é lida e a conexão é estabelecida uma única vez, e qualquer parte do código acessa o mesmo objeto.

```typescript
interface QueryResult {
  rows: unknown[];
}

class Database {
  private static instance: Database;
  private connectionString: string;

  private constructor() {
    // Inicialização "cara" feita apenas uma vez (inicialização preguiçosa).
    this.connectionString = process.env.DB_URL ?? 'mysql://localhost:3306/app';
    console.log(`Conectando ao banco: ${this.connectionString}`);
  }

  static getInstance(): Database {
    if (!Database.instance) {
      Database.instance = new Database();
    }
    return Database.instance;
  }

  query(sql: string): QueryResult {
    console.log(`Executando: ${sql}`);
    return { rows: [] };
  }
}

// Diferentes módulos compartilham a mesma conexão, sem reabri-la.
const repoUsuarios = Database.getInstance();
const repoPedidos = Database.getInstance();

repoUsuarios.query('SELECT * FROM usuarios');
repoPedidos.query('SELECT * FROM pedidos');

console.log(repoUsuarios === repoPedidos); // true — mesma conexão reutilizada
```

## Relações com outros patterns
- Uma classe de Facade pode frequentemente ser transformada em Singleton, já que normalmente basta um único objeto de facade.
- O Flyweight lembraria o Singleton se você conseguisse reduzir todos os estados compartilhados a um único objeto, mas há diferenças fundamentais: deve existir apenas uma instância de Singleton, enquanto uma classe Flyweight pode ter múltiplas instâncias com estados intrínsecos diferentes.
- Fábricas Abstratas, Builders e Prototypes podem todos ser implementados como Singletons.
