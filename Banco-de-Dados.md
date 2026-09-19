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
- [AUTO_INCREMENT e Inserção de Registros](#autoincrement-e-inserção-de-registros)
- [Fluxo Completo de Criação do Banco](#fluxo-completo-de-criação-do-banco)
- [Projeto Prático — Banco de Vendas](#projeto-prático--banco-de-vendas)
- [Boas Práticas](#boas-práticas)
- [ALTER TABLE — Alterando a Estrutura das Tabelas](#alter-table--alterando-a-estrutura-das-tabelas)
- [UPDATE, DELETE, TRUNCATE e Backup](#update-delete-truncate-e-backup)
- [Filtrando e Ordenando Registros (SELECT avançado)](#filtrando-e-ordenando-registros-select-avançado)
- [DISTINCT e Funções de Agregação](#distinct-e-funções-de-agregação)
- [GROUP BY e HAVING](#group-by-e-having)
- [Modelo Relacional e Relacionamentos](#modelo-relacional-e-relacionamentos)
- [JOIN — Relacionamento N:N na Prática](#join--relacionamento-nn-na-prática)
  - [Continuação — Relacionamento entre Tabelas](#continuação--relacionamento-entre-tabelas)
    - [Aula — 26/08/2026](#aula--26082026)
    - [Adicionando uma coluna](#adicionando-uma-coluna)
    - [Visualizando a estrutura das tabelas](#visualizando-a-estrutura-das-tabelas)
    - [Adicionando a chave estrangeira](#adicionando-a-chave-estrangeira)
    - [Relacionando o estudante ao curso](#relacionando-o-estudante-ao-curso)
    - [Aula — 31/08/2026](#aula--31082026)
    - [Vinculando o estudante 5 ao curso 2](#vinculando-o-estudante-5-ao-curso-2)
    - [Consultando as tabelas](#consultando-as-tabelas)
    - [Excluindo cursos](#excluindo-cursos)
    - [Juntando as tabelas](#juntando-as-tabelas)
    - [INNER JOIN](#inner-join)
    - [Apelido para as tabelas](#apelido-para-as-tabelas)
    - [LEFT JOIN](#left-join)
    - [RIGHT JOIN](#right-join)
    - [RIGHT OUTER JOIN](#right-outer-join)
    - [Chave estrangeira e integridade](#chave-estrangeira-e-integridade)
    - [Referência rápida — Relacionamento entre tabelas](#referência-rápida--relacionamento-entre-tabelas)
- [Biblioteca — Chaves Estrangeiras e Relacionamentos](#biblioteca--chaves-estrangeiras-e-relacionamentos)
  - [Selecionando o banco biblioteca](#selecionando-o-banco-biblioteca)
  - [Criando a tabela autores](#criando-a-tabela-autores)
  - [Relacionando livros e autores](#relacionando-livros-e-autores)
  - [Criando a tabela categoria](#criando-a-tabela-categoria)
  - [Relacionando livros e categorias](#relacionando-livros-e-categorias)
  - [Estrutura final dos relacionamentos](#estrutura-final-dos-relacionamentos)
  - [Atualizando livros já existentes](#atualizando-livros-já-existentes)
  - [Referência rápida — Biblioteca](#referência-rápida--biblioteca)


- [JAPDV — Fornecedores, Produtos e Estoque](#japdv--fornecedores-produtos-e-estoque)
- [JAPDV — Vendas, Itens da Venda e Agregação](#japdv--vendas-itens-da-venda-e-agregação)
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
 
## AUTO_INCREMENT e Inserção de Registros
 
### O problema da tabela sem Chave Primária
 
Sem Chave Primária, nada impede registros duplicados:
 
| Nome | Nascimento |
|---|---|
| Gabriel | 29/05/2007 |
| Gabriel | 29/05/2007 |
 
O banco não consegue distinguir os dois registros. Em sistemas reais isso gera erros graves — relatórios incorretos, exclusões que afetam o registro errado, inconsistências em relacionamentos entre tabelas.
 
> **Analogia:** em uma sala de aula, mesmo que existam dois alunos chamados João, cada um tem um RA (Registro Acadêmico) diferente. O nome pode repetir — o identificador nunca.
 
### Como o AUTO_INCREMENT funciona
 
Com `AUTO_INCREMENT`, o MySQL gera um número sequencial automaticamente para cada novo registro:
 
| Registro | id gerado |
|---|---|
| Primeiro | 1 |
| Segundo | 2 |
| Terceiro | 3 |
 
> 💡 Os números são **sequenciais e nunca reutilizados** — se um registro com `id = 3` for excluído, o próximo inserido receberá `id = 4`, não `id = 3`. Isso garante que identificadores antigos nunca se confundam com novos registros.
 
### Inserindo com DEFAULT (forma recomendada)
 
Em vez de informar o `id` manualmente (o que pode causar conflito com valores já existentes), usa-se `DEFAULT`:
 
```sql
INSERT INTO pessoas
(id, nome, nascimento, sexo, peso, altura, nacionalidade)
VALUES
(DEFAULT, 'Gabriel', '2007-05-29', 'm', 70.00, 1.65, 'Brasileiro');
```
 
`DEFAULT` instrui o MySQL a usar o valor padrão da coluna — como `id` tem `AUTO_INCREMENT`, o banco gera o próximo número disponível automaticamente.
 
> ⚠️ Informar o `id` manualmente funciona, mas é arriscado — se o número já existir, o banco retorna erro de chave duplicada. Use sempre `DEFAULT` para chaves com `AUTO_INCREMENT`.
 
### Inserindo vários registros de uma vez
 
O SQL permite inserir múltiplos registros em um único comando, separando os grupos de valores por vírgula:
 
```sql
INSERT INTO pessoas
(id, nome, nascimento, sexo, peso, altura, nacionalidade)
VALUES
(DEFAULT, 'Gabriel', '2007-05-29', 'm', 70.00, 1.65, 'Brasileiro'),
(DEFAULT, 'João',    '2007-07-10', 'm', 78.00, 1.73, DEFAULT),
(DEFAULT, 'Douglas', '2003-09-17', 'm', 70.00, 1.35, DEFAULT),
(DEFAULT, 'Cleiton', '2001-05-13', 'm', 64.00, 1.85, DEFAULT),
(DEFAULT, 'Jones',   '2009-02-19', 'm', 69.00, 1.76, 'Espanhol'),
(DEFAULT, 'Lucas',   '2006-02-20', 'm', 86.00, 1.95, 'Estadunidense');
```
 
> 💡 `DEFAULT` no campo `nacionalidade` aplica o valor padrão definido na tabela — neste caso, `'Brasileiro'`. Isso evita ter que repetir o valor toda vez que ele for o mais comum.
 
Após inserir, consulte para confirmar:
 
```sql
SELECT * FROM pessoas;
```
 
---
 
## Fluxo Completo de Criação do Banco
 
Sequência correta para criar e popular um banco do zero:
 
```sql
-- 1. Criar o banco com suporte a UTF-8
CREATE DATABASE cadastro
DEFAULT CHARACTER SET utf8
DEFAULT COLLATE utf8_general_ci;
 
-- 2. Selecionar o banco
USE cadastro;
 
-- 3. Criar a tabela com Chave Primária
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
 
-- 4. Conferir a estrutura criada
DESCRIBE pessoas;
 
-- 5. Inserir registros
INSERT INTO pessoas
(id, nome, nascimento, sexo, peso, altura, nacionalidade)
VALUES
(DEFAULT, 'Gabriel', '2007-05-29', 'm', 70.00, 1.65, 'Brasileiro');
 
-- 6. Consultar os dados inseridos
SELECT * FROM pessoas;
```
 
| Etapa | Comando | Por quê |
|---|---|---|
| Criar banco | `CREATE DATABASE` | Define o contêiner principal |
| Selecionar banco | `USE` | Obrigatório antes de qualquer operação |
| Criar tabela | `CREATE TABLE` | Define a estrutura dos dados |
| Conferir estrutura | `DESCRIBE` | Valida se a tabela foi criada corretamente |
| Inserir dados | `INSERT INTO` | Popula a tabela |
| Consultar dados | `SELECT *` | Confirma que os dados foram gravados |
 
---
 
## Projeto Prático — Banco de Vendas
 
Banco de dados separado para gerenciar produtos de uma loja.
 
### Criando o banco
 
```sql
CREATE DATABASE vendas
DEFAULT CHARACTER SET utf8
DEFAULT COLLATE utf8_general_ci;
 
USE vendas;
```
 
### Criando a tabela de produtos
 
```sql
CREATE TABLE produtos (
    codigoProduto INT NOT NULL AUTO_INCREMENT,
    nomeProduto   VARCHAR(50) NOT NULL,
    precoProduto  DECIMAL(10,2) NOT NULL,
    PRIMARY KEY (codigoProduto)
) DEFAULT CHARSET=utf8;
```
 
| Campo | Tipo | Detalhe |
|---|---|---|
| `codigoProduto` | `INT AUTO_INCREMENT` | Identificador único gerado automaticamente |
| `nomeProduto` | `VARCHAR(50) NOT NULL` | Nome do produto — obrigatório |
| `precoProduto` | `DECIMAL(10,2) NOT NULL` | Preço com até 10 dígitos e 2 casas decimais — obrigatório |
 
> 💡 `DECIMAL(10,2)` para preços: suporta valores de até `99.999.999,99` — suficiente para qualquer produto. `NOT NULL` impede que um produto seja cadastrado sem preço, o que causaria erros em cálculos de vendas.
 
### Verificando a estrutura
 
```sql
DESCRIBE produtos;
```
 
### Inserindo produtos
 
```sql
INSERT INTO produtos
(codigoProduto, nomeProduto, precoProduto)
VALUES
(DEFAULT, 'Arroz',        23.50),
(DEFAULT, 'Feijão',       50.00),
(DEFAULT, 'Salgadinho',   12.00),
(DEFAULT, 'Café',         70.00),
(DEFAULT, 'Chocolate',    40.00),
(DEFAULT, 'Picanha',     100.99),
(DEFAULT, 'Frango',       32.40),
(DEFAULT, 'Chiclete',     10.50),
(DEFAULT, 'Sorvete',      49.99),
(DEFAULT, 'Refrigerante', 20.78);
```
 
> 💡 Valores numéricos como preços **não precisam de aspas** — `23.50` é um número; `'23.50'` seria texto. O MySQL pode converter automaticamente em alguns casos, mas a prática correta é sempre inserir números sem aspas e textos com aspas.
 
### Consultando os produtos
 
```sql
SELECT * FROM produtos;
```
 
O banco exibirá todos os produtos com seus códigos automáticos e preços.
 
---
 
## ALTER TABLE — Alterando a Estrutura das Tabelas
 
### O que é
 
O comando `ALTER TABLE` modifica a estrutura de uma tabela **já existente** — sem precisar recriá-la do zero.
 
| Comando | O que faz |
|---|---|
| `CREATE TABLE` | Cria uma tabela nova |
| `ALTER TABLE` | Reforma uma tabela existente |
 
> **Analogia:** uma tabela é como uma casa. `CREATE TABLE` constrói a casa; `ALTER TABLE` reforma — adiciona quartos, remove paredes, troca portas — sem demolir tudo.
 
Com `ALTER TABLE` é possível:
 
- Adicionar ou remover colunas
- Alterar o tipo ou as restrições de um campo
- Renomear colunas ou a tabela inteira
- Reposicionar colunas
- Adicionar ou remover Chaves Primárias
---
 
### Referência rápida — comandos ALTER TABLE
 
| Comando | Função |
|---|---|
| `ADD COLUMN` | Adiciona uma nova coluna |
| `DROP COLUMN` | Remove uma coluna (e seus dados) |
| `MODIFY COLUMN` | Altera tipo de dado ou restrições de uma coluna |
| `CHANGE COLUMN` | Renomeia uma coluna e permite alterar tipo e restrições |
| `RENAME TO` | Renomeia a tabela |
| `FIRST` | Posiciona a coluna como a primeira da tabela |
| `AFTER coluna` | Posiciona a nova coluna logo após outra coluna |
| `ADD PRIMARY KEY` | Define uma Chave Primária para a tabela |
 
---
 
### Adicionando uma coluna
 
```sql
ALTER TABLE pessoas
ADD COLUMN profissao VARCHAR(20);
```
 
Sem indicar posição, o MySQL adiciona a coluna **no final** da tabela.
 
**Antes:** `id | nome | nascimento | sexo | ...`
**Depois:** `id | nome | nascimento | sexo | ... | profissao`
 
> 💡 Sempre execute `DESCRIBE pessoas;` após alterações para confirmar que a mudança foi aplicada corretamente.
 
---
 
### Posicionando a coluna — AFTER e FIRST
 
O MySQL não possui `BEFORE` — para controlar a posição usa-se `AFTER` (após uma coluna) ou `FIRST` (primeira posição).
 
#### Colocar após uma coluna específica
 
```sql
-- Primeiro remove a coluna existente
ALTER TABLE pessoas
DROP COLUMN profissao;
 
-- Depois recria na posição correta
ALTER TABLE pessoas
ADD COLUMN profissao VARCHAR(20) AFTER nome;
```
 
**Resultado:** `id | nome | profissao | nascimento | ...`
 
#### Colocar na primeira posição
 
```sql
ALTER TABLE pessoas
ADD COLUMN codigo INT FIRST;
```
 
**Resultado:** `codigo | id | nome | profissao | ...`
 
#### Remover uma coluna
 
```sql
ALTER TABLE pessoas
DROP COLUMN codigo;
```
 
> ⚠️ `DROP COLUMN` remove a coluna **e todos os dados armazenados nela** — permanentemente. Não há lixeira ou desfazer.
 
---
 
### Alterando tipo e restrições — MODIFY COLUMN
 
```sql
ALTER TABLE pessoas
MODIFY COLUMN profissao VARCHAR(30) NOT NULL DEFAULT '';
```
 
O que mudou neste exemplo:
- Tamanho: de `VARCHAR(20)` para `VARCHAR(30)`
- Restrição: campo passa a ser `NOT NULL` (obrigatório)
- Valor padrão: `''` (string vazia) quando nenhum valor for informado
> ⚠️ **Por que aparece um aviso (⚠️)?** Ao tornar um campo `NOT NULL` em uma tabela que já tem registros, o MySQL pode encontrar linhas com valor nulo nessa coluna — isso gera um *truncation warning*. Para evitar, sempre defina um `DEFAULT` ao adicionar `NOT NULL` em tabelas com dados existentes.
 
---
 
### Renomeando uma coluna — CHANGE COLUMN
 
```sql
ALTER TABLE pessoas
CHANGE COLUMN profissao prof VARCHAR(30) NOT NULL DEFAULT '';
```
 
> ⚠️ `CHANGE COLUMN` exige que **tipo de dado e restrições sejam informados novamente** — mesmo que não mudem. Diferente do `MODIFY COLUMN`, que só altera tipo/restrições sem renomear.
 
**Antes:** coluna `profissao`
**Depois:** coluna `prof`
 
---
 
### Renomeando uma tabela
 
```sql
ALTER TABLE pessoas
RENAME TO estudantes;
```
 
A partir deste ponto, todos os comandos devem usar o novo nome:
 
```sql
DESCRIBE estudantes;
```
 
---
 
### Criando uma tabela com recursos avançados — tabela `cursos`
 
```sql
CREATE TABLE IF NOT EXISTS cursos (
    nome      VARCHAR(50) NOT NULL UNIQUE,
    descricao TEXT,
    carga     INT UNSIGNED,
    totalaulas INT,
    ano       YEAR DEFAULT 2026
) DEFAULT CHARSET=utf8;
```
 
#### Novos recursos desta tabela
 
| Campo | Tipo / Restrição | Detalhe |
|---|---|---|
| `nome` | `VARCHAR(50) UNIQUE` | `UNIQUE` impede nomes repetidos — dois cursos com o mesmo nome são recusados |
| `descricao` | `TEXT` | Para textos longos (descrições completas) — sem limite fixo de caracteres |
| `carga` | `INT UNSIGNED` | `UNSIGNED` aceita apenas números positivos — carga horária nunca será negativa |
| `totalaulas` | `INT` | Quantidade de aulas |
| `ano` | `YEAR DEFAULT 2026` | Armazena apenas o ano — valor padrão `2026` se não informado |
 
> 💡 `IF NOT EXISTS` evita erro caso a tabela já exista — o MySQL simplesmente ignora a criação em vez de retornar erro. Útil em scripts que podem ser executados mais de uma vez.
 
> 💡 `UNSIGNED` dobra o limite positivo do inteiro — `INT` suporta até 2.147.483.647; `INT UNSIGNED` suporta até 4.294.967.295. Para campos que nunca terão valores negativos (quantidade, carga, idade), `UNSIGNED` é a escolha mais precisa.
 
#### Adicionando a Chave Primária em etapas
 
```sql
-- 1. Adicionar a coluna identificadora na primeira posição
ALTER TABLE cursos
ADD COLUMN idcurso INT FIRST;
 
-- 2. Definir como Chave Primária
ALTER TABLE cursos
ADD PRIMARY KEY (idcurso);
 
-- 3. Configurar AUTO_INCREMENT
ALTER TABLE cursos
MODIFY COLUMN idcurso INT NOT NULL AUTO_INCREMENT;
 
-- 4. Verificar o resultado
DESC cursos;
```
 
> 💡 É possível adicionar a Chave Primária e o `AUTO_INCREMENT` durante a criação da tabela (como feito na tabela `pessoas`). Aqui foi feito em etapas separadas para demonstrar como aplicar `ALTER TABLE` em uma tabela que começou sem PK — situação comum ao evoluir um banco de dados existente.
 
---
 
### Conceito — Tupla
 
Durante os estudos pode aparecer o termo **tupla**.
 
> No contexto de Banco de Dados, **tupla** é simplesmente um **registro** — uma linha da tabela.
 
| id | nome |
|---|---|
| 1 | Gabriel |
 
Toda essa linha é uma tupla. Hoje o termo mais usado é **registro**, mas ambos têm o mesmo significado.
 
---
 
## UPDATE, DELETE, TRUNCATE e Backup
 
### Referência rápida
 
| Comando | O que faz | Remove a tabela? |
|---|---|---|
| `UPDATE` | Altera valores em registros existentes | ❌ |
| `DELETE` | Remove registros específicos (ou todos) | ❌ |
| `TRUNCATE TABLE` | Remove **todos** os registros rapidamente | ❌ (mantém a estrutura) |
| `DROP TABLE` | Remove a tabela inteira | ✅ |
| `DROP DATABASE` | Remove o banco inteiro | ✅ |
 
> **Analogia do caderno:**
> - `DELETE` → você apaga algumas linhas
> - `TRUNCATE` → você apaga todas as anotações, mas continua com o caderno
> - `DROP` → você joga o caderno fora
 
---
 
### UPDATE — Alterando dados
 
A estrutura básica do UPDATE é:
 
```sql
UPDATE tabela
SET coluna = novo_valor
WHERE condição;
```
 
#### Alterando um campo
 
```sql
UPDATE cursos
SET nome = 'Algoritmos'
WHERE idcurso = 1;
```
 
> ⚠️ **O `WHERE` é crítico.** Sem ele, **todos** os registros da tabela serão alterados:
> ```sql
> UPDATE cursos
> SET nome = 'Algoritmos';   -- altera TODOS os cursos
> ```
> Sempre use a Chave Primária no `WHERE` quando quiser atingir um registro específico — ela garante precisão máxima.
 
#### Alterando vários campos ao mesmo tempo
 
```sql
UPDATE cursos
SET nome = 'Algoritmos',
    carga = 24,
    totalaulas = 6
WHERE idcurso = 1;
```
 
As colunas a alterar são separadas por vírgula dentro do `SET`.
 
---
 
### Safe Updates — Proteção do Workbench
 
O MySQL Workbench possui o **Safe Updates** — mecanismo que rejeita comandos `UPDATE` e `DELETE` sem condição suficientemente restritiva, evitando acidentes.
 
Para desativar (quando necessário):
 
```
Edit → Preferences → SQL Editor
→ Desmarcar: Safe Updates (reject UPDATEs and DELETEs with no restrictions)
→ OK → Reconectar ao servidor
```
 
> ⚠️ Não desative o Safe Updates sem necessidade. Um comando errado pode modificar ou excluir milhares de registros de uma vez. Se precisar operar em toda a tabela, tenha certeza absoluta antes de desativar a proteção.
 
#### Editando diretamente pela grade do Workbench
 
```sql
SELECT * FROM cursos;
```
 
Após executar, o Workbench exibe os registros em formato de tabela. É possível editar os valores diretamente na grade e clicar em **Apply** para confirmar — o Workbench mostra o SQL que será executado antes de confirmar.
 
---
 
### DELETE — Excluindo registros
 
```sql
-- Excluir um registro específico
DELETE FROM cursos
WHERE idcurso = 1;
 
-- Excluir todos os registros (tabela permanece)
DELETE FROM cursos;
```
 
> 💡 `DELETE` remove **registros** — a tabela e sua estrutura (colunas, tipos, chaves) continuam intactas.
 
> ⚠️ `DELETE FROM tabela;` sem `WHERE` remove **todos** os registros. Use com extremo cuidado.
 
---
 
### TRUNCATE TABLE
 
```sql
TRUNCATE TABLE cursos;
```
 
Remove todos os registros rapidamente. A tabela continua existindo com sua estrutura completa — só os dados são apagados.
 
#### DELETE vs TRUNCATE
 
| | DELETE | TRUNCATE |
|---|---|---|
| Remove registros específicos | ✅ (com `WHERE`) | ❌ (sempre todos) |
| Remove todos os registros | ✅ (sem `WHERE`) | ✅ |
| Mantém a estrutura da tabela | ✅ | ✅ |
| Pode ser revertido (com transação) | ✅ | ❌ (em geral) |
| Velocidade em tabelas grandes | Mais lento | Mais rápido |
 
---
 
### Projeto Prático — Banco cadastro com estudantes e cursos
 
#### Criando o banco
 
```sql
CREATE DATABASE cadastro
DEFAULT CHARACTER SET utf8
DEFAULT COLLATE utf8_general_ci;
 
USE cadastro;
```
 
#### Criando a tabela estudantes
 
```sql
CREATE TABLE estudantes (
    nome          VARCHAR(50) NOT NULL,
    nascimento    DATE,
    sexo          ENUM('f','m','o'),
    peso          DECIMAL(5,2),
    altura        DECIMAL(3,2),
    nacionalidade VARCHAR(30) DEFAULT 'Brasileiro'
) DEFAULT CHARSET=utf8;
 
-- Adicionar coluna profissao após nome
ALTER TABLE estudantes
ADD COLUMN profissao VARCHAR(50) AFTER nome;
 
-- Adicionar id como Chave Primária AUTO_INCREMENT na primeira posição
ALTER TABLE estudantes
ADD COLUMN id INT AUTO_INCREMENT PRIMARY KEY FIRST;
```
 
> 💡 O comando `ADD COLUMN id INT AUTO_INCREMENT PRIMARY KEY FIRST` faz três coisas em um único `ALTER TABLE`: adiciona a coluna, define o `AUTO_INCREMENT` e a declara como `PRIMARY KEY`, tudo de uma vez.
 
Estrutura final da tabela:
 
```
id | nome | profissao | nascimento | sexo | peso | altura | nacionalidade
```
 
#### Criando a tabela cursos
 
```sql
CREATE TABLE IF NOT EXISTS cursos (
    nome       VARCHAR(50) NOT NULL UNIQUE,
    descricao  TEXT,
    carga      INT UNSIGNED,
    totalaulas INT,
    ano        YEAR DEFAULT 2026
) DEFAULT CHARSET=utf8;
 
-- Adicionar identificador
ALTER TABLE cursos
ADD COLUMN idcurso INT AUTO_INCREMENT PRIMARY KEY FIRST;
```
 
Estrutura do banco:
 
```
cadastro
├── estudantes
└── cursos
```
 
#### Inserindo cursos
 
```sql
INSERT INTO cursos
(nome, descricao, carga, totalaulas, ano)
VALUES
('Algoritmos', 'Lógica de programação para desenvolvimento de algoritmos e soluções computacionais.', 40, 10, 2026),
('Excel Essencial', 'Criação de planilhas, gráficos, fórmulas, funções e armazenamento em nuvem.', 40, 10, 2027),
('Excel Avançado I', 'Funções avançadas para cálculos, relatórios, gráficos e banco de dados.', 24, 6, 2028),
('Excel Avançado II', 'Recursos avançados do Excel para automação e análise de dados.', 24, 6, 2025),
('Formação Excel do Básico ao Avançado', 'Curso completo de Excel 365 do nível básico ao avançado.', 72, 18, 2026),
('Desenvolvedor Web Front-end I', 'Desenvolvimento de sites responsivos utilizando HTML e CSS.', 60, 15, 2027),
('Desenvolvedor Web Front-end II JavaScript', 'Desenvolvimento de interatividade em páginas web utilizando JavaScript.', 40, 12, 2028),
('PHP com MySQL', 'Desenvolvimento de sistemas web utilizando PHP e banco de dados MySQL.', 40, 12, 2025),
('Lógica de Programação com PHP', 'Desenvolvimento de algoritmos utilizando a linguagem PHP.', 40, 12, 2026);
```
 
> 💡 O `idcurso` não precisa ser informado — o `AUTO_INCREMENT` gera automaticamente os IDs.
 
#### Inserindo estudantes
 
```sql
INSERT INTO estudantes
(nome, profissao, nascimento, sexo, peso, altura, nacionalidade)
VALUES
('Ana Beatriz Almeida Souza', 'Enfermeira', '1998-03-15', 'f', 58, 1.65, 'Brasileira'),
('Carlos Eduardo Pereira Lima', 'Engenheiro', '1995-07-22', 'm', 82, 1.78, 'Português'),
('Mariana Oliveira Santos', 'Professora', '2001-11-09', 'f', 64, 1.70, 'Brasileira'),
('João Victor Rodrigues Costa', 'Analista de Sistemas', '1997-01-30', 'm', 85, 1.80, 'Angolano'),
('Fernanda Martins Ribeiro', 'Enfermeira', '1999-05-18', 'f', 55, 1.62, 'Brasileira'),
('Lucas Henrique Alves Rocha', 'Advogado', '1996-12-03', 'm', 76, 1.75, 'Argentino'),
('Juliana Ferreira Gomes', 'Médica', '2000-08-27', 'f', 60, 1.68, 'Brasileira'),
('Pedro Henrique Barbosa Silva', 'Contador', '1994-04-14', 'm', 88, 1.82, 'Chileno'),
('Camila Dias Carvalho', 'Designer', '2002-09-06', 'f', 52, 1.60, 'Colombiana'),
('Rafael Moreira Araújo', 'Administrador', '1993-02-25', 'm', 79, 1.77, 'Brasileiro'),
('Bruna Cardoso Monteiro', 'Psicóloga', '1998-10-12', 'f', 59, 1.66, 'Portuguesa'),
('Felipe Nascimento Teixeira', 'Desenvolvedor', '1997-06-19', 'm', 90, 1.83, 'Brasileiro'),
('Larissa Batista Correia', 'Arquiteta', '2001-03-08', 'f', 63, 1.69, 'Mexicana'),
('Gabriel Mendes Lopes', 'Técnico em Informática', '1995-11-21', 'm', 74, 1.74, 'Brasileiro'),
('Isabela Ramos Fernandes', 'Nutricionista', '1999-07-02', 'f', 57, 1.63, 'Espanhola'),
('Thiago Gonçalves Vieira', 'Policial', '1996-01-17', 'm', 84, 1.79, 'Brasileiro'),
('Amanda Castro Moura', 'Farmacêutica', '2000-12-29', 'f', 61, 1.67, 'Italiana'),
('Daniel Freitas Andrade', 'Empresário', '1994-05-10', 'm', 87, 1.81, 'Brasileiro');
```
 
#### Conferindo as tabelas
 
```sql
DESC estudantes;
DESC cursos;
 
SELECT * FROM estudantes;
SELECT * FROM cursos;
```
 
---
 
### Backup e Restauração no MySQL Workbench
 
O backup salva uma cópia do banco que pode ser usada para restaurá-lo posteriormente. Em ambientes profissionais é parte essencial da administração de bancos de dados.
 
#### Exportar (criar o backup)
 
```
Server → Data Export
→ Selecionar o banco de dados
→ Dump Structure and Data
→ Export to Self-Contained File
→ Marcar: Include Create Schema
→ Escolher o local de salvamento
→ Start Export
```
 
| Opção | O que salva |
|---|---|
| **Dump Structure and Data** | Estrutura das tabelas + todos os registros |
| **Dump Structure Only** | Apenas a estrutura (sem dados) |
| **Dump Data Only** | Apenas os dados (sem estrutura) |
| **Self-Contained File** | Tudo em um único arquivo `.sql` |
| **Include Create Schema** | Inclui o `CREATE DATABASE` no arquivo |
 
#### Importar (restaurar o backup)
 
```
Server → Data Import
→ Import from Self-Contained File
→ Localizar o arquivo de backup (...)
→ Selecionar o arquivo
→ Start Import
```
 
#### Fluxo do backup
 
```
Banco original
      ↓
   EXPORT  → arquivo .sql
      ↓
    IMPORT
      ↓
Banco restaurado
```
 
> 💡 O arquivo de backup gerado é um arquivo `.sql` de texto puro — ele contém todos os comandos `CREATE TABLE`, `INSERT INTO` etc. necessários para recriar o banco do zero. É possível abri-lo em qualquer editor de texto para inspecionar o conteúdo.
 
---
 
## Filtrando e Ordenando Registros (SELECT avançado)
 
### O que é uma Query?
 
Uma **Query** é uma consulta feita ao banco de dados para pedir uma informação específica — é como fazer uma pergunta ao banco.
 
| Pergunta | Query |
|---|---|
| "Quais cursos existem?" | `SELECT * FROM cursos;` |
| "Quais cursos são de 2028?" | `SELECT * FROM cursos WHERE ano = 2028;` |
| "Nome e carga dos cursos de 2028?" | `SELECT nome, carga FROM cursos WHERE ano = 2028;` |
 
### Estrutura geral de uma consulta
 
```sql
SELECT colunas
FROM tabela
WHERE condição
ORDER BY coluna;
```
 
Como interpretar cada parte:
 
| Cláusula | Pergunta que responde |
|---|---|
| `SELECT` | O que quero ver? |
| `FROM` | De onde vêm os dados? |
| `WHERE` | Quais registros quero? |
| `ORDER BY` | Como quero organizar o resultado? |
 
---
 
### ORDER BY — Ordenando resultados
 
```sql
SELECT * FROM cursos ORDER BY nome;        -- crescente (padrão)
SELECT * FROM cursos ORDER BY nome ASC;    -- crescente (explícito)
SELECT * FROM cursos ORDER BY nome DESC;   -- decrescente
```
 
| Sufixo | Significado | Resultado para texto |
|---|---|---|
| `ASC` (padrão) | Ascending — crescente | A → Z |
| `DESC` | Descending — decrescente | Z → A |
 
---
 
### SELECT — Escolhendo colunas
 
```sql
SELECT * FROM cursos;                -- todas as colunas
SELECT nome, carga, ano FROM cursos; -- somente essas três
```
 
> 💡 Usar `SELECT *` é prático para exploração, mas em sistemas reais é melhor listar as colunas necessárias — evita trafegar dados desnecessários e deixa a Query mais legível.
 
---
 
### WHERE — Filtrando registros
 
#### Operadores de comparação
 
| Operador | Significado | Exemplo |
|---|---|---|
| `=` | Igual | `WHERE ano = 2028` |
| `>` | Maior que | `WHERE carga > 24` |
| `<` | Menor que | `WHERE carga < 24` |
| `>=` | Maior ou igual | `WHERE carga >= 24` |
| `<=` | Menor ou igual | `WHERE carga <= 24` |
| `<>` | Diferente de | `WHERE ano <> 2028` |
 
> 💡 Textos no `WHERE` usam **aspas simples**: `WHERE nome = 'Algoritmos'`. Números são escritos sem aspas: `WHERE ano = 2028`. Misturar pode causar erros ou comportamentos inesperados.
 
---
 
### BETWEEN — Intervalo de valores
 
```sql
SELECT * FROM cursos
WHERE totalaulas BETWEEN 20 AND 30
ORDER BY nome;
```
 
Retorna registros onde `20 ≤ totalaulas ≤ 30` — os limites são **incluídos**.
 
> 💡 Equivale a `WHERE totalaulas >= 20 AND totalaulas <= 30`, mas é mais legível.
 
---
 
### IN — Valores específicos
 
```sql
SELECT nome, carga FROM cursos
WHERE carga IN (16, 24)
ORDER BY nome;
```
 
Equivale a `WHERE carga = 16 OR carga = 24`, mas o `IN` é mais organizado quando há vários valores.
 
---
 
### Operadores lógicos — AND e OR
 
| Operador | Comportamento | Quando usar |
|---|---|---|
| `AND` | Todas as condições precisam ser verdadeiras | "Precisa cumprir os dois requisitos" |
| `OR` | Pelo menos uma condição precisa ser verdadeira | "Pode cumprir qualquer um dos requisitos" |
 
```sql
-- AND: carga > 24 E totalaulas < 16
SELECT nome, carga, totalaulas FROM cursos
WHERE carga > 24 AND totalaulas < 16
ORDER BY nome;
 
-- OR: carga > 24 OU totalaulas < 16
SELECT nome, carga, totalaulas FROM cursos
WHERE carga > 24 OR totalaulas < 16
ORDER BY nome;
```
 
---
 
### LIKE — Buscando padrões em texto
 
O `LIKE` é usado para pesquisar textos com padrões flexíveis, usando os **curingas** `%` e `_`.
 
#### Os dois curingas
 
| Curinga | Representa | Exemplo |
|---|---|---|
| `%` | Zero ou mais caracteres (qualquer quantidade) | `'E%'` → começa com E |
| `_` | Exatamente **um** caractere | `'P__T%'` → P + 2 chars + T + qualquer coisa |
 
> 💡 Pense no `%` como uma caixa que aceita qualquer quantidade de caracteres (inclusive nenhum). O `_` é um espaço reservado para exatamente um caractere — nem mais, nem menos.
 
#### Tabela de padrões do LIKE
 
| Padrão | O que encontra | Exemplo de resultado |
|---|---|---|
| `LIKE 'E%'` | Começa com E | `Excel Essencial`, `Excel Avançado` |
| `LIKE '%E'` | Termina com E | `...E` |
| `LIKE '%E%'` | Contém E em qualquer posição | `Excel`, `Desenvolvedor`, `PHP` |
| `NOT LIKE '%E%'` | Não contém E | Tudo que não tem E |
| `LIKE 'E%L%'` | Começa com E e tem L depois | `Excel Avançado` |
| `LIKE 'P__T%'` | P + 2 chars + T + qualquer coisa | `P..T...` |
| `LIKE '%silva%'` | Contém "silva" em qualquer posição | `João Silva`, `Silva Web` |
 
```sql
SELECT * FROM cursos WHERE nome LIKE 'E%';          -- começa com E
SELECT * FROM cursos WHERE nome LIKE '%E';           -- termina com E
SELECT * FROM cursos WHERE nome LIKE '%E%';          -- contém E
SELECT * FROM cursos WHERE nome NOT LIKE '%E%';      -- não contém E
SELECT * FROM cursos WHERE nome LIKE 'E%L%';         -- começa com E, tem L
SELECT * FROM cursos WHERE nome LIKE '%silva%';      -- contém "silva"
```
 
---
 
### Exemplo completo — combinando tudo
 
Mostrar o nome e a carga dos cursos de 2028 com carga maior que 24, em ordem alfabética:
 
```sql
SELECT nome, carga
FROM cursos
WHERE ano = 2028
  AND carga > 24
ORDER BY nome;
```
 
---
 
### Referência rápida — todos os operadores
 
| Comando / Operador | Função |
|---|---|
| `SELECT` | Escolhe as colunas exibidas |
| `FROM` | Indica a tabela |
| `WHERE` | Filtra registros |
| `ORDER BY` | Ordena o resultado |
| `ASC` | Ordem crescente (padrão) |
| `DESC` | Ordem decrescente |
| `=`, `>`, `<`, `>=`, `<=`, `<>` | Comparações |
| `BETWEEN x AND y` | Intervalo inclusivo |
| `IN (v1, v2, ...)` | Valores específicos |
| `AND` | Todas as condições verdadeiras |
| `OR` | Pelo menos uma condição verdadeira |
| `LIKE` | Busca por padrão em texto |
| `NOT LIKE` | Exclui registros que correspondem ao padrão |
| `%` | Zero ou mais caracteres (curinga) |
| `_` | Exatamente um caractere (curinga) |
 
---
 
## DISTINCT e Funções de Agregação
 
### O que são funções de agregação?
 
Funções de agregação **resumem** vários registros em um único valor — em vez de mostrar linha por linha, elas respondem perguntas gerais sobre os dados.
 
| Função | Pergunta que responde |
|---|---|
| `DISTINCT` | Quais valores diferentes existem? |
| `COUNT()` | Quantos registros existem? |
| `MAX()` | Qual é o maior valor? |
| `MIN()` | Qual é o menor valor? |
| `SUM()` | Qual é o total? |
| `AVG()` | Qual é a média? |
 
> 💡 Funções de agregação normalmente retornam **um único valor resumido**, não uma lista de registros. Se quiser o número máximo de aulas, `MAX()` devolve o número — não o nome do curso que tem esse número.
 
---
 
### DISTINCT — Removendo valores repetidos
 
```sql
SELECT DISTINCT carga
FROM cursos
ORDER BY carga;
```
 
Sem `DISTINCT`, uma tabela com cargas `40, 40, 24, 40, 60` retornaria todos os cinco valores. Com `DISTINCT`, retorna apenas os valores únicos: `24, 40, 60`.
 
> **Analogia:** você tem uma lista de compras com "Arroz, Feijão, Arroz, Café, Café". O `DISTINCT` devolve "Arroz, Feijão, Café" — cada item uma única vez, sem repetição.
 
---
 
### COUNT() — Contando registros
 
```sql
SELECT COUNT(*) FROM cursos;                          -- total de cursos
SELECT COUNT(*) FROM cursos WHERE carga > 40;         -- cursos com carga > 40
SELECT COUNT(*) FROM estudantes WHERE nacionalidade = 'Brasileiro';
SELECT COUNT(nome) FROM cursos WHERE carga >= 60;     -- valores não nulos de nome
```
 
#### COUNT(*) vs COUNT(coluna)
 
| | `COUNT(*)` | `COUNT(coluna)` |
|---|---|---|
| O que conta | Todas as linhas | Valores **não nulos** da coluna |
| Ignora NULL? | ❌ | ✅ |
 
**Exemplo:**
 
```
id | nome
1  | Algoritmos
2  | Excel
3  | NULL
 
COUNT(*)    → 3   (conta todas as linhas)
COUNT(nome) → 2   (ignora o NULL)
```
 
> 💡 Como `nome` foi declarado `NOT NULL`, neste banco `COUNT(nome)` e `COUNT(*)` produzem o mesmo resultado. A diferença aparece em colunas que permitem valores nulos.
 
---
 
### MAX() e MIN() — Maior e menor valor
 
```sql
SELECT MAX(carga) FROM cursos;                        -- maior carga entre todos os cursos
SELECT MIN(carga) FROM cursos;                        -- menor carga
SELECT MAX(totalaulas) FROM cursos WHERE ano = 2026;  -- maior nº de aulas em 2026
SELECT MIN(totalaulas) FROM cursos WHERE ano = 2026;  -- menor nº de aulas em 2026
```
 
| Função | Retorna |
|---|---|
| `MAX()` | Maior valor da coluna |
| `MIN()` | Menor valor da coluna |
 
**Exemplo:**
 
```
cargas: 24, 40, 40, 60, 72
 
MAX(carga) → 72
MIN(carga) → 24
```
 
> 💡 Para ver **quais registros** têm determinado valor (não apenas o valor em si), combine com `ORDER BY` e `LIMIT`, ou use uma subconsulta — `MAX()` sozinho não informa qual curso tem a maior carga.
 
---
 
### SUM() — Somando valores
 
```sql
SELECT SUM(carga) FROM cursos;                        -- soma de todas as cargas
SELECT SUM(carga) FROM cursos WHERE ano = 2027;       -- soma somente dos cursos de 2027
```
 
O banco calcula automaticamente a soma de todos os valores da coluna (ou do conjunto filtrado pelo `WHERE`).
 
---
 
### AVG() — Calculando a média
 
```sql
SELECT AVG(carga) FROM cursos;                        -- média de todas as cargas
SELECT AVG(totalaulas) FROM cursos WHERE ano = 2028;  -- média das aulas de 2028
```
 
> 💡 Dependendo dos valores, `AVG()` pode retornar muitas casas decimais (ex: `30.333...`). Para controlar a exibição, usa-se a função `ROUND(AVG(carga), 2)` — arredonda para 2 casas decimais.
 
---
 
### Fluxo de uma consulta com agregação
 
O `WHERE` filtra **antes** da função de agregação ser aplicada:
 
```
Todos os registros da tabela
         ↓
      WHERE
         ↓
  Registros filtrados
         ↓
  Função de agregação
  (COUNT, MAX, MIN, SUM, AVG)
         ↓
   Resultado resumido
```
 
---
 
### Resultado resumido vs lista de registros
 
| Consulta | O que retorna |
|---|---|
| `SELECT * FROM cursos WHERE ano = 2026 ORDER BY totalaulas` | Vários registros — lista completa dos cursos |
| `SELECT MAX(totalaulas) FROM cursos WHERE ano = 2026` | Um único valor — o número máximo de aulas |
 
---
 
### Referência rápida — DISTINCT e agregação
 
| Função / Comando | O que faz | Exemplo |
|---|---|---|
| `DISTINCT` | Remove valores repetidos do resultado | `SELECT DISTINCT carga FROM cursos` |
| `COUNT(*)` | Conta todas as linhas | `SELECT COUNT(*) FROM cursos` |
| `COUNT(col)` | Conta valores não nulos da coluna | `SELECT COUNT(nome) FROM cursos` |
| `MAX(col)` | Retorna o maior valor | `SELECT MAX(carga) FROM cursos` |
| `MIN(col)` | Retorna o menor valor | `SELECT MIN(carga) FROM cursos` |
| `SUM(col)` | Soma os valores | `SELECT SUM(carga) FROM cursos` |
| `AVG(col)` | Calcula a média | `SELECT AVG(carga) FROM cursos` |
 
---
 
## GROUP BY e HAVING
 
### O que é GROUP BY?
 
O `GROUP BY` agrupa registros que possuem o **mesmo valor** em uma coluna — permitindo aplicar funções de agregação sobre cada grupo separadamente.
 
> 💡 **GROUP BY vs DISTINCT:** ambos podem eliminar valores repetidos, mas o `GROUP BY` é muito mais poderoso porque permite **calcular algo dentro de cada grupo** (contar, somar, calcular média etc.). O `DISTINCT` só remove duplicatas — não calcula nada.
 
### Sintaxe básica
 
```sql
SELECT carga, COUNT(*)
FROM cursos
GROUP BY carga
ORDER BY carga;
```
 
**Resultado exemplo:**
 
| carga | COUNT(*) |
|---|---|
| 24 | 2 |
| 40 | 4 |
| 60 | 2 |
| 72 | 1 |
 
Leitura: "Há 2 cursos com 24h, 4 cursos com 40h..."
 
---
 
### GROUP BY com diferentes funções de agregação
 
O `GROUP BY` define **quais grupos** são analisados — a função de agregação define **o que é calculado** dentro de cada grupo:
 
```sql
-- Contar cursos por carga
SELECT carga, COUNT(*) FROM cursos GROUP BY carga;
 
-- Média de carga por ano
SELECT ano, AVG(carga) FROM cursos GROUP BY ano;
 
-- Soma de carga por ano
SELECT ano, SUM(carga) FROM cursos GROUP BY ano;
 
-- Maior carga por ano
SELECT ano, MAX(carga) FROM cursos GROUP BY ano;
 
-- Menor carga por ano
SELECT ano, MIN(carga) FROM cursos GROUP BY ano;
```
 
---
 
### WHERE com GROUP BY — Filtrar antes de agrupar
 
O `WHERE` filtra os registros **antes** do agrupamento:
 
```sql
SELECT carga, totalaulas
FROM cursos
WHERE totalaulas = 8
GROUP BY carga
ORDER BY carga;
```
 
Fluxo:
 
```
Todos os cursos → WHERE (totalaulas = 8) → registros filtrados → GROUP BY carga → ORDER BY
```
 
---
 
### HAVING — Filtrando grupos
 
O `HAVING` filtra os **grupos** resultantes do `GROUP BY` — diferente do `WHERE`, que filtra registros individuais antes do agrupamento.
 
```sql
SELECT carga, COUNT(*)
FROM cursos
GROUP BY carga
HAVING COUNT(*) >= 2
ORDER BY carga;
```
 
Leitura: "Mostre somente as cargas horárias que possuem pelo menos 2 cursos."
 
### WHERE vs HAVING — diferença essencial
 
| | `WHERE` | `HAVING` |
|---|---|---|
| Quando atua | **Antes** do agrupamento | **Depois** do agrupamento |
| O que filtra | Registros individuais | Grupos inteiros |
| Pode usar agregação? | ❌ | ✅ |
 
```
FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY
```
 
> ⚠️ `WHERE` não pode conter funções de agregação (`WHERE COUNT(*) >= 2` é inválido). Para filtrar por resultado de agregação, use sempre `HAVING`.
 
---
 
### Ordem completa de execução de uma consulta
 
```sql
SELECT ano, COUNT(*)
FROM cursos
WHERE carga >= 40
GROUP BY ano
HAVING COUNT(*) >= 2
ORDER BY ano;
```
 
| Etapa | Cláusula | O que faz |
|---|---|---|
| 1 | `FROM` | Define a tabela fonte |
| 2 | `WHERE` | Filtra registros (carga >= 40) |
| 3 | `GROUP BY` | Agrupa por ano |
| 4 | `HAVING` | Mantém grupos com >= 2 registros |
| 5 | `SELECT` | Define o que será exibido |
| 6 | `ORDER BY` | Organiza o resultado |
 
Tradução da Query acima: *"Pegue somente cursos com pelo menos 40h, agrupe por ano, mantenha anos com pelo menos 2 cursos e organize em ordem crescente."*
 
---
 
### Subconsulta — consulta dentro de outra consulta
 
Uma **subconsulta** é uma `SELECT` colocada dentro de outra. O banco executa a subconsulta primeiro e usa o resultado como valor na consulta principal.
 
```sql
SELECT ano, carga, COUNT(*)
FROM cursos
WHERE ano > 2026
GROUP BY carga
HAVING carga > (SELECT AVG(carga) FROM cursos);
```
 
#### Como funciona
 
```
(SELECT AVG(carga) FROM cursos)   → calcula a média geral (ex: 42,38)
                                          ↓
HAVING carga > 42,38              → mantém somente grupos acima da média
```
 
#### Por que usar subconsulta em vez de escrever o número fixo?
 
```sql
-- Hardcoded (frágil): se a média mudar, o número fica desatualizado
HAVING carga > 42.38
 
-- Dinâmico: recalcula a média toda vez que a consulta roda
HAVING carga > (SELECT AVG(carga) FROM cursos)
```
 
> 💡 Com a subconsulta, a comparação é **dinâmica** — se novos cursos forem inseridos e a média mudar, a consulta se adapta automaticamente sem precisar ser editada.
 
#### Detalhe importante sobre o escopo da subconsulta
 
A subconsulta `(SELECT AVG(carga) FROM cursos)` considera **todos** os cursos — não só os filtrados pelo `WHERE ano > 2026`. Se quiser comparar apenas contra a média dos cursos de 2027 em diante, é preciso replicar o filtro dentro da subconsulta:
 
```sql
HAVING carga > (
    SELECT AVG(carga)
    FROM cursos
    WHERE ano > 2026
);
```
 
---
 
### Referência rápida — GROUP BY e HAVING
 
| Comando | Função |
|---|---|
| `GROUP BY coluna` | Agrupa registros com o mesmo valor na coluna |
| `HAVING condição` | Filtra grupos após o agrupamento |
| `WHERE` + `GROUP BY` | Filtra registros antes de agrupar |
| `GROUP BY` + `COUNT(*)` | Conta registros em cada grupo |
| `GROUP BY` + `AVG()` | Média por grupo |
| `GROUP BY` + `SUM()` | Soma por grupo |
| `HAVING COUNT(*) >= n` | Mantém grupos com pelo menos n registros |
| `HAVING col > (SELECT AVG(...))` | Compara grupos contra valor calculado dinamicamente |
 
---
 
## Modelo Relacional e Relacionamentos
 
### Modelo Relacional
 
O **modelo relacional** organiza dados em tabelas relacionadas entre si. Cada tabela representa uma entidade e possui:
 
| Elemento | Equivale a |
|---|---|
| Tabela | Entidade / conjunto de entidades |
| Coluna | Atributo (característica) |
| Linha | Registro / tupla (uma ocorrência) |
 
---
 
### Categorias do SQL
 
O SQL é dividido em categorias conforme o tipo de operação:
 
| Sigla | Nome | Finalidade | Exemplos |
|---|---|---|---|
| **DDL** | Data Definition Language | Estrutura do banco | `CREATE`, `ALTER`, `DROP` |
| **DML** | Data Manipulation Language | Manipulação de dados | `INSERT`, `UPDATE`, `DELETE` |
| **DQL** | Data Query Language | Consulta de dados | `SELECT` |
| **DCL** | Data Control Language | Permissões e controle de acesso | `GRANT`, `REVOKE` |
| **DTL/TCL** | Data/Transaction Control Language | Controle de transações | `COMMIT`, `ROLLBACK` |
 
> 💡 Forma fácil de memorizar: **DDL** = estrutura · **DML** = dados · **DQL** = consulta · **DCL** = controle · **DTL** = transação
 
---
 
### DER — Diagrama Entidade-Relacionamento
 
O DER é uma **representação visual** do banco de dados — mostra entidades, atributos, relacionamentos, chaves e cardinalidades. É como a planta do banco antes de construí-lo.
 
#### Gerar o DER no MySQL Workbench (Engenharia Reversa)
 
```
Database → Reverse Engineer → Next → Escolher conexão → Next
→ Selecionar o banco → Next → Next → Finish
```
 
> 💡 **Engenharia Reversa** parte do banco existente para gerar o diagrama — caminho inverso ao normal (diagrama → banco). Útil para entender ou documentar um banco já criado.
 
---
 
### Cardinalidade — Quantas ocorrências se relacionam?
 
A **cardinalidade** define quantas ocorrências de uma entidade podem estar associadas a outra:
 
| Símbolo | Significado |
|---|---|
| `1` | Exatamente um |
| `N` | Muitos (zero ou mais) |
| `0` | Nenhum (opcional) |
 
---
 
### Relacionamento 1 : 1 (Um para Um)
 
Uma ocorrência de A está relacionada a exatamente uma ocorrência de B.
 
```
PESSOA ──────── DOCUMENTO
   1                1
```
 
> 💡 Dependendo das regras do sistema, pode fazer sentido manter as informações em uma única tabela. Mas não é obrigatório — a decisão depende do modelo e das necessidades do projeto.
 
---
 
### Relacionamento 1 : N (Um para Muitos)
 
Uma ocorrência de A está relacionada a várias ocorrências de B.
 
```
CLIENTE ──────── PEDIDO
   1                N
 
Cliente 1
 ├── Pedido 1
 ├── Pedido 2
 └── Pedido 3
```
 
**Implementação:** a **Chave Primária do lado 1** é colocada como **Chave Estrangeira (FK) no lado N**.
 
```
CLIENTE               PEDIDO
-----------           -----------
id_cliente ← PK       id_pedido ← PK
nome                  data
                      id_cliente ← FK (referencia CLIENTE.id_cliente)
```
 
---
 
### Relacionamento N : N (Muitos para Muitos)
 
Um estudante pode fazer vários cursos. Um curso pode ter vários estudantes.
 
```
ESTUDANTES ──────── CURSOS
     N                  N
```
 
**Problema:** no modelo relacional, N:N não pode ser representado diretamente com FKs — precisaria de múltiplos valores em uma única coluna, o que viola a estrutura tabular.
 
**Solução:** criar uma **tabela associativa** (também chamada de tabela de junção ou entidade intermediária):
 
```
ESTUDANTES 1 ──── N MATRICULAS N ──── 1 CURSOS
```
 
O N:N vira **dois relacionamentos 1:N**.
 
#### Tabela associativa — MATRICULAS
 
```sql
CREATE TABLE matriculas (
    id            INT NOT NULL AUTO_INCREMENT,
    id_estudante  INT NOT NULL,   -- FK → estudantes.id
    id_curso      INT NOT NULL,   -- FK → cursos.idcurso
    data_matricula DATE,
    status        VARCHAR(20),
    nota          DECIMAL(4,2),
    PRIMARY KEY (id)
);
```
 
| id | id_estudante | id_curso | data_matricula | nota |
|---|---|---|---|---|
| 1 | 1 | 1 | 2026-08-01 | 8.5 |
| 2 | 1 | 2 | 2026-08-01 | 7.0 |
| 3 | 2 | 1 | 2026-08-05 | 9.0 |
 
> 💡 A tabela associativa não guarda apenas as duas FKs — pode ter **atributos próprios do relacionamento**, como `data_matricula`, `nota` e `status`. Esses dados pertencem à relação entre estudante e curso, não ao estudante nem ao curso individualmente.
 
---
 
### Chave Primária (PK) e Chave Estrangeira (FK)
 
| | Primary Key (PK) | Foreign Key (FK) |
|---|---|---|
| **Função** | Identifica unicamente um registro na própria tabela | Cria referência a outra tabela |
| **Valores repetidos?** | ❌ Nunca | ✅ Permitido |
| **Pode ser NULL?** | ❌ Nunca | Depende da regra |
| **Onde fica** | Na tabela que representa a entidade | Na tabela que depende de outra |
 
> 💡 A coluna da FK deve ser **compatível em tipo** com a coluna referenciada. `estudantes.id` é `INT` → `matriculas.id_estudante` também deve ser `INT`.
 
---
 
### Integridade Referencial
 
Quando há FK configurada, o banco **garante que os relacionamentos são válidos** — impede registros "órfãos":
 
```
estudantes.id = 1          → válido
matriculas.id_estudante = 1 → referencia estudante que existe ✅
 
matriculas.id_estudante = 999 → estudante 999 não existe ❌ → banco rejeita
```
 
---
 
### InnoDB — Storage Engine
 
O **InnoDB** é o mecanismo de armazenamento padrão do MySQL. É necessário para usar:
 
- Chaves estrangeiras e integridade referencial
- Transações (`COMMIT` / `ROLLBACK`)
- Controle de concorrência
```sql
CREATE TABLE cursos (
    id   INT NOT NULL AUTO_INCREMENT,
    nome VARCHAR(50) NOT NULL,
    PRIMARY KEY (id)
) ENGINE = InnoDB;
```
 
> 💡 A partir do MySQL 5.5, o InnoDB já é o padrão — não é necessário declarar `ENGINE = InnoDB` explicitamente, mas fazê-lo deixa a intenção clara.
 
---
 
### ACID — Propriedades das Transações
 
Uma **transação** é um conjunto de operações tratado como uma unidade indivisível. As quatro propriedades ACID garantem a confiabilidade das transações:
 
| Letra | Propriedade | O que garante |
|---|---|---|
| **A** | Atomicidade | A transação acontece por completo ou não acontece |
| **C** | Consistência | O banco vai de um estado válido para outro estado válido |
| **I** | Isolamento | Transações simultâneas não interferem incorretamente entre si |
| **D** | Durabilidade | Após `COMMIT`, os dados permanecem mesmo se o sistema falhar |
 
#### Atomicidade — Tudo ou nada
 
```
Transferência bancária:
  Conta A → -R$ 100
  Conta B → +R$ 100
 
Tudo certo → COMMIT → confirma as duas operações
Erro        → ROLLBACK → desfaz as duas operações
```
 
#### Fluxo de uma transação
 
```
Início
  ↓
Operações (INSERT, UPDATE, DELETE...)
  ↓
Tudo certo? ──── SIM ──→ COMMIT  → alterações permanentes
     │
    NÃO
     ↓
  ROLLBACK → alterações desfeitas
```
 
> **Analogia — compra em uma loja:**
> - **Atomicidade:** a compra acontece inteira ou é cancelada
> - **Consistência:** estoque, pagamento e pedido continuam respeitando as regras
> - **Isolamento:** duas compras simultâneas não causam conflito incorreto no estoque
> - **Durabilidade:** após confirmar, a compra permanece registrada mesmo se o sistema reiniciar
 
---
 
### Visão Geral — Estrutura do Banco
 
```
BANCO DE DADOS
     │
     ├── Tabelas
     │      ├── Colunas → atributos
     │      └── Linhas  → tuplas / registros
     │
     ├── Chaves
     │      ├── PK → identifica unicamente cada registro
     │      └── FK → relaciona tabelas entre si
     │
     └── Relacionamentos
            ├── 1 : 1  → FK em um dos lados
            ├── 1 : N  → FK no lado N
            └── N : N  → tabela associativa com duas FKs
```
 
---
 
## JOIN — Relacionamento N:N na Prática
 
### Cenário
 
Estudantes e cursos têm um relacionamento **N:N**:
- Um estudante pode fazer vários cursos
- Um curso pode ter vários estudantes
A solução é uma **tabela intermediária** (`prefere`) que transforma o N:N em dois relacionamentos 1:N.
 
```
ESTUDANTES 1 ──── N prefere N ──── 1 CURSOS
```
 
---
 
### Criando a tabela intermediária
 
```sql
CREATE TABLE prefere (
    idpref  INT AUTO_INCREMENT PRIMARY KEY,
    datas   DATE,
    idest   INT,
    idcurso INT,
    FOREIGN KEY (idest)   REFERENCES estudantes(id),
    FOREIGN KEY (idcurso) REFERENCES cursos(idcurso)
) DEFAULT CHARSET = utf8;
```
 
#### Explicação campo por campo
 
| Campo | Tipo | Função |
|---|---|---|
| `idpref` | `INT AUTO_INCREMENT PRIMARY KEY` | Identificador único do relacionamento |
| `datas` | `DATE` | Data em que o relacionamento foi registrado |
| `idest` | `INT` + FK → `estudantes(id)` | Qual estudante está relacionado |
| `idcurso` | `INT` + FK → `cursos(idcurso)` | Qual curso está relacionado |
 
#### Como as chaves estrangeiras funcionam
 
```sql
FOREIGN KEY (idest) REFERENCES estudantes(id)
```
O valor em `prefere.idest` **precisa existir** em `estudantes.id` — o banco rejeita qualquer ID que não corresponda a um estudante real.
 
```sql
FOREIGN KEY (idcurso) REFERENCES cursos(idcurso)
```
O mesmo vale para `prefere.idcurso` em relação a `cursos.idcurso`.
 
> 💡 As FKs garantem **integridade referencial** — impossível criar um relacionamento apontando para um estudante ou curso inexistente. Se tentar inserir `idest = 999` e o estudante 999 não existir, o banco retorna erro.
 
---
 
### Inserindo relacionamentos
 
```sql
INSERT INTO prefere
(idpref, datas, idest, idcurso)
VALUES
(DEFAULT, '2026-08-31', 1,  2),
(DEFAULT, '2026-08-28', 2,  5),
(DEFAULT, '2026-08-25', 3, 10),
(DEFAULT, '2026-08-24', 4, 25);
```
 
| idpref | datas | estudante (idest) | curso (idcurso) |
|---|---|---|---|
| 1 | 2026-08-31 | 1 | 2 |
| 2 | 2026-08-28 | 2 | 5 |
| 3 | 2026-08-25 | 3 | 10 |
| 4 | 2026-08-24 | 4 | 25 |
 
> 💡 A tabela `prefere` guarda apenas os **IDs** — não repete o nome do estudante nem o nome do curso. Isso evita redundância e garante que, se um nome mudar, só precisa ser alterado em um lugar.
 
---
 
### JOIN — Unindo tabelas
 
O `JOIN` combina informações de tabelas relacionadas em uma única consulta, usando a cláusula `ON` para definir como as tabelas se ligam.
 
#### Estudantes + prefere (2 tabelas)
 
```sql
SELECT * FROM estudantes
JOIN prefere
ON estudantes.id = prefere.idest;
```
 
| Parte | O que faz |
|---|---|
| `FROM estudantes` | Tabela principal da consulta |
| `JOIN prefere` | Tabela a ser unida |
| `ON estudantes.id = prefere.idest` | Condição de ligação — coluna em comum |
 
#### Cursos + prefere (2 tabelas)
 
```sql
SELECT * FROM cursos
JOIN prefere
ON cursos.idcurso = prefere.idcurso;
```
 
---
 
### Selecionando colunas específicas com apelidos (AS)
 
Em vez de `SELECT *`, é possível escolher exatamente o que mostrar. O `AS` cria apelidos para as tabelas, tornando a escrita mais concisa:
 
```sql
SELECT e.nome, e.id, p.idest, p.datas
FROM estudantes AS e
JOIN prefere AS p
ON e.id = p.idest;
```
 
| Apelido | Tabela original |
|---|---|
| `e` | `estudantes` |
| `p` | `prefere` |
 
`e.nome` é o mesmo que `estudantes.nome` — o apelido vale para toda a consulta.
 
---
 
### Juntando as três tabelas
 
Para descobrir qual estudante está fazendo qual curso, é necessário unir as três tabelas em sequência:
 
```sql
SELECT
    estudantes.nome,
    cursos.nome
FROM estudantes
JOIN prefere
    ON estudantes.id = prefere.idest
JOIN cursos
    ON cursos.idcurso = prefere.idcurso
ORDER BY estudantes.nome;
```
 
#### Como o banco percorre as relações
 
```
estudantes.id = 1  →  prefere.idest = 1  →  prefere.idcurso = 2  →  cursos.idcurso = 2  →  "Excel Essencial"
```
 
O banco não repete o nome do curso dentro da tabela de estudantes — guarda apenas a referência (ID) e usa o JOIN para resolver o nome na hora da consulta.
 
#### Resultado esperado
 
| estudantes.nome | cursos.nome |
|---|---|
| Ana Beatriz Almeida Souza | Excel Essencial |
| Carlos Eduardo Pereira Lima | Formação Excel do Básico ao Avançado |
| ... | ... |
 
---
 
### Por que não colocar o curso direto na tabela de estudantes?
 
| Abordagem | Problema |
|---|---|
| `nome \| curso` (texto) | Um estudante em vários cursos exigiria múltiplos valores em uma coluna — viola o modelo relacional |
| Repetir o estudante por curso | `1 \| Bruss \| Algoritmos` + `1 \| Bruss \| MySQL` — duplica dados do estudante |
| **Tabela intermediária** ✅ | Estudante aparece uma vez; relacionamentos ficam em `prefere` com apenas os IDs |
 
---
 
### Conceito de Normalização
 
Essa organização aplica o princípio de **normalização** — que busca:
 
- Reduzir repetição de dados
- Evitar inconsistências
- Separar entidades diferentes
- Facilitar alterações
> **Exemplo prático:** se o nome de um curso mudar, basta alterar `cursos.nome` em **um único lugar**. Todos os relacionamentos em `prefere` continuam apontando para o mesmo `idcurso` — nada mais precisa ser atualizado.
 
---
 
### Estrutura das chaves neste modelo
 
```
estudantes.id (PK)
      ↑
prefere.idest (FK)
 
cursos.idcurso (PK)
      ↑
prefere.idcurso (FK)
 
prefere.idpref (PK própria)
```
 
---
 
### Referência rápida — JOIN
 
| Comando | Função |
|---|---|
| `JOIN tabela` | Une uma tabela à consulta |
| `ON col1 = col2` | Define as colunas usadas para ligar as tabelas |
| `tabela AS apelido` | Cria um apelido para a tabela naquela consulta |
| `SELECT t1.col, t2.col` | Especifica de qual tabela vem cada coluna |
| Múltiplos `JOIN` | Encadeados para unir 3+ tabelas |
| `FOREIGN KEY (col) REFERENCES tab(col)` | Define e garante a integridade da FK |
 
---
 


---

---

# Continuação — Relacionamento entre Tabelas

## Aula — 26/08/2026

### Continuação das atividades e explicação de relacionamento

Nesta aula foi dada continuidade às atividades e à explicação de **relacionamento entre tabelas**.

### Adicionando uma coluna

```sql
ALTER TABLE estudantes
ADD COLUMN cursoprefere INT;
```

O `ALTER TABLE` altera a estrutura de uma tabela existente.

O `ADD COLUMN` adiciona uma nova coluna. Neste caso, foi criada a coluna `cursoprefere` com o tipo `INT`, que será usada para guardar o `idcurso` relacionado ao estudante.

---

### Visualizando a estrutura das tabelas

```sql
DESC estudantes;
DESC cursos;
```

O `DESC` mostra a estrutura da tabela, permitindo verificar suas colunas, tipos de dados, chaves e outras informações.

---

### Adicionando a chave estrangeira

```sql
ALTER TABLE estudantes
ADD FOREIGN KEY (cursoprefere)
REFERENCES cursos(idcurso);
```

Aqui foi criada uma **chave estrangeira** na coluna `cursoprefere`.

- `FOREIGN KEY (cursoprefere)` → define a coluna como chave estrangeira.
- `REFERENCES cursos(idcurso)` → indica que ela se relaciona com `idcurso` da tabela `cursos`.

O relacionamento fica:

```text
estudantes.cursoprefere → cursos.idcurso
```

> 💡 A chave estrangeira ajuda a manter a integridade do relacionamento entre as tabelas.

---

### Relacionando o estudante ao curso

```sql
UPDATE estudantes
SET cursoprefere = 1
WHERE id = 20;
```

O `UPDATE` altera dados de registros existentes.

Nesse caso, o estudante com `id = 20` recebe `1` em `cursoprefere`, ficando relacionado ao curso com `idcurso = 1`.

---

## Aula — 31/08/2026

### Selecionando o banco de dados

```sql
USE cadastro;
```

O `USE` seleciona o banco de dados que será utilizado nos próximos comandos.

---

### Vinculando o estudante 5 ao curso 2

```sql
UPDATE estudantes
SET cursoprefere = 2
WHERE id = 5;
```

Aqui, o estudante com `id = 5` recebe `2` em `cursoprefere`, ficando relacionado ao curso com `idcurso = 2`.

---

### Consultando as tabelas

```sql
SELECT * FROM estudantes;
SELECT * FROM cursos;
```

O `SELECT` é usado para consultar dados.

O `*` significa que todas as colunas da tabela serão exibidas.

Também foram utilizadas consultas específicas:

```sql
SELECT nome, cursoprefere
FROM estudantes;

SELECT idcurso, nome, ano
FROM cursos;
```

Nesse caso, apenas as colunas informadas no `SELECT` são apresentadas.

---

### Excluindo cursos

```sql
DELETE FROM cursos
WHERE idcurso = 2;

DELETE FROM cursos
WHERE idcurso = 30;
```

O `DELETE` exclui registros da tabela.

O `WHERE` define qual registro será excluído.

> ⚠️ O `WHERE` é importante no `DELETE`. Sem ele, todos os registros da tabela podem ser excluídos.

Quando existe um relacionamento por chave estrangeira, a exclusão de um registro que está sendo utilizado pode ser impedida pelo banco de dados. Isso faz parte da **integridade referencial**.

---

# Juntando as tabelas

```sql
SELECT estudantes.nome,
       estudantes.cursoprefere,
       cursos.idcurso,
       cursos.nome,
       cursos.ano
FROM estudantes
JOIN cursos
ON cursos.idcurso = estudantes.cursoprefere;
```

O `JOIN` permite juntar informações de tabelas relacionadas.

A condição:

```sql
ON cursos.idcurso = estudantes.cursoprefere;
```

define como as duas tabelas serão relacionadas.

```text
cursos.idcurso = estudantes.cursoprefere
```

---

# INNER JOIN

### inner join só traz quem está ligado

```sql
SELECT estudantes.nome,
       cursos.nome,
       cursos.ano
FROM estudantes
INNER JOIN cursos
ON cursos.idcurso = estudantes.cursoprefere;
```

O `INNER JOIN` traz **somente os registros que possuem relacionamento entre as tabelas**.

Se um estudante não tiver um curso correspondente, ele não será apresentado.

> 💡 **INNER JOIN → somente o que é relacionado.**

---

# Apelido para as tabelas

### cursos é `c` e estudantes é `e`

Para facilitar a escrita, podemos criar apelidos para as tabelas usando `AS`.

```sql
SELECT e.nome,
       c.nome,
       c.ano
FROM estudantes AS e
INNER JOIN cursos AS c
ON c.idcurso = e.cursoprefere
ORDER BY e.nome;
```

Neste exemplo:

```text
estudantes → e
cursos     → c
```

Assim, `e.nome` representa `estudantes.nome` e `c.nome` representa `cursos.nome`.

### `ORDER BY`

```sql
ORDER BY e.nome;
```

O `ORDER BY` ordena os resultados. Neste caso, os nomes dos estudantes serão organizados em ordem crescente.

---

# LEFT JOIN

### left join lista também quem não faz cursos

```sql
SELECT e.nome,
       c.nome,
       c.ano
FROM estudantes AS e
LEFT JOIN cursos AS c
ON c.idcurso = e.cursoprefere
ORDER BY e.nome;
```

O `LEFT JOIN` traz **todos os registros da tabela da esquerda**, mesmo quando não existe um registro correspondente na tabela da direita.

Neste caso, todos os estudantes serão listados. Se o estudante não tiver um curso relacionado, os dados do curso poderão aparecer como `NULL`.

> 💡 **LEFT JOIN → mantém todos os registros da tabela da esquerda.**

---

# RIGHT JOIN

### right join lista também quem não possui estudante relacionado

```sql
SELECT e.nome,
       c.nome,
       c.ano
FROM estudantes AS e
RIGHT JOIN cursos AS c
ON c.idcurso = e.cursoprefere
ORDER BY e.nome;
```

O `RIGHT JOIN` traz **todos os registros da tabela da direita**, mesmo quando não existe um registro correspondente na tabela da esquerda.

Neste caso, todos os cursos serão considerados.

> 💡 **RIGHT JOIN → mantém todos os registros da tabela da direita.**

---

# RIGHT OUTER JOIN

Também foi utilizado:

```sql
SELECT e.nome,
       c.nome,
       c.ano
FROM estudantes AS e
RIGHT OUTER JOIN cursos AS c
ON c.idcurso = e.cursoprefere
ORDER BY e.nome;
```

`RIGHT JOIN` e `RIGHT OUTER JOIN` representam o mesmo tipo de junção.

A palavra `OUTER` deixa explícita a ideia de manter também os registros sem correspondência.

---

# Chave estrangeira e integridade

Outro exemplo de relacionamento foi realizado entre as tabelas `livros` e `categorias`.

```sql
ALTER TABLE livros
ADD CONSTRAINT fk_livros_categorias
FOREIGN KEY (id_categoria)
REFERENCES categorias(id_categoria);
```

### `CONSTRAINT`

O `CONSTRAINT` define uma restrição. Neste caso, foi criado o nome:

```text
fk_livros_categorias
```

para a chave estrangeira.

### `FOREIGN KEY`

```sql
FOREIGN KEY (id_categoria)
```

define `id_categoria` como chave estrangeira na tabela `livros`.

### `REFERENCES`

```sql
REFERENCES categorias(id_categoria);
```

indica que `livros.id_categoria` faz referência a `categorias.id_categoria`.

O relacionamento fica:

```text
livros.id_categoria → categorias.id_categoria
```

### Regra de integridade

> **Proíbe de excluir quem está ligado, regra de integridade.**

A chave estrangeira ajuda a impedir ações que quebrariam o relacionamento entre as tabelas. Por exemplo, uma categoria que está sendo utilizada por um livro pode não poder ser excluída enquanto esse relacionamento existir.

> ⚠️ O comportamento da exclusão depende das regras configuradas na chave estrangeira.

---

# Referência rápida — Relacionamento entre tabelas

| Comando / conceito | Função |
|---|---|
| `ALTER TABLE` | Altera a estrutura de uma tabela |
| `ADD COLUMN` | Adiciona uma coluna |
| `DESC` | Mostra a estrutura da tabela |
| `FOREIGN KEY` | Define uma chave estrangeira |
| `REFERENCES` | Define a tabela e a coluna relacionadas |
| `UPDATE` | Altera registros existentes |
| `USE` | Seleciona o banco de dados |
| `SELECT` | Consulta dados |
| `DELETE` | Exclui registros |
| `JOIN` | Junta dados de tabelas relacionadas |
| `INNER JOIN` | Traz somente registros relacionados |
| `AS` | Cria um apelido |
| `ORDER BY` | Ordena os resultados |
| `LEFT JOIN` | Mantém todos os registros da tabela da esquerda |
| `RIGHT JOIN` | Mantém todos os registros da tabela da direita |
| `CONSTRAINT` | Define uma restrição |
| Integridade referencial | Mantém a consistência dos relacionamentos |

---

---

# Biblioteca — Chaves Estrangeiras e Relacionamentos

Nesta atividade, pratiquei **chaves estrangeiras e relacionamentos** no banco `biblioteca`.

Primeiro, relacionei a tabela `livros` com `autores`. Depois, criei uma tabela própria para `categoria` e substituí a categoria armazenada diretamente em `livros` por uma referência à nova tabela.

---

## Selecionando o banco biblioteca

```sql
USE biblioteca;
```

O comando `USE` define qual banco de dados será utilizado pelos próximos comandos.

Neste caso:

```text
biblioteca
```

passa a ser o banco ativo.

> 💡 Comandos como `CREATE TABLE`, `ALTER TABLE` e `INSERT` serão executados dentro do banco selecionado.

---

## Criando a tabela autores

```sql
CREATE TABLE autores (
    id_autor INT NOT NULL AUTO_INCREMENT,
    nome VARCHAR(100) NOT NULL,
    nacionalidade VARCHAR(50),
    data_nascimento DATE,
    PRIMARY KEY (id_autor)
) DEFAULT CHARSET = utf8;
```

Essa tabela representa a entidade **Autor**.

### Estrutura

| Campo | Tipo | Função |
|---|---|---|
| `id_autor` | `INT` | Identificador do autor |
| `nome` | `VARCHAR(100)` | Nome do autor |
| `nacionalidade` | `VARCHAR(50)` | Nacionalidade |
| `data_nascimento` | `DATE` | Data de nascimento |

### `id_autor`

```sql
id_autor INT NOT NULL AUTO_INCREMENT
```

- `INT` → número inteiro;
- `NOT NULL` → não pode ficar vazio;
- `AUTO_INCREMENT` → o MySQL gera automaticamente o próximo número.

E:

```sql
PRIMARY KEY (id_autor)
```

define `id_autor` como **chave primária**.

Assim, cada autor possui um identificador único.

### Verificando a tabela

```sql
DESC autores;
```

`DESC` é uma forma abreviada de `DESCRIBE` e mostra a estrutura da tabela.

Já:

```sql
SELECT * FROM autores;
```

mostra os registros existentes.

---

### Inserindo os autores

```sql
INSERT INTO autores
(id_autor, nome, nacionalidade, data_nascimento)
VALUES
(DEFAULT, 'J.K. Rowling', 'Britânica', '1965-07-31'),
(DEFAULT, 'Dan Brown', 'Americana', '1964-06-22'),
(DEFAULT, 'Markus Zusak', 'Australiana', '1975-06-23'),
(DEFAULT, 'Stephenie Meyer', 'Americana', '1973-12-24'),
(DEFAULT, 'Suzanne Collins', 'Americana', '1962-08-10'),
(DEFAULT, 'Rick Riordan', 'Americana', '1964-06-05'),
(DEFAULT, 'Patrick Rothfuss', 'Americana', '1973-06-06'),
(DEFAULT, 'John Green', 'Americana', '1977-08-24'),
(DEFAULT, 'R.J. Palacio', 'Americana', '1963-07-13'),
(DEFAULT, 'Carlos Ruiz Zafón', 'Espanhola', '1964-09-25');
```

Como `id_autor` é `AUTO_INCREMENT`, usamos `DEFAULT` para deixar o MySQL gerar os IDs.

Esses IDs serão utilizados para relacionar cada livro ao seu autor.

---

## Relacionando livros e autores

Agora a tabela `livros` precisa ter uma coluna capaz de guardar qual autor escreveu cada livro.

### Adicionando `id_autor`

```sql
ALTER TABLE livros
ADD COLUMN id_autor INT;
```

O `ALTER TABLE` modifica a estrutura de uma tabela existente.

O `ADD COLUMN` adiciona a nova coluna `id_autor`.

Inicialmente, ela é apenas uma coluna `INT`. Ainda falta definir o relacionamento.

### Criando a chave estrangeira

```sql
ALTER TABLE livros
ADD FOREIGN KEY (id_autor)
REFERENCES autores(id_autor);
```

A coluna `livros.id_autor` passa a fazer referência a `autores.id_autor`.

```text
autores.id_autor ← livros.id_autor
```

Isso representa um relacionamento **1:N**:

```text
AUTORES 1 ───── N LIVROS
```

> 💡 Um autor pode ter vários livros, enquanto cada livro, nesse modelo, referencia um autor.

### Inserindo livros com seus autores

```sql
INSERT INTO livros
(id_livro, titulo, editora, categoria, paginas, preco, estoque, lingua, ano, disponivel, id_autor)
VALUES
(DEFAULT, 'Inferno', 'Arqueiro', 'Suspense', 448, 54.90, 14, 'Português', 2013, DEFAULT, 2),
(DEFAULT, 'O Mar de Monstros', 'Intrínseca', 'Fantasia', 304, 42.90, 16, 'Português', 2006, DEFAULT, 6),
(DEFAULT, 'O Teorema Katherine', 'Intrínseca', 'Romance', 304, 39.90, 10, 'Português', 2006, DEFAULT, 8);
```

O último valor de cada registro representa o `id_autor`.

```text
Inferno              → id_autor = 2 → Dan Brown
O Mar de Monstros    → id_autor = 6 → Rick Riordan
O Teorema Katherine  → id_autor = 8 → John Green
```

---

## Criando a tabela categoria

Na segunda parte da atividade, foi feita uma melhoria na estrutura do banco.

Em vez de guardar diretamente o texto da categoria dentro de `livros`, foi criada uma tabela própria:

```sql
CREATE TABLE categoria (
    id_categoria INT NOT NULL AUTO_INCREMENT,
    nome VARCHAR(100) NOT NULL,
    descricao TEXT,
    PRIMARY KEY (id_categoria)
) DEFAULT CHARSET = utf8;
```

Agora existe uma tabela específica para armazenar as categorias.

### Estrutura

| Campo | Função |
|---|---|
| `id_categoria` | Identificador único da categoria |
| `nome` | Nome da categoria |
| `descricao` | Descrição da categoria |

### Inserindo as categorias

```sql
INSERT INTO categoria
(id_categoria, nome, descricao)
VALUES
(DEFAULT, 'Fantasia', 'Livros que apresentam elementos mágicos, mundos imaginários e criaturas fantásticas.'),
(DEFAULT, 'Suspense', 'Livros que apresentam mistério, tensão e situações que prendem a atenção do leitor.'),
(DEFAULT, 'Drama', 'Livros que abordam conflitos emocionais, sociais ou pessoais dos personagens.'),
(DEFAULT, 'Romance', 'Livros que têm relacionamentos amorosos e questões afetivas como parte importante da história.'),
(DEFAULT, 'Ficção Científica', 'Livros que exploram ciência, tecnologia, futuro e conceitos científicos imaginários ou especulativos.'),
(DEFAULT, 'Distopia', 'Livros que apresentam sociedades fictícias marcadas por controle, desigualdade ou condições sociais negativas.');
```

O `AUTO_INCREMENT` gera os IDs automaticamente:

```text
1 → Fantasia
2 → Suspense
3 → Drama
4 → Romance
5 → Ficção Científica
6 → Distopia
```

---

## Relacionando livros e categorias

Agora precisamos substituir o campo antigo `categoria` por uma referência à tabela `categoria`.

### Adicionando `id_categoria`

```sql
ALTER TABLE livros
ADD COLUMN id_categoria INT;
```

A coluna `id_categoria` armazenará o ID da categoria relacionada ao livro.

### Removendo a coluna antiga

```sql
ALTER TABLE livros
DROP COLUMN categoria;
```

A antiga coluna textual `categoria` é removida.

> 💡 Agora `livros` não guarda mais o nome da categoria diretamente. Guarda apenas sua referência.

### Criando a chave estrangeira da categoria

```sql
ALTER TABLE livros
ADD CONSTRAINT fk_livros_categorias
FOREIGN KEY (id_categoria)
REFERENCES categoria(id_categoria);
```

O `ADD CONSTRAINT` cria uma restrição com um nome específico.

Neste caso:

```text
fk_livros_categorias
```

`fk` é uma abreviação muito utilizada para **Foreign Key**.

O relacionamento fica:

```text
categoria.id_categoria ← livros.id_categoria
```

Uma categoria pode estar associada a vários livros.

---

### O que mudou no banco?

Antes, a categoria era armazenada diretamente como texto:

```text
Inferno → "Suspense"
O Mar de Monstros → "Fantasia"
```

Agora, `livros` guarda apenas o ID:

```text
livros.id_categoria = 2
          ↓
categoria.id_categoria = 2
          ↓
categoria.nome = "Suspense"
```

Esse modelo evita repetir informações e facilita a manutenção do banco.

---

## Estrutura final dos relacionamentos

Ao final da atividade, temos três entidades relacionadas:

```text
AUTORES ───────< LIVROS >─────── CATEGORIA
```

Ou de forma mais detalhada:

```text
AUTORES
┌─────────────┐
│ id_autor PK │
│ nome        │
└──────┬──────┘
       │ 1
       │
       │ N
┌──────▼──────────────┐
│       LIVROS        │
├─────────────────────┤
│ id_livro PK         │
│ titulo              │
│ id_autor FK         │
│ id_categoria FK     │
└──────────┬──────────┘
           │ N
           │
           │ 1
┌──────────▼──────────┐
│      CATEGORIA      │
├─────────────────────┤
│ id_categoria PK     │
│ nome                │
│ descricao           │
└─────────────────────┘
```

> 💡 Um autor pode escrever vários livros, e uma categoria pode classificar vários livros.

---

## Atualizando livros já existentes

Depois de criar `id_categoria` e remover a coluna antiga `categoria`, os livros que já existiam precisam receber seus respectivos IDs.

Exemplo:

```sql
UPDATE livros
SET id_categoria = 2
WHERE titulo = 'Inferno';
```

Aqui:

```text
2 → Suspense
```

Então `Inferno` passa a apontar para a categoria `Suspense`.

Da mesma forma, os demais livros podem receber seus IDs correspondentes.

---

## Referência rápida — Biblioteca

| Comando / conceito | Função |
|---|---|
| `CREATE TABLE` | Cria uma tabela |
| `ALTER TABLE` | Modifica a estrutura de uma tabela existente |
| `ADD COLUMN` | Adiciona uma coluna |
| `DROP COLUMN` | Remove uma coluna |
| `PRIMARY KEY` | Identifica exclusivamente cada registro |
| `FOREIGN KEY` | Cria uma ligação entre tabelas |
| `REFERENCES` | Indica a tabela e a coluna referenciadas |
| `CONSTRAINT` | Define uma restrição com um nome |
| `AUTO_INCREMENT` | Gera IDs automaticamente |
| `JOIN` | Permite consultar informações de tabelas relacionadas |

### Resumo final

O principal aprendizado dessa atividade é entender que uma **chave estrangeira conecta tabelas**.

Em vez de repetir informações:

```text
Livro → "Suspense"
Livro → "Suspense"
Livro → "Suspense"
```

podemos armazenar uma referência:

```text
Livro → id_categoria = 2
              ↓
        Categoria → Suspense
```

Da mesma forma:

```text
Livro → id_autor = 2
           ↓
        Autor → Dan Brown
```

Ou seja, as tabelas armazenam as informações separadamente e as chaves estrangeiras permitem relacioná-las.

---

---

## JAPDV — Fornecedores, Produtos e Estoque

Nesta prática, foi iniciada a construção do banco `japdv`, voltado para um **Sistema de Ponto de Venda (PDV)** e para o controle de estoque de uma loja. A atividade trabalhou o relacionamento **1:N (um para muitos)** entre `fornecedores` e `produtos`, os tipos de dados, as restrições e uma consulta com `INNER JOIN`.

### Visão geral

| Conceito | Aplicação no JAPDV |
|---|---|
| **`fornecedores`** | Tabela pai: armazena os dados de quem fornece os produtos |
| **`produtos`** | Tabela filha: armazena os produtos e a referência ao fornecedor |
| **`DECIMAL(8,2)`** | Armazena preços com duas casas decimais |
| **`UNIQUE`** | Evita a repetição de códigos de barras não nulos |
| **`FOREIGN KEY`** | Relaciona o produto a um fornecedor cadastrado |
| **`ORDER BY nome`** | Ordena os fornecedores pelo nome |
| **`INNER JOIN`** | Exibe informações de produtos junto aos fornecedores relacionados |

---

### Entendendo o relacionamento 1:N

Em uma loja, os produtos vendidos no caixa precisam estar associados aos fornecedores.

```text
FORNECEDORES (tabela pai)
       1
       │
       │ fornece
       │
       N
PRODUTOS (tabela filha)
```

**Um fornecedor pode fornecer vários produtos**, enquanto, neste modelo, cada produto tem espaço para indicar **um fornecedor principal**.

A coluna `produtos.idFornecedor` referencia a chave primária `fornecedores.idFornecedor`.

> 💡 A chave estrangeira exige um fornecedor existente quando um ID é informado. No script da aula, `idFornecedor` não possui `NOT NULL`; portanto, o banco também permite produtos sem fornecedor informado (`NULL`).

---

### `DECIMAL(8,2)` — Preços com precisão decimal

Tipos como `FLOAT` e `DOUBLE` utilizam ponto flutuante e podem apresentar pequenas diferenças de representação. Por exemplo, em JavaScript e em outros contextos de ponto flutuante:

```text
0.1 + 0.2 → 0.30000000000000004
```

Para os preços desta atividade, foi escolhido **`DECIMAL(8,2)`**, um tipo decimal exato dentro de sua precisão declarada.

| Parte | Significado |
|---|---|
| **`8`** | Quantidade total de dígitos |
| **`2`** | Quantidade de casas decimais |
| **Maior valor positivo** | `999999.99`, sem considerar outros atributos da coluna |

```sql
precoCusto DECIMAL(8,2) NOT NULL,
precoVenda DECIMAL(8,2) NOT NULL
```

> 💡 Para esta modelagem, `DECIMAL` é adequado para armazenar preços em centavos. A precisão decimal não substitui regras de arredondamento, validação e cálculo do sistema.

---

### `UNIQUE` — Evitando códigos de barras duplicados

A restrição **`UNIQUE`** impede que um código de barras já registrado seja repetido em outro produto.

```sql
codigoBarras VARCHAR(100) UNIQUE
```

Se o código `'7891234567890'` já estiver cadastrado, tentar inseri-lo novamente gera erro de duplicidade.

| Restrição | Finalidade |
|---|---|
| **`PRIMARY KEY`** | Identifica unicamente cada registro; não aceita `NULL` |
| **`UNIQUE`** | Impede valores duplicados nas colunas restringidas |

> ⚠️ O campo `codigoBarras` do exemplo permite `NULL`, pois não recebeu `NOT NULL`. No MySQL, uma coluna `UNIQUE` pode ter múltiplos registros com `NULL`. Para exigir código de barras em todo produto, seria necessário acrescentar `NOT NULL`.

---

### Conceitos fundamentais

| Comando / conceito | Função |
|---|---|
| **`DECIMAL(P,D)`** | `P`: total de dígitos; `D`: casas decimais |
| **`UNIQUE`** | Impede a repetição de valores não nulos |
| **`FOREIGN KEY`** | Cria o vínculo entre a tabela filha e a tabela pai |
| **`ORDER BY nome`** | Ordena por `nome` em ordem crescente, por padrão |
| **`INNER JOIN`** | Retorna as combinações de registros que atendem à condição de junção |
| **`AS fornecedor`** | Define o nome da coluna exibida no resultado da consulta |

---

### Script da aula — Criação, inserção e consulta

O código abaixo mantém as instruções e os dados da atividade: criação do banco `japdv`, cadastro de **3 fornecedores**, cadastro de **6 produtos** e consulta relacionando as duas tabelas.

```sql
-- 1. Criação e seleção do banco de dados JAPDV
CREATE DATABASE japdv
DEFAULT CHARACTER SET utf8
DEFAULT COLLATE utf8_general_ci;

USE japdv;

-- 2. Criação da Tabela Pai: FORNECEDORES
CREATE TABLE fornecedores (
    idFornecedor INT NOT NULL AUTO_INCREMENT,
    nome VARCHAR(100) NOT NULL,
    fone VARCHAR(50),
    email VARCHAR(100),
    PRIMARY KEY (idFornecedor)
) DEFAULT CHARSET = utf8;

-- Inserção de fornecedores para o sistema
INSERT INTO fornecedores
(idFornecedor, nome, fone, email)
VALUES
(DEFAULT, 'Tech Supplies LTDA', '(11) 987654321', 'contato@techsupplies.com.br'),
(DEFAULT, 'Distribuidora Silva S/A', '(21) 34567890', 'vendas@distribuidorasilva.com'),
(DEFAULT, 'Comércio de Embalagens Brasil', '(31) 991234567', 'atendimento@embalagensbrasil.com.br');

-- Listagem de fornecedores ordenada alfabeticamente
SELECT * FROM fornecedores
ORDER BY nome;

-- 3. Criação da Tabela Filho: PRODUTOS (com UNIQUE e FOREIGN KEY)
CREATE TABLE produtos (
    idProduto INT NOT NULL AUTO_INCREMENT,
    codigoBarras VARCHAR(100) UNIQUE,
    descricao TEXT NOT NULL,
    categoria VARCHAR(100),
    precoCusto DECIMAL(8,2) NOT NULL,
    precoVenda DECIMAL(8,2) NOT NULL,
    quantidade INT NOT NULL,
    estoqueMinimo INT NOT NULL,
    idFornecedor INT,
    FOREIGN KEY (idFornecedor) REFERENCES fornecedores(idFornecedor),
    PRIMARY KEY (idProduto)
) DEFAULT CHARSET = utf8;

-- Inserção de produtos vinculados aos seus fornecedores (IDs 1, 2 e 3)
INSERT INTO produtos
(idProduto, codigoBarras, descricao, categoria, precoCusto, precoVenda, quantidade, estoqueMinimo, idFornecedor)
VALUES
(DEFAULT, '7891234567890', 'Mouse Sem Fio óptico', 'Periféricos', 25.00, 49.90, 20, 5, 1),
(DEFAULT, '7891234567891', 'Teclado Mecânico RGB', 'Periféricos', 110.00, 199.90, 12, 3, 1),
(DEFAULT, '7891234567892', 'Suporte Ergonomico para Notebook', 'Acessórios', 35.00, 69.90, 15, 4, 2),
(DEFAULT, '7891234567893', 'Cabo HDMI 2.0 2 Metros', 'Cabos', 12.00, 29.90, 50, 10, 2),
(DEFAULT, '7891234567894', 'Caixa de Papelão 30x30x30 (10 Unid)', 'Embalagens', 18.00, 35.00, 100, 20, 3),
(DEFAULT, '7891234567895', 'Fita Adesiva Transparente 45mm x 45m', 'Embalagens', 4.50, 12.00, 80, 15, 3);

-- 4. Consulta Relatório de Estoque com INNER JOIN
SELECT 
    produtos.idProduto, 
    produtos.descricao, 
    produtos.categoria, 
    produtos.precoVenda, 
    produtos.quantidade, 
    produtos.estoqueMinimo, 
    fornecedores.nome AS fornecedor
FROM produtos
INNER JOIN fornecedores
ON fornecedores.idFornecedor = produtos.idFornecedor;
```

> 💡 Os códigos de barras foram armazenados em `VARCHAR`, e não em um tipo numérico: isso evita tratar um identificador como número e permite preservar zeros à esquerda quando existirem.

---

### Desmontando o código

#### `codigoBarras VARCHAR(100) UNIQUE`

Cria a coluna de código de barras e aplica a restrição de unicidade. Um segundo produto com o mesmo código não nulo gera erro de chave duplicada.

#### `precoCusto DECIMAL(8,2) NOT NULL`

Define o custo como decimal com **até oito dígitos**, dos quais **dois são casas decimais**. `NOT NULL` exige que um valor seja informado.

#### `FOREIGN KEY (idFornecedor) REFERENCES fornecedores(idFornecedor)`

Relaciona `produtos.idFornecedor` com `fornecedores.idFornecedor`, impedindo referências a IDs inexistentes.

```text
fornecedores.idFornecedor (PK)
              ↑
produtos.idFornecedor (FK)
```

#### `fornecedores.nome AS fornecedor`

**`AS` cria um apelido para a coluna no resultado**, sem renomeá-la na tabela original.

```sql
SELECT fornecedores.nome AS fornecedor
FROM fornecedores;
```

| Expressão | Significado |
|---|---|
| **`fornecedores.nome`** | Coluna `nome` da tabela `fornecedores` |
| **`AS fornecedor`** | Mostra essa coluna com o título `fornecedor` no resultado |

Na consulta completa, o `INNER JOIN` encontra o fornecedor ligado a cada produto por meio da igualdade entre as duas colunas `idFornecedor`.

---

### Comparação — `PRIMARY KEY` x `UNIQUE`

| Característica | `PRIMARY KEY` | `UNIQUE` |
|---|---|---|
| **Função** | Identificador principal do registro | Impede duplicidade de valores |
| **Quantidade por tabela** | Uma chave primária (que pode conter várias colunas) | Várias restrições são permitidas |
| **Aceita `NULL`?** | Não | Sim, se a coluna permitir `NULL` |
| **Exemplo no JAPDV** | `idProduto` | `codigoBarras` |

### Comparação — Tipos numéricos

| Tipo | Representação | Uso na atividade / exemplos |
|---|---|---|
| **`FLOAT` / `DOUBLE`** | Aproximada, em ponto flutuante | Medições como peso, altura e coordenadas |
| **`DECIMAL(M,D)`** | Decimal exata dentro da precisão declarada | Preços, valores monetários e saldos |
| **`INT`** | Inteiros | Quantidades em estoque, IDs e contadores |

---

### Erros comuns e cuidados

#### Usar `FLOAT` para guardar preços

O ponto flutuante pode apresentar pequenas diferenças de representação, que exigem cuidado em operações financeiras. Nesta aula, a escolha foi **`DECIMAL(8,2)`** para os campos de preço.

#### Tentar inserir um código de barras duplicado

Exemplo ilustrativo da tentativa incorreta — os `...` são marcadores de campos omitidos, **não um comando SQL pronto para executar**:

```sql
-- Exemplo esquemático: faltam os nomes de colunas e valores omitidos.
INSERT INTO produtos (codigoBarras, descricao, ...)
VALUES ('7891234567890', 'Mouse Gamer', ...);
```

**Motivo:** `UNIQUE` não permite cadastrar novamente o mesmo código de barras não nulo. O MySQL pode retornar o erro **1062 — Duplicate entry**.

---

### Referência rápida — JAPDV: fornecedores e produtos

| Objetivo | Comando / conceito |
|---|---|
| **Criar o banco** | `CREATE DATABASE japdv` |
| **Selecionar o banco** | `USE japdv;` |
| **Preço decimal** | `DECIMAL(8,2) NOT NULL` |
| **Código de barras único** | `codigoBarras VARCHAR(100) UNIQUE` |
| **Relacionar produtos e fornecedores** | `FOREIGN KEY (idFornecedor) REFERENCES fornecedores(idFornecedor)` |
| **Ordenar fornecedores** | `ORDER BY nome` |
| **Consultar as duas tabelas** | `INNER JOIN ... ON fornecedores.idFornecedor = produtos.idFornecedor` |
| **Dar nome à coluna exibida** | `AS fornecedor` |

### Resumo relâmpago

1. O banco **`japdv`** representa um sistema de ponto de venda e estoque.
2. **`fornecedores`** é a tabela pai e **`produtos`** é a tabela filha, em um relacionamento **1:N**.
3. A consulta de fornecedores utiliza **`ORDER BY nome`** para ordenação alfabética.
4. Os preços utilizam **`DECIMAL(8,2)`** para representação decimal exata dentro da precisão definida.
5. **`UNIQUE`** evita cadastrar códigos de barras repetidos quando não nulos.
6. A chave estrangeira **`idFornecedor`** relaciona os produtos aos fornecedores cadastrados.
7. O script inclui **3 fornecedores e 6 produtos**.
8. **`INNER JOIN`** combina os registros das duas tabelas por meio da condição `ON`.
9. **`AS fornecedor`** melhora o nome exibido na consulta sem alterar a tabela original.

---

## JAPDV — Vendas, Itens da Venda e Agregação

Na continuação do banco `japdv`, a aula abordou o registro de vendas com o modelo **mestre/detalhe**, data e hora automáticas, **`ON DELETE CASCADE`**, armazenamento do preço unitário da venda e consultas com **`COUNT()`**. Foram registrados exemplos de **5 vendas** e seus respectivos itens.

### Visão geral

| Conceito | Função no sistema |
|---|---|
| **`vendas`** | Cabeçalho da transação: ID, data/hora e total |
| **`itens_venda`** | Detalhes: produto, quantidade e preço unitário |
| **`CURRENT_TIMESTAMP`** | Preenche automaticamente a data/hora na inserção |
| **`ON DELETE CASCADE`** | Exclui itens vinculados quando uma venda é excluída |
| **`precoUnitario`** | Preserva o preço utilizado no momento da compra |
| **`COUNT()`** | Conta registros em consultas SQL |

---

### Estrutura mestre/detalhe — Vendas e itens

Em um PDV ou comércio eletrônico, a venda é organizada em duas tabelas:

- **`vendas` (mestre / cabeçalho):** número da venda, data/hora e valor total registrado.
- **`itens_venda` (detalhes):** produtos comprados, quantidades e preços unitários praticados.

```text
VENDAS (cabeçalho)
 idVenda (PK)
       1
       │
       N
ITENS_VENDA (detalhes)
 idVenda (FK) ── idProduto (FK) ──> PRODUTOS
```

A tabela `itens_venda` conecta vendas e produtos, representando o relacionamento **N:N (muitos para muitos)** entre essas duas entidades por meio de registros de itens.

> 💡 **Analogia — Cupom fiscal:** a parte superior traz número da venda, data e total (`vendas`); cada linha do cupom representa um item (`itens_venda`).

---

### Data e hora automáticas — `CURRENT_TIMESTAMP`

```sql
dataVenda DATETIME DEFAULT CURRENT_TIMESTAMP
```

O MySQL preenche `dataVenda` com a data e a hora atuais quando a inserção não informa esse campo.

Isso evita exigir que o operador de caixa digite a data e a hora de cada venda.

> 💡 O horário registrado depende da configuração de data/hora e fuso utilizados pelo servidor ou sessão do banco. O valor padrão atua quando a coluna é omitida ou quando se utiliza `DEFAULT`.

---

### Exclusão em cascata — `ON DELETE CASCADE`

```sql
FOREIGN KEY (idVenda)
REFERENCES vendas(idVenda)
ON DELETE CASCADE
```

Ao excluir uma venda da tabela `vendas`, o banco também remove automaticamente seus registros dependentes em `itens_venda`.

```text
DELETE da venda 1
       ↓
ON DELETE CASCADE
       ↓
Exclusão dos itens ligados à venda 1
```

Sem a regra de cascata, uma chave estrangeira com comportamento restritivo pode bloquear a exclusão de uma venda que possua itens.

> ⚠️ **Cuidado:** excluir uma venda em cascata também elimina seus itens. Em sistemas reais, cancelamento, estorno ou inativação podem ser preferíveis à exclusão física quando é necessário preservar o histórico fiscal e financeiro.

---

### Preço congelado — `precoUnitario`

```sql
precoUnitario DECIMAL(10,2) NOT NULL
```

O campo guarda o preço efetivamente registrado **naquela venda**. Se o cadastro do produto for alterado depois, o valor histórico dos itens já vendidos permanece o mesmo.

```text
Cadastro do produto hoje → R$ 49,90
Item vendido anteriormente → preço da venda armazenado em itens_venda
```

> 💡 O preço do item e a quantidade precisam ser consistentes com o total registrado em `vendas`; a estrutura apresentada na aula **não automatiza essa conferência**.

---

### `COUNT()` — Contando registros

A função de agregação **`COUNT()`** conta linhas ou valores de uma consulta.

```sql
SELECT COUNT(*) FROM produtos;
```

Conta todos os produtos cadastrados.

```sql
SELECT COUNT(*) FROM produtos
WHERE quantidade = 0;
```

Conta apenas os produtos cujo estoque está zerado.

| Expressão | O que conta |
|---|---|
| **`COUNT(*)`** | Todas as linhas retornadas pela consulta |
| **`COUNT(coluna)`** | Valores não nulos da coluna |
| **`COUNT(DISTINCT coluna)`** | Valores distintos e não nulos da coluna |

---

### Script da aula — Vendas, itens e consultas

O código abaixo preserva os **valores e comandos da atividade**, incluindo as cinco vendas, seus itens e as duas consultas de contagem.

```sql
USE japdv;

-- 1. Criação da Tabela de Vendas (Cabeçalho da Transação)
CREATE TABLE vendas (
    idVenda INT NOT NULL AUTO_INCREMENT,
    dataVenda DATETIME DEFAULT CURRENT_TIMESTAMP,
    total DECIMAL(10,2) NOT NULL,
    PRIMARY KEY(idVenda)
) DEFAULT CHARSET = utf8;

-- 2. Criação da Tabela de Itens da Venda (com Exclusão em Cascata)
CREATE TABLE itens_venda (
    idItem INT NOT NULL AUTO_INCREMENT,
    idVenda INT NOT NULL,
    FOREIGN KEY (idVenda) REFERENCES vendas(idVenda) ON DELETE CASCADE,
    idProduto INT NOT NULL,
    FOREIGN KEY (idProduto) REFERENCES produtos(idProduto),
    quantidade INT NOT NULL,
    precoUnitario DECIMAL(10,2) NOT NULL,
    PRIMARY KEY(idItem)
) DEFAULT CHARSET = utf8;

-- 3. Registro das Transações de Venda (DML)

-- Venda 1
INSERT INTO vendas (total) VALUES (16.00);

INSERT INTO itens_venda (idVenda, idProduto, quantidade, precoUnitario) VALUES
(1, 1, 2, 3.00),
(1, 4, 1, 10.00);

-- Venda 2
INSERT INTO vendas (total) VALUES (199.90);

INSERT INTO itens_venda (idVenda, idProduto, quantidade, precoUnitario) VALUES
(2, 2, 1, 199.90);

-- Venda 3
INSERT INTO vendas (total) VALUES (165.70);

INSERT INTO itens_venda (idVenda, idProduto, quantidade, precoUnitario) VALUES
(3, 1, 2, 49.90),
(3, 4, 1, 29.90),
(3, 6, 3, 12.00);

-- Venda 4
INSERT INTO vendas (total) VALUES (139.90);

INSERT INTO itens_venda (idVenda, idProduto, quantidade, precoUnitario) VALUES
(4, 3, 1, 69.90),
(4, 5, 2, 35.00);

-- Venda 5
INSERT INTO vendas (total) VALUES (60.00);

INSERT INTO itens_venda (idVenda, idProduto, quantidade, precoUnitario) VALUES
(5, 6, 5, 12.00);

-- Validação das vendas realizadas
SELECT * FROM vendas;

-- 4. Consultas de Agregação e Estoque (DQL)

-- Total de produtos cadastrados no sistema
SELECT COUNT(*) FROM produtos;

-- Total de produtos que estão com estoque zerado
SELECT COUNT(*) FROM produtos
WHERE quantidade = 0;
```

> ⚠️ **Observação sobre os dados de exemplo:** na venda 1, os preços unitários dos itens (`3.00` para o produto 1 e `10.00` para o produto 4) são diferentes dos preços de venda registrados anteriormente no cadastro desses produtos (`49.90` e `29.90`). Mantive os valores originais da aula. Isso ilustra a diferença entre **preço cadastrado** e **preço registrado em uma transação**, mas o motivo concreto dessa diferença não foi informado nas anotações.

---

### Desmontando o código

#### `dataVenda DATETIME DEFAULT CURRENT_TIMESTAMP`

Cria a coluna de data/hora e atribui a data e a hora atuais como padrão quando o campo não é informado no `INSERT`.

#### `ON DELETE CASCADE`

Define a exclusão automática dos itens relacionados quando seu registro pai na tabela `vendas` é excluído.

#### `precoUnitario DECIMAL(10,2) NOT NULL`

Armazena, em cada item, o preço registrado no momento da venda. O campo tem **10 dígitos no total e 2 casas decimais**.

#### `SELECT COUNT(*) FROM produtos;`

Conta todas as linhas existentes na tabela `produtos`.

#### `SELECT COUNT(*) FROM produtos WHERE quantidade = 0;`

Aplica o filtro `WHERE` e retorna apenas a quantidade de produtos sem estoque.

---

### Comparação — Comportamentos de exclusão

| Opção | Ao excluir o registro pai | Exemplo de aplicação |
|---|---|---|
| **`RESTRICT` / `NO ACTION`** | Impede exclusão quando há registros filhos que dependem dele | Produtos, clientes e fornecedores |
| **`ON DELETE CASCADE`** | Exclui automaticamente os filhos vinculados | Itens de venda quando a exclusão da venda é permitida |
| **`ON DELETE SET NULL`** | Mantém o filho e coloca `NULL` na chave estrangeira | Vínculos opcionais, se a coluna aceitar `NULL` |

> ⚠️ `ON DELETE SET NULL` requer que a coluna da chave estrangeira possa receber `NULL`. Já `ON DELETE CASCADE` só deve ser adotado quando a exclusão dos dados dependentes fizer sentido para o negócio.

---

### Erros comuns e cuidados

#### Não guardar o preço unitário da venda

Se a consulta histórica buscar sempre o preço atual da tabela `produtos`, uma alteração posterior no cadastro poderá modificar indevidamente o valor exibido para vendas antigas.

**Nesta modelagem, o preço histórico fica em `itens_venda.precoUnitario`.**

#### Aplicar `ON DELETE CASCADE` à referência de produtos

Se a chave estrangeira `itens_venda.idProduto` usasse cascata, a exclusão de um produto poderia apagar itens de vendas antigas.

Na aula, a referência a `produtos(idProduto)` foi criada **sem cascata**. Uma alternativa de negócio para preservar histórico é manter produtos antigos cadastrados e marcá-los como inativos quando necessário.

#### Conferir o total informado para cada venda

Os totais são preenchidos manualmente no script da aula. A verificação abaixo calcula o total dos itens de cada venda com `SUM()` e permite compará-lo com `vendas.total`:

```sql
SELECT
    v.idVenda,
    v.total AS totalRegistrado,
    SUM(iv.quantidade * iv.precoUnitario) AS totalCalculado
FROM vendas AS v
INNER JOIN itens_venda AS iv
    ON iv.idVenda = v.idVenda
GROUP BY v.idVenda, v.total;
```

> 💡 Essa consulta é **complementar**. O script original apresenta `COUNT()` e uma consulta de subtotais, mas não automatiza a manutenção do total das vendas.

---

### Consulta complementar — Detalhes de uma venda

A consulta abaixo, presente nas anotações como exemplo de aprofundamento, lista os itens da venda `1` com o subtotal de cada linha:

```sql
SELECT
    v.idVenda,
    v.dataVenda,
    p.descricao AS produto,
    iv.quantidade,
    iv.precoUnitario,
    (iv.quantidade * iv.precoUnitario) AS subtotal
FROM vendas AS v
INNER JOIN itens_venda AS iv
    ON v.idVenda = iv.idVenda
INNER JOIN produtos AS p
    ON p.idProduto = iv.idProduto
WHERE v.idVenda = 1;
```

A expressão **`quantidade * precoUnitario AS subtotal`** calcula o valor de cada item e nomeia a coluna exibida como `subtotal`.

> 💡 **Diferença importante:** essa consulta mostra **um subtotal por item**. Para obter o total somado de todos os itens de uma venda, é necessário utilizar `SUM(iv.quantidade * iv.precoUnitario)`.

---

### Referência rápida — JAPDV: vendas e agregação

| Objetivo | Comando / conceito |
|---|---|
| **Registrar data/hora automática** | `DATETIME DEFAULT CURRENT_TIMESTAMP` |
| **Apagar itens ao excluir uma venda** | `ON DELETE CASCADE` |
| **Preservar o preço histórico** | `precoUnitario DECIMAL(10,2) NOT NULL` |
| **Contar produtos cadastrados** | `SELECT COUNT(*) FROM produtos;` |
| **Contar produtos sem estoque** | `SELECT COUNT(*) FROM produtos WHERE quantidade = 0;` |
| **Contar valores não nulos** | `COUNT(coluna)` |
| **Contar valores distintos** | `COUNT(DISTINCT coluna)` |
| **Calcular subtotal do item** | `quantidade * precoUnitario` |
| **Somar os itens da venda** | `SUM(quantidade * precoUnitario)` |

### Resumo relâmpago

1. O modelo **mestre/detalhe** separa `vendas` (cabeçalho) de `itens_venda` (detalhes).
2. **`CURRENT_TIMESTAMP`** preenche a data e a hora automaticamente na inserção, quando a coluna não é informada.
3. **`ON DELETE CASCADE`** remove os itens quando a venda relacionada é excluída.
4. A tabela **`itens_venda`** conecta vendas e produtos no relacionamento **N:N**.
5. **`precoUnitario`** mantém o preço histórico da transação.
6. O script registra **5 vendas** e seus itens de exemplo.
7. **`COUNT(*)`** conta as linhas da consulta; o filtro `WHERE quantidade = 0` seleciona produtos sem estoque.
8. **`DECIMAL(10,2)`** é usado no valor total da venda e no preço unitário dos itens.
9. A consulta de detalhes mostra os subtotais; **`SUM()`** permite verificar o total calculado a partir dos itens.

---

*Documentação produzida durante o Curso Técnico de Informática — Senac Tatuapé*
