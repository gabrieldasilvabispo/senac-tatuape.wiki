> Fundamentos de banco de dados relacionais: criação de bancos, tabelas, registros, tipos de dados, chave primária e primeiros comandos SQL com XAMPP, phpMyAdmin e MySQL Workbench.
 
---
 
## Sumário
 
- [O que é um Banco de Dados?](#o-que-é-um-banco-de-dados)
- [Estrutura de um Banco de Dados](#estrutura-de-um-banco-de-dados)
- [XAMPP — Servidor Local](#xampp--servidor-local)
- [MySQL Workbench](#mysql-workbench)
- [Tipos de Dados](#tipos-de-dados)
- [Comandos SQL — Banco e Tabela](#comandos-sql--banco-e-tabela)
- [Chave Primária (Primary Key)](#chave-primária-primary-key)
- [Criando a Estrutura Completa e Correta](#criando-a-estrutura-completa-e-correta)
- [Manipulando Dados](#manipulando-dados)
- [Boas Práticas](#boas-práticas)
---
 
## O que é um Banco de Dados?
 
Um **Banco de Dados** (*Database*) é um sistema utilizado para armazenar informações de forma organizada. Essas informações normalmente vêm de formulários, sistemas, aplicativos ou sites.
 
> **Analogia:** imagine um grande arquivo de escritório.
> - O **armário inteiro** = o Banco de Dados
> - Cada **gaveta** = uma Tabela
> - Cada **folha** = um Registro
> - Cada **informação escrita na folha** = um campo da tabela
 
**Exemplo prático:** um cadastro de escola onde cada aluno preenche um formulário com nome, data de nascimento, sexo, altura, peso e nacionalidade. Todos esses dados precisam ser guardados em algum lugar — esse lugar é o banco de dados.
 
---
 
## Estrutura de um Banco de Dados
 
A organização segue uma hierarquia de três níveis:
 
```
Banco de Dados
│
├── Tabela Pessoas
│      ├── Registro 1
│      ├── Registro 2
│      └── Registro 3
│
├── Tabela Produtos
│
└── Tabela Funcionários
```
 
| Nível | O que é | Analogia |
|---|---|---|
| **Banco de Dados** | Contêiner de tudo | Armário de arquivo |
| **Tabela** | Organiza informações do mesmo tipo | Gaveta do armário |
| **Registro** | Uma única linha cadastrada | Folha dentro da gaveta |
| **Campo** | Uma coluna da tabela | Informação escrita na folha |
 
### O que é um Registro?
 
Um registro representa **uma única entrada cadastrada** — é uma linha completa da tabela.
 
**Exemplo:**
 
| Nome | Nascimento | Sexo |
|---|---|---|
| Gabriel | 29/05/2007 | M |
 
Toda essa linha é um registro.
 
### O que é uma Tabela?
 
A tabela organiza informações do mesmo tipo em linhas (registros) e colunas (campos). Cada coluna possui um tipo específico de dado.
 
---
 
## XAMPP — Servidor Local
 
O **XAMPP** é um pacote de programas que cria um **servidor local** — tudo funciona apenas no próprio computador, sem precisar de hospedagem externa. É usado para desenvolver e testar sistemas antes de publicá-los na internet.
 
> 💡 É como montar uma "internet particular" dentro do computador — permite testar sem custos e sem risco de afetar um sistema em produção.
 
### Componentes utilizados
 
| Serviço | Função |
|---|---|
| **Apache** | Servidor web — interpreta páginas PHP e disponibiliza o sistema |
| **MySQL** | Banco de Dados — armazena todas as informações |
 
### Iniciando o XAMPP
 
```
1. Abrir o XAMPP
2. Clicar em Start → Apache
3. Clicar em Start → MySQL
```
 
Quando ambos estiverem com a barra **em verde**, estão funcionando corretamente.
 
### phpMyAdmin
 
Após iniciar o MySQL, clique em **Admin** — o navegador abrirá automaticamente o **phpMyAdmin**.
 
O phpMyAdmin é uma **interface gráfica** para administrar bancos de dados. Com ele é possível criar bancos, criar tabelas, inserir, alterar e excluir dados — tudo visualmente, sem precisar escrever SQL.
 
#### Criando um banco pelo phpMyAdmin
 
```
Menu esquerdo → Novo → escolher um nome → Criar
```
 
Após criar, o phpMyAdmin abre automaticamente a tela para criar a primeira tabela.
 
---
 
## MySQL Workbench
 
O **MySQL Workbench** é um editor especializado em SQL — facilita o desenvolvimento com destaque de sintaxe, organização dos comandos, execução rápida e visualização de erros.
 
### Criando a conexão
 
```
1. Clicar em +
2. Preencher:
   - Connection Name: qualquer nome (ex: Servidor Local)
   - Hostname: localhost ou 127.0.0.1
   - Porta: 3306
   - Usuário: root
3. Clicar em OK
4. Abrir a conexão criada
```
 
| Campo | Valor padrão | Por quê |
|---|---|---|
| Hostname | `localhost` ou `127.0.0.1` | Ambos representam o próprio computador |
| Porta | `3306` | Porta padrão do MySQL (verificável no XAMPP) |
| Usuário | `root` | Usuário administrador criado pelo XAMPP |
 
### Áreas do Workbench
 
| Área | Função |
|---|---|
| **Editor SQL** | Onde os comandos são escritos |
| **Resultado** (parte inferior) | Exibe erros, mensagens e resultado das consultas |
| **Schemas** (canto inferior esquerdo) | Lista todos os bancos existentes |
 
### Criando um banco pelo Workbench
 
```
Botão direito em Schemas → Create Schema → escolher nome → Apply → Apply → Finish
```
 
### Executando comandos
 
Use `Ctrl + Enter` ou o botão do **raio** para executar comandos no Workbench.
 
---
 
## Tipos de Dados
 
Os tipos de dados definem qual tipo de informação cada coluna pode armazenar — o banco precisa saber como tratar cada valor para armazená-lo e compará-lo corretamente.
 
| Tipo | O que armazena | Quando usar | Exemplo |
|---|---|---|---|
| `VARCHAR(n)` | Texto de tamanho variável (até n caracteres) | Nomes, e-mails, endereços | `'Gabriel'`, `'São Paulo'` |
| `CHAR(n)` | Texto de tamanho fixo | Sexo, UF, siglas curtas | `'M'`, `'SP'` |
| `INT` | Números inteiros | Idades, quantidades, IDs | `18`, `250` |
| `FLOAT` | Números decimais (precisão simples) | Valores aproximados | `72.5`, `1.80` |
| `DECIMAL(t,d)` | Números decimais com precisão exata | Dinheiro, peso, altura | `72.50`, `1.65` |
| `DATE` | Datas | Data de nascimento, datas em geral | `2007-05-29` |
| `ENUM(v1,v2)` | Lista de valores permitidos | Sexo, status, categorias | `'m'`, `'f'`, `'o'` |
 
> 💡 **VARCHAR vs CHAR:** `VARCHAR` ocupa apenas o espaço necessário para o texto armazenado — `'Ana'` ocupa 3 bytes em um `VARCHAR(50)`. `CHAR` sempre ocupa o tamanho fixo declarado — `'M'` em `CHAR(1)` ocupa exatamente 1 byte. Para campos curtos e fixos (sexo, UF), `CHAR` é ligeiramente mais eficiente.
 
> 💡 **FLOAT vs DECIMAL:** `FLOAT` pode ter pequenas imprecisões de arredondamento — aceitável para medidas aproximadas. `DECIMAL` armazena com precisão exata — **obrigatório para dinheiro** e recomendado para peso e altura.
 
> 💡 **DATE:** o MySQL armazena datas no formato `AAAA-MM-DD`. Para exibir no formato brasileiro (`DD/MM/AAAA`), usa-se a função `DATE_FORMAT()` nas consultas.
 
---
 
## Comandos SQL — Banco e Tabela
 
### Criar um banco de dados
 
```sql
CREATE DATABASE cadastro;
```
 
### Criar um banco com suporte a caracteres especiais (recomendado)
 
```sql
CREATE DATABASE cadastro
DEFAULT CHARACTER SET utf8
DEFAULT COLLATE utf8_general_ci;
```
 
| Cláusula | O que faz |
|---|---|
| `DEFAULT CHARACTER SET utf8` | Define a codificação — permite armazenar acentos, cedilha e caracteres especiais |
| `DEFAULT COLLATE utf8_general_ci` | Define as regras de comparação — `ci` significa *case insensitive* (maiúsculas e minúsculas são equivalentes nas comparações) |
 
> 💡 Sempre crie bancos com `utf8` se o sistema precisar armazenar nomes em português — sem isso, acentos e cedilhas podem ser armazenados incorretamente.
 
### Selecionar o banco ativo
 
```sql
USE cadastro;
```
 
> ⚠️ **Este comando é obrigatório antes de criar tabelas.** Sem ele, o MySQL não sabe em qual banco executar os próximos comandos e retorna erro. Execute sempre `USE nome_do_banco;` antes de criar ou manipular tabelas.
 
### Criar uma tabela
 
```sql
USE cadastro;
 
CREATE TABLE pessoas (
    nome        VARCHAR(50) NOT NULL,
    nascimento  DATE,
    sexo        ENUM('f','m','o'),
    peso        DECIMAL(5,2),
    altura      DECIMAL(3,2),
    nacionalidade VARCHAR(30) DEFAULT 'Brasileiro'
) DEFAULT CHARSET=utf8;
```
 
#### Explicação campo por campo
 
| Campo | Tipo | Detalhe |
|---|---|---|
| `nome` | `VARCHAR(50) NOT NULL` | Texto de até 50 caracteres — **obrigatório** (não pode ficar vazio) |
| `nascimento` | `DATE` | Data de nascimento — preferível a `idade` (veja [Boas Práticas](#boas-práticas)) |
| `sexo` | `ENUM('f','m','o')` | Aceita apenas os valores `f`, `m` ou `o` — rejeita qualquer outro |
| `peso` | `DECIMAL(5,2)` | Até 5 dígitos no total, sendo 2 decimais (ex: `999.99`) |
| `altura` | `DECIMAL(3,2)` | Até 3 dígitos, sendo 2 decimais (ex: `1.80`) |
| `nacionalidade` | `VARCHAR(30) DEFAULT 'Brasileiro'` | Se nenhum valor for informado, assume `'Brasileiro'` automaticamente |
 
### Visualizar a estrutura de uma tabela
 
```sql
DESCRIBE pessoas;
-- ou forma abreviada:
DESC pessoas;
```
 
O MySQL exibe os nomes dos campos, tipos, restrições e chaves configuradas.
 
### Excluir uma tabela
 
```sql
DROP TABLE pessoas;
```
 
> ⚠️ Remove a tabela e **todos os dados** permanentemente — sem confirmação e sem lixeira.
 
### Excluir um banco de dados
 
```sql
DROP DATABASE cadastro;
```
 
> ⚠️ Remove o banco inteiro junto com todas as tabelas e registros. Use com extremo cuidado.
 
---
 
## Chave Primária (Primary Key)
 
### O problema
 
Sem chave primária, nada impede que o mesmo registro seja cadastrado várias vezes. Como diferenciar duas pessoas com o mesmo nome e data de nascimento?
 
### O que é a Chave Primária
 
É um campo que **identifica cada registro de forma única** — nenhum valor pode se repetir na tabela e o campo não pode ser nulo.
 
| Exemplo de Chave Primária | Contexto |
|---|---|
| CPF | Pessoas físicas |
| CNPJ | Empresas |
| Matrícula | Alunos ou funcionários |
| `id` (gerado automaticamente) | Sistemas em geral |
 
> 💡 Na maioria dos sistemas usa-se um campo chamado `id` com **AUTO_INCREMENT** — o banco gera automaticamente um número único e crescente para cada novo registro, sem precisar informar manualmente.
 
### Criando uma tabela com Chave Primária
 
```sql
USE cadastro;
 
CREATE TABLE pessoas (
    id            INT NOT NULL AUTO_INCREMENT,
    nome          VARCHAR(50) NOT NULL,
    nascimento    DATE,
    sexo          ENUM('f','m','o'),
    peso          DECIMAL(5,2),
    altura        DECIMAL(3,2),
    nacionalidade VARCHAR(30) DEFAULT 'Brasileiro',
    PRIMARY KEY (id)
) DEFAULT CHARSET=utf8;
```
 
| Elemento | O que faz |
|---|---|
| `id INT NOT NULL` | Campo numérico inteiro, obrigatório |
| `AUTO_INCREMENT` | O banco gera o valor automaticamente (1, 2, 3...) |
| `PRIMARY KEY (id)` | Define `id` como a chave primária da tabela |
 
> 💡 Com `AUTO_INCREMENT`, ao inserir um registro você **não precisa informar o `id`** — o banco atribui o próximo número disponível automaticamente. Se um registro for excluído, o número não é reutilizado.
 
---
 
## Manipulando Dados
 
### Inserir um registro
 
```sql
INSERT INTO pessoas
(nome, nascimento, sexo, peso, altura, nacionalidade)
VALUES
('Gabriel', '2007-05-29', 'm', 70.00, 1.65, 'Brasileiro');
```
 
> 💡 Note que `id` não foi informado — o `AUTO_INCREMENT` cuida disso. Cada valor em `VALUES` corresponde à coluna listada na mesma posição.
 
### Consultar todos os registros
 
```sql
SELECT * FROM pessoas;
```
 
| Parte | Significado |
|---|---|
| `SELECT` | Selecionar dados |
| `*` | Todas as colunas |
| `FROM pessoas` | Da tabela `pessoas` |
 
O resultado é uma lista com todos os registros cadastrados na tabela.
 
---
 
## Boas Práticas
 
| Prática | Por quê |
|---|---|
| Sempre execute `USE banco;` antes de criar tabelas | Sem isso o MySQL não sabe onde criar e retorna erro |
| Use `DATE` em vez de um campo `idade` | A idade muda todo ano — `DATE` permite calcular automaticamente quando necessário |
| Use `DECIMAL` para peso, altura e dinheiro | `FLOAT` pode ter imprecisões de arredondamento |
| Sempre defina uma Chave Primária | Garante que cada registro seja único e identificável |
| Crie bancos com `utf8` | Garante suporte correto a acentos e caracteres especiais |
| Use `SELECT * FROM tabela;` após inserções | Confirma se os dados foram gravados corretamente |
| Evite `DROP TABLE` e `DROP DATABASE` sem certeza | Apagam dados permanentemente sem confirmação |
 
---
 
*Documentação produzida durante o Curso Técnico de Informática — Senac Tatuapé*
 
