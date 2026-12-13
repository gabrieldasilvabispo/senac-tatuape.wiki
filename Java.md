> Introdução ao Java: história, JVM, JDK, configuração do ambiente, variáveis, tipos de dados e operadores.

---

## Sumário

- [História do Java](#história-do-java)
- [Onde o Java é Usado Hoje](#onde-o-java-é-usado-hoje)
- [A Arquitetura do Java e a JVM](#a-arquitetura-do-java-e-a-jvm)
- [JDK vs JRE vs JVM](#jdk-vs-jre-vs-jvm)
- [Variáveis e Tipos de Dados](#variáveis-e-tipos-de-dados)
- [Regras para Nomear Variáveis](#regras-para-nomear-variáveis)
- [Estrutura de um Programa Java](#estrutura-de-um-programa-java)
- [Compilando e Executando pelo Terminal](#compilando-e-executando-pelo-terminal)
- [Criando um Projeto no Eclipse](#criando-um-projeto-no-eclipse)
- [Operadores](#operadores)
- [Exemplos Práticos](#exemplos-práticos)
- [Erros Comuns](#erros-comuns)
- [Referência Rápida](#referência-rápida)
- [Estruturas Condicionais e Laços de Repetição](#estruturas-condicionais-e-laços-de-repetição)
- [POO — Abstração, Classes e Objetos](#poo--abstração-classes-e-objetos)
- [Construtores, Herança, Polimorfismo e Modificadores de Acesso](#construtores-herança-polimorfismo-e-modificadores-de-acesso)
- [Encapsulamento, Getters/Setters e Métodos — Projeto Agência Bancária](#encapsulamento-getterssetters-e-métodos--projeto-agência-bancária)
- [Impressão Térmica em Rede — Sockets e ESC/POS](#impressão-térmica-em-rede--sockets-e-escpos)
- [Impressão Térmica — Alinhamento e Colunas Manuais](#impressão-térmica--alinhamento-e-colunas-manuais)
- [Arrays e ArrayList](#arrays-e-arraylist)
- [Interface Gráfica — Swing, WindowBuilder e FlatLaf](#interface-gráfica--swing-windowbuilder-e-flatlaf)
- [Integração Java com MySQL via JDBC (Projeto GB-PDV)](#integração-java-com-mysql-via-jdbc-projeto-gb-pdv)
- [Painel Lateral, Refatoração de Escopo e JDialog (Projeto GB-PDV)](#painel-lateral-refatoração-de-escopo-e-jdialog-projeto-gb-pdv)
- [Eventos de Interface, Integração com o SO, Formulário de Fornecedores e Padrão Model (Projeto GB-PDV)](#eventos-de-interface-integração-com-o-so-formulário-de-fornecedores-e-padrão-model-projeto-gb-pdv)
- [Validação de Campos (PlainDocument), Camada Controller (CRUD) e Inserção de Dados via JDBC (Projeto GB-PDV)](#validação-de-campos-plaindocument-camada-controller-crud-e-inserção-de-dados-via-jdbc-projeto-gb-pdv)
- [Operações CRUD: Pesquisa (Read), Edição (Update) e Limpeza de Formulário em Java Swing (Projeto GB-PDV)](#operações-crud-pesquisa-read-edição-update-e-limpeza-de-formulário-em-java-swing-projeto-gb-pdv)
- [Conclusão do CRUD: Exclusão de Registros (Delete) com Confirmação Visual em Java Swing (Projeto GB-PDV)](#conclusão-do-crud-exclusão-de-registros-delete-com-confirmação-visual-em-java-swing-projeto-gb-pdv)
- [Cadastro de Produtos: Tela frmProduto, ComboBox de Fornecedores e Modelo Produto (Projeto GB-PDV)](#cadastro-de-produtos-tela-frmproduto-combobox-de-fornecedores-e-modelo-produto-projeto-gb-pdv)
- [Cadastro de Produtos: Campos Obrigatórios, Create e Read por Código de Barras (Projeto GB-PDV)](#cadastro-de-produtos-campos-obrigatórios-create-e-read-por-código-de-barras-projeto-gb-pdv)
- [CRUD de Produtos: Exclusão (Delete) e Atualização (Update) sem Supervisão (Projeto GB-PDV)](#crud-de-produtos-exclusão-delete-e-atualização-update-sem-supervisão-projeto-gb-pdv)
- [Botões Editar, Deletar, Limpar e Relatório de Produtos (Projeto GB-PDV)](#botões-editar-deletar-limpar-e-relatório-de-produtos-projeto-gb-pdv)
- [Dashboard e Botão Sair na Tela Principal (Projeto GB-PDV)](#dashboard-e-botão-sair-na-tela-principal-projeto-gb-pdv)
- [CRUD de Clientes: Model Cliente, ClienteController e frmCliente (Atividade Prática do Projeto GB-PDV)](#crud-de-clientes-model-cliente-clientecontroller-e-frmcliente-atividade-prática-do-projeto-gb-pdv)
- [Resumo do Projeto GB-PDV](#resumo-do-projeto-gb-pdv)
- [Glossário: O que cada comando do projeto faz](#glossário-o-que-cada-comando-do-projeto-faz)
- [Conceitos de Orientação a Objetos: Objeto, Parâmetros, Construtores e Métodos](#conceitos-de-orientação-a-objetos-objeto-parâmetros-construtores-e-métodos)

---

## História do Java

O Java nasceu na década de 1990 dentro da **Sun Microsystems**, criado por uma equipe liderada por **James Gosling** (o "Green Team").

> 💡 **Curiosidade:** a ideia inicial não era uma linguagem de programação para a web — era um dispositivo portátil sem fio com tela sensível ao toque para controlar eletrodomésticos (o projeto **Star7**). Como o mercado não estava pronto para essa tecnologia, a equipe reaproveitou o trabalho em 1995 para a internet recém-nascida, criando o navegador **HotJava**, capaz de rodar pequenos programas (**Applets**) diretamente na web.

Anos depois, a Sun Microsystems foi adquirida pela **Oracle**, que mantém e desenvolve o Java até hoje.

### O slogan WORA

> **"Write Once, Run Anywhere"** — Escreva uma vez, execute em qualquer lugar.

Um programa Java pode rodar em praticamente qualquer sistema operacional sem precisar ser reescrito — essa portabilidade é o maior diferencial histórico da linguagem.

---

## Onde o Java é Usado Hoje

| Área | Aplicação |
|---|---|
| **Back-end Web** | Forte no mercado corporativo e bancário (Servlets, JSP e frameworks modernos) |
| **Android** | Linguagem base nativa para apps móveis |
| **Sistemas Desktop** | Softwares corporativos (ex: programa da Declaração de Imposto de Renda no Brasil) |
| **Games** | Jogos de grande porte — o exemplo mais famoso é o **Minecraft** |
| **Embarcados e Robótica** | Smartcards, robôs, sistemas de som, até sondas espaciais da NASA |

---

## A Arquitetura do Java e a JVM

O segredo por trás do WORA está na **JVM** (*Java Virtual Machine*) — uma camada intermediária entre o código e o sistema operacional.

### Compilação em duas etapas

Em C ou C++, o código é compilado direto para o código de máquina de um sistema específico — mudar de sistema exige recompilar tudo. Em Java, o processo é diferente:

```
Código-fonte (.java)
        ↓
  javac (compilador)
        ↓
  Bytecode (.class)  ← linguagem intermediária universal
        ↓
      JVM             ← traduz para o sistema operacional específico
        ↓
Sistema Operacional (Windows / Linux / Mac)
```

| Etapa | Comando | O que faz |
|---|---|---|
| **Compilação** | `javac` | Traduz `.java` (código-fonte humano) para `.class` (bytecode universal) |
| **Execução** | `java` | A JVM lê o `.class` e traduz em tempo real para o SO onde está instalada |

> **Analogia do tradutor universal:** você escreve um livro em um idioma neutro (o Bytecode). Em vez de reescrever o livro para cada país, você contrata um tradutor nativo (a JVM de cada sistema operacional) para lê-lo à plateia local. O texto original nunca muda.

---

## JDK vs JRE vs JVM

Os três componentes formam uma relação de "bonecas russas" — cada um contém o anterior:

```
JDK = JRE + Ferramentas de desenvolvimento (javac, depuradores...)
JRE = JVM + Bibliotecas padrão (Java API)
JVM = motor que executa o bytecode
```

| Componente | O que é | Quem precisa |
|---|---|---|
| **JVM** | Máquina virtual — só executa bytecode | Está embutida no JRE/JDK |
| **JRE** | JVM + bibliotecas padrão | Usuário final que só quer **rodar** programas Java |
| **JDK** | JRE + ferramentas de desenvolvimento (`javac`, debugger) | Desenvolvedor que vai **programar** em Java |

> 💡 Para programar em Java, é preciso baixar o **JDK** — ele já inclui tudo (JVM e JRE) necessário tanto para escrever quanto para rodar o código.

### IDE — Integrated Development Environment

O programa onde o código é escrito — oferece editor com destaque de sintaxe, autocompletar, gerenciamento de projetos e botões para compilar/rodar com um clique.

**Exemplos:** Eclipse, NetBeans, IntelliJ IDEA, ou editores como VS Code.

---

## Variáveis e Tipos de Dados

Uma variável em Java é um espaço na memória RAM para armazenar um valor que pode mudar durante a execução.

> ⚠️ Java é **fortemente tipado** — é obrigatório declarar o tipo exato de cada variável antes de usá-la, e ela só aceita valores daquele tipo. Diferente do JavaScript, não é possível trocar o tipo de uma variável depois de declarada.

### Tipos Primitivos vs Não Primitivos

| Grupo | O que é |
|---|---|
| **Primitivos** | Tipos nativos da linguagem — guardam valores simples diretamente na memória |
| **Não Primitivos (Referência)** | Objetos e estruturas mais complexas, como `String` |

### Tabela completa de tipos

| Grupo | Tipo | Tamanho | Faixa / Descrição | Exemplo |
|---|---|---|---|---|
| Inteiro | `byte` | 1 byte | -128 a 127 | `byte idade = 25;` |
| Inteiro | `short` | 2 bytes | -32.768 a 32.767 | `short ano = 2026;` |
| Inteiro | `int` | 4 bytes | ±2,1 bilhões (mais comum) | `int populacao = 50000;` |
| Inteiro | `long` | 8 bytes | Inteiros gigantescos (exige sufixo `L`) | `long distancia = 999999999L;` |
| Decimal | `float` | 4 bytes | Precisão simples (exige sufixo `f`) | `float nota = 8.5f;` |
| Decimal | `double` | 8 bytes | Precisão dupla (mais comum) | `double preco = 29.90;` |
| Lógico | `boolean` | 1 byte | Apenas `true` ou `false` | `boolean ativo = true;` |
| Caractere | `char` | 2 bytes | Um único caractere (aspas **simples**) | `char sexo = 'M';` |
| Não primitivo | `String` | Variável | Texto (aspas **duplas**) | `String nome = "Gabriel";` |

> 💡 **Por que `int` e `double` são os mais usados?** `int` cobre a grande maioria dos casos de números inteiros do dia a dia sem desperdiçar memória como `long`. `double` tem precisão suficiente para praticamente qualquer cálculo decimal comum — `float` só é preferido quando memória é extremamente limitada (embarcados, por exemplo).

> ⚠️ **Uma variável precisa ser inicializada antes de ser usada** — declarar `int idade;` sem atribuir um valor e tentar usá-la gera erro de compilação.

---

## Regras para Nomear Variáveis

| Regra | Detalhe |
|---|---|
| Deve começar com letra minúscula | `idade`, não `Idade` |
| Sem espaços ou caracteres especiais | Exceto `$` e `_` |
| Não usar palavras reservadas | `public`, `class`, `static`, `int`... |
| Usar **camelCase** | Primeira palavra minúscula, demais com inicial maiúscula |

### Exemplos de camelCase

```java
temperaturaAmbiente
arCondicionado
nomeCompleto
```

### Convenções gerais de nomenclatura

| Elemento | Convenção | Exemplo |
|---|---|---|
| Classes | **PascalCase** (toda palavra com inicial maiúscula) | `MinhaClasse` |
| Variáveis e métodos | **camelCase** | `meuNome` |
| Pacotes | **lowercase** (tudo minúsculo, sem acento) | `meupacote` |

---

## Estrutura de um Programa Java

### Hello World — desmontado

```java
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello World!");
    }
}
```

#### `public class Hello`

| Parte | Significado |
|---|---|
| `public` | Modificador de acesso — classe visível de qualquer parte do programa |
| `class` | Palavra-chave obrigatória — tudo em Java vive dentro de uma classe |
| `Hello` | Nome da classe |

> ⚠️ **Regra de ouro:** o nome da classe `public` deve ser **idêntico** ao nome do arquivo (`Hello.java` → `class Hello`). Diferença de maiúscula/minúscula já impede a compilação.

#### `public static void main(String[] args)`

Este é o **ponto de entrada** (entry point) — é por onde a JVM começa a executar o programa.

| Parte | Significado |
|---|---|
| `public` | Permite que a JVM acesse o método de fora |
| `static` | Permite executar o método sem precisar criar um objeto da classe |
| `void` | Não retorna nenhum valor |
| `main` | Nome padronizado, reconhecido pela JVM como ponto de partida |
| `String[] args` | Parâmetro para receber argumentos digitados no terminal (array de texto) |

#### `System.out.println("Hello World!");`

| Parte | Significado |
|---|---|
| `System` | Classe nativa que dá acesso a recursos do sistema |
| `out` | Objeto de saída padrão (o console) |
| `println` | *Print line* — imprime o texto e pula para a próxima linha |
| `;` | Obrigatório ao final de toda instrução Java |

### Estrutura com pacote (package)

```java
package cursojava;

public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello World!");
    }
}
```

> 💡 `package` organiza as classes em pastas lógicas e evita conflitos de nomes entre classes de projetos diferentes. Por convenção, o nome do pacote é sempre em letras minúsculas.

---

## Compilando e Executando pelo Terminal

Processo manual, sem depender da IDE, para entender o que acontece "por baixo dos panos":

```
1. Criar a pasta do projeto e abrir no VS Code
2. Criar o arquivo Hello.java (nome idêntico ao da classe)
3. Escrever o código e salvar
4. Abrir o terminal (Ctrl + J no VS Code)
5. Conferir o arquivo: dir (Windows) ou ls (Linux/Mac)
6. Compilar: javac Hello.java
   → gera o bytecode Hello.class
7. Conferir novamente: dir / ls
   → agora existem Hello.java E Hello.class
8. Executar: java Hello
   → a JVM lê o bytecode e roda o programa
```

> ⚠️ No comando `java Hello`, **não** se coloca a extensão `.class` — apenas o nome da classe.

### Comandos essenciais

| Comando | Função |
|---|---|
| `javac Arquivo.java` | Compila o código-fonte e gera `Arquivo.class` |
| `java Arquivo` | Executa a classe compilada (sem extensão) |

---

## Criando um Projeto no Eclipse

```
1. Abrir o Eclipse e fechar a tela de Welcome

2. Ajustar a perspectiva:
   Window → Perspective → Open Perspective → Java

3. Criar o projeto:
   File → New → Java Project
   Nome sem espaços (ex: CursoJava)
   Desmarcar "Create module-info.java file"
   → Finish

4. Criar um pacote:
   Botão direito em src → New → Package
   Nome em minúsculas (ex: cursojava)

5. Criar a classe:
   Botão direito no pacote → New → Class
   Nome (ex: Hello)
   Marcar: public static void main(String[] args)
   Marcar: Generate comments
   → Finish

6. Executar:
   Botão ▶️ Play (ou Ctrl + F11)
   Resultado aparece na aba Console
```

> 💡 **Por que criar um pacote?** Pacotes (packages) organizam as classes em pastas e evitam que duas classes com o mesmo nome entrem em conflito dentro de um projeto maior — o mesmo princípio de organização de pastas em qualquer sistema de arquivos.

---

## Operadores

### Tipos de operadores

| Categoria | Operadores | Função | Exemplo |
|---|---|---|---|
| Aritméticos | `+` `-` `*` `/` `%` | Cálculos matemáticos | `i + 5` / `i % 2` |
| Atribuição combinada | `+=` `-=` `*=` `/=` | Executa a operação e já atualiza a variável | `i += 5` equivale a `i = i + 5` |
| Incremento/Decremento | `++` `--` | Soma ou subtrai exatamente 1 | `i++` equivale a `i = i + 1` |
| Comparativos | `>` `>=` `<` `<=` `==` `!=` | Compara valores, retorna booleano | `idade >= 18` |
| Lógicos | `&&` `\|\|` `!` | Combina condições booleanas | `idade >= 18 && ativo` |

### Tabela-verdade dos operadores lógicos

| Condição 1 | Condição 2 | AND (`&&`) | OR (`\|\|`) | NOT (`!`) da Condição 1 |
|---|---|---|---|---|
| false | false | false | false | true |
| false | true | false | true | true |
| true | false | false | true | false |
| true | true | true | true | false |

| Operador | Nome | Regra |
|---|---|---|
| `&&` (AND) | E | `true` somente se **ambas** as condições forem verdadeiras |
| `\|\|` (OR) | OU | `true` se **pelo menos uma** condição for verdadeira |
| `!` (NOT) | NÃO | Inverte o valor booleano |

---

## Exemplos Práticos

### Variáveis de texto

```java
package cursojava;

public class Fundamentos {
    public static void main(String[] args) {
        // Declaração e inicialização na mesma linha
        String nome = "Gabriel Bispo";
        System.out.println(nome);

        // Declaração e atribuição separadas
        String nome1;
        nome1 = "Gabriel da Silva Bispo";

        // Concatenação com o operador +
        System.out.println("Nome: " + nome1);
    }
}
```

### Múltiplos tipos de dados

```java
package cursojava;

public class FundamentosTipos {
    public static void main(String[] args) {
        String nome = "Gabriel Bispo";
        int idade = 19;
        char sexo = 'M';
        double temperatura = 30.5;
        boolean arCondicionado = false;

        System.out.println("Nome: " + nome);
        System.out.println("Idade: " + idade);
        System.out.println("Sexo: " + sexo);
        System.out.println("Temperatura: " + temperatura);
        System.out.println("Ar condicionado: " + arCondicionado);
    }
}
```

### Operadores aritméticos e incremento

```java
package cursojava;

public class Operadores {
    public static void main(String[] args) {
        double i = 10;

        System.out.println("i = " + i);

        System.out.println(i + " + 5 | i = " + (i + 5)); // 15.0
        System.out.println(i + " - 5 | i = " + (i - 5)); // 5.0
        System.out.println(i + " * 5 | i = " + (i * 5)); // 50.0
        System.out.println(i + " / 5 | i = " + (i / 5)); // 2.0
        System.out.println(i + " % 5 | i = " + (i % 5)); // 0.0

        // Atribuição cumulativa — cada linha ALTERA i
        System.out.println(i + " += 5 | i = " + (i += 5)); // i = 15.0
        System.out.println(i + " -= 5 | i = " + (i -= 5)); // i = 10.0
        System.out.println(i + " *= 5 | i = " + (i *= 5)); // i = 50.0
        System.out.println(i + " /= 5 | i = " + (i /= 5)); // i = 10.0

        // Incremento e decremento
        i++; // i = 11.0
        System.out.println("i++ | " + i);

        i--; // i = 10.0
        System.out.println("i-- | " + i);
    }
}
```

> 💡 Diferente dos operadores aritméticos simples (`i + 5`), que apenas calculam um resultado sem alterar `i`, os operadores de **atribuição cumulativa** (`i += 5`) alteram permanentemente o valor armazenado na variável.

---

## Erros Comuns

### Palavras reservadas coladas

```java
// ❌ Incorreto — falta de espaço
publicclass Operadores {
    publicstaticvoid main(String[] args) { ... }
}

// ✅ Correto
public class Operadores {
    public static void main(String[] args) { ... }
}
```

### Aspas simples vs duplas

| Aspas | Uso exclusivo |
|---|---|
| `" "` (duplas) | `String` — texto |
| `' '` (simples) | `char` — um único caractere |

```java
// ❌ Incorreto
char sexo = "M";        // String em char gera erro
String nome = 'Gabriel'; // aspas simples em String gera erro

// ✅ Correto
char sexo = 'M';
String nome = "Gabriel";
```

### Nome do arquivo diferente do nome da classe

```java
// Arquivo salvo como "Hello.java":

// ❌ Incorreto
public class HelloWorld { ... }  // nome não bate com o arquivo

// ✅ Correto
public class Hello { ... }
```

---

## Referência Rápida

| Conceito | Função |
|---|---|
| `javac Arquivo.java` | Compila o código-fonte para bytecode (`.class`) |
| `java Arquivo` | Executa a classe compilada (sem extensão) |
| `JDK` | Kit completo do desenvolvedor (JRE + ferramentas) |
| `JRE` | Ambiente de execução (JVM + bibliotecas) |
| `JVM` | Máquina virtual que executa o bytecode |
| `public static void main(String[] args)` | Ponto de entrada de todo programa Java |
| `System.out.println()` | Imprime no console e pula linha |
| `int`, `long`, `byte`, `short` | Tipos inteiros |
| `double`, `float` | Tipos decimais |
| `boolean` | Verdadeiro/falso |
| `char` | Um caractere (aspas simples) |
| `String` | Texto (aspas duplas, não primitivo) |
| `+=`, `-=`, `*=`, `/=` | Atribuição cumulativa |
| `++`, `--` | Incremento / decremento |
| `&&`, `\|\|`, `!` | Operadores lógicos E, OU, NÃO |

---

## Estruturas Condicionais e Laços de Repetição

### Ideia principal

Até aqui, o código executava de forma estritamente sequencial — linha após linha. Com estruturas de controle, o programa ganha "inteligência" para:

- **Tomar decisões** — executar um bloco apenas se uma condição for verdadeira (`if`, `else if`, `else`, `switch`)
- **Repetir tarefas** — executar o mesmo bloco várias vezes sem duplicar código (`for`, `while`, `do-while`)

> **Analogia da estrada (condicionais):** em uma bifurcação, uma placa diz "Se a carteira for categoria B, dobre à direita; caso contrário, siga em frente". A estrutura condicional faz exatamente essa checagem antes de decidir o caminho.

> **Analogia da corrida (laços):** um treinador diz "Dê 10 voltas na pista" — o atleta conta 1, 2, 3... até a 10ª e para. Isso é o `for`. Já "continue correndo enquanto não estiver cansado" é o `while`.

---

### if / else if / else

```java
char sexo = 'M';
int idade = 19;

// if simples
if (sexo == 'M') {
    System.out.println("Alistamento militar obrigatório!");
}

// if-else
if (idade < 18) {
    System.out.println("Você é menor de idade!");
} else {
    System.out.println("Você é maior de idade");
}

// else-if — múltiplas condições
if (idade < 16) {
    System.out.println("Proibido votar!");
} else if (idade >= 18 && idade <= 70) {
    System.out.println("Obrigatório votar!");
} else {
    System.out.println("Voto facultativo!");
}
```

| Estrutura | Comportamento |
|---|---|
| `if` | Avalia uma condição — executa o bloco se `true` |
| `else if` | Testada apenas se o `if` anterior foi `false` |
| `else` | Executado como recurso final, se nenhuma condição anterior foi verdadeira |

---

### switch-case

Ideal para testar o **valor exato** de uma única variável — como um menu de opções.

```java
int opcao = 1;

switch (opcao) {
    case 1:
        System.out.println("Clientes");
        break;
    case 2:
        System.out.println("Usuários");
        break;
    case 3:
        System.out.println("Relatórios");
        break;
    default:
        System.out.println("Opção inválida!");
        break;
}
```

| Palavra-chave | Função |
|---|---|
| `case valor:` | Define uma opção possível |
| `break` | Interrompe o `switch` — essencial após cada `case` |
| `default` | Executado quando nenhum `case` corresponde |

> ⚠️ **Efeito fall-through:** esquecer o `break` faz o Java continuar executando os `case` seguintes até encontrar um `break` ou o fim do bloco:
```java
// ❌ Sem break: se opcao == 1, executa "Clientes" E "Usuários"
switch (opcao) {
    case 1:
        System.out.println("Clientes");  // falta o break aqui
    case 2:
        System.out.println("Usuários");
        break;
}
```

---

### if-else vs switch-case

| Recurso | if-else | switch-case |
|---|---|---|
| Tipo de avaliação | Intervalos, expressões complexas, operadores lógicos (`>`, `<`, `&&`) | Valor exato de uma variável |
| Tipos suportados | Todos (booleanos, números, textos, objetos) | Inteiros, `char`, `String`, Enums |
| Legibilidade | Pode ficar poluído com muitos `else if` aninhados | Limpo e organizado para menus/seleções |

---

### Laço for

Ideal quando o número de repetições é conhecido previamente.

```java
// Contagem regressiva
for (int i = 10; i > 0; i--) {
    System.out.println("Hello, Gabriel");
}

// Contagem progressiva
for (int j = 0; j <= 10; j++) {
    System.out.println(j);
}
```

#### For encadeado — tabuada completa

```java
for (int tab = 0; tab <= 10; tab++) {
    System.out.println("");
    for (int valor = 0; valor <= 10; valor++) {
        System.out.println(tab + " x " + valor + " = " + (tab * valor));
    }
}
```

| Parte | Função |
|---|---|
| `for` externo (`tab`) | Controla qual tabuada está sendo calculada (0, 1, 2...) |
| `for` interno (`valor`) | Para cada `tab`, executa as 11 repetições completas (0 a 10) |

**Fluxo:** `tab=0` roda `valor` de 0 a 10 → termina o interno → `tab` vira 1 → `valor` roda de 0 a 10 de novo... até `tab=10`.

> 💡 Esse é o padrão clássico de **laços aninhados** — o laço interno completa todas as suas voltas antes do laço externo avançar uma posição.

---

### Laço while

Testa a condição **antes** de executar — pode rodar zero vezes.

```java
int cont = 1;
while (cont <= 10) {
    System.out.println(cont);
    cont++; // fundamental para evitar loop infinito
}
```

> ⚠️ **Loop infinito:** esquecer de atualizar a variável de controle dentro do `while` faz a condição permanecer sempre verdadeira, travando o programa:
```java
// ❌ Loop infinito — cont nunca muda
while (cont <= 10) {
    System.out.println(cont);
}
```

---

### Laço do-while

Executa o bloco **pelo menos uma vez** e só depois testa a condição.

```java
char novoJogo = 'n';
do {
    System.out.println("Deseja jogar novamente [s/n]?");
    novoJogo = 'n';
} while (novoJogo == 's');
System.out.println("Game Over");
```

#### Comparando Strings — .equals() vs ==

```java
String sinal = "verde";

do {
    System.out.println("O sinal está " + sinal);
    sinal = "vermelho";
} while (sinal.equals("verde"));  // compara o CONTEÚDO
System.out.println("O sinal mudou. Pare!");
```

> ⚠️ **Nunca compare `String` com `==`** — em Java, `==` compara a **referência de memória** dos objetos, não o conteúdo do texto. Isso pode falhar dependendo de como a `String` foi criada:
```java
// ❌ Não recomendado — pode falhar dependendo de como a String foi criada
while (sinal == "verde") { ... }

// ✅ Correto — compara o conteúdo
while (sinal.equals("verde")) { ... }
```

---

### Comparativo das estruturas de repetição

| Estrutura | Teste da condição | Mínimo de execuções | Quando usar |
|---|---|---|---|
| `for` | No início | 0 vezes | Número de repetições conhecido de antemão |
| `while` | No início | 0 vezes | Repetição depende de uma condição, quantidade desconhecida |
| `do-while` | No final | 1 vez | O bloco precisa rodar obrigatoriamente ao menos uma vez |

---

### Exercícios Práticos

#### Atividade 1 — Fahrenheit para Celsius

**Fórmula:** `C = (5 × (F - 32)) / 9`

```java
double f = 100.0;
double c = (5 * (f - 32)) / 9;

System.out.println("Temperatura em Fahrenheit: " + f);
System.out.printf("Temperatura em Celsius: %.2f%n", c);
```

#### Atividade 2 — Álcool vs Gasolina

**Regra:** álcool é vantajoso se custar até 70% do preço da gasolina.

```java
double alcool = 3.50;
double gasolina = 5.80;

if (alcool < 0.7 * gasolina) {
    System.out.println("Resultado: O Álcool é mais vantajoso!");
} else {
    System.out.println("Resultado: A Gasolina é mais vantajosa!");
}
```

#### Atividade 3 — Cálculo e Classificação de IMC

**Fórmula:** `IMC = Peso / (Altura × Altura)`

```java
double peso = 75.0;
double altura = 1.75;
String classificacao;

double imc = peso / (altura * altura);

if (imc < 18.5) {
    classificacao = "Abaixo do peso";
} else if (imc <= 24.9) {
    classificacao = "Peso ideal";
} else if (imc <= 29.9) {
    classificacao = "Levemente acima do peso";
} else if (imc <= 34.9) {
    classificacao = "Obesidade grau I";
} else if (imc <= 39.9) {
    classificacao = "Obesidade grau II (severa)";
} else {
    classificacao = "Obesidade grau III (mórbida)";
}

System.out.println("Peso: " + peso + " kg");
System.out.println("Altura: " + altura + " m");
System.out.printf("IMC: %.2f%n", imc);
System.out.println("Classificação: " + classificacao);
```

#### Por que a cadeia de else-if funciona sem repetir a condição

```
1. Testa imc < 18.5 → se falso, já sabemos que imc >= 18.5
2. else if (imc <= 24.9) → não precisa testar >= 18.5 de novo, já é garantido
3. ... e assim por diante
4. else final → cobre automaticamente tudo que sobrou (imc > 39.9)
```

> 💡 Como o `else if` só é avaliado quando a condição anterior foi `false`, cada novo teste **já herda** a garantia de que os limites anteriores foram ultrapassados. Isso simplifica o código — não é necessário escrever `imc >= 18.5 && imc <= 24.9`, basta `imc <= 24.9`.

---

### Formatação com System.out.printf()

Essencial para exibir valores financeiros ou científicos sem dízimas infinitas (ex: `21.11111111111111`).

```java
System.out.printf("Item: %s | Qtd: %d | Preço Un: R$ %.2f%n", produto, quantidade, preco);
// Saída: Item: Caneta | Qtd: 5 | Preço Un: R$ 2,51
```

#### Especificadores de formato

| Especificador | Substitui por |
|---|---|
| `%s` | Texto (`String`) |
| `%d` | Número inteiro (`byte`, `short`, `int`, `long`) |
| `%f` | Número decimal (`float`, `double`) |
| `%.2f` | Decimal com 2 casas após a vírgula |
| `%.1f` | Decimal com 1 casa após a vírgula |
| `%n` | Quebra de linha — funciona em qualquer sistema operacional |

> 💡 `%n` é preferível a `\n` em Java porque garante compatibilidade entre Windows, Linux e Mac — cada sistema tem sua própria convenção de quebra de linha internamente, e `%n` se adapta automaticamente.

---

### Erros Comuns

| Erro | Correção |
|---|---|
| Esquecer `break` no `switch` | Sempre adicionar `break` ao final de cada `case` |
| Comparar `String` com `==` | Usar `.equals()` para comparar conteúdo |
| Esquecer de incrementar no `while` | Sempre atualizar a variável de controle dentro do laço |

---

### Referência rápida — Condicionais e Laços

```java
// Condicionais
if (condicao1) { ... }
else if (condicao2) { ... }
else { ... }

switch (variavel) {
    case valor1: ...; break;
    default: ...; break;
}

// Laços
for (int i = 0; i < 10; i++) { ... }          // início; condição; incremento

while (condicao) { ...; incremento; }          // checa no início

do { ...; incremento; } while (condicao);      // checa no fim — roda ao menos 1x
```

| Conceito | Função |
|---|---|
| `if` / `else if` / `else` | Estruturas de decisão em cadeia |
| `switch` / `case` / `break` / `default` | Escolha entre valores específicos |
| `for` | Repetição com contagem conhecida |
| `while` | Repetição condicionada, pode rodar 0 vezes |
| `do-while` | Repetição que roda ao menos 1 vez |
| `.equals()` | Compara o conteúdo de `String`s (nunca use `==`) |
| `System.out.printf()` | Impressão formatada com casas decimais controladas |
| `%.2f`, `%d`, `%s`, `%n` | Especificadores de formato do `printf` |

---

## POO — Abstração, Classes e Objetos

### Ideia principal

A **Programação Orientada a Objetos (POO)** é um paradigma que modela o software de forma mais próxima da vida real — em vez de pensar só em funções e sequências de comandos, o sistema é estruturado em **objetos** que têm características (dados) e comportamentos (ações).

### Os 4 pilares da POO

| Pilar | Foco |
|---|---|
| **Abstração** | Isolar apenas o essencial de uma entidade real (tema desta seção) |
| **Encapsulamento** | Proteger dados e controlar o acesso a eles |
| **Herança** | Reaproveitar características entre classes relacionadas |
| **Polimorfismo** | Um mesmo método se comportar de formas diferentes |

### Vantagens da POO

| Vantagem | Benefício |
|---|---|
| Aproximação do mundo real | Facilita traduzir problemas do cotidiano em código |
| Reutilização de código | Evita reescrever a mesma lógica várias vezes |
| Organização e modularidade | Cada parte tem responsabilidade bem definida |
| Escalabilidade | Permite projetos grandes com estrutura limpa |

---

### Abstração — Classe vs Objeto

A **Abstração** consiste em isolar do mundo real apenas as características e comportamentos essenciais para o sistema, ignorando o que é irrelevante.

| Elemento | O que é |
|---|---|
| **Classe** | O modelo (blueprint) — define como um objeto deve ser, mas não é o objeto em si |
| **Objeto** | A instância concreta criada a partir do modelo da classe |

```
CLASSE (Modelo)
public class Carro
        │
        │ Instanciação (new)
        ▼
OBJETO 1                    OBJETO 2
ferrari (Roxo, 2026)        fusca (Amarelo, 1967)
```

> **Analogia da patente do LEGO:** a planta técnica de um bloco de LEGO descreve as dimensões e como os pinos se encaixam — mas você não brinca com a planta. A planta é a **Classe**. Quando a fábrica injeta plástico no molde e produz a peça física, cada pecinha gerada é um **Objeto**.

---

### Atributos e Métodos

| Elemento | O que representa | Estrutura no código | Exemplo |
|---|---|---|---|
| **Atributo** | O que o objeto **é/tem** (estado) | Variável dentro da classe | `int ano;` |
| **Método** | O que o objeto **faz** (comportamento) | Bloco de código com `()` | `void ligar() { ... }` |

---

### Classe Modelo — Carro.java

```java
package aula03poo;

public class Carro {

    // Atributos (variáveis da classe)
    int ano;
    String cor;

    // Métodos (ações que o carro pode realizar)
    void ligar() {
        System.out.println("Engine ON..........");
    }

    void desligar() {
        System.out.println("Engine OFF.........");
    }

    void acelerar() {
        System.out.println("Vrummmmm...........");
    }
}
```

> ⚠️ Uma classe modelo **não precisa** (e geralmente não deve) ter o método `main`. Tentar executar `Carro.java` diretamente gera erro — o `main` fica em uma classe executável separada.

---

### Instanciando Objetos — Ferrari.java e Fusca.java

```java
package aula03poo;

public class Ferrari {
    public static void main(String[] args) {
        Carro ferrari = new Carro();

        ferrari.ano = 2026;
        ferrari.cor = "Roxo";

        System.out.println("Carro Ferrari");
        System.out.println("Ano: " + ferrari.ano);
        System.out.println("Cor: " + ferrari.cor);

        ferrari.ligar();
        ferrari.acelerar();
    }
}
```

```java
package aula03poo;

public class Fusca {
    public static void main(String[] args) {
        Carro fusca = new Carro();

        fusca.ano = 1967;
        fusca.cor = "Amarelo";

        System.out.println("Carro Fusca");
        System.out.println("Ano: " + fusca.ano);
        System.out.println("Cor: " + fusca.cor);

        fusca.ligar();
        fusca.acelerar();
        fusca.desligar();
    }
}
```

> 💡 `ferrari` e `fusca` são **dois objetos independentes**, ambos criados a partir da **mesma classe** `Carro`. Cada um guarda seus próprios valores de `ano` e `cor` — alterar um não afeta o outro.

---

### Segundo exemplo — Minecraft.java e Steve.java

```java
package aula03poo;

public class Minecraft {
    int resistencia;
    String textura;

    void construir() {
        System.out.println("Construindo.......");
    }

    void minerar() {
        System.out.println("Minerando........");
    }

    void craftar() {
        System.out.println("Criando o item...");
    }
}
```

```java
package aula03poo;

public class Steve {
    public static void main(String[] args) {
        Minecraft steve = new Minecraft();

        steve.resistencia = 1000000;
        steve.textura = "Cúbica";

        System.out.println("Personagem: Steve");
        System.out.println("Resistência: " + steve.resistencia);
        System.out.println("Textura: " + steve.textura);

        steve.construir();
        steve.minerar();
        steve.craftar();
    }
}
```

---

### Desmontando a linha de instanciação

```java
Carro ferrari = new Carro();
```

| Parte | Significado |
|---|---|
| `Carro` | Tipo de referência — diz que `ferrari` vai referenciar um objeto da classe `Carro` |
| `ferrari` | Nome da variável que guarda o **endereço de memória** do objeto |
| `=` | Atribuição — associa a variável ao objeto recém-criado |
| `new` | Operador de instanciação — pede à JVM que reserve espaço na memória (Heap) |
| `Carro()` | Construtor — inicializa o novo objeto |

### Acessando membros com o operador ponto (.)

```java
ferrari.ano = 2026;    // acessa o atributo 'ano' e atribui 2026
ferrari.ligar();       // executa o método 'ligar()' deste objeto específico
```

---

### Passo a passo — criando uma estrutura orientada a objetos

```
1. Criar um pacote dedicado (ex: aula03poo)

2. Criar a classe modelo (SEM método main)
   - Declarar os atributos
   - Escrever os métodos

3. Criar a classe executável (COM método main)

4. Instanciar e usar:
   NomeDaClasse objeto = new NomeDaClasse();
   objeto.atributo = valor;
   objeto.metodo();
```

---

### Classe vs Objeto — comparação

| Característica | Classe | Objeto |
|---|---|---|
| Definição | Modelo / planta baixa / blueprint | Instância concreta do modelo |
| Existência na memória | Apenas definição estática de código | Ocupa espaço real na memória RAM |
| Quantidade | Única por arquivo/projeto | Infinitos objetos podem ser criados a partir de uma classe |
| Exemplo | `Carro` | `ferrari`, `fusca` |

---

### Erros Comuns

#### Não seguir PascalCase para classes

```java
// ❌ Incorreto
public class minecraft { ... }

// ✅ Correto
public class Minecraft { ... }
```

#### Tentar rodar uma classe modelo sem main

Executar `Carro.java` diretamente gera erro — classes modelo não têm `main`; ele fica em uma classe executável separada (`Ferrari.java`, `Fusca.java`).

#### Acessar membros sem instanciar

```java
// ❌ Incorreto — tentando usar direto da classe
Carro.cor = "Vermelho";
Carro.acelerar();

// ✅ Correto — criando o objeto com 'new' primeiro
Carro meuCarro = new Carro();
meuCarro.cor = "Vermelho";
meuCarro.acelerar();
```

---

### Aprofundamento — Memória Stack vs Heap

| Região | O que armazena |
|---|---|
| **Stack** (Pilha) | Chamadas de métodos e variáveis locais/referências — o "ponteiro" `ferrari` fica aqui |
| **Heap** (Monte) | Os objetos reais — quando `new Carro()` é executado, a JVM aloca espaço aqui |

```
[ MEMÓRIA STACK ]                 [ MEMÓRIA HEAP ]

ferrari (ponteiro) ─────────────→ Objeto Carro
                                    - ano: 2026
                                    - cor: "Roxo"

fusca (ponteiro) ───────────────→ Objeto Carro
                                    - ano: 1967
                                    - cor: "Amarelo"
```

> 💡 A variável na **Stack** não guarda o objeto em si — guarda apenas o **endereço** de onde o objeto real está na **Heap**. É por isso que dois objetos criados a partir da mesma classe (`ferrari` e `fusca`) ocupam espaços diferentes na memória e têm valores independentes.

---

### Referência rápida — POO

```java
// Estrutura de uma classe modelo
public class NomeDaClasse {
    tipo atributo1;

    void nomeDoMetodo() {
        // código do método
    }
}

// Instanciação e acesso
NomeDaClasse objeto = new NomeDaClasse();
objeto.atributo1 = valor;
objeto.nomeDoMetodo();
```

| Conceito | Função |
|---|---|
| `class` | Define o modelo (blueprint) |
| Atributo | Variável dentro da classe — representa estado |
| Método | Função dentro da classe — representa comportamento |
| `new` | Instancia um objeto, alocando-o na Heap |
| `.` (ponto) | Acessa atributos ou chama métodos do objeto |
| Stack | Guarda os ponteiros/referências das variáveis |
| Heap | Guarda os objetos reais criados com `new` |

---

## Construtores, Herança, Polimorfismo e Modificadores de Acesso

### Ideia principal

Recursos essenciais para construir sistemas reais com POO:

| Recurso | O que faz |
|---|---|
| **Construtores** | Inicializam o objeto no momento em que ele é criado (`new`) |
| **`this`** | Diferencia atributos do objeto de parâmetros locais |
| **`java.util.Random`** | Gera números aleatórios (ex: número de chassi) |
| **Herança (`extends`)** | Reaproveita atributos e métodos de uma classe mãe |
| **Polimorfismo (sobrescrita)** | Redefine o comportamento de um método herdado |
| **Modificadores de acesso** | Controlam quem pode ver/alterar cada membro da classe |

---

### Construtores

O construtor é um bloco especial executado **automaticamente** no momento exato em que o objeto nasce (`new`).

> **Analogia da certidão de nascimento:** quando um bebê nasce, ele sai do hospital com um registro inicial (nome, data, número de registro). O construtor funciona como esse registro de fábrica — garante que o objeto não nasça "vazio" ou sem configurações essenciais.

#### Regras dos construtores

| Regra | Detalhe |
|---|---|
| Nome | **Idêntico** ao da classe |
| Tipo de retorno | **Nenhum** — nem mesmo `void` |
| Sobrecarga | Pode haver vários construtores na mesma classe, com parâmetros diferentes (*constructor overloading*) |

#### A palavra-chave this

```java
this.ano = ano;
```

| Parte | Significado |
|---|---|
| `this.ano` | O **atributo** da classe (`int ano` declarado no topo) |
| `ano` | O **parâmetro** recebido pelo construtor |

> 💡 `this` elimina a ambiguidade quando o parâmetro tem o mesmo nome do atributo — sem ele, `ano = ano;` apenas atribuiria o parâmetro a ele mesmo, e o atributo da classe nunca seria preenchido.

#### A classe java.util.Random

```java
Random gerador = new Random();
int chassi = gerador.nextInt(1000);   // número inteiro entre 0 e 999
```

`nextInt(1000)` sorteia um valor de **0 a 999** (o limite superior é exclusivo).

---

### Classe Carro com dois construtores

```java
package aula04;

import java.util.Random;

public class Carro {

    // Atributos
    int ano;
    String cor;

    // Construtor padrão — sem parâmetros: new Carro();
    public Carro() {
        Random gerador = new Random();
        int chassi = gerador.nextInt(1000);
        System.out.println("Chassi: " + chassi);
    }

    // Construtor sobrecarregado — com parâmetros: new Carro(1988, "Roxo");
    public Carro(int ano, String cor) {
        this.ano = ano;
        this.cor = cor;

        Random gerador = new Random();
        int chassi = gerador.nextInt(1000);
        System.out.println("Chassi: " + chassi);
    }

    void ligar()    { System.out.println("Engine ON.........."); }
    void desligar() { System.out.println("Engine OFF........."); }
    void acelerar() { System.out.println("Vrummmmm..........."); }
}
```

#### Instanciando com o construtor parametrizado

```java
package aula04;

public class Brasilia {
    public static void main(String[] args) {
        Carro brasilia = new Carro(1988, "Roxo");

        System.out.println("Carro Brasília");
        System.out.println("Ano: " + brasilia.ano);
        System.out.println("Cor: " + brasilia.cor);

        brasilia.ligar();
        brasilia.acelerar();
        brasilia.desligar();
    }
}
```

> 💡 Sem construtor parametrizado, seria preciso criar o objeto e depois atribuir `ano` e `cor` linha por linha (como na aula anterior). O construtor permite **criar e inicializar em uma única instrução**.

#### Imports no Eclipse — Ctrl + Shift + O

Ao digitar `Random`, o Eclipse sublinha em vermelho porque a classe não está importada.

```
Ctrl + Shift + O
→ O Eclipse adiciona automaticamente: import java.util.Random;
→ Se houver mais de uma opção com o mesmo nome, abre uma janela:
  escolher a de java.util
```

---

### Herança (extends)

Permite criar uma nova classe baseada em uma classe já existente, aproveitando todo o código já escrito.

> **Analogia da genética:** um filho herda a cor dos olhos e a altura dos pais (atributos), além do talento para cozinhar (métodos) — mas também pode desenvolver características próprias (novos atributos) e aprender habilidades exclusivas (novos métodos).

```java
public class Aviao extends Carro { ... }
```

| Termo | Significado |
|---|---|
| `Carro` | **Superclasse** (classe mãe) |
| `Aviao` | **Subclasse** (classe filha) |
| `extends` | Estabelece o vínculo de herança |

`Aviao` herda automaticamente `ano`, `cor`, `ligar()`, `desligar()` e `acelerar()` — e ainda pode adicionar o que é exclusivo de aviões.

---

### Polimorfismo — Sobrescrita de Método (Override)

"Polimorfismo" significa **"muitas formas"** — um método herdado pode se comportar de maneira diferente na classe filha.

> **Analogia do acelerar:** tanto um Carro quanto um Avião aceleram — mas no Carro significa injetar combustível para girar as rodas (`Vrummmmm...`), e no Avião significa dar potência às turbinas para ganhar velocidade na pista (`_______-------`). A ação tem o mesmo nome, mas o comportamento é diferente.

#### Classe Aviao

```java
package aula04;

public class Aviao extends Carro {

    // Atributo específico de Aviao
    double envergadura;

    // Método específico de Aviao
    void aterrizar() {
        System.out.println("------_____");
    }

    // POLIMORFISMO: sobrescreve o acelerar() herdado de Carro
    @Override
    void acelerar() {
        System.out.println("_______-------");
    }
}
```

#### Testando a subclasse

```java
package aula04;

public class Embraer {
    public static void main(String[] args) {
        Aviao embraer = new Aviao();

        // Atributos herdados de Carro
        embraer.ano = 2000;
        embraer.cor = "Amarelo";

        // Atributo próprio de Aviao
        embraer.envergadura = 11;

        System.out.println("Avião Embraer");
        System.out.println("Ano: " + embraer.ano);
        System.out.println("Cor: " + embraer.cor);
        System.out.println("Envergadura: " + embraer.envergadura + "m");

        embraer.ligar();      // herdado de Carro
        embraer.acelerar();   // SOBRESCRITO — imprime: _______-------
        embraer.aterrizar();  // próprio de Aviao
        embraer.desligar();   // herdado de Carro
    }
}
```

| Método chamado | Origem | Comportamento |
|---|---|---|
| `ligar()` | Herdado de `Carro` | Igual ao da classe mãe |
| `acelerar()` | **Sobrescrito** em `Aviao` | Comportamento próprio do avião |
| `aterrizar()` | Exclusivo de `Aviao` | Não existe em `Carro` |
| `desligar()` | Herdado de `Carro` | Igual ao da classe mãe |

> 💡 Ao executar `new Aviao()`, o construtor padrão de `Carro` também é executado automaticamente (o Java chama o construtor da superclasse antes do da subclasse) — por isso o **chassi aleatório** é impresso no console mesmo sem `Aviao` ter construtor próprio.

---

### Modificadores de Acesso

Definem o nível de **visibilidade e proteção** de cada membro (atributo ou método) da classe.

> **Analogia da casa e do condomínio:**
> - `private` → seus objetos pessoais dentro do seu quarto (só você acessa)
> - `default` → a área comum do seu apartamento (quem mora no mesmo pacote/casa)
> - `protected` → o salão de festas do condomínio (vizinhos e parentes/herdeiros, mesmo morando fora)
> - `public` → a calçada da rua (qualquer pessoa que passar pode ver e usar)

#### Matriz de visibilidade

| Modificador | Própria classe | Mesmo pacote | Subclasses em outros pacotes | Qualquer classe |
|---|---|---|---|---|
| `private` | ✅ | ❌ | ❌ | ❌ |
| `default` (sem modificador) | ✅ | ✅ | ❌ | ❌ |
| `protected` | ✅ | ✅ | ✅ | ❌ |
| `public` | ✅ | ✅ | ✅ | ✅ |

> 💡 **Regra para memorizar:** `private` → só a própria classe. `default` → só o mesmo pacote. `protected` → mesmo pacote + subclasses de outros pacotes. `public` → todo o projeto.

> 💡 Os modificadores de acesso são a base do **Encapsulamento** — o quarto pilar da POO — que será aprofundado nas próximas aulas.

---

### Herança simples — por que não existe extends múltiplo

Java **não suporta herança múltipla de classes** — uma subclasse só pode ter **uma única superclasse direta**.

```java
// ❌ PROIBIDO em Java
public class Aviao extends Carro, VeiculoAereo { ... }

// ✅ PERMITIDO — cadeia de herança linear
public class Veiculo { ... }
public class Carro extends Veiculo { ... }
public class Aviao extends Carro { ... }
```

**Por que essa limitação?** Para evitar o **Problema do Diamante** (*Diamond Problem*): se duas superclasses tiverem métodos com o mesmo nome, o compilador não saberia qual deles a classe filha deve herdar. Para classes que precisam de múltiplos comportamentos, o Java utiliza **Interfaces** (conceito estudado mais adiante).

---

### Novo projeto — Agência Bancária

Estrutura preparada para praticar Encapsulamento e Modificadores de Acesso:

```
1. File → New → Java Project
2. Nome: AgenciaBancaria
3. Desmarcar "Create module-info.java" → Finish
4. Botão direito em src → New → Package → nome: contas
5. Botão direito em src → New → Package → nome: seguros
```

> 💡 Dois pacotes (`contas` e `seguros`) permitem demonstrar na prática a diferença entre `default` e `protected`/`public` — classes em pacotes diferentes se enxergam de formas diferentes dependendo do modificador usado.

---

### Erros Comuns

#### Tipo de retorno em construtor

```java
// ❌ INCORRETO — o Java interpreta como método comum, NÃO como construtor
public void Carro() {
    System.out.println("Criando carro...");
}

// ✅ CORRETO — construtor não tem tipo de retorno
public Carro() {
    System.out.println("Criando carro...");
}
```

> ⚠️ Adicionar um tipo de retorno **não gera erro de compilação** — apenas transforma a estrutura em um método comum, que **não será executado** no `new`. É um bug silencioso.

#### Esquecer @Override

```java
// ❌ RISCO — erro de digitação passa despercebido
void acelera() { ... }   // cria método NOVO, não sobrescreve acelerar()

// ✅ SEGURO — o compilador avisa se o nome estiver errado
@Override
void acelerar() { ... }
```

---

### Comparativo — Herança vs Polimorfismo

| | Herança | Polimorfismo |
|---|---|---|
| O que faz | Reaproveita membros da classe mãe | Altera o comportamento de um método herdado |
| Palavra-chave | `extends` | `@Override` |
| Exemplo | `Aviao` herda `ligar()` de `Carro` | `Aviao` redefine `acelerar()` |

---

### Referência rápida — Construtores, Herança e Acesso

```java
// Classe mãe
public class Veiculo {
    void mover() { ... }
}

// Classe filha — herança + polimorfismo
public class Carro extends Veiculo {
    @Override
    void mover() {
        // novo comportamento para Carro
    }
}
```

| Conceito | Função |
|---|---|
| Construtor | Mesmo nome da classe, sem retorno — executa no `new` |
| Sobrecarga de construtores | Vários construtores com parâmetros diferentes |
| `this` | Referencia o atributo do próprio objeto |
| `Random.nextInt(n)` | Sorteia inteiro entre `0` e `n-1` |
| `extends` | Estabelece herança (apenas uma superclasse) |
| `@Override` | Indica sobrescrita de método herdado |
| `private` / `default` / `protected` / `public` | Níveis de visibilidade, do mais restrito ao mais aberto |
| `Ctrl + Shift + O` | Importa bibliotecas ausentes (Eclipse) |
| `Ctrl + F11` | Executa a aplicação ativa (Eclipse) |

---

## Encapsulamento, Getters/Setters e Métodos — Projeto Agência Bancária

### Ideia principal

Aplicação prática de POO em um sistema de **Agência Bancária**, dividido em dois pacotes (`contas` e `seguros`) para testar como o Java se comporta quando classes de pacotes diferentes tentam acessar umas às outras.

| Aprendizado | O que é |
|---|---|
| **Modificadores na prática** | Testar `public`, `private`, `protected` e `default` entre pacotes e heranças |
| **Métodos operacionais** | Saque, depósito, transferência e relatório com retorno |
| **Objeto como parâmetro** | Um objeto recebe outro objeto inteiro como argumento |
| **Encapsulamento completo** | Atributos `private` + acesso seguro via Getters e Setters |

---

### O pilar do Encapsulamento

**Encapsular** é proteger os dados internos de um objeto contra acessos ou alterações indevidas vindas de outras partes do sistema.

> **Analogia do cofre eletrônico:** o dinheiro (saldo) fica trancado dentro do cofre (`private`). Ninguém enfia a mão para pegar notas ou colocar notas falsas — a interação acontece pelo painel eletrônico (`getSaldo()`, `depositar()`, `sacar()`), que **valida a operação** antes de mexer no que está lá dentro.

```
┌─────────────────────────────────────────────────┐
│                  CLASSE CONTA                   │
│                                                 │
│  [ ATRIBUTOS PRIVADOS ]                         │
│  - clientes: String   ← protegidos              │
│  - saldo: double      ← trancados contra uso    │
│                          direto                 │
│                                                 │
│  [ MÉTODOS PÚBLICOS — painel de acesso ]        │
│  + getClientes() / setClientes()                │
│  + getSaldo()    / setSaldo()                   │
│  + sacar() / depositar() / transferir()         │
└─────────────────────────────────────────────────┘
```

---

### Modificadores de acesso testados entre pacotes

Ao acessar a classe `Conta` (pacote `contas`) a partir de `SeguroPessoaFisica` (pacote `seguros`):

| Modificador | Comportamento observado |
|---|---|
| `default` (sem modificador) | Funciona **só no mesmo pacote** — a classe em `seguros` gera erro de compilação |
| `public` | Libera para **qualquer pacote**, mas deixa a classe vulnerável a alterações diretas sem validação |
| `private` | Bloqueia o acesso para **todas** as outras classes, inclusive as do mesmo pacote — só a própria `Conta` enxerga |
| `protected` | Libera para o **mesmo pacote** e para **herdeiros** (`extends`) em outros pacotes |

#### Resumo da matriz — o que cada classe consegue acessar

| Modificador | Na própria classe (`Conta`) | Mesmo pacote (`PessoaFisica`) | Outro pacote via herança (`SeguroPessoaFisica`) | Outro pacote sem herança |
|---|---|---|---|---|
| `public` | ✅ | ✅ | ✅ | ✅ |
| `protected` | ✅ | ✅ | ✅ | ❌ |
| `default` | ✅ | ✅ | ❌ | ❌ |
| `private` | ✅ | ❌ | ❌ | ❌ |

---

### Getters e Setters

Métodos **públicos** que permitem leitura e escrita **controlada** de atributos privados.

| Tipo | Papel | Assinatura típica |
|---|---|---|
| **Getter** (`get...`) | Leitura — retorna o valor atual do atributo | `public double getSaldo()` — sem parâmetros, com retorno |
| **Setter** (`set...`) | Escrita — recebe um valor e atualiza o atributo (usando `this`) | `public void setSaldo(double saldo)` — com parâmetro, `void` |

```java
public double getSaldo() {
    return saldo;
}

public void setSaldo(double saldo) {
    this.saldo = saldo;
}
```

---

### Métodos void vs métodos com retorno

| Característica | `void` | Com retorno (`double`, `String`, `int`...) |
|---|---|---|
| Objetivo | Executar uma ação sem devolver dados | Processar e **devolver** um resultado |
| Palavra `return` | Não usa (ou só `return;` para sair antes) | **Obrigatório**: `return valor;` |
| Exemplo de chamada | `cc1.exibirSaldo();` | `double total = gerente.soma(a, b);` |

---

### Classe Conta — encapsulada

```java
package contas;

public class Conta {

    // Atributos privados (Encapsulamento)
    private String clientes;
    private double saldo;

    // Construtor
    public Conta() {
        System.out.println("Agência 0123");
    }

    // --- GETTERS E SETTERS ---
    public String getClientes() { return clientes; }
    public void setClientes(String clientes) { this.clientes = clientes; }

    public double getSaldo() { return saldo; }
    public void setSaldo(double saldo) { this.saldo = saldo; }

    // --- MÉTODOS OPERACIONAIS ---

    protected void exibirSaldo() {
        System.out.println("Saldo: R$ " + saldo);
    }

    void sacar(double valor) {
        saldo -= valor;
        System.out.println("Débito: R$ " + valor);
    }

    void depositar(double valor) {
        saldo += valor;
        System.out.println("Crédito: R$ " + valor);
    }

    // Recebe OUTRO OBJETO Conta como parâmetro
    void transferir(Conta destino, double valor) {
        this.sacar(valor);         // tira da conta atual
        destino.depositar(valor);  // coloca na conta de destino
        System.out.println("Transferência: R$ " + valor);
    }

    // Método com retorno
    double soma(double cc1, double cc2) {
        double total = cc1 + cc2;
        return total;
    }
}
```

> 💡 **Níveis de acesso nesta classe:** os atributos são `private`; os getters/setters, `public`; `exibirSaldo()` é `protected`; e `sacar()`, `depositar()` e `transferir()` **não têm modificador** (`default`). Isso importa na prática: esses três só podem ser chamados por classes do **mesmo pacote** (`contas`). Em `seguros`, nem mesmo uma subclasse conseguiria chamá-los — o que ela consegue usar é o `protected`.

---

### Testando no mesmo pacote — PessoaFisica

```java
package contas;

public class PessoaFisica {
    public static void main(String[] args) {

        // --- CLIENTE 1 ---
        Conta cc1 = new Conta();
        cc1.setClientes("Gabriel Bispo");
        cc1.setSaldo(100000);

        System.out.println("Cliente: " + cc1.getClientes());
        cc1.exibirSaldo();

        cc1.sacar(1000);
        cc1.exibirSaldo();

        // --- CLIENTE 2 ---
        Conta cc2 = new Conta();
        cc2.setClientes("Sirlene Sanches");
        cc2.setSaldo(2500);

        cc2.exibirSaldo();
        cc2.depositar(300);
        cc2.exibirSaldo();

        // --- TRANSFERÊNCIA ---
        System.out.println("Cliente origem: " + cc2.getClientes());
        System.out.println("Favorecido: " + cc1.getClientes());

        cc2.transferir(cc1, 500);   // cc2 envia R$ 500 para cc1

        cc2.exibirSaldo();
        cc1.exibirSaldo();

        // --- RELATÓRIO GERENCIAL (método com retorno) ---
        Conta gerente = new Conta();
        double relatorio = gerente.soma(cc1.getSaldo(), cc2.getSaldo());
        System.out.println("Saldo total nas contas: R$ " + relatorio);
    }
}
```

> 💡 Cada `new Conta()` executa o construtor, que imprime `Agência 0123`. Neste programa isso acontece **três vezes** (`cc1`, `cc2` e `gerente`) — o `gerente` é criado apenas para chamar `soma()`, que não usa nenhum atributo do próprio objeto.

---

### Testando em outro pacote — SeguroPessoaFisica

```java
package seguros;

import contas.Conta;

public class SeguroPessoaFisica extends Conta {
    public static void main(String[] args) {

        SeguroPessoaFisica cc3 = new SeguroPessoaFisica();

        // Acesso via Setters encapsulados
        cc3.setClientes("José de Assis");
        cc3.setSaldo(2000);

        System.out.println("Cliente: " + cc3.getClientes());
        cc3.exibirSaldo();  // funciona por causa do 'protected' + herança!
    }
}
```

| Linha | Por que funciona |
|---|---|
| `import contas.Conta;` | Traz a classe de outro pacote |
| `extends Conta` | Cria o vínculo de herança — é isso que libera o `protected` |
| `cc3.setClientes(...)` | Setter é `public` — qualquer pacote acessa |
| `cc3.exibirSaldo()` | `protected` + herança → acesso liberado |

---

### Desmontando o método transferir

```java
void transferir(Conta destino, double valor) {
    this.sacar(valor);
    destino.depositar(valor);
    System.out.println("Transferência: R$ " + valor);
}
```

| Parte | Significado |
|---|---|
| `Conta destino` | Primeiro parâmetro: uma **referência a outro objeto** da classe `Conta` |
| `this.sacar(valor)` | Executa `sacar()` na conta de **origem** (a que chamou o método, ex: `cc2`) |
| `destino.depositar(valor)` | Chama `depositar()` no objeto recebido por parâmetro (`cc1`) |

> **Analogia do Pix:** a sua conta (`this`) executa o saque do valor e, em seguida, chama a conta do amigo (`destino`) para depositar o mesmo valor. O saldo de quem envia diminui e o de quem recebe aumenta **na mesma operação**.

### Desmontando o método com retorno

```java
double soma(double cc1, double cc2) {
    double total = cc1 + cc2;
    return total;
}
```

| Parte | Significado |
|---|---|
| `double` (antes do nome) | Tipo de retorno — o método **promete** entregar um decimal ao final |
| `double total = cc1 + cc2;` | Soma os parâmetros e guarda em uma variável local |
| `return total;` | Devolve o valor para a linha onde o método foi chamado |
| `double relatorio = gerente.soma(...)` | Captura o retorno e guarda em `relatorio` |

---

### Passo a passo — refatorando uma classe para encapsulamento

```
1. Alterar os atributos para private
   String clientes;  →  private String clientes;

2. Gerar os Getters e Setters
   (Eclipse: botão direito → Source → Generate Getters and Setters...)

3. Atualizar as ESCRITAS
   cc1.clientes = "Gabriel";  →  cc1.setClientes("Gabriel");

4. Atualizar as LEITURAS
   System.out.println(cc1.clientes);  →  System.out.println(cc1.getClientes());
```

---

### A força do encapsulamento — validação nos setters

A grande vantagem de **não** deixar o atributo `public` é poder barrar dados incorretos dentro do `set`:

```java
public void setSaldo(double saldo) {
    if (saldo < 0) {
        System.out.println("ERRO: Não é permitido cadastrar saldo inicial negativo!");
    } else {
        this.saldo = saldo;
    }
}
```

Se o atributo fosse `public`, qualquer um poderia escrever `cc1.saldo = -50000;` sem passar por validação alguma.

> 💡 Repare que, no código da aula, o método `sacar()` altera `saldo` **diretamente** (`saldo -= valor`), sem verificar se há saldo suficiente — então uma conta poderia ficar negativa por saque. Aplicar a mesma ideia de validação dentro de `sacar()` seria um passo natural de melhoria do projeto.

---

### Anatomia completa de `public static void main(String[] args)`

| Parte | Significado |
|---|---|
| `public` | Torna o método visível para a JVM conseguir iniciá-lo de fora |
| `static` | O método pertence à classe, não a um objeto — a JVM executa sem precisar de `new` |
| `void` | Não devolve resultado ao sistema operacional ao terminar |
| `main` | Nome do método de entrada reconhecido pelos compiladores Java |
| `String[] args` | Vetor de textos para receber dados via terminal na inicialização |

---

### Erros Comuns

#### Acessar atributo privado diretamente

```java
// ❌ INCORRETO — erro: "The field Conta.saldo is not visible"
cc1.saldo = 5000;

// ✅ CORRETO
cc1.setSaldo(5000);
```

#### Esquecer o return em método não-void

```java
// ❌ INCORRETO — erro: "This method must return a result of type double"
double soma(double a, double b) {
    double total = a + b;
    // esqueceu o return!
}

// ✅ CORRETO
double soma(double a, double b) {
    double total = a + b;
    return total;
}
```

#### Inverter a atribuição no setter

```java
// ❌ INCORRETO — o atributo não é atualizado
public void setClientes(String clientes) {
    clientes = this.clientes;
}

// ✅ CORRETO
public void setClientes(String clientes) {
    this.clientes = clientes;
}
```

> ⚠️ Na versão incorreta, o **parâmetro** recebe o valor do atributo (o contrário do desejado) — o atributo da classe permanece com o valor padrão (`null` para `String`) e o dado enviado é descartado, sem nenhum erro de compilação.

---

### Referência rápida — Encapsulamento

```java
public class Exemplo {
    // 1. Atributo privado
    private String nome;

    // 2. Getter (leitura)
    public String getNome() {
        return nome;
    }

    // 3. Setter (escrita)
    public void setNome(String nome) {
        this.nome = nome;
    }
}
```

| Conceito | Função |
|---|---|
| `private` | Atributo visível **só** para a própria classe |
| Getter | Método público de leitura (retorna o valor) |
| Setter | Método público de escrita (atualiza com `this`) |
| Objeto como parâmetro | Permite que dois objetos interajam (ex: `transferir`) |
| `void` | Método que executa uma ação sem devolver valor |
| `return` | Devolve o resultado em métodos com tipo de retorno |
| Validação no setter | Impede que dados inválidos entrem no objeto |

**Regra de ouro dos modificadores:** `private` → só a própria classe · `default` → só o mesmo pacote · `protected` → mesmo pacote + subclasses · `public` → todo o sistema.

---

## Impressão Térmica em Rede — Sockets e ESC/POS

### Ideia principal

Integração do Java com um **hardware real**: uma impressora térmica não fiscal de cupom, do tipo usado em caixas de supermercado, farmácias e restaurantes (sistemas de **PDV** — Ponto de Venda).

Não é preciso instalar drivers de impressão do sistema operacional. A impressora é conectada **direto na rede local (TCP/IP)** e o Java envia **bytes** para a porta dela.

O fluxo da prática:

```
Conectar por IP → resetar → imprimir data/hora → estilizar título
      → imprimir corpo → avançar papel → cortar → fechar conexão
```

---

### Comunicação via Socket TCP/IP

Um **Socket** é um canal de comunicação de rede bidirecional entre duas máquinas.

| Papel | Quem é |
|---|---|
| **Cliente** | O computador com o software Java, que solicita a conexão |
| **Servidor** | A impressora térmica, que escuta requisições em uma porta |

A porta usada é a **9100** — padrão da indústria para impressão **RAW** (também chamada JetDirect).

> 💡 Cruzando com a wiki de Redes: a 9100 não está entre as portas "bem conhecidas" (0–1023) da tabela de portas. Ela é uma **porta registrada** (faixa 1024–49151), reservada para esse tipo de serviço de impressão.

> ⚠️ A porta 9100 em modo RAW **não tem autenticação**: qualquer máquina que alcance o IP da impressora consegue mandar bytes para ela. Em redes reais, vale restringir quem acessa a impressora (VLAN própria ou regra de firewall).

> **Analogia da chamada telefônica:** abrir o Socket é ligar para o IP da impressora. Quando ela "atende" no ramal 9100, não falamos português puro — enviamos pequenos "códigos Morse" (bytes ESC/POS) para comandar o hardware: um código para ajustar a máquina, o texto do cupom e um código final que aciona a lâmina de corte.

---

### O protocolo ESC/POS

**ESC/POS** é o padrão de comandos das impressoras térmicas — criado pela Epson e adotado por marcas como Bematech, Daruma, Elgin e Diebold.

Os comandos **não são texto comum**: são sequências de bytes em hexadecimal, iniciadas quase sempre por:

| Byte | Nome | Significado |
|---|---|---|
| `0x1B` | **ESC** (Escape) | Início da maioria dos comandos |
| `0x1D` | **GS** (Group Separator) | Início de outro grupo de comandos |

Ao receber esses bytes, a impressora interpreta o sinal e muda uma configuração física: liga o negrito, gira a guilhotina, altera o tamanho do caractere.

---

### Classes do Java utilizadas

| Classe | Função |
|---|---|
| `java.net.Socket` | Estabelece a conexão TCP/IP com a impressora |
| `java.io.OutputStream` | Fluxo de saída ligado ao Socket — o "cano" por onde seguem os bytes |
| `java.time.LocalDateTime` | Captura data e hora atuais (API do Java 8+) |
| `java.time.format.DateTimeFormatter` | Define a máscara de exibição, ex: `"dd/MM/yy HH:mm:ss"` |

```java
Socket impressora = new Socket("IP_DA_IMPRESSORA", PORTA);
OutputStream saida = impressora.getOutputStream();
```

### Codificação CP850

Impressoras térmicas **não usam UTF-8** por padrão. Elas trabalham com **páginas de código** (*code pages*). A **CP850** (ou IBM850) é a usada no Brasil para imprimir corretamente `á`, `é`, `ç`, `ã` e outros caracteres especiais.

```java
"SENAC Tatuapé\n".getBytes("CP850")
```

---

### Código completo — Impressora.java

```java
package impressora;

import java.io.OutputStream;
import java.net.Socket;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;

/**
 * Envia comandos de impressão e corte para impressora térmica de PDV.
 *
 * @author Gabriel Bispo
 */
public class Impressora {

    public static void main(String[] args) {

        // IP da impressora na rede local e porta padrão RAW (9100)
        String ipImpressora = "10.26.45.49";
        int portaImpressora = 9100;

        try {
            // 1. Conecta com a impressora via Socket
            System.out.println("Conectando à impressora no IP " + ipImpressora + "...");
            Socket impressora = new Socket(ipImpressora, portaImpressora);
            OutputStream saida = impressora.getOutputStream();

            // 2. Inicializa/reseta a impressora (ESC @)
            saida.write(new byte[]{0x1B, 0x40});

            // 3. Data e hora atuais
            LocalDateTime agora = LocalDateTime.now();
            DateTimeFormatter formato = DateTimeFormatter.ofPattern("dd/MM/yy HH:mm:ss");
            String dataHora = "Data: " + agora.format(formato) + "\n";
            saida.write(dataHora.getBytes("CP850"));

            // 4. Estilo do título
            saida.write(new byte[]{0x1D, 0x21, 0x22});  // fonte expandida (GS ! 0x22)
            saida.write(new byte[]{0x1B, 0x61, 0x01});  // centralizar (ESC a 0x01)
            saida.write(new byte[]{0x1B, 0x45, 0x01});  // negrito (ESC E 0x01)

            saida.write("PDV\n".getBytes("CP850"));     // '\n' é obrigatório

            // 5. Volta o tamanho da fonte ao normal (GS ! 0x00)
            saida.write(new byte[]{0x1D, 0x21, 0x00});

            saida.write("Gabriel Bispo\n".getBytes("CP850"));
            saida.write("SENAC Tatuapé\n".getBytes("CP850"));

            // 6. Avança 5 linhas de papel (ESC d 0x05)
            saida.write(new byte[]{0x1B, 0x64, 0x05});

            // Corte de papel / guilhotina (GS V 0x00)
            saida.write(new byte[]{0x1D, 0x56, 0x00});

            // 7. Descarrega o buffer e encerra a conexão
            saida.flush();
            saida.close();
            impressora.close();

            System.out.println("Dados enviados com sucesso! Cupom impresso e cortado.");

        } catch (Exception e) {
            System.err.println("Erro ao se comunicar com a impressora: " + e.getMessage());
            e.printStackTrace();
        }
    }
}
```

> ⚠️ **Atenção ao que o código realmente faz:** o comentário do passo 5 fala em desativar o negrito, mas **nenhum comando de negrito desligado é enviado** (`ESC E 0x00`). O alinhamento centralizado também não é restaurado (`ESC a 0x00`). Como esses estados **ficam ativos até serem trocados ou a impressora ser resetada**, as linhas `Gabriel Bispo` e `SENAC Tatuapé` saem **centralizadas e em negrito**, apenas em tamanho normal. Para o corpo do cupom ficar comum, é preciso enviar os dois comandos de volta.

---

### Desmontando os comandos

| Comando | Bytes | O que faz |
|---|---|---|
| **ESC @** | `0x1B, 0x40` | Reseta: limpa o buffer interno e restaura as configurações de fábrica antes do novo cupom |
| **GS ! n** | `0x1D, 0x21, n` | Altera a **escala da fonte** (largura e altura) |
| **ESC a n** | `0x1B, 0x61, n` | Define o **alinhamento** da linha |
| **ESC E n** | `0x1B, 0x45, n` | Liga (`0x01`) ou desliga (`0x00`) o **negrito** |
| **ESC d n** | `0x1B, 0x64, n` | **Avança** `n` linhas de papel |
| **GS V m** | `0x1D, 0x56, m` | Aciona a **guilhotina** (`0x00` = corte total) |

#### GS ! n — como o byte define o tamanho

O byte `n` guarda **dois valores**, um em cada metade (nibble):

| Parte do byte | Controla | Exemplo em `0x22` |
|---|---|---|
| Nibble alto (`2_`) | Multiplicador de **largura** | `2` → 3× |
| Nibble baixo (`_2`) | Multiplicador de **altura** | `2` → 3× |

Por isso `0x22` produz um texto **3× maior em largura e em altura** (o título grande do cupom) e `0x00` volta ao tamanho normal.

#### ESC a n — alinhamento

| Byte | Alinhamento |
|---|---|
| `0x00` | Esquerda (padrão) |
| `0x01` | Centralizado |
| `0x02` | Direita |

> 💡 Pela especificação ESC/POS, o comando de alinhamento deve ser enviado **no início de uma linha** para valer. No código, ele vem logo depois do `\n` da linha de data, então funciona como esperado.

#### Por que o `\n` é obrigatório

A impressora térmica imprime **por linha**. Sem o `\n`, o texto fica retido na memória (buffer) e nada sai no papel.

#### Por que avançar o papel antes de cortar

A cabeça térmica fica a alguns centímetros da lâmina. O `ESC d 0x05` empurra o papel o suficiente para que o texto impresso passe da lâmina **antes** do corte — sem isso o cupom seria cortado no meio do conteúdo.

#### O papel do `flush()`

`saida.flush()` descarrega imediatamente qualquer byte que ainda esteja no buffer do Java e o envia pela rede.

---

### Passo a passo — teste de impressão em rede

```
1. Descobrir/confirmar o IP da impressora
   → Imprimir o autodiagnóstico (em geral, segurar o botão FEED
     enquanto liga) para ver o IP configurado, ex: 10.26.45.49

2. Testar a conectividade pelo CMD (Windows)
   ping 10.26.45.49
   → Esperado: "Resposta de 10.26.45.49: bytes=32 tempo..."
   → "Esgotado o tempo limite" ou "Destino inacessível" = computador e
     impressora não estão na mesma rede

3. Criar o projeto, o pacote impressora e a classe Impressora no Eclipse

4. Codificar: Socket + comandos ESC/POS + formatação do texto

5. Executar (Ctrl + F11)
   → Abre o Socket, envia os bytes, a impressora imprime, avança
     5 linhas e aciona o corte
```

---

### Dicionário de comandos ESC/POS

| Comando | Bytes (hex) | Efeito |
|---|---|---|
| ESC @ | `{0x1B, 0x40}` | Reseta/inicializa a impressora |
| GS ! n | `{0x1D, 0x21, 0x00}` | Fonte tamanho normal |
| GS ! n | `{0x1D, 0x21, 0x22}` | Fonte expandida 3× |
| ESC a n | `{0x1B, 0x61, 0x01}` | Alinha ao centro |
| ESC a n | `{0x1B, 0x61, 0x00}` | Alinha à esquerda |
| ESC E n | `{0x1B, 0x45, 0x01}` | Liga o negrito |
| ESC E n | `{0x1B, 0x45, 0x00}` | Desliga o negrito |
| ESC d n | `{0x1B, 0x64, 0x05}` | Avança 5 linhas |
| GS V m | `{0x1D, 0x56, 0x00}` | Corte total do papel |

---

### Erros Comuns

#### Falha na conexão — `ConnectException` / timeout

| Possível causa | O que verificar |
|---|---|
| IP errado no código | Conferir com o autodiagnóstico da impressora |
| Cabo de rede desconectado | Checar o link físico |
| Computador em rede diferente (ex: outro Wi-Fi) | Confirmar que estão na mesma rede |

**Solução:** rodar `ping IP` no CMD **antes** de executar o programa Java.

#### Esquecer o `\n` no fim das frases

O programa termina sem erro, mas **nada é impresso**: a impressora aguarda o fim de linha para descarregar o texto e queimar o papel.

#### Acentos virando símbolos estranhos

```
❌ "SÃO PAULO" imprime como "S├âO PAULO"   → bytes enviados em UTF-8
✅ usar sempre  .getBytes("CP850")
```

---

### Boa prática — try-with-resources

No código da aula, o `Socket` e o `OutputStream` são fechados manualmente no fim do `try`. Se ocorresse um erro no meio da impressão, a execução pularia para o `catch` e **deixaria a conexão aberta**.

Desde o Java 7, a estrutura **try-with-resources** fecha os recursos **automaticamente**, mesmo se houver exceção:

```java
try (Socket impressora = new Socket("10.26.45.49", 9100);
     OutputStream saida = impressora.getOutputStream()) {

    saida.write(new byte[]{0x1B, 0x40});
    saida.write("Teste de Impressão Seguro\n".getBytes("CP850"));
    saida.flush();
    // Socket e OutputStream são fechados AUTOMATICAMENTE ao sair do bloco

} catch (Exception e) {
    System.err.println("Erro na comunicação: " + e.getMessage());
}
```

---

### Referência rápida — cupom térmico

```java
// 1. Abrir o canal
Socket socket = new Socket("10.26.45.49", 9100);
OutputStream out = socket.getOutputStream();

// 2. Resetar a impressora
out.write(new byte[]{0x1B, 0x40});

// 3. Texto (acentos em CP850 + quebra de linha \n)
out.write("Texto do Cupom\n".getBytes("CP850"));

// 4. Avançar 5 linhas
out.write(new byte[]{0x1B, 0x64, 0x05});

// 5. Cortar o papel (guilhotina)
out.write(new byte[]{0x1D, 0x56, 0x00});

// 6. Enviar e fechar
out.flush();
socket.close();
```

| Conceito | Função |
|---|---|
| `Socket(ip, 9100)` | Abre a conexão TCP/IP com a impressora |
| `getOutputStream()` | Fluxo para enviar os bytes |
| ESC/POS | Padrão de comandos em bytes das impressoras térmicas |
| `0x1B` / `0x1D` | Prefixos ESC e GS dos comandos |
| `getBytes("CP850")` | Converte texto para a tabela de caracteres da impressora |
| `\n` | Obrigatório para a impressora liberar a linha |
| `flush()` | Força o envio dos bytes pendentes |
| `try-with-resources` | Fecha Socket e OutputStream automaticamente |

---

## Impressão Térmica — Alinhamento e Colunas Manuais

### Ideia principal

Continuação da prática de impressão térmica para PDV, agora focada no **posicionamento visual** dos dados no cupom: alinhar o texto (esquerda, centro, direita) com comandos de hardware e montar **duas colunas na mesma linha** com espaçamento por caracteres.

> 💡 O IP da impressora do laboratório mudou: de `10.26.45.49` para **`10.26.45.41`**.

---

### Como a impressora trata o alinhamento (ESC a n)

A impressora térmica processa **linha por linha**. Quando recebe um comando de alinhamento, o texto que vier **a seguir** passa a seguir essa posição — até que outro comando de alinhamento seja enviado.

| Byte `n` | Alinhamento | Efeito no papel | Uso comum |
|---|---|---|---|
| `0x00` | Esquerda (*Left*) — padrão | Encosta o texto na margem esquerda | Lista de itens, descrições, dados do cliente |
| `0x01` | Centro (*Center*) | Posiciona o texto no meio da bobina | Título do PDV, CNPJ, agradecimento |
| `0x02` | Direita (*Right*) | Encosta o texto na margem direita | Totais, subtotais, data de emissão no rodapé |

Comando completo: `0x1B, 0x61, n`.

---

### O desafio: duas colunas na mesma linha

O alinhamento por hardware afeta a **linha inteira**, não palavras isoladas. Então não dá para pedir "Cliente à esquerda" e "SENAC à direita" com dois comandos `ESC a` na mesma linha.

> **Analogia da máquina de escrever:** se você ajusta a margem para a direita, tudo o que digitar naquela linha vai para a direita. Para ter um texto no canto esquerdo e outro no canto direito, é preciso deixar a margem na esquerda, digitar a primeira palavra, apertar a barra de espaço até o carrinho chegar ao canto direito e só então digitar a segunda.

Em Java, o equivalente é: alinhar à **esquerda** e preencher o meio do texto com **espaços em branco**.

> ⚠️ Pela especificação ESC/POS, o comando de alinhamento só vale quando é processado **no início de uma linha**. Se ele for enviado no meio de uma linha, a maioria das impressoras o ignora até a linha seguinte (o comportamento exato varia por modelo). O resultado prático é o mesmo: **não dá para ter dois alinhamentos na mesma linha**, e por isso se usa o truque dos espaços.

---

### Alinhamento por hardware vs por string

| Método | Como funciona | Vantagem | Limitação |
|---|---|---|---|
| **Comando `ESC a n`** | Altera a configuração física da impressora | Simples para centralizar ou alinhar blocos inteiros | Afeta a linha inteira; não coloca dois dados em cantos opostos |
| **Espaçamento por string** | Preenche a linha com caracteres de espaço | Permite 2 ou mais colunas na mesma linha (estilo tabela) | Exige calcular a quantidade exata de caracteres para não estourar a margem |

---

### Código atualizado — Impressora.java

```java
package impressora;

import java.io.OutputStream;
import java.net.Socket;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;

/**
 * Testes de alinhamento e formatação visual em impressora térmica.
 *
 * @author Gabriel Bispo
 */
public class Impressora {

    public static void main(String[] args) {

        // IP atualizado da impressora do laboratório e porta padrão 9100
        String ipImpressora = "10.26.45.41";
        int portaImpressora = 9100;

        try {
            Socket impressora = new Socket(ipImpressora, portaImpressora);
            OutputStream saida = impressora.getOutputStream();

            // Reseta a impressora (ESC @)
            saida.write(new byte[] {0x1B, 0x40});

            // 1. Data e hora atuais
            LocalDateTime agora = LocalDateTime.now();
            DateTimeFormatter formato = DateTimeFormatter.ofPattern("dd/MM/yy HH:mm:ss");
            String dataHora = "Data: " + agora.format(formato) + "\n";
            saida.write(dataHora.getBytes("CP850"));

            // 2. Título principal
            saida.write(new byte[] {0x1D, 0x21, 0x22});  // fonte expandida
            saida.write(new byte[] {0x1B, 0x61, 0x01});  // centralizar
            saida.write(new byte[] {0x1B, 0x45, 0x01});  // negrito
            saida.write("PDV\n".getBytes("CP850"));

            // 3. Fonte volta ao normal
            saida.write(new byte[] {0x1D, 0x21, 0x00});

            // 4. Alinhamento à ESQUERDA (ESC a 0x00)
            saida.write(new byte[] {0x1B, 0x61, 0x00});
            saida.write("Gabriel Bispo\n".getBytes("CP850"));

            // 5. Alinhamento à DIREITA (ESC a 0x02)
            saida.write(new byte[] {0x1B, 0x61, 0x02});
            saida.write("SENAC Tatuapé\n".getBytes("CP850"));

            // 6. Esquerda + colunas manuais (truque dos espaços)
            saida.write(new byte[] {0x1B, 0x61, 0x00});
            saida.write("Gabriel Bispo                     SENAC Tatuapé\n".getBytes("CP850"));

            // 7. Avanço de papel (5 linhas) e corte
            saida.write(new byte[] {0x1B, 0x64, 0x05});
            saida.write(new byte[] {0x1D, 0x56, 0x00});

            saida.flush();
            saida.close();
            impressora.close();

            System.out.println("Dados enviados para a Impressora!");

        } catch (Exception e) {
            System.err.println("Erro na comunicação com a impressora: " + e.getMessage());
            e.printStackTrace();
        }
    }
}
```

> 💡 **Conta dos espaços:** `"Gabriel Bispo"` (13 caracteres) + 21 espaços + `"SENAC Tatuapé"` (13 caracteres) = **47 caracteres**, dentro das 48 colunas de uma bobina de 80mm. Se o texto da esquerda for trocado por um nome maior, a quantidade de espaços precisa ser **recalculada** — com a mesma quantidade, a linha passaria do limite e quebraria.

> ⚠️ **O negrito continua ligado.** O `ESC E 0x01` do título nunca é desligado, então os textos dos passos 4 a 6 também saem em **negrito** (só o tamanho e o alinhamento foram trocados). Para o corpo do cupom em texto normal, é preciso enviar `{0x1B, 0x45, 0x00}` depois do título.

---

### Desmontando os trechos novos

#### Alinhamento à esquerda

```java
saida.write(new byte[] {0x1B, 0x61, 0x00});
saida.write("Gabriel Bispo\n".getBytes("CP850"));
```

O byte `0x00` diz: "a partir de agora, encoste todo texto na margem esquerda".

#### Alinhamento à direita

```java
saida.write(new byte[] {0x1B, 0x61, 0x02});
saida.write("SENAC Tatuapé\n".getBytes("CP850"));
```

O byte `0x02` muda para alinhamento à direita — a frase vai para a extremidade direita do papel.

#### Duas colunas na mesma linha

```java
saida.write(new byte[] {0x1B, 0x61, 0x00});
saida.write("Gabriel Bispo                     SENAC Tatuapé\n".getBytes("CP850"));
```

| Parte | Função |
|---|---|
| `0x1B, 0x61, 0x00` | Garante que a linha começa na margem esquerda |
| `"Gabriel Bispo"` | Primeiro dado (coluna da esquerda) |
| Vários espaços | Preenchem o meio da linha |
| `"SENAC Tatuapé\n"` | Segundo dado (coluna da direita), empurrado até a borda |

---

### Passo a passo — layout de duas colunas

```
1. Garantir o alinhamento à esquerda
   → new byte[] {0x1B, 0x61, 0x00}

2. Conhecer a largura máxima da impressora
   → 80mm: em geral 48 caracteres por linha (fonte normal)

3. Montar a string com espaços calculados
   → tamanho do texto da esquerda + tamanho do texto da direita
   → preencher a diferença com espaços

4. Terminar obrigatoriamente com \n
   → enviar com .getBytes("CP850")
```

> 💡 A largura em colunas varia por modelo e por fonte. Bobinas de 58mm costumam ter cerca de **32 colunas**. Vale conferir o manual da impressora.

---

### Erros Comuns

#### Mandar `ESC a 0x02` no meio da linha

```java
// ❌ Não coloca a 1ª palavra à esquerda e a 2ª à direita
saida.write("Gabriel Bispo".getBytes("CP850"));
saida.write(new byte[] {0x1B, 0x61, 0x02});
saida.write("SENAC\n".getBytes("CP850"));
```

O alinhamento vale para a linha inteira. **Solução:** manter `0x00` (esquerda) e colocar os espaços no meio da string.

#### Passar do limite de caracteres da linha

Se a impressora aceita 48 caracteres e a string com espaços tem 52, a impressora corta a palavra no final e joga o restante para a linha de baixo, desmontando o visual do cupom. **Sempre meça o tamanho total antes de imprimir.**

#### Hexadecimal com `X` maiúsculo

Bytes escritos como `0X22` ou `0X01` funcionam, porque o Java aceita. Mas a convenção é escrever hexadecimais com `x` **minúsculo**: `0x22`, `0x01`, `0x00`.

---

### Colunas dinâmicas — sem contar espaços na mão

Digitar os espaços manualmente funciona para teste, mas quebra no uso real: se o nome for maior, o alinhamento se perde. Uma função que calcula os espaços resolve:

```java
public static String montarLinhaDupla(String esquerda, String direita, int larguraMax) {
    int espacosNecessarios = larguraMax - esquerda.length() - direita.length();

    // Se o texto for maior que a linha, trunca para não quebrar o layout
    if (espacosNecessarios < 1) {
        return esquerda.substring(0, larguraMax - direita.length() - 1) + " " + direita + "\n";
    }

    String espacos = " ".repeat(espacosNecessarios);
    return esquerda + espacos + direita + "\n";
}

// Uso:
String linha = montarLinhaDupla("Gabriel Bispo", "SENAC Tatuapé", 48);
saida.write(linha.getBytes("CP850"));
```

> 💡 `String.repeat()` existe a partir do **Java 11**. Em versões anteriores, é preciso montar os espaços com um laço ou usar `String.format`.

#### Alternativa com String.format

```java
// %-Ns = alinha à esquerda, preenchendo com espaços até N caracteres
String linha = String.format("%-" + (48 - "SENAC Tatuapé".length()) + "s%s\n",
                             "Gabriel Bispo", "SENAC Tatuapé");
```

O `%-35s` completa o texto da esquerda com espaços até 35 caracteres, e a coluna da direita vem logo depois. Diferente da função acima, o `String.format` **não trunca**: se o texto da esquerda for maior que o espaço, a linha ultrapassa a largura da bobina.

---

### Referência rápida — alinhamento

| Bytes | Alinhamento |
|---|---|
| `0x1B, 0x61, 0x00` | Esquerda (*Left*) |
| `0x1B, 0x61, 0x01` | Centro (*Center*) |
| `0x1B, 0x61, 0x02` | Direita (*Right*) |

**Fórmula da linha com duas colunas:**

```
[Texto da esquerda] + [espaços para preencher] + [Texto da direita] + "\n"
```

| Conceito | Função |
|---|---|
| `ESC a n` | Alinha a **linha inteira** (esquerda, centro ou direita) |
| Espaçamento por string | Cria 2 ou mais colunas na mesma linha |
| 48 colunas | Largura típica de bobina de 80mm em fonte normal |
| `\n` | Obrigatório para a impressora liberar a linha |
| CP850 | Necessária para os acentos saírem corretos |

---

## Arrays e ArrayList

### Ideia principal

Armazenamento e manipulação de coleções de dados em memória com duas estruturas: **Array** (tamanho fixo) e **ArrayList** (tamanho dinâmico).

| Estrutura | Característica |
|---|---|
| **Array** (vetor) | Indexado, sequencial, de **tamanho fixo** — definido na criação e imutável durante a execução |
| **ArrayList** (`java.util.ArrayList`) | Vetor **dinâmico** — permite adicionar, remover e pesquisar elementos sem definir um limite máximo |

> **Analogia da caixa de ovos vs mochila expansível:**
> - **Array** é uma caixa de ovos com 6 compartimentos fixos (índices 0 a 5). Não cabe um 7º ovo sem rasgar a caixa — seria preciso uma caixa nova.
> - **ArrayList** é uma mochila expansível: ela se estica conforme você coloca objetos e a quantidade de itens diminui quando você tira.

---

### Índices, `.length` e `.size()`

Toda estrutura indexada em Java é **baseada em zero**:

| Posição | Índice |
|---|---|
| Primeiro elemento | `0` |
| Segundo elemento | `1` |
| Último elemento (tamanho `N`) | `N - 1` |

| Estrutura | Como saber o tamanho | Como acessar por índice |
|---|---|---|
| Array | `array.length` (**atributo**, sem parênteses) | `array[index]` |
| ArrayList | `list.size()` (**método**, com parênteses) | `list.get(index)` |
| String | `texto.length()` (**método**, com parênteses) | `texto.charAt(index)` |

> ⚠️ Os três são parecidos e se confundem fácil: `length` sem parênteses no array, `length()` com parênteses na `String`, e `size()` no `ArrayList`.

---

### Array estático — Vetor1.java

```java
package vetor;

public class Vetor1 {

    public static void main(String[] args) {
        // Array de Strings com 6 posições (índices 0 a 5)
        String[] carros = {"Ferrari", "Camaro", "Fusca", "Kombi", "Brasília", "Porsche"};

        System.out.println("Tamanho do array: " + carros.length);     // 6
        System.out.println("Carro na posição 3: " + carros[3]);        // Kombi

        // Altera o valor da posição 3
        carros[3] = "Gol";
        System.out.println("Carro alterado na posição 3: " + carros[3]);

        // for tradicional: do índice 0 até length - 1
        for (int i = 0; i < carros.length; i++) {
            System.out.println("Índice " + i + ": " + carros[i]);
        }
    }
}
```

---

### Sorteador de cartas — JogoCarta.java

```java
package vetor;

public class JogoCarta {

    public static void main(String[] args) {
        String[] nipes = {"Ouros", "Copas", "Espadas", "Paus"};
        String[] faces = {"Ás", "2", "3", "4", "5", "6", "7", "8", "9", "10",
                          "Valete", "Dama", "Rei"};

        // Sorteia um índice válido de cada array
        String nipe = nipes[(int) (Math.random() * nipes.length)];   // 0 a 3
        String face = faces[(int) (Math.random() * faces.length)];   // 0 a 12

        System.out.println("Carta sorteada: " + face + " de " + nipe);
    }
}
```

#### Desmontando o sorteio de índice

`Math.random()` devolve um `double` no intervalo **[0.0, 1.0)** — maior ou igual a 0 e **estritamente menor que 1**. Para transformar isso em um índice válido:

```
1. Math.random()          → ex: 0.725
2. * faces.length (13)    → 0.725 × 13 = 9.425
3. (int) (...)            → 9   (o casting descarta as casas decimais)
4. faces[9]               → "10"
```

Como o resultado nunca chega a `1.0`, o índice máximo sorteado é `length - 1` — sempre válido.

> 💡 Alternativa já vista na seção de construtores: `new Random().nextInt(faces.length)` faz o mesmo sorteio em uma chamada só, sem precisar de multiplicação e casting.

---

### ArrayList — ArrayLista.java

```java
package vetor;

import java.util.ArrayList;   // importação obrigatória

public class ArrayLista {

    public static void main(String[] args) {
        // ArrayList que aceita apenas Strings (Generics)
        ArrayList<String> contatos = new ArrayList<>();

        // Adiciona dados dinamicamente com .add()
        contatos.add("Gabriel Bispo");
        contatos.add("11 1234-5678");
        contatos.add("gabrielbispo@email.com");

        contatos.add("Sirlene Sanches");
        contatos.add("11 1234-1234");
        contatos.add("sirlenesanches@email.com");

        contatos.add("Leandro Ramos");
        contatos.add("11 8765-4321");
        contatos.add("ramos@email.com");

        System.out.println("Tamanho do ArrayList: " + contatos.size());   // 9
        System.out.println("Conteúdo bruto: " + contatos);

        // Acessa pelo índice com .get(index)
        System.out.println("E-mail da Sirlene Sanches (índice 5): " + contatos.get(5));

        // for de 0 até size() - 1
        for (int i = 0; i < contatos.size(); i++) {
            System.out.println("Posição [" + i + "]: " + contatos.get(i));
        }
    }
}
```

| Parte | Significado |
|---|---|
| `ArrayList<String>` | Os `< >` são **Generics**: a lista só aceita objetos do tipo `String` |
| `new ArrayList<>()` | Cria a lista vazia — sem definir tamanho |
| `.add(valor)` | Insere um elemento no final |
| `.size()` | Quantidade **atual** de elementos |
| `.get(5)` | Lê o elemento do índice 5 |

> ⚠️ Em `ArrayList`, **não se usa colchetes**: `contatos[0]` gera erro de compilação. O acesso é sempre `contatos.get(0)`.

> 💡 Neste exemplo, cada contato ocupa **3 posições seguidas** (nome, telefone, e-mail), por isso o e-mail da Sirlene está no índice `5`. Isso funciona, mas é frágil — qualquer contato com um campo a mais desalinha os índices. O caminho natural é criar uma classe `Contato` (como nas aulas de POO) e guardar objetos: `ArrayList<Contato>`.

#### Principais métodos do ArrayList

| Método | Função |
|---|---|
| `add(valor)` | Adiciona no final |
| `get(index)` | Lê o elemento do índice |
| `set(index, valor)` | Substitui o elemento do índice |
| `remove(index)` | Remove o elemento do índice |
| `size()` | Quantidade de elementos |
| `contains(valor)` | `true` se o valor existe na lista |
| `indexOf(valor)` | Índice da primeira ocorrência (`-1` se não existir) |
| `isEmpty()` | `true` se a lista está vazia |
| `clear()` | Remove todos os elementos |

---

### Array vs ArrayList

| Recurso | Array (`String[]`) | ArrayList (`ArrayList<String>`) |
|---|---|---|
| Tamanho | Fixo (definido na criação) | Dinâmico (cresce e diminui) |
| Desempenho | Levemente mais rápido, menos memória | Pequena sobrecarga por usar objetos internos |
| Adicionar item | `array[pos] = valor;` | `list.add(valor);` |
| Ler item | `array[index]` | `list.get(index)` |
| Tamanho | `.length` | `.size()` |
| Tipos aceitos | Primitivos (`int`, `double`) **e** objetos | Apenas **objetos** |

> 💡 Como o `ArrayList` só guarda objetos, para números usa-se as classes *wrapper*: `ArrayList<Integer>`, `ArrayList<Double>`. O Java converte automaticamente entre `int` e `Integer` (*autoboxing*).

---

### For-each — percorrendo sem controlar o índice

```java
String[] carros = {"Ferrari", "Camaro", "Fusca"};

// "para cada carro do tipo String contido em carros"
for (String carro : carros) {
    System.out.println("Carro: " + carro);
}
```

Funciona igual para `Array` e `ArrayList`, quando não é preciso saber o número do índice.

---

### Erros Comuns

#### Índice fora dos limites

```java
String[] carros = {"Ferrari", "Camaro"};   // índices 0 e 1

// ❌ ArrayIndexOutOfBoundsException: Index 2 out of bounds for length 2
System.out.println(carros[2]);

// ✅ O último elemento fica em length - 1
System.out.println(carros[carros.length - 1]);
```

Em `ArrayList`, o equivalente é a `IndexOutOfBoundsException`.

#### Parênteses do casting em Math.random()

```java
// ❌ O casting vale só para Math.random(): (int) 0.7 = 0 → 0 * 4 = 0 SEMPRE
int indice = (int) Math.random() * 4;

// ✅ Multiplica primeiro, converte o resultado
int indice = (int) (Math.random() * 4);
```

> ⚠️ O erro da versão incorreta não aparece como falha: o programa roda normalmente e **sempre sorteia o índice 0**, o que pode passar despercebido nos testes.

#### Colchetes em ArrayList

```java
ArrayList<String> contatos = new ArrayList<>();
contatos.add("Gabriel");

// ❌ Erro de compilação
System.out.println(contatos[0]);

// ✅ Correto
System.out.println(contatos.get(0));
```

---

### Referência rápida — Arrays e ArrayList

```java
// ARRAY
String[] vetor = new String[5];        // criação com tamanho fixo
String[] nomes = {"A", "B", "C"};      // inicialização direta
int tam = nomes.length;                // tamanho
String item = nomes[0];                // leitura

// ARRAYLIST
ArrayList<String> lista = new ArrayList<>();   // criação
lista.add("A");                                // inserção
int tam2 = lista.size();                       // tamanho
String item2 = lista.get(0);                   // leitura
```

---

## Interface Gráfica — Swing, WindowBuilder e FlatLaf

### Ideia principal

Até aqui, as aplicações exibiam resultados apenas no **terminal**. Com o **Java Swing** e a ferramenta **WindowBuilder**, é possível construir **janelas visuais** (botões, campos de texto, ícones, menus) de forma *drag-and-drop*. A prática foi o início da interface de um sistema de **PDV** (projeto `gbpdv`).

| Elemento | O que é |
|---|---|
| **Swing** | Biblioteca do Java para interfaces gráficas desktop |
| **WindowBuilder** | Ferramenta visual do Eclipse para montar a interface arrastando componentes |
| **`JFrame`** | Classe do Swing que representa a **janela principal** (barra de título, fechar, minimizar, redimensionar) |
| **FlatLaf** (`flatlaf.jar`) | Biblioteca externa de *Look and Feel* — aplica um visual moderno aos componentes |

> 💡 A interface nativa do Swing tem visual antigo. O **FlatLaf** troca o tema por um limpo e moderno, sem mudar a lógica do programa.

---

### Passo a passo — fechar projetos inativos no Eclipse

Para liberar memória e organizar o *Package Explorer*:

```
1. Botão direito na pasta do projeto
2. Close Project
```

O ícone do projeto fica cinza/fechado, e o ambiente deixa de carregá-lo.

---

### Passo a passo — configurando a janela (projeto gbpdv)

```
1. Criar o projeto e o pacote
   File → New → Java Project → gbpdv
   Botão direito em src → New → Package → view

2. Criar a janela JFrame com o WindowBuilder
   Botão direito no pacote view → New → Other...
   WindowBuilder → Swing Designer → JFrame → Next
   Nome da classe: Main (M maiúsculo) → Finish

3. Adicionar a biblioteca flatlaf.jar
   Botão direito na raiz do projeto → New → Folder → "lib" → Finish
   Arrastar o flatlaf.jar para dentro da pasta lib
   Botão direito no flatlaf.jar → Build Path → Add to Build Path
   (o Eclipse cria "Referenced Libraries", confirmando a importação)

4. Configurar as propriedades do JFrame
   Aba "Design" (parte inferior do editor)
   Selecionar javax.swing.JFrame no painel Components
   Na aba Properties:
     • Dimensão da janela: 800 x 600 pixels
     • resizable: false  (impede o usuário de redimensionar a tela)
     • iconImage: botão "...", escolher a imagem do projeto (ícone 64x64)
```

| Propriedade | Valor | Efeito |
|---|---|---|
| Tamanho | `800 x 600` | Dimensão da janela em pixels |
| `resizable` | `false` | O usuário não consegue redimensionar |
| `iconImage` | Imagem 64x64 | Ícone da janela |

---

### Aplicando o tema FlatLaf no código

Adicionar o `.jar` ao Build Path **não muda o visual por si só**. É preciso ativar o tema no código, no início do `main`:

```java
import com.formdev.flatlaf.FlatDarkLaf;

public static void main(String[] args) {
    try {
        // Ativa o tema escuro moderno do FlatLaf
        FlatDarkLaf.setup();
    } catch (Exception e) {
        e.printStackTrace();
    }

    // Inicializa a janela
    Main frame = new Main();
    frame.setVisible(true);
}
```

> 💡 O tema precisa ser ativado **antes** de qualquer componente ser criado — por isso a chamada fica no começo do `main`, antes do `new Main()`.

> 💡 O `main` gerado pelo WindowBuilder costuma criar a janela dentro de `EventQueue.invokeLater(...)`. Isso porque o Swing não é *thread-safe*: a interface deve ser criada e alterada na **thread de eventos** (*Event Dispatch Thread*). O exemplo acima funciona para os testes da aula, mas em projetos maiores o padrão é manter o `invokeLater` que o WindowBuilder gera.

---

### Referência rápida — Swing

| Conceito | Função |
|---|---|
| `JFrame` | Janela principal da aplicação desktop |
| WindowBuilder | Construtor visual (aba **Design**) de interfaces Swing |
| `flatlaf.jar` | Biblioteca de visual moderno (*Look and Feel*) |
| `lib/` | Pasta do projeto onde fica o `.jar` |
| Build Path → Add to Build Path | Registra o `.jar` no classpath do projeto |
| `resizable = false` | Impede o redimensionamento da janela |
| `FlatDarkLaf.setup()` | Ativa o tema escuro do FlatLaf |
| Close Project | Libera memória e organiza o *Package Explorer* |

---

## Integração Java com MySQL via JDBC (Projeto GB-PDV)

### Ideia principal

Passo importante no sistema **GB-PDV**: a aplicação Java Swing passa a conversar com um banco **MySQL** através do **JDBC** (*Java Database Connectivity*).

O que foi feito nesta etapa:

| Etapa | O que foi feito |
|---|---|
| **Driver** | Adicionado o MySQL Connector/J 8.4.0 à pasta `lib` e ao Build Path |
| **Banco** | Criados o banco `gbpdv` e a tabela `fornecedores` no MySQL Workbench |
| **Classe `Database`** | Métodos para conectar e para testar se o banco está disponível |
| **Rodapé do `Main`** | Ícone, legenda e um ponto colorido (•) verde/vermelho indicando o status do MySQL |
| **Cabeçalho** | Início da montagem com os componentes de data (`lblCalendario` e `lblData`) |

---

### O que é o JDBC

O **JDBC** é a especificação padrão do Java para executar instruções SQL e integrar com bancos relacionais. O Java é neutro e não conhece as particularidades de cada banco — por isso é preciso um **Driver JDBC** fornecido pelo fabricante. No caso do MySQL: `mysql-connector-j-8.4.0.jar`.

> **Analogia da tomada e do adaptador:** o código Java é um aparelho no padrão brasileiro e o MySQL é uma tomada europeia. O JDBC é o padrão elétrico do aparelho, e o `.jar` do driver é o adaptador que permite ligar um no outro sem queimar nada.

### As 4 peças principais do JDBC

| Classe / interface | Função |
|---|---|
| `DriverManager` | Gerencia os drivers e tenta estabelecer a conexão com a URL informada |
| `Connection` | Representa a sessão ativa entre o Java e o banco |
| `Statement` / `PreparedStatement` | Enviam e executam comandos SQL (`SELECT`, `INSERT`, `UPDATE`, `DELETE`) |
| `ResultSet` | Guarda a tabela de resultados devolvida por um `SELECT` |

> 💡 Nesta aula só foram usados `DriverManager` e `Connection`. Quando as consultas começarem, o `PreparedStatement` é o preferido em relação ao `Statement`: ele separa o SQL dos valores e protege contra **SQL Injection**.

---

### URL de conexão

```
jdbc:mysql://localhost/gbpdv
```

| Parte | Significado |
|---|---|
| `jdbc:mysql://` | Protocolo de comunicação |
| `localhost` | Servidor onde o MySQL roda (a própria máquina) |
| `gbpdv` | Nome **exato** do banco criado no Workbench |

> 💡 Como a porta não aparece, vale a **3306** (padrão do MySQL). Ela pode ser escrita de forma explícita: `jdbc:mysql://localhost:3306/gbpdv`.

> ⚠️ Na URL, o que vale é o nome **exato** do banco criado no Workbench (`gbpdv`). Uma letra trocada ou invertida (por exemplo `gbpvd`) gera o erro `Unknown database`.

---

### Script do banco — script_gbpdv.sql

```sql
-- Banco com suporte a caracteres acentuados (UTF-8)
CREATE DATABASE gbpdv
DEFAULT CHARACTER SET utf8
DEFAULT COLLATE utf8_general_ci;

USE gbpdv;

-- Tabela de fornecedores
CREATE TABLE fornecedores (
    idFornecedor INT AUTO_INCREMENT,
    nome  VARCHAR(50)  NOT NULL,
    fone  VARCHAR(20)  NOT NULL,
    email VARCHAR(50),
    site  VARCHAR(100),
    PRIMARY KEY (idFornecedor)
) DEFAULT CHARSET = utf8;
```

> 💡 No MySQL 8, `utf8` é um apelido de `utf8mb3`, que já é considerado obsoleto. Para novos projetos, o recomendado é `utf8mb4` (que também cobre emojis). Para o laboratório, o `utf8` funciona.

> 💡 No Workbench, `Ctrl + Shift + Enter` executa o **script inteiro**; `Ctrl + Enter` executa só a instrução em que o cursor está.

---

### Classe de conexão — Database.java

```java
package database;

import java.sql.Connection;
import java.sql.DriverManager;

/**
 * Gerencia a conexão com o banco de dados MySQL.
 *
 * @author Gabriel Bispo
 */
public class Database {

    // Dados de acesso ao MySQL
    private String driver = "com.mysql.cj.jdbc.Driver";
    private String url = "jdbc:mysql://localhost/gbpdv";
    private String user = "root";
    private String password = "";   // senha padrão do MySQL do XAMPP é vazia

    /**
     * Abre e retorna uma conexão com o banco.
     * @return Connection, ou null em caso de falha
     */
    public Connection conectar() {
        try {
            // Carrega a classe do driver JDBC do MySQL
            Class.forName(driver);
            // Pede a conexão ao DriverManager
            return DriverManager.getConnection(url, user, password);

        } catch (Exception e) {
            System.err.println("Erro ao conectar ao banco: " + e.getMessage());
            return null;
        }
    }

    /**
     * Testa se o banco está online, sem manter o canal aberto.
     * @return true se o banco estiver online; false caso contrário
     */
    public boolean testarConexao() {
        Connection con = conectar();

        if (con == null) {
            return false;
        }

        try {
            con.close();   // fecha a conexão de teste imediatamente
            return true;
        } catch (Exception e) {
            System.err.println("Erro ao fechar conexão de teste: " + e.getMessage());
            return false;
        }
    }
}
```

#### Desmontando a classe

| Trecho | O que faz |
|---|---|
| `Class.forName(driver)` | Força o Java a carregar na memória a classe do driver que vem do `.jar` |
| `DriverManager.getConnection(url, user, password)` | Abre o canal TCP com o MySQL. Se porta, usuário ou senha estiverem errados, dispara uma exceção (`SQLException`) |
| `if (con == null) return false;` | Se a conexão falhou, o banco está indisponível |
| `con.close()` | **Essencial.** Fecha a conexão de teste logo depois de confirmar que o banco responde |

> ⚠️ **Connection leak:** se a conexão de teste não for fechada, cada execução deixa uma sessão aberta no servidor. Com o tempo, o banco esgota o número máximo de conexões permitidas.

> 💡 **O `Class.forName` já não é necessário** com o Connector/J 8. Desde o JDBC 4.0 (Java 6), os drivers presentes no classpath são registrados automaticamente, e o `DriverManager.getConnection()` sozinho funciona. A linha continua válida e aparece em muito material, mas pode ser removida.

> 💡 **Quanto à senha vazia:** ela é o padrão do MySQL que vem com o **XAMPP**. O Workbench é só um cliente — não define senha nenhuma. Em uma instalação própria do MySQL Server, o `root` tem a senha definida na instalação.

> ⚠️ **Boas práticas para além do laboratório:** usuário e senha escritos direto no código-fonte ficam expostos no repositório. Em projetos reais, eles vêm de um arquivo de configuração ou de variáveis de ambiente, e a aplicação usa um usuário próprio com privilégios limitados (via `GRANT`) em vez do `root`.

> 💡 Uma versão mais enxuta do teste usa **try-with-resources**, que fecha a conexão sozinho (mesmo padrão visto na seção de impressão térmica):
```java
public boolean testarConexao() {
    try (Connection con = conectar()) {
        return con != null;
    } catch (Exception e) {
        return false;
    }
}
```

---

### O indicador visual de status

Em um PDV, o operador precisa saber de imediato se o sistema está falando com o banco **antes** de iniciar uma venda.

| Situação | Retorno de `testarConexao()` | Texto em `lblMysql` | Cor de `lblStatus` (•) |
|---|---|---|---|
| MySQL rodando | `true` | `"MySQL Conectado"` | Verde (`#009600`) |
| MySQL parado ou senha errada | `false` | `"MySQL Desconectado"` | Vermelho (`Color.RED`) |

> 💡 **Quando a verificação acontece:** o teste roda **uma única vez**, no construtor da janela, ao abrir o sistema. Se o MySQL cair depois, o indicador continua verde. Para um status realmente "em tempo real", seria preciso repetir o teste periodicamente (por exemplo, com um `javax.swing.Timer`).

> 💡 Como esse teste roda na thread da interface, uma conexão que demore (por exemplo, a um servidor remoto fora do ar) congela a janela até o tempo limite. Com `localhost` e o serviço parado, a recusa é imediata e não há problema. Para banco em outra máquina, o teste costuma ir para uma thread separada (`SwingWorker`).

---

### Janela principal — Main.java

```java
package view;

import java.awt.Color;
import java.awt.EventQueue;
import java.awt.Font;
import java.awt.Toolkit;
import javax.swing.ImageIcon;
import javax.swing.JFrame;
import javax.swing.JLabel;
import javax.swing.JPanel;
import javax.swing.SwingConstants;
import javax.swing.border.EmptyBorder;

import com.formdev.flatlaf.FlatLightLaf;
import database.Database;

public class Main extends JFrame {

    private static final long serialVersionUID = 1L;
    private JPanel contentPane;

    // Objeto da camada de banco de dados
    private Database db = new Database();

    public static void main(String[] args) {
        // Visual moderno do FlatLaf (antes de criar qualquer componente)
        FlatLightLaf.setup();

        EventQueue.invokeLater(new Runnable() {
            public void run() {
                try {
                    Main frame = new Main();
                    frame.setVisible(true);
                } catch (Exception e) {
                    e.printStackTrace();
                }
            }
        });
    }

    public Main() {
        // Configurações da janela
        setTitle("GB-PDV");
        setIconImage(Toolkit.getDefaultToolkit()
                .getImage(Main.class.getResource("/img/gbpdv.png")));
        setResizable(false);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setBounds(100, 100, 800, 600);

        // Painel com layout absoluto
        contentPane = new JPanel();
        contentPane.setBorder(new EmptyBorder(5, 5, 5, 5));
        setContentPane(contentPane);
        contentPane.setLayout(null);

        // --- RODAPÉ: status do banco de dados ---

        // Ícone do banco (16x16)
        JLabel lblDataBase = new JLabel("");
        lblDataBase.setIcon(new ImageIcon(Main.class.getResource("/img/banco.png")));
        lblDataBase.setBounds(10, 530, 16, 23);
        contentPane.add(lblDataBase);

        // Texto do status
        JLabel lblMysql = new JLabel("");
        lblMysql.setFont(new Font("Tahoma", Font.PLAIN, 11));
        lblMysql.setBounds(32, 533, 130, 18);
        contentPane.add(lblMysql);

        // Ponto colorido (verde ou vermelho)
        JLabel lblStatus = new JLabel("•");
        lblStatus.setHorizontalAlignment(SwingConstants.CENTER);
        lblStatus.setFont(new Font("Tahoma", Font.BOLD, 20));
        lblStatus.setBounds(165, 533, 15, 18);
        contentPane.add(lblStatus);

        // --- CABEÇALHO: data e calendário ---

        // Ícone do calendário (24x24)
        JLabel lblCalendario = new JLabel("");
        lblCalendario.setIcon(new ImageIcon(Main.class.getResource("/img/calendario.png")));
        lblCalendario.setBounds(620, 15, 24, 24);
        contentPane.add(lblCalendario);

        // Texto da data
        JLabel lblData = new JLabel("");
        lblData.setFont(new Font("Tahoma", Font.PLAIN, 12));
        lblData.setBounds(650, 18, 120, 18);
        contentPane.add(lblData);

        // --- TESTE DE CONEXÃO ao abrir a janela ---
        if (db.testarConexao()) {
            System.out.println("Banco de Dados Conectado com Sucesso!");
            lblMysql.setText("MySQL Conectado");
            lblStatus.setForeground(new Color(0, 150, 0));   // verde
        } else {
            System.err.println("Erro ao Conectar com o Banco de Dados!");
            lblMysql.setText("MySQL Desconectado");
            lblStatus.setForeground(Color.RED);              // vermelho
        }
    }
}
```

#### A troca dinâmica de cor

| Trecho | Função |
|---|---|
| `lblMysql.setText(...)` | Muda a legenda de texto durante a execução |
| `lblStatus.setForeground(...)` | Muda a cor do caractere `•` |
| `new Color(0, 150, 0)` | Verde escuro, mais legível que o verde puro |
| `Color.RED` | Vermelho para falha |

#### Absolute Layout — `setLayout(null)`

Com `contentPane.setLayout(null)`, cada componente é posicionado manualmente por `setBounds(X, Y, largura, altura)`.

```java
lblMysql.setBounds(32, 533, 130, 18);
//                 X   Y   larg alt
```

> 💡 O layout absoluto dá posição exata, pixel a pixel, mas **não se adapta** a mudanças de tamanho da janela. Combina com `setResizable(false)`, usado aqui. Em telas com escala de fonte/DPI diferente, textos podem ficar cortados.

> 💡 O `getResource("/img/...")` só encontra as imagens se a pasta `img` estiver **dentro do classpath**, isto é, em uma pasta de código-fonte (`src`) do projeto. Se ela estiver fora, o `getResource` devolve `null` e a janela falha com `NullPointerException` ao abrir.

---

### Passo a passo — importar o driver MySQL

```
1. Site oficial do MySQL → Connector/J
2. Versão 8.4.0, plataforma "Independent" → baixar o .zip
3. Extrair e localizar mysql-connector-j-8.4.0.jar
4. No Eclipse, abrir o projeto
5. Arrastar o .jar para dentro da pasta lib
6. Botão direito no .jar → Build Path → Add to Build Path
```

### Passo a passo — criar a base no Workbench

```
1. Abrir o MySQL Workbench e conectar na "Local instance 3306"
2. Abrir uma nova aba de Query e colar o script SQL
3. Ctrl + Shift + Enter para executar tudo
4. Confirmar a criação no painel Schemas
```

### Passo a passo — rodapé no WindowBuilder

```
1. Abrir Main.java e ir para a aba Design
2. Clicar no contentPane → Properties → Layout → Absolute Layout (null)

3. Ícone do banco
   JLabel no canto esquerdo do rodapé
   variable: lblDataBase · icon: banco.png (16x16) · apagar o texto

4. Legenda do banco
   JLabel ao lado do ícone
   variable: lblMysql · texto vazio

5. Ponto de status
   JLabel ao lado da legenda
   variable: lblStatus · text: •  (Alt + 7 no teclado numérico)
   fonte: Tahoma, Bold, 20 · alinhamento horizontal: Center

6. Ctrl + S e conferir na aba Source
```

---

### Resumo das peças do JDBC

| Componente | Função | Usado aqui |
|---|---|---|
| Driver JDBC | Biblioteca que traduz o Java para o MySQL | `mysql-connector-j-8.4.0.jar` |
| Nome da classe do driver | Carregada via `Class.forName()` | `com.mysql.cj.jdbc.Driver` |
| URL de conexão | Endereço do servidor e do banco | `jdbc:mysql://localhost/gbpdv` |
| Objeto de conexão | Sessão ativa para enviar consultas | `java.sql.Connection` |

---

### Exibindo a data atual no cabeçalho

```java
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;

// Dentro do construtor do Main, depois de criar o lblData:
DateTimeFormatter formatoData = DateTimeFormatter.ofPattern("dd/MM/yyyy");
lblData.setText(LocalDate.now().format(formatoData));
```

> 💡 Como só a data interessa, `LocalDate` é mais apropriado que `LocalDateTime` (que também guarda a hora). O resultado é o mesmo no formato `dd/MM/yyyy`.

---

### Erros Comuns

| Erro | Causa | Solução |
|---|---|---|
| `ClassNotFoundException: com.mysql.cj.jdbc.Driver` | O `.jar` do MySQL não está no Build Path | Conferir se `mysql-connector-j-8.4.0.jar` aparece em *Referenced Libraries* |
| Texto cortado na `JLabel` | Largura do `setBounds()` pequena demais para o texto | Definir largura suficiente na criação (mínimo ~120 px para `"MySQL Desconectado"`) |
| `Unknown database 'gbpdv'` | O banco ainda não foi criado, ou o nome da URL está diferente | Rodar `CREATE DATABASE gbpdv;` no Workbench e conferir a grafia |

> ⚠️ O erro do texto cortado só aparece depois: o texto vazio (`""`) não denuncia o problema na hora de desenhar a tela. Ele só aparece quando o código troca o texto para `"MySQL Desconectado"`, por isso a largura precisa ser prevista desde o `setBounds()`.

---

### Referência rápida — JDBC

```java
Class.forName("com.mysql.cj.jdbc.Driver");   // opcional no Connector/J 8
Connection con = DriverManager.getConnection(
        "jdbc:mysql://localhost/nome_banco", "usuario", "senha");
```

```sql
CREATE DATABASE gbpdv DEFAULT CHARACTER SET utf8;
USE gbpdv;
CREATE TABLE tabela ( id INT AUTO_INCREMENT PRIMARY KEY );
```

| Conceito | Função |
|---|---|
| JDBC | Padrão Java para acessar bancos relacionais |
| `mysql-connector-j-8.4.0.jar` | Driver do MySQL (na pasta `lib` + Build Path) |
| `DriverManager.getConnection()` | Autentica e abre a sessão |
| `Connection.close()` | Libera a conexão (evita *connection leak*) |
| `testarConexao()` | Abre e fecha uma sessão para checar a disponibilidade |
| `setLayout(null)` | Layout absoluto — posição por `setBounds` |
| `setForeground(Color)` | Muda a cor do texto/caractere do componente |
| `jdbc:mysql://host/banco` | Formato da URL de conexão |

---

## Painel Lateral, Refatoração de Escopo e JDialog (Projeto GB-PDV)

### Ideia principal

Evolução da interface do **GB-PDV** em três frentes:

| Frente | O que foi feito |
|---|---|
| **Escopo de variáveis** | `lblData` deixou de ser variável local e virou **atributo da classe**, permitindo o método `atualizarData()` |
| **Painel lateral** | Um `JPanel` com layout absoluto virou a barra de navegação: logo, títulos, botões e divisória |
| **Janela secundária** | A classe `Sobre` (um `JDialog`) mostra logotipo, autor, versão e descrição do sistema |

---

### Escopo de variáveis em interfaces gráficas

Um componente declarado **dentro do construtor** é uma **variável local**: só existe enquanto o construtor executa. Um método fora do construtor, como `atualizarData()`, não consegue enxergá-la.

```
lblData cannot be resolved to a variable.
```

A solução é **promover** o componente a **atributo de classe**: declará-lo no topo da classe e apenas instanciá-lo no construtor.

```java
public class Main extends JFrame {

    // ATRIBUTO: visível por todos os métodos da classe
    private JLabel lblData;

    public Main() {
        lblData = new JLabel("");   // só instancia, não declara de novo
        atualizarData();
    }

    private void atualizarData() {
        lblData.setText(...);       // agora o método enxerga lblData
    }
}
```

| Característica | Variável local (no construtor) | Atributo de classe (`private`) |
|---|---|---|
| Declaração | `JLabel lblData = new JLabel("");` | `private JLabel lblData;` no topo da classe |
| Escopo | Só durante a execução do construtor | Visível por **todos** os métodos da classe |
| Alteração posterior | Impossível fora do bloco onde foi criada | Possível por métodos como `atualizarData()` |

> 💡 **Regra prática:** todo componente Swing que precisar ter o valor alterado **depois** da criação (por evento de botão, banco de dados ou relógio) deve ser atributo de instância.

> ⚠️ Ao promover, é fácil cometer o erro de manter `JLabel` na frente da atribuição dentro do construtor (`JLabel lblData = new JLabel("")`). Isso **cria uma nova variável local** que esconde o atributo, e o atributo continua `null` — o que causa `NullPointerException` em `atualizarData()`. No construtor deve ficar só `lblData = new JLabel("")`.

---

### O método `atualizarData()`

```java
private void atualizarData() {
    DateTimeFormatter formatoData = DateTimeFormatter.ofPattern("dd/MM/yyyy");
    String data = LocalDate.now().format(formatoData);
    lblData.setText(data);
}
```

| Linha | O que faz |
|---|---|
| `DateTimeFormatter.ofPattern("dd/MM/yyyy")` | Máscara: dia (2 dígitos), mês (2) e ano (4), separados por barra |
| `LocalDate.now()` | Data do sistema operacional, sem horário |
| `.format(formatoData)` | Converte a data em `String` (ex: `"27/10/2026"`) |
| `lblData.setText(data)` | Escreve no componente, agora acessível por ser atributo |

> 💡 O método é chamado **uma vez**, ao final do construtor. Se o sistema ficar aberto passando da meia-noite, a data na tela **não muda sozinha**. Para um cabeçalho sempre atual, o método precisaria ser chamado de novo por um `javax.swing.Timer`.

---

### Painel lateral — `panelLateral`

Um `JPanel` com **layout absoluto** funciona como barra vertical de navegação.

```java
JPanel panelLateral = new JPanel();
panelLateral.setBackground(new Color(40, 45, 60));   // azul-acinzentado escuro
panelLateral.setBounds(0, 0, 196, 538);              // x, y, largura, altura
contentPane.add(panelLateral);
panelLateral.setLayout(null);
```

| Propriedade | Valor | Efeito |
|---|---|---|
| `background` | RGB `(40, 45, 60)` = `#282D3C` | Cor de fundo escura |
| `bounds` | `0, 0, 196, 538` | Encostado no canto superior esquerdo, 196px de largura |
| `layout` | `absolute` (`null`) | Os componentes dentro dele são posicionados por `setBounds` |

#### Componentes do painel

| Componente | Variável | Configuração |
|---|---|---|
| Logo | `lblLogo` | `JLabel` com `carrinho.png` (48x48) |
| Título | `lblGBPDV` | Texto "GB-PDV", Arial Bold 25, branco |
| Subtítulo | `lblSistema` | "Sistema de PDV", Arial Plain 12, cinza claro |
| Botão de fornecedores | `btnFornecedores` | `JButton` com `fornecedor.png` (32x32) |
| Divisória | `lblDivisor` | `JLabel` com uma linha de traços, cor cinza |
| Botão "Sobre" | `btnSobre` | `JButton` com `sobre.png` (32x32) |

```java
JButton btnFornecedores = new JButton("Fornecedores");
btnFornecedores.setFont(new Font("Arial", Font.BOLD, 15));
btnFornecedores.setIcon(new ImageIcon(Main.class.getResource("/img/fornecedor.png")));
btnFornecedores.setBounds(10, 90, 176, 40);
btnFornecedores.setBorderPainted(false);   // remove a borda padrão
panelLateral.add(btnFornecedores);
```

> 💡 **`setBorderPainted(false)`** remove a borda cinza elevada que o Swing desenha por padrão nos botões, deixando um visual **plano** (*flat design*): só ícone, texto e cor de fundo.

> 💡 A divisória feita com uma `JLabel` de traços (`"-----------"`) funciona, mas é um improviso. O Swing tem um componente próprio para isso, o **`JSeparator`**, que desenha uma linha de verdade e se ajusta à largura.

> ⚠️ **Cor do indicador de status:** nesta versão o ponto verde usa `Color.GREEN` (`0, 255, 0`), um verde muito vivo que **tem pouco contraste** sobre fundo claro. Na versão anterior, o `new Color(0, 150, 0)` era mais legível. Vale manter o verde escuro.

---

### `JFrame` vs `JDialog`

| Característica | `JFrame` | `JDialog` |
|---|---|---|
| Tipo de janela | Principal da aplicação | Diálogo / secundária |
| Fechamento típico | `EXIT_ON_CLOSE` (encerra a aplicação) | `DISPOSE_ON_CLOSE` (fecha só a janela atual) |
| Modalidade | Não pode ser modal | **Pode ser modal** (`setModal(true)`) |
| Uso típico | Tela de vendas, dashboard | Tela "Sobre", avisos, formulários pop-up |

> **Analogia:** o `JFrame` é a casa inteira (a tela do PDV onde as vendas acontecem). O `JDialog` é um aviso colado na porta (a tela "Sobre" ou uma confirmação de exclusão): aparece para passar uma informação rápida e depois é dispensado.

#### O que é uma janela **modal**

Uma janela modal assume o foco e **bloqueia a interação** com a janela principal até ser fechada. Sem `setModal(true)`, o usuário poderia clicar no PDV atrás da caixa "Sobre", e a janela de diálogo ficaria escondida atrás do programa principal.

---

### Classe Sobre — JDialog

```java
package view;

import java.awt.EventQueue;
import java.awt.Font;
import java.awt.Toolkit;

import javax.swing.JDialog;
import javax.swing.JLabel;
import javax.swing.SwingConstants;

/**
 * Janela secundária (JDialog) com informações do sistema.
 *
 * @author Gabriel Bispo
 */
public class Sobre extends JDialog {

    private static final long serialVersionUID = 1L;

    // Execução isolada, só para testar a janela
    public static void main(String[] args) {
        EventQueue.invokeLater(new Runnable() {
            public void run() {
                try {
                    Sobre dialog = new Sobre();
                    dialog.setDefaultCloseOperation(JDialog.DISPOSE_ON_CLOSE);
                    dialog.setVisible(true);
                } catch (Exception e) {
                    e.printStackTrace();
                }
            }
        });
    }

    public Sobre() {
        setTitle("Sobre");
        setIconImage(Toolkit.getDefaultToolkit()
                .getImage(Sobre.class.getResource("/img/sobre.png")));
        setModal(true);          // bloqueia a janela principal enquanto aberta
        setResizable(false);
        setBounds(100, 100, 270, 370);
        getContentPane().setLayout(null);

        // Título
        JLabel lblGBPDV = new JLabel("GB-PDV");
        lblGBPDV.setFont(new Font("Arial", Font.BOLD, 15));
        lblGBPDV.setHorizontalAlignment(SwingConstants.CENTER);
        lblGBPDV.setBounds(10, 20, 234, 25);
        getContentPane().add(lblGBPDV);

        // Descrição
        JLabel lblDescricao = new JLabel("Sistema para gestão em estoque e PDV");
        lblDescricao.setFont(new Font("Arial", Font.BOLD, 12));
        lblDescricao.setHorizontalAlignment(SwingConstants.CENTER);
        lblDescricao.setBounds(10, 55, 234, 20);
        getContentPane().add(lblDescricao);

        // Autor
        JLabel lblAutor = new JLabel("Autor: Gabriel Bispo");
        lblAutor.setFont(new Font("Arial", Font.PLAIN, 12));
        lblAutor.setBounds(20, 100, 200, 20);
        getContentPane().add(lblAutor);

        // Versão
        JLabel lblVersao = new JLabel("Versão 1.0");
        lblVersao.setFont(new Font("Arial", Font.PLAIN, 12));
        lblVersao.setBounds(20, 130, 200, 20);
        getContentPane().add(lblVersao);
    }
}
```

#### Desmontando a janela

| Trecho | Função |
|---|---|
| `extends JDialog` | A classe é uma janela de diálogo secundária, não um `JFrame` independente |
| `setModal(true)` | Dá o foco total à janela e impede cliques no `JFrame` principal |
| `getContentPane().setLayout(null)` | Layout absoluto dentro da área de conteúdo do diálogo |
| `DISPOSE_ON_CLOSE` | Ao fechar, destrói **só o diálogo**, mantendo o `JFrame` principal rodando |

> ⚠️ **O `DISPOSE_ON_CLOSE` está só no `main` de teste.** No código da aula, ele é configurado dentro do `main` da classe `Sobre`, que **não é executado** quando a janela é aberta pelo botão da tela principal (esse caminho usa `new Sobre()` direto). Nesse caso, vale o padrão do `JDialog`, que é `HIDE_ON_CLOSE`: a janela some da tela, mas **não é destruída**, e cada clique em "Sobre" cria mais uma instância que fica na memória. Para corrigir, mova a linha para o **construtor**: `setDefaultCloseOperation(JDialog.DISPOSE_ON_CLOSE);`

---

### Abrindo o `JDialog` pelo botão "Sobre"

```java
// No construtor da classe Main:
btnSobre.addActionListener(new java.awt.event.ActionListener() {
    public void actionPerformed(java.awt.event.ActionEvent e) {
        Sobre telaSobre = new Sobre();
        telaSobre.setLocationRelativeTo(null);   // centraliza na tela
        telaSobre.setVisible(true);
    }
});
```

| Trecho | Função |
|---|---|
| `addActionListener` | Registra o que acontece quando o botão é clicado |
| `new Sobre()` | Cria a janela de diálogo |
| `setLocationRelativeTo(null)` | Centraliza a janela **no monitor** |
| `setVisible(true)` | Exibe a janela (e, sendo modal, bloqueia a principal) |

> 💡 `setLocationRelativeTo(null)` centraliza no **monitor**. Passar a janela principal (`setLocationRelativeTo(Main.this)`) centraliza o diálogo **em cima do PDV**, o que costuma ficar melhor quando a janela principal não está no meio da tela.

> 💡 Com Java 8 ou superior, o mesmo evento pode ser escrito em uma linha com **expressão lambda**: `btnSobre.addActionListener(e -> new Sobre().setVisible(true));`

> 💡 Uma boa prática é passar o `JFrame` principal como **dono** do diálogo (`super(parent, true)` no construtor). Assim o `JDialog` fica sempre acima do dono e não aparece como uma janela solta na barra de tarefas.

---

### Passo a passo — painel lateral no WindowBuilder

```
1. Abrir Main.java → aba Design
2. Paleta Containers → JPanel → clicar dentro do contentPane
3. Properties:
   variable:   panelLateral
   bounds:     X=0, Y=0, largura=196, altura=538
   background: RGB (40, 45, 60)
   layout:     absolute

4. Dentro do painel:
   JLabel lblLogo        → carrinho.png
   JLabel lblGBPDV       → "GB-PDV", Arial Bold 25, branco
   JLabel lblSistema     → "Sistema de PDV", Arial 12, cinza claro

5. Botão Fornecedores (JButton)
   variable: btnFornecedores · text: "Fornecedores"
   icon: fornecedor.png (32x32)
   Show advanced properties → desmarcar borderPainted

6. Divisória e botão Sobre
   JLabel com traços perto do rodapé do painel
   JButton "Sobre" · icon: sobre.png (32x32) · borderPainted = false
```

### Passo a passo — criando o JDialog no Eclipse

```
1. Botão direito no pacote view → New → Other...
2. WindowBuilder → Swing Designer → JDialog → Next
3. Nome da classe: Sobre → Finish

4. Na aba Design:
   - Apagar os botões OK e Cancel que o WindowBuilder cria
   - javax.swing.JDialog → bounds: 270 x 370
   - title: "Sobre"
   - iconImage: sobre.png
   - layout do getContentPane(): absolute

5. Adicionar os textos (JLabel)
   lblGBPDV      → "GB-PDV", centralizado, Arial Bold 15
   lblDescricao  → "Sistema para gestão em estoque e PDV", Arial Bold 12
   lblAutor      → "Autor: Gabriel Bispo", Arial Plain 12
   lblVersao     → "Versão 1.0", Arial Plain 12
```

> 💡 O WindowBuilder gera por padrão uma barra inferior com os botões **OK** e **Cancel**. Em uma janela puramente informativa como a "Sobre", eles só poluem — por isso são apagados na aba Design.

---

### Erros Comuns

| Erro | Causa | Solução |
|---|---|---|
| `lblData cannot be resolved to a variable` | O `JLabel` é local ao construtor e foi usado em outro método | Declarar `private JLabel lblData;` no topo e só instanciar no construtor |
| Botões OK/Cancel sobrando no `JDialog` | O WindowBuilder os cria por padrão | Selecionar e apagar na aba Design |
| Janela "Sobre" escondida atrás do PDV | `setModal(true)` não foi configurado | Definir `setModal(true)` antes de exibir |

---

### Referência rápida — painel lateral e JDialog

```java
// Capturando e formatando a data atual
DateTimeFormatter formato = DateTimeFormatter.ofPattern("dd/MM/yyyy");
String dataHoje = LocalDate.now().format(formato);
lblData.setText(dataHoje);

// Abrindo um JDialog a partir de um evento de botão
Sobre tela = new Sobre();
tela.setLocationRelativeTo(null);   // centraliza na tela
tela.setVisible(true);
```

| Conceito | Função |
|---|---|
| Atributo de classe (`private JLabel lblData`) | Permite alterar o componente em qualquer método |
| `atualizarData()` | Lê a data do sistema e escreve em `lblData` |
| `JPanel` + layout absoluto | Painel lateral posicionado por `setBounds` |
| `setBorderPainted(false)` | Botão com visual plano, sem borda |
| `JDialog` | Janela secundária / de diálogo |
| `setModal(true)` | Bloqueia a janela principal enquanto aberta |
| `DISPOSE_ON_CLOSE` | Fecha só o diálogo, sem encerrar o programa |
| `setLocationRelativeTo(null)` | Centraliza a janela no monitor |
| `JSeparator` | Linha divisória própria do Swing |

## Eventos de Interface, Integração com o SO, Formulário de Fornecedores e Padrão Model (Projeto GB-PDV)

### Ideia principal

Nesta aula a interface do **GB-PDV** ganhou **interatividade** e a arquitetura ganhou uma nova camada:

| Frente | O que foi feito |
|---|---|
| **Eventos na janela Sobre** | O botão **OK** fecha a janela com `dispose()` e o rótulo do GitHub vira um **hiperlink real**, que abre o navegador padrão |
| **Integração Main ↔ Sobre** | O botão "Sobre" do menu lateral da `Main` instancia e exibe a janela `Sobre` |
| **Módulo de cadastros** | Criação do `JDialog` **`FrmFornecedor`** com `JTextField` e `JLabel` |
| **Padrão Model** | Pacote `model` com a classe **JavaBean** `Fornecedor`, que espelha em memória a tabela `fornecedores` do MySQL |

---

### Programação orientada a eventos

Em interfaces gráficas o código **não roda do início ao fim**. O sistema entra em estado de espera (*Event Loop*) aguardando uma ação do usuário: clique, digitação, movimento da janela.

Quando o usuário interage com um componente, um **evento** é disparado. Para responder, registra-se um **listener** (ouvinte) no componente, que executa um bloco de código específico.

| Listener | Uso principal |
|---|---|
| `ActionListener` | Cliques em botões (`JButton`) |
| `MouseListener` / `MouseAdapter` | Interações do mouse (clique, passagem do ponteiro) em componentes que não são botões, como um `JLabel` |

---

### Integração com o sistema — `java.awt.Desktop`

A classe `Desktop` permite que a aplicação use os programas nativos do sistema operacional: navegador padrão, leitor de e-mail ou gerenciador de arquivos.

> 💡 **Analogia da secretária:** a aplicação Java é um executivo em reunião. Quando precisa abrir uma página web, ele não constrói um navegador na própria sala: pede à secretária (`Desktop.getDesktop()`) que abra o navegador já instalado e vá até o endereço (`browse(uri)`).

| Recurso | O que faz |
|---|---|
| `dispose()` | Fecha **só a janela atual**, liberando seus recursos. Diferente de `System.exit(0)`, que encerra o programa inteiro |
| `java.net.URI` | Representa e valida a sintaxe de um endereço web |
| `Desktop.getDesktop().browse(uri)` | Abre o navegador padrão do SO no endereço informado |
| `setEnabled(false)` | Desabilita o componente. No `FrmFornecedor`, usado em `textID` e `lblID`, porque a chave primária é gerada pelo banco (`AUTO_INCREMENT`) |

---

### A camada Model no padrão MVC

O pacote `model` é a **camada de dados**. A classe `Fornecedor` é um **JavaBean** (ou **DTO**, *Data Transfer Object*): não tem código visual nem código de banco. É só um "container", com atributos privados e *getters* e *setters*, que transporta os dados entre a View e o banco.

```
+------------------------------------+        +------------------------------------+
|            CAMADA VIEW             |        |            CAMADA MODEL            |
|       (FrmFornecedor.java)         |        |          (Fornecedor.java)         |
|                                    |        |                                    |
| [TextID]    -> "1"                 |        | private int idFornecedor = 1;      |
| [TextNome]  -> "Empresa X"         | -----> | private String nome = "Empresa X"; |
| [TextFone]  -> "11 9999-9999"      |        | private String fone = "...";       |
|                                    |        | (Getters & Setters)                |
+------------------------------------+        +------------------------------------+
```

---

### Código — Sobre.java (janela de diálogo interativa)

```java
package view;

import java.awt.Desktop;
import java.awt.Font;
import java.awt.Toolkit;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.awt.event.MouseAdapter;
import java.awt.event.MouseEvent;
import java.net.URI;

import javax.swing.ImageIcon;
import javax.swing.JButton;
import javax.swing.JDialog;
import javax.swing.JLabel;
import javax.swing.SwingConstants;

import com.formdev.flatlaf.FlatDarkLaf;

/**
 * Janela de diálogo 'Sobre' com links e modo escuro.
 *
 * @author Gabriel Bispo
 */
public class Sobre extends JDialog {

    private static final long serialVersionUID = 1L;

    // Execução de teste isolada da janela Sobre
    public static void main(String[] args) {
        FlatDarkLaf.setup();                                   // tema escuro para os testes

        try {
            Sobre dialog = new Sobre();
            dialog.setDefaultCloseOperation(JDialog.DISPOSE_ON_CLOSE);
            dialog.setVisible(true);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    public Sobre() {
        setTitle("Sobre");
        setIconImage(Toolkit.getDefaultToolkit().getImage(Sobre.class.getResource("/img/sobre.png")));
        setBounds(100, 100, 270, 370);
        getContentPane().setLayout(null);

        // Título
        JLabel lblGBPDV = new JLabel("GB-PDV");
        lblGBPDV.setHorizontalAlignment(SwingConstants.CENTER);
        lblGBPDV.setFont(new Font("Arial", Font.BOLD, 15));
        lblGBPDV.setBounds(74, 11, 90, 24);
        getContentPane().add(lblGBPDV);

        // Descrição, autor e versão
        JLabel lblDescricao = new JLabel("Sistema para gestão de estoque e PDV");
        lblDescricao.setFont(new Font("Arial", Font.BOLD, 12));
        lblDescricao.setBounds(10, 46, 235, 14);
        getContentPane().add(lblDescricao);

        JLabel lblAutor = new JLabel("Autor: Gabriel Bispo");
        lblAutor.setFont(new Font("Arial", Font.BOLD, 12));
        lblAutor.setBounds(10, 71, 150, 14);
        getContentPane().add(lblAutor);

        JLabel lblVersao = new JLabel("Versão 1.0");
        lblVersao.setFont(new Font("Arial", Font.BOLD, 14));
        lblVersao.setBounds(10, 96, 100, 14);
        getContentPane().add(lblVersao);

        // Ícones de licença e repositório
        JLabel lblMit = new JLabel("");
        lblMit.setIcon(new ImageIcon(Sobre.class.getResource("/img/mit.png")));
        lblMit.setBounds(10, 174, 32, 39);
        getContentPane().add(lblMit);

        JLabel lblGithub = new JLabel("");
        lblGithub.setIcon(new ImageIcon(Sobre.class.getResource("/img/github.png")));
        lblGithub.setBounds(10, 225, 32, 32);
        getContentPane().add(lblGithub);

        // Hiperlink: o rótulo reage ao clique do mouse
        JLabel lblRepositorio = new JLabel("github.com/gabrieldasilvabispo");
        lblRepositorio.setFont(new Font("Tahoma", Font.PLAIN, 11));
        lblRepositorio.setBounds(50, 233, 150, 17);
        lblRepositorio.addMouseListener(new MouseAdapter() {
            @Override
            public void mouseClicked(MouseEvent e) {
                link("https://github.com/gabrieldasilvabispo");
            }
        });
        getContentPane().add(lblRepositorio);

        // Botão OK: fecha só esta janela
        JButton btnOK = new JButton("OK");
        btnOK.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                dispose();                                     // destrói só a janela Sobre
            }
        });
        btnOK.setBounds(85, 285, 89, 23);
        getContentPane().add(btnOK);

        setLocationRelativeTo(null);                           // centraliza na tela
    }

    /** Abre a URL no navegador padrão do SO. */
    private void link(String url) {
        Desktop desktop = Desktop.getDesktop();
        try {
            URI uri = new URI(url);                            // valida a sintaxe do endereço
            desktop.browse(uri);                               // pede ao SO que abra o navegador
        } catch (Exception e) {
            System.err.println("Erro ao abrir o navegador: " + e.getMessage());
        }
    }
}
```

#### Desmontando o Sobre

| Trecho | Função |
|---|---|
| `lblRepositorio.addMouseListener(new MouseAdapter() {...})` | Registra o clique do mouse no rótulo. `MouseAdapter` é uma implementação vazia de `MouseListener`: sobrescreve-se só o que interessa (`mouseClicked`) |
| `desktop.browse(uri)` | Pede ao SO que abra a URI na aplicação associada ao protocolo `https://` |
| `try-catch` | Obrigatório: `new URI(...)` pode lançar `URISyntaxException`, e `browse()` pode lançar `IOException` |
| `dispose()` | Libera a janela Sobre. A `Main` continua aberta |

> ⚠️ **O `DISPOSE_ON_CLOSE` está só no `main` de teste.** Quando a janela é aberta pelo botão da tela principal (`new Sobre().setVisible(true)`), o padrão é `HIDE_ON_CLOSE`: a janela some, mas não é destruída. Para corrigir, mova `setDefaultCloseOperation(JDialog.DISPOSE_ON_CLOSE);` para o construtor.

---

### Código — Main.java (botão Sobre e botão Fornecedores)

Trecho do construtor da `Main` que interessa a esta aula. O restante (painel lateral, rodapé e cabeçalho) segue a seção **Painel Lateral** acima.

```java
// Botão Fornecedores: abre o formulário modal
JButton btnFornecedores = new JButton("Fornecedores");
btnFornecedores.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {
        FrmFornecedor fornecedor = new FrmFornecedor();        // cria a janela
        fornecedor.setVisible(true);                           // exibe (modal)
    }
});
btnFornecedores.setToolTipText("Fornecedor");
btnFornecedores.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR));
panelLateral.add(btnFornecedores);

// Botão Sobre: abre a janela de diálogo
btnSobre = new JButton("Sobre");
btnSobre.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {
        Sobre sobre = new Sobre();                             // cria o JDialog
        sobre.setVisible(true);                                // exibe
    }
});
```

---

### Código — FrmFornecedor.java (versão inicial do formulário)

Esta versão monta a tela e tem o botão **Adicionar** ainda sem validação. As validações entram na seção seguinte.

```java
package view;

import java.awt.Font;
import java.awt.Toolkit;
import javax.swing.JDialog;
import javax.swing.JLabel;
import javax.swing.JTextField;

import com.formdev.flatlaf.FlatDarkLaf;

/**
 * Interface gráfica (formulário) para o cadastro de fornecedores.
 */
public class FrmFornecedor extends JDialog {

    private static final long serialVersionUID = 1L;

    // Campos declarados como atributos, para serem acessados pelos listeners
    private JTextField textID;
    private JTextField textNome;
    private JTextField textFone;
    private JTextField textEmail;
    private JTextField textSite;

    public static void main(String[] args) {
        FlatDarkLaf.setup();
        try {
            FrmFornecedor dialog = new FrmFornecedor();
            dialog.setDefaultCloseOperation(JDialog.DISPOSE_ON_CLOSE);
            dialog.setVisible(true);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    public FrmFornecedor() {
        setResizable(false);
        setTitle("Fornecedores");
        setIconImage(Toolkit.getDefaultToolkit().getImage(FrmFornecedor.class.getResource("/img/fornecedor.png")));
        setBounds(100, 100, 680, 480);
        getContentPane().setLayout(null);
        setLocationRelativeTo(null);

        // Campo ID (desabilitado: gerado pelo banco)
        JLabel lblID = new JLabel("ID");
        lblID.setEnabled(false);
        lblID.setFont(new Font("Arial", Font.BOLD, 14));
        lblID.setBounds(10, 11, 19, 17);
        getContentPane().add(lblID);

        textID = new JTextField();
        textID.setEnabled(false);
        textID.setBounds(29, 10, 96, 20);
        getContentPane().add(textID);

        // Campo Nome
        JLabel lblNome = new JLabel("Nome");
        lblNome.setFont(new Font("Arial", Font.BOLD, 14));
        lblNome.setBounds(10, 44, 48, 17);
        getContentPane().add(lblNome);

        textNome = new JTextField();
        textNome.setBounds(57, 43, 281, 20);
        getContentPane().add(textNome);

        // Campo Fone
        JLabel lblFone = new JLabel("Fone");
        lblFone.setFont(new Font("Arial", Font.BOLD, 14));
        lblFone.setBounds(10, 72, 48, 17);
        getContentPane().add(lblFone);

        textFone = new JTextField();
        textFone.setBounds(57, 71, 121, 20);
        getContentPane().add(textFone);

        // Campo Email
        JLabel lblEmail = new JLabel("Email");
        lblEmail.setFont(new Font("Arial", Font.BOLD, 14));
        lblEmail.setBounds(10, 103, 48, 17);
        getContentPane().add(lblEmail);

        textEmail = new JTextField();
        textEmail.setBounds(57, 102, 281, 20);
        getContentPane().add(textEmail);

        // Campo Site
        JLabel lblSite = new JLabel("Site");
        lblSite.setFont(new Font("Arial", Font.BOLD, 14));
        lblSite.setBounds(10, 138, 32, 17);
        getContentPane().add(lblSite);

        textSite = new JTextField();
        textSite.setBounds(57, 137, 281, 20);
        getContentPane().add(textSite);
    }
}
```

---

### Código — Fornecedor.java (JavaBean do pacote model)

```java
package model;

/**
 * JavaBean que representa a tabela 'fornecedores' em memória.
 *
 * @author Gabriel Bispo
 */
public class Fornecedor {

    // Atributos privados, com os mesmos nomes das colunas do MySQL
    private int idFornecedor;
    private String nome;
    private String fone;
    private String email;
    private String site;

    // --- GETTERS E SETTERS ---

    public int getIdFornecedor() { return idFornecedor; }
    public void setIdFornecedor(int idFornecedor) { this.idFornecedor = idFornecedor; }

    public String getNome() { return nome; }
    public void setNome(String nome) { this.nome = nome; }

    public String getFone() { return fone; }
    public void setFone(String fone) { this.fone = fone; }

    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }

    public String getSite() { return site; }
    public void setSite(String site) { this.site = site; }
}
```

#### Desmontando o Model

| Parte | Função |
|---|---|
| Atributos `private` | Só a própria classe acessa diretamente (encapsulamento, visto na seção de POO) |
| Getters/Setters | Único caminho de leitura e escrita. Permitem validar no futuro, sem mudar quem usa a classe |
| Nomes iguais às colunas | Facilitam o mapeamento entre o objeto e a tabela (`nome` ↔ `nome`, `fone` ↔ `fone`) |

---

### Passo a passo — pacote model e formulário

```
1. Package Explorer → botão direito em src → New → Package → "model"
2. Botão direito no pacote model → New → Class → "Fornecedor"
3. Declarar os atributos privados com os nomes das colunas
4. Botão direito no editor → Source → Generate Getters and Setters
5. No Main: vincular o botão Fornecedores ao FrmFornecedor (ActionListener)
6. Na Sobre: vincular o rótulo do GitHub ao evento de mouse
   (botão direito → Add event handler → mouse → mouseClicked)
```

---

### Erros comuns

| Erro | Causa / correção |
|---|---|
| `public class frmFornecedor` | Classes começam com **letra maiúscula** (PascalCase). Correto: `public class FrmFornecedor extends JDialog` |
| `Desktop.getDesktop().browse()` sem `try-catch` | Erro de compilação: `browse()` lança exceções checadas (`IOException`, `URISyntaxException`) |
| Janela "Sobre" fica aberta atrás da `Main` | Falta `setModal(true)` (ver seção **Painel Lateral**) |

---

### Referência rápida — eventos, Desktop e Model

| Tarefa | Código |
|---|---|
| Abrir URL no navegador | `Desktop.getDesktop().browse(new URI("https://github.com/gabrieldasilvabispo"));` |
| Fechar só a janela atual | `dispose();` |
| Evento de botão | `btn.addActionListener(new ActionListener() { ... });` |
| Evento de clique em rótulo | `lbl.addMouseListener(new MouseAdapter() { ... });` |
| Desabilitar campo de chave | `textID.setEnabled(false);` |

| Conceito | Função |
|---|---|
| `ActionListener` | Ouve cliques em botões |
| `MouseAdapter` | Ouve eventos de mouse em qualquer componente |
| `Desktop` | Acessa programas do SO (navegador, e-mail) |
| `dispose()` | Fecha só a janela atual |
| JavaBean / DTO | Classe que só transporta dados entre camadas |

---

## Validação de Campos (PlainDocument), Camada Controller (CRUD) e Inserção de Dados via JDBC (Projeto GB-PDV)

### Ideia principal

Esta aula fez a arquitetura do GB-PDV funcionar de ponta a ponta:

| Frente | O que foi feito |
|---|---|
| **Validação na digitação** | Classe `Validador`, que estende `PlainDocument`: limita o tamanho e o tipo de dado de cada `JTextField` |
| **Camada Controller** | Classe `FornecedorController` (pacote `controller`), com o método `adicionar()` |
| **Inserção no banco** | `PreparedStatement` com `?` para gravar o fornecedor (**Create** do CRUD) |
| **Validação de campos obrigatórios** | `isBlank()` e `requestFocus()` antes de salvar |
| **Janela modal** | `setModal(true)` bloqueia a `Main` enquanto o cadastro está aberto |
| **UX** | Cursor de mãozinha (`HAND_CURSOR`) e dicas (`setToolTipText`) nos botões |

> 💡 **Por que validar duas vezes?** A validação na digitação (`Validador`) impede que caracteres inválidos entrem no campo. A validação ao clicar (`isBlank()`) impede que um campo obrigatório fique vazio. Uma não substitui a outra.

---

### Validação na digitação — `PlainDocument`

Um `JTextField` aceita quantos caracteres o usuário digitar. Se a coluna `fone` aceita 20 caracteres e o usuário digita 25, o banco rejeita a gravação (*Data too long*).

Para impedir isso antes, usa-se o `PlainDocument`, que intercepta cada caractere **antes** de ele aparecer na tela.

> 💡 **Analogia da catraca:** o `PlainDocument` é uma catraca com contador na entrada de um evento. Se o limite de pessoas for atingido, ou se o visitante não tiver o tipo de ingresso correto (letras num campo de números), a catraca simplesmente não gira.

### A arquitetura MVC em ação

```
+---------------------+           +---------------------+           +--------------------------+
|     CAMADA VIEW     |  (Objeto) |    CAMADA MODEL     |  (Objeto) |    CAMADA CONTROLLER     |
|   (FrmFornecedor)   | --------> |    (Fornecedor)     | --------> |  (FornecedorController)  |
|  [Interface Visual] |           | [Transporte Dados]  |           |   [Regra de Negócio/SQL] |
+---------------------+           +---------------------+           +--------------------------+
                                                                                |
                                                                                | (PreparedStatement)
                                                                                v
                                                                  +--------------------------+
                                                                  |     BANCO DE DADOS       |
                                                                  |     (MySQL - gbpdv)      |
                                                                  +--------------------------+
```

| Camada | Responsabilidade |
|---|---|
| **View** (`FrmFornecedor`) | Captura os dados, valida os obrigatórios e monta o objeto `Fornecedor` |
| **Model** (`Fornecedor`) | Carrega os dados, com *getters* e *setters* |
| **Controller** (`FornecedorController`) | Recebe o Model, abre a conexão, monta o SQL com `?` e executa |

---

### Segurança com `PreparedStatement`

Em vez de concatenar texto no SQL (`"... VALUES ('" + nome + "')"`), usa-se `?` como curinga:

> 💡 **Analogia dos envelopes numerados:** o SQL com `?` é uma carta com envelopes lacrados (?1, ?2, ?3, ?4). O banco compila o comando primeiro e só depois recebe o conteúdo dos envelopes. Assim, texto digitado pelo usuário nunca é interpretado como comando SQL (prevenção de **SQL Injection**).

---

### Conceitos fundamentais

| Conceito | O que faz |
|---|---|
| `insertString(int ofs, String str, AttributeSet a)` | Chamado sempre que um caractere é inserido. Com `super.insertString(...)` o texto é aceito; com `return` antecipado, é descartado |
| `str.matches("[0-9]+")` | Expressão regular: só dígitos de 0 a 9 |
| `novoTexto.matches("[0-9]*([,.][0-9]*)?")` | Só números com no máximo um separador decimal (ponto ou vírgula) |
| `text.getText().isBlank()` | Verdadeiro se o campo está vazio ou só com espaços (Java 11+) |
| `text.requestFocus()` | Coloca o cursor no campo com problema |
| `setModal(true)` | A janela assume o controle: a `Main` não recebe cliques até o diálogo fechar |

---

### Código — Validador.java

```java
package utils;

import javax.swing.text.AttributeSet;
import javax.swing.text.BadLocationException;
import javax.swing.text.PlainDocument;

/**
 * Limita o tamanho e o tipo de dado digitado em um JTextField.
 *
 * @author Gabriel Bispo
 */
public class Validador extends PlainDocument {

    private static final long serialVersionUID = 1L;
    private int limite;
    private String tipo;

    /** Limite de caracteres, com tipo "texto". */
    public Validador(int limite) {
        super();
        this.limite = limite;
        this.tipo = "texto";
    }

    /**
     * @param limite quantidade máxima de caracteres
     * @param tipo "texto", "inteiro" ou "decimal"
     */
    public Validador(int limite, String tipo) {
        super();
        this.limite = limite;
        this.tipo = tipo;
    }

    @Override
    public void insertString(int ofs, String str, AttributeSet a) throws BadLocationException {
        if (str == null) {
            return;                                            // nada a inserir
        }

        if (getLength() + str.length() > limite) {
            return;                                            // passou do limite: descarta
        }

        if (tipo.equals("texto")) {
            super.insertString(ofs, str, a);                   // aceita qualquer caractere

        } else if (tipo.equals("inteiro")) {
            if (str.matches("[0-9]+")) {                       // só dígitos (sem sinal negativo)
                super.insertString(ofs, str, a);
            }

        } else if (tipo.equals("decimal")) {
            // Monta como o texto ficaria depois da inserção, para validar o conjunto
            String textoAtual = getText(0, getLength());
            String novoTexto = textoAtual.substring(0, ofs) + str + textoAtual.substring(ofs);

            if (novoTexto.matches("[0-9]*([,.][0-9]*)?")) {    // dígitos + no máximo um separador
                super.insertString(ofs, str, a);
            }
        }
    }
}
```

#### Desmontando o Validador

| Trecho | Função |
|---|---|
| `getLength() + str.length() > limite` | Calcula o tamanho **depois** da inserção e descarta se passar do limite |
| `tipo.equals("inteiro")` | Usa `equals`, e não `==`, para comparar texto |
| `novoTexto = ... substring ...` | No tipo `decimal`, valida o texto **final** e não só o caractere novo, porque o separador pode aparecer em qualquer posição |
| Sem `else` final | Um tipo não reconhecido não insere nada (bloqueio seguro) |

---

### Código — FornecedorController.java (CRUD: Create)

```java
package controller;

import java.sql.Connection;
import java.sql.PreparedStatement;

import database.Database;
import model.Fornecedor;

/**
 * Regras de negócio e acesso ao banco para fornecedores.
 *
 * @author Gabriel Bispo
 */
public class FornecedorController {

    private Database database = new Database();

    /**
     * Insere um fornecedor na tabela 'fornecedores'.
     * @param fornecedor Model já preenchido pela View
     */
    public void adicionar(Fornecedor fornecedor) {
        String sql = """
            INSERT INTO fornecedores (nome, fone, email, site) VALUES (?, ?, ?, ?)
            """;                                               // 4 curingas, na ordem das colunas

        try {
            Connection con = database.conectar();
            PreparedStatement stmt = con.prepareStatement(sql);

            stmt.setString(1, fornecedor.getNome());           // 1º "?" -> nome
            stmt.setString(2, fornecedor.getFone());           // 2º "?" -> fone
            stmt.setString(3, fornecedor.getEmail());          // 3º "?" -> email
            stmt.setString(4, fornecedor.getSite());           // 4º "?" -> site

            stmt.executeUpdate();                              // executa o INSERT

            stmt.close();
            con.close();

        } catch (Exception e) {
            System.err.println("Erro ao adicionar fornecedor no banco: " + e.getMessage());
            e.printStackTrace();                               // mostra o erro real no console
        }
    }
}
```

> ⚠️ **Tratamento de erro:** no rascunho original o `catch` trazia `System.out.println(2);`, o que esconde a falha. Use sempre `e.printStackTrace()` ou `System.err.println(...)` para ver a mensagem real do SQL.

---

### Código — FrmFornecedor.java (validações e botão Adicionar)

Os trechos novos, dentro do construtor. O restante da tela segue a seção anterior.

```java
// Limites de digitação em cada campo
textNome.setDocument(new Validador(50, "texto"));              // máx. 50 caracteres
textFone.setDocument(new Validador(20));                       // máx. 20 caracteres
textEmail.setDocument(new Validador(50));                      // máx. 50 caracteres

// Botão Adicionar (CRUD Create)
btnAdicionar = new JButton("");
btnAdicionar.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {
        if (textNome.getText().isBlank()) {                    // nome obrigatório
            JOptionPane.showMessageDialog(null, "Preencha o nome do fornecedor.");
            textNome.requestFocus();                           // cursor no campo Nome
        } else if (textFone.getText().isBlank()) {             // fone obrigatório
            JOptionPane.showMessageDialog(null, "Preencha o telefone do fornecedor.");
            textFone.requestFocus();                           // cursor no campo Fone
        } else {
            fornecedor.setNome(textNome.getText());            // tela -> model
            fornecedor.setFone(textFone.getText());
            fornecedor.setEmail(textEmail.getText());
            fornecedor.setSite(textSite.getText());

            controller.adicionar(fornecedor);                  // model -> controller -> banco
            JOptionPane.showMessageDialog(null, "Fornecedor adicionado com sucesso.");
        }
    }
});
btnAdicionar.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR));
btnAdicionar.setToolTipText("Adicionar");
btnAdicionar.setIcon(new ImageIcon(FrmFornecedor.class.getResource("/img/adicionar.png")));
btnAdicionar.setBounds(29, 338, 89, 73);
getContentPane().add(btnAdicionar);
```

#### Desmontando o botão Adicionar

| Trecho | Função |
|---|---|
| `isBlank()` | Impede salvar campo vazio ou só com espaços |
| `requestFocus()` | Leva o cursor ao campo que precisa de correção |
| `fornecedor.setNome(...)` | Copia o conteúdo da tela para o Model |
| `controller.adicionar(fornecedor)` | Chama a camada de banco com o Model preenchido |
| `JOptionPane.showMessageDialog(...)` | Confirma a operação ao usuário |

---

### Passo a passo — teste de inserção

```
1. Executar Main.java (Ctrl + F11) e clicar em "Fornecedores"
2. Tentar clicar na Main atrás: a janela modal deve bloquear o clique
3. Digitar um nome com mais de 50 caracteres: o 51º não aparece
4. Preencher nome, fone, e-mail e site, e clicar em Adicionar
5. Confirmar a mensagem "Fornecedor adicionado com sucesso."
6. No MySQL Workbench, executar:
```

```sql
USE gbpdv;
SELECT * FROM fornecedores;
```

**Resultado esperado:** o fornecedor aparece, com `idFornecedor` gerado automaticamente.

---

### Tabelas comparativas

#### Tipos de validação do `Validador`

| Tipo | Expressão regular | Comportamento |
|---|---|---|
| `"texto"` | (sem filtro de tipo) | Letras, números, símbolos e acentos, até o limite |
| `"inteiro"` | `"[0-9]+"` | Só dígitos. Rejeita letras, espaços e sinal de menos |
| `"decimal"` | `"[0-9]*([,.][0-9]*)?"` | Dígitos e no máximo um ponto ou vírgula |

#### `executeUpdate()` vs `executeQuery()`

| Método | Comandos SQL | Retorno |
|---|---|---|
| `executeUpdate()` | `INSERT`, `UPDATE`, `DELETE` | `int` com a quantidade de linhas alteradas |
| `executeQuery()` | `SELECT` | `ResultSet` com os dados consultados |

---

### Erros comuns e cuidados

#### Índice de parâmetro começando em 0

```java
// ❌ Dispara exceção: parâmetros do JDBC começam em 1
stmt.setString(0, fornecedor.getNome());

// ✅ Primeiro "?" da query
stmt.setString(1, fornecedor.getNome());
```

#### Extensão de imagem errada

Se o arquivo é `adicionar.png` e o código carrega `adicionar.jpg`, o `getResource()` devolve `null` e o botão fica sem ícone. Confira a extensão exata na pasta `img`.

---

### Aprofundamento — limpar os campos depois de salvar

Depois de salvar, é boa prática limpar a tela para o próximo cadastro:

```java
void limparCampos() {
    textID.setText("");
    textNome.setText("");
    textFone.setText("");
    textEmail.setText("");
    textSite.setText("");
    textNome.requestFocus();                                   // cursor no campo Nome
}

// Dentro da ação do botão Adicionar, depois de gravar:
controller.adicionar(fornecedor);
JOptionPane.showMessageDialog(null, "Fornecedor adicionado com sucesso.");
limparCampos();
```

---

### Referência rápida

```java
// Inserção via JDBC
String sql = "INSERT INTO tabela (c1, c2) VALUES (?, ?)";
PreparedStatement stmt = con.prepareStatement(sql);
stmt.setString(1, model.getCampo1());
stmt.setString(2, model.getCampo2());
stmt.executeUpdate();
stmt.close();

// Validação no JTextField
textCampo.setDocument(new Validador(50, "texto"));
textCampo.setDocument(new Validador(10, "inteiro"));
```

| Conceito | Função |
|---|---|
| `PlainDocument` | Base para validar a digitação em `JTextField` |
| `PreparedStatement` + `?` | Grava dados sem risco de SQL Injection |
| `setString(1, ...)` | Índices de parâmetro começam em 1 |
| `executeUpdate()` | Executa `INSERT`, `UPDATE` e `DELETE` |
| `isBlank()` | Campo vazio ou só com espaços |
| `setModal(true)` | Bloqueia as outras janelas enquanto o diálogo está aberto |

---

## Operações CRUD: Pesquisa (Read), Edição (Update) e Limpeza de Formulário em Java Swing (Projeto GB-PDV)

### Ideia principal

Esta aula completou os métodos **Read** (busca) e **Update** (edição) do CRUD de fornecedores:

| Função | O que faz |
|---|---|
| `limparCampos()` | Zera os campos e reabilita o botão **Adicionar** (volta ao modo Inserção) |
| `buscar(nome)` | Consulta com `LIKE`, lê o resultado com `ResultSet` e preenche a tela |
| `setDefaultButton` | Associa a tecla **Enter** ao botão **Buscar** |
| `editarFornecedor()` | Executa o `UPDATE` filtrado pela chave primária (`idFornecedor`) |

---

### Estados do formulário: Inserção x Edição

| Modo | `textID` | `btnAdicionar` | O que o operador faz |
|---|---|---|---|
| **Inserção** | Vazio | Habilitado | Digita os dados e clica em **Adicionar** |
| **Edição** | Preenchido com o código | **Desabilitado** | Altera os dados e clica em **Editar**, ou **Limpar** para voltar |

```
            +--------------------------+
            |  Formulário inicializado |
            |  (Adicionar habilitado)  |
            +--------------------------+
                         |
        +----------------+----------------+
        |                                 |
  [Clique em Buscar]                [Clique em Limpar]
        |                                 |
        v                                 v
+-----------------------+         +---------------------+
| Fornecedor encontrado |         | Campos resetados    |
| (Adicionar DESABILITADO)        | (Adicionar HABILITADO)
+-----------------------+         +---------------------+
```

---

### Pesquisa parcial com `LIKE` e `%`

O SQL usa `LIKE ?`, e o Java coloca `%` nas duas pontas do texto. Assim, pesquisar "Tatuapé" encontra "Distribuidora Senac Tatuapé Ltda".

| Padrão | Significado |
|---|---|
| `'Senac%'` | Começa com "Senac" |
| `'%Senac'` | Termina com "Senac" |
| `'%Senac%'` | Contém "Senac" em qualquer posição (usado no projeto) |

### `ResultSet`: a tabela temporária de resultados

O `executeQuery()` devolve um `ResultSet`. O ponteiro começa **antes** da primeira linha, e `rs.next()` o avança:

| Retorno de `rs.next()` | Significado |
|---|---|
| `true` | Há um registro: leia com `rs.getInt()` e `rs.getString()` |
| `false` | A consulta não retornou nada |

> 💡 **Analogia do bibliotecário:** o `ResultSet` é a pilha de fichas trazida depois da pesquisa. O ponteiro começa antes da primeira ficha, e `rs.next()` pega a próxima. Pilha vazia responde `false`.

---

### Conceitos fundamentais

| Conceito | O que faz |
|---|---|
| `getRootPane().setDefaultButton(btn)` | Enter em qualquer campo do `JDialog` aciona esse botão |
| `UPDATE ... WHERE idFornecedor = ?` | O `WHERE` é obrigatório: sem ele, todos os registros são alterados |
| `String.valueOf(int)` | Converte o ID numérico em `String` para o `JTextField` |
| `Integer.parseInt(String)` | Converte o ID da tela de volta para `int` |
| `stmt.setInt(5, ...)` | Parâmetro numérico do `WHERE` |
| `rs.close()` | Ordem de fechamento: `rs`, depois `stmt`, depois `con` |

---

### Código — FornecedorController.java (Read e Update)

Os métodos `adicionar()` e `buscar()`/`editarFornecedor()` completos. Os imports e a classe seguem o padrão da seção anterior.

```java
/**
 * Pesquisa fornecedores pelo nome (busca parcial).
 * @return o primeiro fornecedor encontrado, ou null
 */
public Fornecedor buscar(String nome) {
    String sql = """
        SELECT idFornecedor, nome, fone, email, site
        FROM fornecedores
        WHERE nome LIKE ?
        """;

    Fornecedor fornecedor = null;                              // começa como "não encontrado"

    try {
        Connection con = database.conectar();
        PreparedStatement stmt = con.prepareStatement(sql);

        stmt.setString(1, "%" + nome + "%");                   // "Senac" vira "%Senac%"

        ResultSet rs = stmt.executeQuery();                    // executa o SELECT

        if (rs.next()) {                                       // avança para a 1ª linha; false se vazio
            fornecedor = new Fornecedor();
            fornecedor.setIdFornecedor(rs.getInt("idFornecedor"));   // coluna inteira
            fornecedor.setNome(rs.getString("nome"));                // coluna de texto
            fornecedor.setFone(rs.getString("fone"));
            fornecedor.setEmail(rs.getString("email"));
            fornecedor.setSite(rs.getString("site"));
        }

        rs.close();                                            // 1º fecha o ResultSet
        stmt.close();                                          // 2º fecha o comando
        con.close();                                           // 3º fecha a conexão

        return fornecedor;

    } catch (Exception e) {
        System.err.println("Erro ao buscar fornecedor: " + e.getMessage());
        e.printStackTrace();
        return null;                                           // erro conta como "não encontrado"
    }
}

/**
 * Atualiza os dados de um fornecedor existente, identificado pelo ID.
 */
public void editarFornecedor(Fornecedor fornecedor) {
    String sql = """
        UPDATE fornecedores
        SET nome = ?, fone = ?, email = ?, site = ?
        WHERE idFornecedor = ?
        """;                                                   // WHERE limita a UM registro

    try {
        Connection con = database.conectar();
        PreparedStatement stmt = con.prepareStatement(sql);

        stmt.setString(1, fornecedor.getNome());               // 1º "?" -> nome
        stmt.setString(2, fornecedor.getFone());               // 2º "?" -> fone
        stmt.setString(3, fornecedor.getEmail());              // 3º "?" -> email
        stmt.setString(4, fornecedor.getSite());               // 4º "?" -> site
        stmt.setInt(5, fornecedor.getIdFornecedor());          // 5º "?" -> id do WHERE

        stmt.executeUpdate();

        stmt.close();
        con.close();

    } catch (Exception e) {
        System.err.println("Erro ao editar fornecedor: " + e.getMessage());
        e.printStackTrace();
    }
}
```

#### Desmontando o Controller

| Linha | Função |
|---|---|
| `"%" + nome + "%"` | A busca parcial nasce no **valor** do parâmetro, e não no SQL |
| `executeQuery()` | Método do `SELECT`. Devolve `ResultSet` |
| `if (rs.next())` | Avança o ponteiro **e** responde se há linha. Sem essa chamada, `rs.getInt()` falha |
| `rs.getInt("idFornecedor")` | Lê pelo nome da coluna. O método precisa combinar com o tipo da coluna |
| `stmt.setInt(5, ...)` | O último `?` pertence ao `WHERE`. Garante que só o fornecedor escolhido seja alterado |

| Índice | Campo | Posição no SQL |
|---|---|---|
| 1 | `nome` | `SET nome = ?` |
| 2 | `fone` | `fone = ?` |
| 3 | `email` | `email = ?` |
| 4 | `site` | `site = ?` |
| 5 | `idFornecedor` | `WHERE idFornecedor = ?` |

---

### Código — FrmFornecedor.java (botões Buscar, Editar e Limpar)

```java
// Campos de texto de comprimento limitado
textNome.setDocument(new Validador(50, "texto"));
textFone.setDocument(new Validador(20));
textEmail.setDocument(new Validador(50));

// --- BOTÃO BUSCAR (Read) ---
btnBuscar = new JButton("Buscar");
btnBuscar.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {
        if (textNome.getText().isBlank()) {
            JOptionPane.showMessageDialog(null, "Informe o nome do fornecedor");
            textNome.requestFocus();
        } else {
            Fornecedor f = controller.buscar(textNome.getText());

            if (f != null) {                                   // encontrou
                textID.setText(String.valueOf(f.getIdFornecedor()));   // int -> String
                textNome.setText(f.getNome());
                textFone.setText(f.getFone());
                textEmail.setText(f.getEmail());
                textSite.setText(f.getSite());
                btnAdicionar.setEnabled(false);                // entra no modo Edição
            } else {                                           // não encontrou
                JOptionPane.showMessageDialog(null, "Fornecedor não cadastrado");
                limparCampos();                                // volta ao modo Inserção
            }
        }
    }
});
getRootPane().setDefaultButton(btnBuscar);                     // Enter aciona o Buscar
btnBuscar.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR));
btnBuscar.setIcon(new ImageIcon(FrmFornecedor.class.getResource("/img/buscar.png")));
btnBuscar.setBounds(350, 37, 126, 33);
getContentPane().add(btnBuscar);

// --- BOTÃO EDITAR (Update) ---
btnEditar = new JButton("");
btnEditar.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {
        if (textNome.getText().isBlank()) {
            JOptionPane.showMessageDialog(null, "Preencha o nome do fornecedor");
            textNome.requestFocus();
        } else if (textFone.getText().isBlank()) {
            JOptionPane.showMessageDialog(null, "Preencha o telefone do fornecedor");
            textFone.requestFocus();
        } else if (textEmail.getText().isBlank()) {
            JOptionPane.showMessageDialog(null, "Preencha o email do fornecedor");
            textEmail.requestFocus();
        } else if (textSite.getText().isBlank()) {
            JOptionPane.showMessageDialog(null, "Preencha o site do fornecedor");
            textSite.requestFocus();
        } else {
            fornecedor.setIdFornecedor(Integer.parseInt(textID.getText()));   // String -> int
            fornecedor.setNome(textNome.getText());
            fornecedor.setFone(textFone.getText());
            fornecedor.setEmail(textEmail.getText());
            fornecedor.setSite(textSite.getText());

            controller.editarFornecedor(fornecedor);
            JOptionPane.showMessageDialog(null, "Dados do fornecedor alterados com sucesso.");
            limparCampos();                                    // volta ao modo Inserção
        }
    }
});
btnEditar.setIcon(new ImageIcon(FrmFornecedor.class.getResource("/img/editar.png")));
btnEditar.setBounds(135, 338, 89, 73);
getContentPane().add(btnEditar);

// --- BOTÃO LIMPAR ---
btnLimpar = new JButton("");
btnLimpar.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {
        limparCampos();
    }
});
btnLimpar.setIcon(new ImageIcon(FrmFornecedor.class.getResource("/img/limpar.png")));
btnLimpar.setBounds(241, 338, 89, 73);
getContentPane().add(btnLimpar);

/** Apaga os campos e volta ao modo Inserção. */
void limparCampos() {
    textID.setText(null);
    textNome.setText(null);
    textFone.setText(null);
    textEmail.setText(null);
    textSite.setText(null);
    btnAdicionar.setEnabled(true);                             // reabilita o Adicionar
    textNome.requestFocus();
}
```

#### Desmontando os trechos da View

| Trecho | Função |
|---|---|
| `getRootPane().setDefaultButton(btnBuscar)` | Enter, em qualquer campo, dispara a busca |
| `btnAdicionar.setEnabled(false)` | Bloqueia a inclusão de um registro que já existe |
| `Integer.parseInt(textID.getText())` | Converte o ID exibido de volta para `int` antes do `UPDATE` |
| `limparCampos()` depois de buscar sem sucesso | Evita deixar o Adicionar desabilitado sem fornecedor carregado |
| `textNome.setText(null)` | Equivale a `setText("")` |

---

### Passo a passo — testar busca, edição e limpeza

```
1. Executar Main.java e abrir "Fornecedores"
2. Digitar parte do nome de um fornecedor cadastrado e apertar Enter
3. Conferir: ID, fone, e-mail e site foram preenchidos; Adicionar ficou cinza
4. Alterar o telefone e clicar em Editar
5. Confirmar a mensagem; os campos são limpos e Adicionar volta a ficar ativo
6. No MySQL Workbench:
```

```sql
USE gbpdv;
SELECT * FROM fornecedores;
```

---

### Tabelas comparativas

#### CRUD implementado até aqui

| Operação | Método do Controller | Comando SQL | Método JDBC | Ação na View |
|---|---|---|---|---|
| **Create** | `adicionar(fornecedor)` | `INSERT INTO ...` | `executeUpdate()` | Botão Adicionar |
| **Read** | `buscar(nome)` | `SELECT ... WHERE nome LIKE ?` | `executeQuery()` | Botão Buscar / Enter |
| **Update** | `editarFornecedor(fornecedor)` | `UPDATE ... WHERE idFornecedor = ?` | `executeUpdate()` | Botão Editar |

#### Estado da tela conforme a busca

| Estado | `textID` | `btnAdicionar` |
|---|---|---|
| Inicial / após limpar | Vazio | Habilitado |
| Após busca com sucesso | Preenchido | Desabilitado |

---

### Erros comuns e cuidados

#### `UPDATE` sem `WHERE`

```sql
-- PERIGO: altera TODOS os fornecedores da tabela
UPDATE fornecedores SET nome = 'Empresa X', fone = '11 0000-0000';

-- CORRETO: altera só o fornecedor selecionado
UPDATE fornecedores SET nome = ?, fone = ? WHERE idFornecedor = ?;
```

#### `NumberFormatException` ao editar sem buscar

Se o usuário clica em **Editar** sem ter buscado antes, `textID` está vazio e `Integer.parseInt("")` lança `NumberFormatException`. A seção seguinte já resolve isso no botão Excluir, e o mesmo teste deve ser aplicado ao Editar:

```java
if (textID.getText().isBlank()) {                              // nenhum fornecedor carregado
    JOptionPane.showMessageDialog(null, "Busque um fornecedor antes de editar.");
    textNome.requestFocus();
    return;                                                    // não chega ao parseInt
}
```

> ⚠️ **Inconsistência entre Adicionar e Editar:** no Adicionar, só nome e fone são obrigatórios. No Editar, e-mail e site também viram obrigatórios. Se a regra deve ser a mesma, escolha uma e aplique nos dois botões.

#### Extensões de imagem padronizadas

Mantenha `adicionar.png`, `buscar.png`, `editar.png` e `limpar.png`. Misturar `.jpg` e `.png` faz o `getResource()` não encontrar o arquivo.

---

### Aprofundamento — busca com vários resultados

O `LIKE` pode devolver mais de um fornecedor ("Distribuidora A" e "Distribuidora B", por exemplo). Como o código usa `if (rs.next())`, **só o primeiro** é lido. Quando a busca precisar mostrar vários, o caminho é usar `while (rs.next())` e exibir uma lista (`JTable`) para o operador escolher.

---

### Referência rápida

```java
// Busca parcial
String sql = "SELECT * FROM fornecedores WHERE nome LIKE ?";
stmt.setString(1, "%" + nome + "%");
ResultSet rs = stmt.executeQuery();
if (rs.next()) { /* carrega os dados */ }

// Alteração por ID
String sql = "UPDATE fornecedores SET nome=?, fone=?, email=?, site=? WHERE idFornecedor=?";
stmt.setInt(5, f.getIdFornecedor());
stmt.executeUpdate();
```

| Conceito | Função |
|---|---|
| `LIKE ?` + `%` | Busca parcial |
| `executeQuery()` | Executa `SELECT`, devolve `ResultSet` |
| `rs.next()` | Avança e informa se há linha |
| `setDefaultButton` | Enter aciona um botão |
| `UPDATE ... WHERE` | Altera um registro pela chave |
| `setEnabled(false)` | Bloqueia um botão em um determinado modo |

---

## Conclusão do CRUD: Exclusão de Registros (Delete) com Confirmação Visual em Java Swing (Projeto GB-PDV)

### Ideia principal

Esta aula fechou o ciclo **CRUD** (*Create, Read, Update, Delete*) do cadastro de fornecedores com a **exclusão**:

| Item | O que foi feito |
|---|---|
| **`btnExcluir`** | Botão em `FrmFornecedor`, com caixa de confirmação (`JOptionPane.showConfirmDialog()`) |
| **`excluir(int idFornecedor)`** | Método do `FornecedorController` que executa o `DELETE` com `PreparedStatement` |
| **Teste de ponta a ponta** | View → Controller → banco: busca, confirmação, limpeza da tela e conferência no Workbench |

---

### Por que confirmar antes de excluir

A exclusão física é **irreversível**. Por isso o `DELETE` nunca roda direto no clique: o sistema pergunta, e só envia o comando se o usuário escolher **Sim** (`YES_OPTION`).

> 💡 **Analogia da lixeira:** ao apertar Delete num arquivo importante, o sistema pergunta "Tem certeza?". O `JOptionPane.showConfirmDialog` faz esse papel.

```
              [Clique em Excluir]
                      |
       textID ou textNome vazio?
          /                    \
        SIM                    NAO
         |                      |
   Avisa e para          showConfirmDialog
                                 |
                      +----------+----------+
                      |                     |
                  [ SIM ]           [ NÃO / X ]
                      |                     |
             controller.excluir()    Nada acontece
             limparCampos()          (nenhum SQL enviado)
             Mensagem de sucesso
```

---

### Conceitos fundamentais

| Conceito | O que faz |
|---|---|
| `JOptionPane.showConfirmDialog(...)` | Mostra um pop-up de decisão e **devolve um `int`** com a escolha |
| `JOptionPane.YES_NO_OPTION` | Mostra os botões Sim e Não |
| `JOptionPane.QUESTION_MESSAGE` | Ícone de interrogação |
| `JOptionPane.YES_OPTION` | Valor que representa o clique em **Sim**. É com ele que se compara |
| `DELETE FROM ... WHERE` | Remove linhas. O `WHERE` pela chave primária garante que apenas um registro seja apagado |
| Exclusão pela chave primária | Usa o **ID**, e não o nome, para apagar exatamente o registro carregado na tela |

---

### Código — FornecedorController.java (método excluir)

Os métodos do Controller já vistos (`adicionar`, `buscar` e `editarFornecedor`) continuam como estão. O método novo é este:

```java
/**
 * Exclui o fornecedor com o ID informado.
 * @param idFornecedor chave primária do registro a remover
 */
public void excluir(int idFornecedor) {
    String sql = """
        DELETE FROM fornecedores
        WHERE idFornecedor = ?
        """;                                                   // apaga só a linha com esse ID

    try {
        Connection con = database.conectar();
        PreparedStatement stmt = con.prepareStatement(sql);

        stmt.setInt(1, idFornecedor);                          // 1º "?" -> chave primária

        stmt.executeUpdate();                                  // executa o DELETE

        stmt.close();
        con.close();

    } catch (Exception e) {
        System.err.println("Erro ao excluir fornecedor: " + e.getMessage());
        e.printStackTrace();
    }
}
```

#### Por que recebe só um `int`

Para apagar, o banco precisa saber **quem** apagar, e isso é a chave primária. Receber o objeto `Fornecedor` inteiro seria desnecessário e enviaria dados que não serão usados.

---

### Código — FrmFornecedor.java (botão Excluir e botão Limpar)

```java
// --- BOTÃO EXCLUIR (Delete) ---
btnExcluir = new JButton("");
btnExcluir.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {
        // Só prossegue se houver fornecedor carregado (nome e ID preenchidos)
        if (textNome.getText().isBlank() || textID.getText().isBlank()) {
            JOptionPane.showMessageDialog(null, "Selecione ou busque um fornecedor para excluir.");
            textNome.requestFocus();
        } else {
            int idFornecedor = Integer.parseInt(textID.getText());

            // Pergunta Sim/Não e guarda a escolha
            int resposta = JOptionPane.showConfirmDialog(
                null,                                          // sem janela "pai" fixa
                "Deseja realmente excluir este fornecedor?",   // pergunta
                "Atenção!",                                    // título do pop-up
                JOptionPane.YES_NO_OPTION,                     // botões Sim e Não
                JOptionPane.QUESTION_MESSAGE                   // ícone de interrogação
            );

            // Só exclui se o usuário clicou em Sim
            if (resposta == JOptionPane.YES_OPTION) {
                controller.excluir(idFornecedor);              // DELETE no banco
                limparCampos();                                // tela limpa antes da mensagem
                JOptionPane.showMessageDialog(null, "Fornecedor excluído com sucesso.");
            }
        }
    }
});
btnExcluir.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR));
btnExcluir.setToolTipText("Excluir");
btnExcluir.setIcon(new ImageIcon(FrmFornecedor.class.getResource("/img/excluir.png")));
btnExcluir.setBounds(241, 338, 89, 73);                        // ocupa a posição do antigo Limpar
getContentPane().add(btnExcluir);

// --- BOTÃO LIMPAR (deslocado para a direita) ---
btnLimpar.setBounds(347, 338, 89, 73);                         // antes estava em x = 241
```

#### Desmontando a exclusão

| Trecho | Função |
|---|---|
| `isBlank() \|\| isBlank()` | O `\|\|` (OU) avisa se **qualquer** campo estiver vazio. Checar o `textID` impede o `NumberFormatException` |
| `showConfirmDialog(...)` | Pausa a execução até a resposta e devolve um `int` |
| `resposta == JOptionPane.YES_OPTION` | Linha de segurança. Clicar em Não ou fechar no X não apaga nada |
| `excluir` → `limparCampos` → mensagem | A tela é limpa antes da mensagem, para o operador não tentar editar um registro que já não existe |
| `setBounds(347, ...)` no Limpar | O Excluir ocupou a posição 241. Botões de 89 px com 17 px de espaço entre eles |

| Parâmetro do `showConfirmDialog` | Valor usado | Função |
|---|---|---|
| 1º | `null` | Janela "pai" (`null` centraliza na tela) |
| 2º | `"Deseja realmente..."` | Mensagem |
| 3º | `"Atenção!"` | Título |
| 4º | `YES_NO_OPTION` | Botões exibidos |
| 5º | `QUESTION_MESSAGE` | Ícone |

---

### Passo a passo — testar a exclusão

```
1. Executar Main.java e abrir "Fornecedores"
2. Buscar um fornecedor de teste pelo nome (Enter)
3. Clicar em Excluir: aparece "Deseja realmente excluir este fornecedor?"
4. Clicar em Não: os dados continuam na tela e nada é apagado
5. Clicar em Excluir de novo e em Sim:
   - aparece "Fornecedor excluído com sucesso."
   - os campos são limpos e Adicionar volta a ficar ativo
6. No MySQL Workbench:
```

```sql
USE gbpdv;
SELECT * FROM fornecedores;
```

**Resultado esperado:** o registro excluído não aparece mais.

---

### Tabelas comparativas

#### CRUD completo do GB-PDV

| Operação | Método do Controller | Comando SQL | Método JDBC | Ação na View |
|---|---|---|---|---|
| **Create** | `adicionar(fornecedor)` | `INSERT INTO ...` | `executeUpdate()` | Botão Adicionar |
| **Read** | `buscar(nome)` | `SELECT ... WHERE nome LIKE ?` | `executeQuery()` | Botão Buscar / Enter |
| **Update** | `editarFornecedor(fornecedor)` | `UPDATE ... WHERE idFornecedor = ?` | `executeUpdate()` | Botão Editar |
| **Delete** | `excluir(idFornecedor)` | `DELETE FROM ... WHERE idFornecedor = ?` | `executeUpdate()` | Botão Excluir |

#### Tipos de caixa do `JOptionPane`

| Método | Objetivo | Retorno |
|---|---|---|
| `showMessageDialog(...)` | Aviso ou erro simples | `void` |
| `showConfirmDialog(...)` | Pergunta Sim/Não/Cancelar | `int` (`YES_OPTION`, `NO_OPTION`, `CANCEL_OPTION`) |
| `showInputDialog(...)` | Pede um texto ao usuário | `String` (ou `null`) |

---

### Erros comuns e cuidados

| Erro | Causa / correção |
|---|---|
| `DELETE FROM fornecedores;` sem `WHERE` | Apaga **toda** a tabela. Sempre use `WHERE idFornecedor = ?` |
| Excluir com `textID` vazio | `Integer.parseInt("")` lança `NumberFormatException`. Valide `isBlank()` antes |
| `if (resposta == 0)` | Número fixo frágil. Use a constante `JOptionPane.YES_OPTION` |
| `DELETE` direto no clique | Sem confirmação, um clique errado apaga o dado para sempre |

---

### Aprofundamento — exclusão física x exclusão lógica

Aqui foi feita a **exclusão física (Hard Delete)**: a linha sai do banco com `DELETE`.

Em sistemas corporativos é comum a **exclusão lógica (Soft Delete)**:

1. A tabela ganha uma coluna `ativo` (`TINYINT` / `BOOLEAN`).
2. Em vez de `DELETE`, roda-se `UPDATE fornecedores SET ativo = false WHERE idFornecedor = ?`.
3. O registro some da tela, mas o histórico fiscal e financeiro continua no banco.

| Característica | Hard Delete | Soft Delete |
|---|---|---|
| Comando | `DELETE` | `UPDATE ... SET ativo = false` |
| Dado no banco | Removido | Mantido, marcado como inativo |
| Reversível | Não | Sim |
| Histórico | Perdido | Preservado |

---

### Referência rápida

```java
// Exclusão via JDBC
String sql = "DELETE FROM fornecedores WHERE idFornecedor = ?";
PreparedStatement stmt = con.prepareStatement(sql);
stmt.setInt(1, idFornecedor);
stmt.executeUpdate();

// Caixa de confirmação
int resposta = JOptionPane.showConfirmDialog(null, "Deseja excluir?", "Atenção",
                                             JOptionPane.YES_NO_OPTION);
if (resposta == JOptionPane.YES_OPTION) {
    // executa a exclusão
}
```

| Conceito | Função |
|---|---|
| `DELETE ... WHERE` | Remove o registro pela chave |
| `showConfirmDialog` | Pergunta antes de agir |
| `YES_OPTION` | Valor que confirma a ação |
| `excluir(int id)` | Recebe só a chave primária |
| Hard Delete | Remoção definitiva |
| Soft Delete | Marcação de inativo, reversível |

## Cadastro de Produtos: Tela frmProduto, ComboBox de Fornecedores e Modelo Produto (Projeto GB-PDV)

### Ideia principal

Esta aula deu início ao módulo de **produtos** do GB-PDV. A tela `frmProduto` é um `JDialog` modal com campos validados, e o campo de fornecedor é um `JComboBox` alimentado com os dados do banco.

| Frente | O que foi feito |
|---|---|
| **Tela `frmProduto`** | `JDialog` modal com campos de texto, ComboBox e botões com ícones |
| **Validação dos campos** | `Validador` em cada campo (texto, inteiro e decimal) |
| **Modelo `Produto`** | Classe no pacote `model`, com atributos privados, getters e setters |
| **Controller `ProdutoController`** | Classe esqueleto no pacote `controller`, com a conexão com o banco |
| **ComboBox de fornecedores** | Lista preenchida com `listarFornecedores()` e o ID do fornecedor escolhido copiado para um campo |
| **Tema e posição** | `FlatLightLaf.setup()` no `main` e `setLocationRelativeTo(null)` no construtor |

---

### Ajustes de tela

| Ajuste | Código | Motivo |
|---|---|---|
| Tipar o ComboBox | `JComboBox<String> cboFornecedor = new JComboBox<>();` | Sem o tipo, o Eclipse mostra aviso (*raw type*). Com `<String>`, o `getSelectedItem()` devolve `String`, e não `Object` |
| Tema claro | `FlatLightLaf.setup();` no início do `main` | Aplica o visual antes de criar os componentes |
| Centralizar | `setLocationRelativeTo(null);` no construtor | Centraliza a janela no monitor |

> 💡 O `<>` vazio (*diamond*) faz o Java inferir o tipo a partir da declaração à esquerda. É a forma recomendada desde o Java 7.

---

### Validação dos campos

| Campo | Validador | Motivo |
|---|---|---|
| `textDescricao` | `new Validador(100)` | Descrição do produto, texto livre até 100 caracteres |
| `textCategoria` | `new Validador(50)` | Categoria, texto até 50 caracteres |
| `textPrecoCusto` | `new Validador(10, "decimal")` | Aceita dígitos e um separador decimal |
| `textPrecoVenda` | `new Validador(10, "decimal")` | Mesma regra do preço de custo |
| `textQuantidade` | `new Validador(10, "inteiro")` | Só dígitos, sem sinal negativo |
| `textEstoqueMinimo` | `new Validador(10, "inteiro")` | Só dígitos |

---

### Declarações no topo da classe

As três camadas são instanciadas como **atributos**, para que os métodos e os listeners as enxerguem:

```java
public class frmProduto extends JDialog {

    // Camada Controller (acesso ao banco)
    FornecedorController controllerFornecedor = new FornecedorController();
    ProdutoController controllerProduto = new ProdutoController();

    // Camada Model (dados em memória)
    Fornecedor fornecedor = new Fornecedor();
    Produto produto = new Produto();

    // ... componentes da tela ...
}
```

| Declaração | Função |
|---|---|
| `controllerFornecedor` | Lista os fornecedores para o ComboBox |
| `controllerProduto` | Reservado para as operações de produto (ainda vazio) |
| `fornecedor` / `produto` | Objetos Model que vão transportar os dados da tela para o banco |

---

### Modelo Produto — pacote model

Atributos privados, com os mesmos nomes das colunas da futura tabela `produtos`. Os getters e setters foram gerados pelo Eclipse (botão direito → **Source** → **Generate Getters and Setters**).

```java
package model;

public class Produto {

    // Atributos privados (encapsulamento)
    private int idProduto;
    private String codigoBarras;
    private String descricao;
    private String categoria;
    private double precoCusto;
    private double precoVenda;
    private int quantidade;
    private int estoqueMinimo;
    private int idFornecedor;

    // --- GETTERS E SETTERS ---

    public int getIdProduto() { return idProduto; }
    public void setIdProduto(int idProduto) { this.idProduto = idProduto; }

    public String getCodigoBarras() { return codigoBarras; }
    public void setCodigoBarras(String codigoBarras) { this.codigoBarras = codigoBarras; }

    public String getDescricao() { return descricao; }
    public void setDescricao(String descricao) { this.descricao = descricao; }

    public String getCategoria() { return categoria; }
    public void setCategoria(String categoria) { this.categoria = categoria; }

    public double getPrecoCusto() { return precoCusto; }
    public void setPrecoCusto(double precoCusto) { this.precoCusto = precoCusto; }

    public double getPrecoVenda() { return precoVenda; }
    public void setPrecoVenda(double precoVenda) { this.precoVenda = precoVenda; }

    public int getQuantidade() { return quantidade; }
    public void setQuantidade(int quantidade) { this.quantidade = quantidade; }

    public int getEstoqueMinimo() { return estoqueMinimo; }
    public void setEstoqueMinimo(int estoqueMinimo) { this.estoqueMinimo = estoqueMinimo; }

    public int getIdFornecedor() { return idFornecedor; }
    public void setIdFornecedor(int idFornecedor) { this.idFornecedor = idFornecedor; }
}
```

> ⚠️ **Preço em `double`:** serve para a aula, mas para dinheiro o ideal é `BigDecimal`, pelo mesmo motivo do `DECIMAL(8,2)` visto na wiki de Banco de Dados (ponto flutuante acumula pequenos erros de arredondamento).

---

### ProdutoController — esqueleto

```java
package controller;

import database.Database;

public class ProdutoController {
    Database database = new Database();   // conexão que será usada pelos métodos CRUD de produto
}
```

> 💡 A classe nasce só com a conexão. Os métodos de produto (adicionar, buscar, editar, excluir) seguem o mesmo padrão do `FornecedorController`, e entram nas próximas aulas.

---

### Listando fornecedores — FornecedorController

Método novo, que lê `idFornecedor` e `nome` e devolve uma lista:

```java
//==============
//Listar fornecedores -> Produtos
//==============
public ArrayList<Fornecedor> listarFornecedores() {
    ArrayList<Fornecedor> lista = new ArrayList<>();
    try {
        String sql = """
                select idFornecedor, nome
                from fornecedores
                order by nome
                """;
        Connection con = database.conectar();
        PreparedStatement stmt = con.prepareStatement(sql);
        ResultSet rs = stmt.executeQuery();

        while (rs.next()) {                                        // percorre todas as linhas
            Fornecedor fornecedor = new Fornecedor();
            fornecedor.setIdFornecedor(rs.getInt("idFornecedor"));
            fornecedor.setNome(rs.getString("nome"));
            lista.add(fornecedor);                                 // guarda na lista
        }

        rs.close();
        stmt.close();
        con.close();

    } catch (Exception e) {
        System.out.println(e);
    }
    return lista;
}
```

| Trecho | Função |
|---|---|
| `while (rs.next())` | Repete para cada linha. Diferente do `if` usado na busca, aqui queremos **todos** os registros |
| `order by nome` | Ordena a lista alfabeticamente no ComboBox |
| `return lista` | Devolve a lista mesmo se der erro: vazia em caso de falha |

---

### Preenchendo o ComboBox — carregarFornecedor()

```java
//==================== Preencher o comboBox com a lista de fornecedores
private void carregarFornecedor() {
    cboFornecedor.removeAllItems();                            // limpa o ComboBox
    cboFornecedor.addItem("Selecione");                        // opção padrão

    ArrayList<Fornecedor> lista = controllerFornecedor.listarFornecedores();

    for (Fornecedor fornecedor : lista) {
        // Cada item vira um texto no formato "ID - Nome"
        cboFornecedor.addItem(fornecedor.getIdFornecedor() + " - " + fornecedor.getNome());
    }
}
```

O método é chamado uma vez, no fim do construtor, depois que o ComboBox já existe.

---

### Copiando o ID do fornecedor escolhido — listener do ComboBox

```java
cboFornecedor = new JComboBox<>();
cboFornecedor.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {
        String selecionado = (String) cboFornecedor.getSelectedItem();

        if (selecionado != null && !selecionado.equals("Selecione")) {
            String id = selecionado.split(" - ")[0];           // "3 - Distribuidora X" -> "3"
            textIDFornecedor.setText(id);
        } else {
            textIDFornecedor.setText("");                      // limpa quando volta para "Selecione"
        }
    }
});
```

#### Desmontando o listener

| Trecho | Função |
|---|---|
| `(String) cboFornecedor.getSelectedItem()` | Lê o item escolhido. O cast é seguro porque o ComboBox é `JComboBox<String>` |
| `split(" - ")[0]` | Separa no hífen com espaços e pega a primeira parte, que é o ID |
| `textIDFornecedor.setText(id)` | Mostra o ID no campo desabilitado, que vai para o `Produto` na hora de salvar |

> ⚠️ **Bug na comparação:** o item padrão é `"Selecione"`, mas o listener compara com `"Selecionado"`. Com isso, ao escolher "Selecione", a condição dá verdadeiro e o `split` grava a palavra `"Selecione"` no campo do ID. A correção é a que já está no código acima: `!selecionado.equals("Selecione")`.

---

### Botão Adicionar — situação atual

```java
btnAdicionarProduto.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {
        if (textBarcode.getText().isBlank()) {
            JOptionPane.showMessageDialog(null, "Preencha o codigo de barras");
            textBarcode.requestFocus();
        } else if (textDescricao.getText().isBlank()) {
            JOptionPane.showMessageDialog(null, "Preencha o nome do produto");
            textDescricao.requestFocus();
        }
        // ainda não grava no banco: o método adicionar() de ProdutoController vem na próxima aula
    }
});
```

> ⚠️ Por enquanto o botão só valida código de barras e descrição. Nenhum produto é salvo no banco.

---

### Passo a passo

```
1. Criar a janela frmProduto: botão direito no pacote view → New → Other → JDialog
2. Criar o pacote model e a classe Produto; declarar os atributos privados
3. Botão direito no editor → Source → Generate Getters and Setters
4. Criar o pacote controller e a classe ProdutoController com a conexão
5. Em frmProduto, declarar os controllers e os models no topo da classe
6. Adicionar listarFornecedores() no FornecedorController
7. Criar carregarFornecedor() e chamá-lo no fim do construtor
8. Vincular o listener ao ComboBox e conferir o ID copiado para o campo
9. Executar: botão Produtos da Main abre a janela, e o ComboBox lista os fornecedores
```

---

### Erros comuns

| Erro | Causa / correção |
|---|---|
| Aviso amarelo no `JComboBox` | Falta o tipo. Use `JComboBox<String>` e `new JComboBox<>()` |
| ComboBox vazio | Verifique se `carregarFornecedor()` é chamado e se há fornecedores cadastrados |
| "Selecione" aparece no campo do ID | Comparação com o texto errado (`"Selecionado"`). Use `"Selecione"` |
| `frmProduto` como nome de classe | Fora do padrão PascalCase. O correto é `FrmProduto`, como em `FrmFornecedor` |

---

### Referência rápida

```java
// ComboBox tipado e preenchido
JComboBox<String> cbo = new JComboBox<>();
cbo.addItem("Selecione");
cbo.addItem(id + " - " + nome);

// Lendo o item escolhido e extraindo o ID
String item = (String) cbo.getSelectedItem();
String id = item.split(" - ")[0];

// Tema e posição
FlatLightLaf.setup();                  // no main, antes dos componentes
setLocationRelativeTo(null);           // no construtor
```

| Conceito | Função |
|---|---|
| `JComboBox<String>` | Lista suspensa tipada com texto |
| `getSelectedItem()` | Devolve o item escolhido |
| `split(" - ")` | Separa o texto "ID - Nome" |
| `while (rs.next())` | Lê todas as linhas do resultado |
| `FlatLightLaf.setup()` | Aplica o tema claro do FlatLaf |
| `setLocationRelativeTo(null)` | Centraliza a janela |

---

## Cadastro de Produtos: Campos Obrigatórios, Create e Read por Código de Barras (Projeto GB-PDV)

### Ideia principal

Esta aula completou a validação obrigatória do botão **Adicionar** do `frmProduto`, implementou o **Create** de produtos no `ProdutoController` e criou o **Read** por código de barras, disparado pela tecla **Enter** no campo de código.

| Frente | O que foi feito |
|---|---|
| **Campos obrigatórios** | Cadeia `if / else if` no botão Adicionar, com aviso e foco para cada campo vazio |
| **Conversão de números** | Vírgula trocada por ponto antes do `Double.parseDouble` |
| **Create** | `adicionar(Produto)` no `ProdutoController`, com `PreparedStatement` e retorno `boolean` |
| **Read por código de barras** | `KeyListener` no campo de código, com `buscarCodigoBarras(String)` no controller |

---

### Campos obrigatórios no botão Adicionar

```java
btnAdicionarProduto = new JButton("");
btnAdicionarProduto.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {
        // Validações dos campos obrigatórios
        if (textBarcode.getText().isBlank()) {
            JOptionPane.showMessageDialog(null, "Preencha o codigo de barras");
            textBarcode.requestFocus();

        } else if (textDescricao.getText().isBlank()) {
            JOptionPane.showMessageDialog(null, "Preencha o nome do produto");
            textDescricao.requestFocus();

        } else if (textCategoria.getText().isBlank()) {
            JOptionPane.showMessageDialog(null, "Preencha o nome do produto");
            textCategoria.requestFocus();

        } else if (textPrecoVenda.getText().isBlank()) {
            JOptionPane.showMessageDialog(null, "Preencha o preço da venda");
            textPrecoVenda.requestFocus();

        } else if (textQuantidade.getText().isBlank()) {
            JOptionPane.showMessageDialog(null, "Preencha a quantidade");
            textQuantidade.requestFocus();

        } else if (textIDFornecedor.getText().isBlank()) {
            JOptionPane.showMessageDialog(null, "Preencha o nome do produto");
            cboFornecedor.requestFocus();

        } else if (textPrecoCusto.getText().isBlank()) {
            JOptionPane.showMessageDialog(null, "Preencha o  preço de custo");
            textPrecoCusto.requestFocus();

        } else if (textEstoqueMinimo.getText().isBlank()) {
            JOptionPane.showMessageDialog(null, "Preencha o estoque minimo");
            textEstoqueMinimo.requestFocus();

        } else {
            // Preenche o Model com os dados da tela
            produto.setCodigoBarras(textBarcode.getText());
            produto.setDescricao(textDescricao.getText());
            produto.setCategoria(textCategoria.getText());

            // Vírgula vira ponto antes da conversão para double
            produto.setPrecoCusto(Double.parseDouble(textPrecoCusto.getText().replace(",", ".")));
            produto.setPrecoVenda(Double.parseDouble(textPrecoVenda.getText().replace(",", ".")));

            produto.setQuantidade(Integer.parseInt(textQuantidade.getText()));
            produto.setEstoqueMinimo(Integer.parseInt(textEstoqueMinimo.getText()));
            produto.setIdFornecedor(Integer.parseInt(textIDFornecedor.getText()));

            // Grava no banco e devolve true (sucesso) ou false (falha)
            boolean sucesso = controllerProduto.adicionar(produto);

            if (sucesso == true) {
                JOptionPane.showMessageDialog(null, "Produto adicionado com sucesso");
                limparCampos();
            } else {
                JOptionPane.showMessageDialog(null, "Não foi possivel adicionar o produto.\nCodigo de barras duplicado");
                textBarcode.setText(null);
                textBarcode.requestFocus();
            }
        }
    }
});
```

#### Desmontando a validação

| Trecho | Função |
|---|---|
| `if / else if / else` | Cada campo é testado em ordem. No primeiro vazio, o aviso aparece, o foco vai para o campo e a cadeia para |
| `replace(",", ".")` | Aceita "12,50" digitado pelo usuário. `Double.parseDouble` só entende ponto |
| `Integer.parseInt(...)` | Converte quantidades e o ID do fornecedor. Só funciona porque o `Validador` já aceitou apenas dígitos |
| `boolean sucesso` | O controller devolve `true` ou `false`. A tela decide a mensagem, e não o banco |
| `textBarcode.setText(null)` | Em caso de falha, apaga o código repetido para o operador digitar outro |

> ⚠️ **Mensagens erradas no código colado:**
> - A validação de **categoria** mostra "Preencha o nome do produto". O correto seria "Preencha a categoria do produto".
> - A validação de **fornecedor** mostra "Preencha o nome do produto", mas o campo testado é o ID do fornecedor. O correto seria "Selecione o fornecedor".
>
> Como o aviso aparece com o foco no campo certo, o erro é só de texto, mas confunde quem usa a tela.

> ⚠️ **Campo de fornecedor vazio:** a validação testa `textIDFornecedor`. Esse campo só é preenchido pelo listener do ComboBox, então o aviso aparece quando o usuário deixa "Selecione" escolhido. Isso está correto. Mas se o campo estiver em branco depois de um ENTER de busca, o aviso também aparece, e isso é o esperado.

---

### Create — ProdutoController.adicionar()

```java
//===========
//Adicionar Produto - Crud Create
//===========
public boolean adicionar(Produto produto) {
    try {
        String sql = """
                insert into produtos(codigoBarras, descricao, categoria,
                precoCusto, precoVenda, quantidade, estoqueMinimo, idFornecedor
                values(?,?,?,?,?,?,?,?)
                """;

        Connection con = database.conectar();
        PreparedStatement stmt = con.prepareStatement(sql);

        // Código de barras vazio vai como NULL (a coluna aceita NULL)
        if (produto.getCodigoBarras().isBlank()) {
            stmt.setNull(1, java.sql.Types.VARCHAR);
        } else {
            stmt.setString(1, produto.getCodigoBarras());
        }

        stmt.setString(2, produto.getDescricao());
        stmt.setString(3, produto.getCategoria());
        stmt.setDouble(4, produto.getPrecoCusto());
        stmt.setDouble(4, produto.getPrecoVenda());     // ⚠️ índice repetido (ver abaixo)
        stmt.setInt(6, produto.getQuantidade());
        stmt.setInt(7, produto.getEstoqueMinimo());
        stmt.setInt(8, produto.getIdFornecedor());

        stmt.executeUpdate();

        stmt.close();
        con.close();

        return true;                                     // produto inserido com sucesso

    } catch (Exception e) {
        System.out.println("Erro ao adicionar o produto: " + e);
        return false;
    }
}
```

> ⚠️ **Três erros no método, e o primeiro impede a gravação:**
>
> 1. **Parêntese faltando no SQL.** A lista de colunas não fecha antes de `values`:
>    ```sql
>    insert into produtos(codigoBarras, descricao, categoria, precoCusto, precoVenda, quantidade, estoqueMinimo, idFornecedor) values(?,?,?,?,?,?,?,?)
>    ```
>    Sem o `)`, o banco devolve erro de sintaxe e o método retorna `false` em todos os casos.
>
> 2. **Índice 4 repetido.** A linha `setDouble(4, ...)` aparece duas vezes, e o índice 5 nunca é preenchido. A correção é usar `setDouble(5, produto.getPrecoVenda())`.
>
> 3. **Erro escondido.** O `catch` devolve `false` sem mostrar a causa real. Com isso, qualquer erro aparece para o usuário como "Código de barras duplicado", mesmo quando o problema é outro. Enquanto a aula não corrige o `catch`, o console (`System.out.println`) é o único lugar onde o erro real aparece.
>
> Com o SQL e os índices corrigidos, o método fica:
```java
String sql = """
        insert into produtos(codigoBarras, descricao, categoria,
        precoCusto, precoVenda, quantidade, estoqueMinimo, idFornecedor)
        values(?,?,?,?,?,?,?,?)
        """;
// ...
stmt.setDouble(4, produto.getPrecoCusto());
stmt.setDouble(5, produto.getPrecoVenda());
stmt.setInt(6, produto.getQuantidade());
stmt.setInt(7, produto.getEstoqueMinimo());
stmt.setInt(8, produto.getIdFornecedor());
```

> 💡 **Código de barras duplicado:** a mensagem "Codigo de barras duplicado" depende de a coluna `codigoBarras` ter a restrição `UNIQUE`, como visto na wiki de Banco de Dados (seção JAPDV). Sem essa restrição, o banco aceita dois produtos com o mesmo código, e a mensagem nunca aparece.

---

### Read por código de barras — campo de código com Enter

Em vez de um botão de busca, o `textBarcode` ganha um `KeyListener`. Assim, o leitor de código de barras (que digita o código e envia Enter) já dispara a busca.

```java
textBarcode = new JTextField();
textBarcode.addKeyListener(new KeyAdapter() {
    @Override
    public void keyPressed(KeyEvent e) {
        // Só age quando a tecla pressionada é o ENTER
        if (e.getKeyCode() == KeyEvent.VK_ENTER) {
            String barcode = textBarcode.getText();

            Produto produto = controllerProduto.buscarCodigoBarras(barcode);

            if (produto != null) {                                  // produto já cadastrado
                textIdProduto.setText(String.valueOf(produto.getIdProduto()));
                textDescricao.setText(produto.getDescricao());
                textCategoria.setText(produto.getCategoria());
                textPrecoCusto.setText(String.valueOf(produto.getPrecoCusto()));
                textPrecoVenda.setText(String.valueOf(produto.getPrecoVenda()));
                textQuantidade.setText(String.valueOf(produto.getQuantidade()));
                textEstoqueMinimo.setText(String.valueOf(produto.getEstoqueMinimo()));
                textIDFornecedor.setText(String.valueOf(produto.getIdFornecedor()));

                // Seleciona o fornecedor certo no ComboBox, a partir do ID
                for (int i = 0; i < cboFornecedor.getItemCount(); i++) {
                    String item = cboFornecedor.getItemAt(i);
                    if (item.startsWith(produto.getIdFornecedor() + " - ")) {
                        cboFornecedor.setSelectedIndex(i);

                        btnAdicionarProduto.setEnabled(false);      // modo Edição: não pode duplicar
                    } else {
                        int resposta = JOptionPane.showConfirmDialog(null,
                                "Produto não cadastrado.\nDeseja cadastrar este produto?",
                                "Aviso", JOptionPane.YES_NO_OPTION);

                        if (resposta == JOptionPane.NO_OPTION) {
                            limparCampos();
                        } else {
                            textDescricao.requestFocus();
                        }
                    }
                }
            }
        }
    }
});
```

> ⚠️ **O listener tem dois bugs de lógica, e o segundo impede o cadastro de produto novo:**
>
> 1. **Diálogo dentro do `for`.** O `else` está ligado ao `if` do fornecedor, e não ao `if` do produto. Para cada item do ComboBox que não é o fornecedor do produto, a pergunta "Produto não cadastrado" aparece. Com 5 fornecedores, o usuário vê a mesma pergunta até 4 vezes para um produto que existe.
>
> 2. **Produto novo nunca avisa.** Quando `buscarCodigoBarras()` devolve `null`, não há nenhum `else` no `if (produto != null)`. O código de barras não cadastrado passa em silêncio, e o usuário não tem a oportunidade de cadastrar o produto.
>
> A versão corrigida separa os dois casos e usa `break` ao achar o fornecedor:
```java
Produto encontrado = controllerProduto.buscarCodigoBarras(barcode);

if (encontrado != null) {
    textIdProduto.setText(String.valueOf(encontrado.getIdProduto()));
    // ... preenche os demais campos ...

    for (int i = 0; i < cboFornecedor.getItemCount(); i++) {
        if (cboFornecedor.getItemAt(i).startsWith(encontrado.getIdFornecedor() + " - ")) {
            cboFornecedor.setSelectedIndex(i);
            break;                                  // achou: para o laço
        }
    }
    btnAdicionarProduto.setEnabled(false);
} else {
    int resposta = JOptionPane.showConfirmDialog(null,
            "Produto não cadastrado.\nDeseja cadastrar este produto?",
            "Aviso", JOptionPane.YES_NO_OPTION);

    if (resposta == JOptionPane.NO_OPTION) {
        limparCampos();
    } else {
        textDescricao.requestFocus();
    }
}
```

> ⚠️ **Nome do campo de ID:** o listener usa `textIdProduto`, mas o campo criado na tela se chama `textProduto` (com a legenda "ID"). Com o nome errado, o projeto não compila. Use o mesmo nome em todo o código, ou renomeie o campo no WindowBuilder.

> ⚠️ **Botão Adicionar desabilitado:** quando o produto é encontrado, o botão é desabilitado. Para voltar a ele, `limparCampos()` precisa reabilitá-lo com `btnAdicionarProduto.setEnabled(true);`. O método não aparece no código desta aula; confira se ele faz isso.

---

### Read — ProdutoController.buscarCodigoBarras()

```java
//===========
//Buscar produto pelo codigo de barras - Crud Read
//===========
public Produto buscarCodigoBarras(String codigoBarras) {
    try {
        String sql = """
                select idProduto, descricao, categoria, precoCusto, precoVenda, quantidade, EstoqueMinimo, IdFornecedor
                from produtos
                where codigoBarras = ?
                """;

        Produto produto = null;

        Connection con = database.conectar();
        PreparedStatement stmt = con.prepareStatement(sql);

        stmt.setString(1, codigoBarras);

        ResultSet rs = stmt.executeQuery();

        if (rs.next()) {                                    // existe produto com esse código
            produto = new Produto();
            produto.setIdProduto(rs.getInt("IdProduto"));
            produto.setDescricao(rs.getString("descricao"));
            produto.setCategoria(rs.getString("categoria"));
            produto.setPrecoCusto(rs.getDouble("precoCusto"));
            produto.setPrecoVenda(rs.getDouble("precoVenda"));
            produto.setQuantidade(rs.getInt("quantidade"));
            produto.setEstoqueMinimo(rs.getInt("estoqueMinimo"));
            produto.setIdFornecedor(rs.getInt("idFornecedor"));
        }

        rs.close();
        stmt.close();
        con.close();

        return produto;                                     // preenchido ou null

    } catch (Exception e) {
        System.out.println("Erro ao buscar o produto" + e);
        return null;
    }
}
```

#### Desmontando a busca

| Trecho | Função |
|---|---|
| `where codigoBarras = ?` | Busca exata. Diferente da busca de fornecedor por nome, aqui não há `LIKE`: código de barras tem de ser idêntico |
| `if (rs.next())` | Como o código é único, no máximo uma linha volta, então o `if` basta (não é preciso `while`) |
| `rs.getInt("IdProduto")` | Nomes de coluna não diferenciam maiúsculas no MySQL, então `IdProduto` e `idProduto` funcionam |
| `return produto` | Devolve `null` quando não existe, e a tela usa esse `null` para decidir o que fazer |

> 💡 **Por que `null` e não uma exceção:** "produto não encontrado" é um resultado esperado, e não um erro. Devolver `null` deixa o código da tela simples: basta testar `if (produto != null)`.

> ⚠️ **Erro engolido:** o `catch` devolve `null`, o mesmo valor de "não encontrado". Se o banco estiver fora do ar, a tela vai tratar como produto novo e oferecer cadastro. O erro só aparece no console.

---

### Passo a passo

```
1. No WindowBuilder, selecionar o botão Adicionar → ActionListener → ajustar a cadeia de validação
2. Adicionar a conversão de vírgula com replace(",", ".") nos campos de preço
3. Em ProdutoController, criar adicionar(Produto) com retorno boolean
4. Conferir o SQL: parênteses fechados e um ? para cada coluna
5. Na tela, o campo de código de barras: botão direito → Add event handler → key → keyPressed
6. No listener, verificar ENTER com KeyEvent.VK_ENTER
7. Em ProdutoController, criar buscarCodigoBarras(String) com where codigoBarras = ?
8. Testar: cadastrar um produto, depois digitar o mesmo código e apertar Enter
```

---

### Erros comuns

| Erro | Causa / correção |
|---|---|
| Produto nunca é salvo, sempre aparece "código duplicado" | Parêntese faltando no SQL ou índice repetido no `setDouble`. Ver o erro real no console |
| Aviso "Produto não cadastrado" aparece várias vezes | `else` dentro do `for`. Separar o caso "encontrou" do caso "não encontrou" |
| Código novo passa em silêncio | Falta o `else` no `if (produto != null)` |
| `NumberFormatException` ao salvar | Campo de número com texto ou vazio. A validação deve vir antes da conversão |
| Preço salvo como zero ou erro ao digitar "12,50" | Falta o `replace(",", ".")` antes do `Double.parseDouble` |

---

### Referência rápida

```java
// Validação antes de salvar
if (campo.getText().isBlank()) {
    JOptionPane.showMessageDialog(null, "Preencha o campo");
    campo.requestFocus();
}

// Conversão de preço com vírgula
double preco = Double.parseDouble(texto.replace(",", "."));

// Enter em um campo
campo.addKeyListener(new KeyAdapter() {
    @Override
    public void keyPressed(KeyEvent e) {
        if (e.getKeyCode() == KeyEvent.VK_ENTER) {
            // ação
        }
    }
});

// Busca exata: retorna null se não existe
String sql = "select * from produtos where codigoBarras = ?";
```

| Conceito | Função |
|---|---|
| `isBlank()` | Campo vazio ou só com espaços |
| `replace(",", ".")` | Troca vírgula por ponto para converter preço |
| `KeyAdapter` / `keyPressed` | Reage a teclas pressionadas |
| `KeyEvent.VK_ENTER` | Código da tecla Enter |
| `setNull(1, Types.VARCHAR)` | Grava NULL quando o campo está vazio |
| `where codigoBarras = ?` | Busca exata pelo código |

---

## CRUD de Produtos: Exclusão (Delete) e Atualização (Update) sem Supervisão (Projeto GB-PDV)

### Ideia principal

Nesta aula o CRUD de produtos foi completado com **Delete** e **Update**. Diferente das aulas anteriores, esta foi feita sem acompanhamento direto da professora: a turma implementou as operações por conta própria, seguindo o padrão já usado em fornecedores.

| Operação | Método no `ProdutoController` | Botão no `frmProduto` | Comando SQL |
|---|---|---|---|
| **Create** | `adicionar(Produto)` | Adicionar | `INSERT INTO produtos ...` |
| **Read** | `buscarCodigoBarras(String)` | Tecla Enter no campo de código | `SELECT ... WHERE codigoBarras = ?` |
| **Update** | `editarProduto(Produto)` | Editar | `UPDATE produtos SET ... WHERE idProduto = ?` |
| **Delete** | `delete(int)` | Excluir | `DELETE FROM produtos WHERE idProduto = ?` |

> 💡 O Update e o Delete usam o **ID** do produto (`idProduto`), e não o código de barras. Por isso a busca pelo código precisa vir antes: ela carrega o ID no campo `textIdProduto`, e é esse campo que os botões usam.

---

### Delete — ProdutoController.delete()

```java
public void delete(int idProduto) {
    try {
        String sql = """
                delete from produtos
                where idProduto = ?
                """;

        Connection con = database.conectar();
        PreparedStatement stmt = con.prepareStatement(sql);

        stmt.setInt(1, idProduto);                     // apaga só a linha com esse ID
        stmt.executeUpdate();

        stmt.close();
        con.close();
    } catch (Exception e) {
        System.out.println("Erro ao excluir produto: " + e);
    }
}
```

### Delete — botão Excluir no frmProduto

```java
btnExcluirProd = new JButton("");
btnExcluirProd.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {
        if (textIdProduto.getText().isBlank()) {       // nenhum produto carregado
            JOptionPane.showMessageDialog(null, "Busque o produto pelo código de barras antes de excluir");
            textBarcode.requestFocus();
        } else {
            int idProduto = Integer.parseInt(textIdProduto.getText());

            int conf = JOptionPane.showConfirmDialog(null,
                    "Deseja realmente excluir este produto?",
                    "Atenção!",
                    JOptionPane.YES_NO_OPTION);

            if (conf == JOptionPane.YES_OPTION) {
                controllerProduto.delete(idProduto);
                limparCampos();
                JOptionPane.showMessageDialog(null, "Produto excluído com sucesso");
            }
        }
    }
});
btnExcluirProd.setBorderPainted(false);
btnExcluirProd.setIcon(new ImageIcon(frmProduto.class.getResource("/img/limpar3.png")));
btnExcluirProd.setBounds(84, 370, 89, 65);
getContentPane().add(btnExcluirProd);
```

#### Desmontando o Delete

| Trecho | Função |
|---|---|
| `textIdProduto.getText().isBlank()` | Impede excluir sem produto carregado. Sem essa checagem, o `parseInt("")` lançaria `NumberFormatException` |
| `showConfirmDialog(..., YES_NO_OPTION)` | Pergunta antes de apagar. Só `YES_OPTION` segue para o `delete` |
| `controllerProduto.delete(idProduto)` | Envia só o ID, que é a chave primária |
| `limparCampos()` antes da mensagem | A tela é limpa antes do aviso de sucesso |

> ⚠️ **Falha silenciosa no delete.** O método `delete` devolve `void` e engole a exceção: o `catch` só imprime no console. Se o produto estiver ligado a uma venda (tabela `itens_venda`, com chave estrangeira sem `ON DELETE CASCADE`), o banco recusa a exclusão. O botão, porém, mostra "Produto excluído com sucesso" de qualquer forma. A correção é fazer o método devolver `boolean`, como o `adicionar`, e a tela decidir a mensagem:
> ```java
> public boolean delete(int idProduto) {
>     try {
>         // ... mesmo código ...
>         stmt.executeUpdate();
>         stmt.close();
>         con.close();
>         return true;
>     } catch (Exception e) {
>         System.out.println("Erro ao excluir produto: " + e);
>         return false;
>     }
> }
> ```
> ```java
> if (controllerProduto.delete(idProduto)) {
>     limparCampos();
>     JOptionPane.showMessageDialog(null, "Produto excluído com sucesso");
> } else {
>     JOptionPane.showMessageDialog(null, "Não foi possível excluir o produto.\nEle pode estar vinculado a uma venda.");
> }
> ```

> ⚠️ **ID antigo continua na tela.** O `limparCampos()` não apaga `textIdProduto`. Depois de excluir, o campo ID continua com o número do produto que já não existe. Como o botão Excluir só verifica se o campo está vazio, clicar de novo tenta apagar esse ID e mostra "excluído com sucesso" mesmo sem nenhuma linha afetada. Acrescente essa linha ao `limparCampos()`:
> ```java
> textIdProduto.setText(null);
> ```

> ⚠️ **Ícone errado.** O botão Excluir usa `limpar3.png`, que é o nome de um ícone de limpar. Confira se existe um ícone de lixeira na pasta `img` e use o nome certo.

---

### Update — ProdutoController.editarProduto()

```java
public void editarProduto(Produto produto) {
    try {
        String sql = """
                update produtos
                set codigoBarras = ?, descricao = ?, categoria = ?, precoCusto = ?, precoVenda = ?,
                    quantidade = ?, estoqueMinimo = ?, idFornecedor = ?
                where idProduto = ?
                """;

        Connection con = database.conectar();
        PreparedStatement stmt = con.prepareStatement(sql);

        if (produto.getCodigoBarras().isBlank()) {
            stmt.setNull(1, java.sql.Types.VARCHAR);
        } else {
            stmt.setString(1, produto.getCodigoBarras());
        }

        stmt.setString(2, produto.getDescricao());
        stmt.setString(3, produto.getCategoria());
        stmt.setDouble(4, produto.getPrecoCusto());
        stmt.setDouble(5, produto.getPrecoVenda());
        stmt.setInt(6, produto.getQuantidade());
        stmt.setInt(7, produto.getEstoqueMinimo());
        stmt.setInt(8, produto.getIdFornecedor());
        stmt.setInt(9, produto.getIdProduto());        // 9º "?" -> WHERE

        stmt.executeUpdate();

        stmt.close();
        con.close();

    } catch (Exception e) {
        System.out.println("Erro ao editar o produto: " + e);
    }
}
```

#### Desmontando o Update

| Parte | Função |
|---|---|
| 8 colunas no `SET` + 1 no `WHERE` | São 9 parâmetros. O último (`setInt(9, ...)`) é a chave do `WHERE` |
| `setNull(1, Types.VARCHAR)` | Código de barras vazio é gravado como `NULL`, que a coluna aceita |
| `setDouble` para os preços | Os valores já chegam convertidos da tela |

> ⚠️ **Sucesso mesmo com erro.** Assim como o delete, o `editarProduto` devolve `void`. Quando o código de barras novo já existe em outro produto (`UNIQUE`), o banco recusa, a exceção é só impressa, e a tela mostra "Dados do produto alterado". O usuário acha que salvou e não salvou. A correção é a mesma do delete: `boolean` no método e mensagem condicional na tela.

> ⚠️ **Campo de ID não é validado antes do `parseInt`.** Na tela, o botão Editar testa todos os campos obrigatórios, mas não testa `textIdProduto`. Como o campo de ID só é preenchido pela busca, o botão pode ser clicado antes de qualquer busca e o `Integer.parseInt("")` lança exceção. A primeira checagem do método é a certa: `if (textIdProduto.getText().isBlank())`, que já existe no código.

---

### Update — botão Editar no frmProduto

```java
btnupdateProd = new JButton("");
btnupdateProd.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {
        if (textIdProduto.getText().isBlank()) {
            JOptionPane.showMessageDialog(null, "Busque o produto antes de atualizar");
            textBarcode.requestFocus();
        } else if (textBarcode.getText().isBlank()) {
            // ... demais validações, uma para cada campo obrigatório ...
        } else {
            produto.setIdProduto(Integer.parseInt(textIdProduto.getText()));
            produto.setCodigoBarras(textBarcode.getText());
            produto.setDescricao(textDescricao.getText());
            produto.setCategoria(textCategoria.getText());
            produto.setPrecoCusto(Double.parseDouble(textPrecoCusto.getText().replace(",", ".")));
            produto.setPrecoVenda(Double.parseDouble(textPrecoVenda.getText().replace(",", ".")));
            produto.setQuantidade(Integer.parseInt(textQuantidade.getText()));
            produto.setEstoqueMinimo(Integer.parseInt(textEstoqueMinimo.getText()));
            produto.setIdFornecedor(Integer.parseInt(textIDFornecedor.getText()));

            controllerProduto.editarProduto(produto);
            JOptionPane.showMessageDialog(null, "Dados do produto alterado");
            limparCampos();
        }
    }
});
btnupdateProd.setBorderPainted(false);
btnupdateProd.setIcon(new ImageIcon(frmProduto.class.getResource("/img/update (1).png")));
btnupdateProd.setBounds(173, 359, 83, 76);
getContentPane().add(btnupdateProd);
```

> ⚠️ **Nome de arquivo com espaço e parênteses.** `update (1).png` funciona no código, mas nomes com espaço costumam dar problema em sistemas de build e em repositórios. Renomeie o arquivo para `update.png` e atualize o caminho.

> ⚠️ **Posição fora do padrão.** Os outros botões da linha de ações estão em `y = 370` com 65 px de altura. O botão Editar está em `y = 359` com 76 px, por isso ele fica desalinhado dos vizinhos. Ajuste para `setBounds(173, 370, 83, 65)` para ficar na mesma linha.

---

### Limpar campos — versão completa

```java
void limparCampos() {
    textIdProduto.setText(null);                   // ⚠️ linha que faltava
    textBarcode.setText(null);
    textDescricao.setText(null);
    textCategoria.setText(null);
    textPrecoCusto.setText(null);
    textPrecoVenda.setText(null);
    textQuantidade.setText(null);
    textEstoqueMinimo.setText(null);
    textIDFornecedor.setText(null);
    cboFornecedor.setSelectedItem("Selecione");
    textBarcode.requestFocus();
    btnAdicionarProduto.setEnabled(true);          // reabilita o Adicionar
}
```

> ⚠️ Além do `textIdProduto`, vale checar o botão Editar e o Excluir: como o ID é limpo, eles passam a exigir uma nova busca. Isso é o comportamento esperado.

---

### Ajustes pequenos no código

| Trecho | Observação |
|---|---|
| `import com.lowagie.text.pdf.Barcode;` | Import não usado. Pode ser removido |
| `protected ProdutoController controller;` | Campo não usado (já existe `controllerProduto`). Pode ser removido |
| `Produto produto = controllerProduto...` dentro do listener do código de barras | Cria uma variável local que esconde o campo `produto`. Funciona, mas um nome diferente (ex.: `encontrado`) evita confusão |
| `setIcon(... "limpar3.png")` no botão Excluir | Ver aviso acima sobre ícone |

---

### Passo a passo — teste de Delete e Update

```
1. Executar frmProduto (Ctrl + F11)
2. Cadastrar um produto de teste com código de barras novo
3. Digitar o mesmo código no campo de código e apertar Enter
   → campos preenchidos, Adicionar desabilitado, fornecedor selecionado
4. Alterar um preço e clicar em Editar
   → mensagem "Dados do produto alterado", campos limpos
5. Buscar de novo e confirmar a alteração no MySQL Workbench:
```

```sql
USE gbpdv;
SELECT * FROM produtos;
```

```
6. Buscar o produto, clicar em Excluir e confirmar com Sim
   → mensagem de sucesso, campos limpos (com a correção do textIdProduto)
7. Clicar em Excluir de novo sem buscar
   → deve aparecer o aviso "Busque o produto..." e não a mensagem de sucesso
8. Testar a exclusão de um produto ligado a uma venda
   → com a correção de boolean, deve aparecer a mensagem de falha
```

---

### Erros comuns

| Erro | Causa / correção |
|---|---|
| "Excluído com sucesso" mas o produto continua no banco | `delete` engole a exceção (FK ou erro de SQL). Retornar `boolean` |
| "Alterado com sucesso" mas nada mudou | `editarProduto` engole a exceção (ex.: código de barras duplicado). Retornar `boolean` |
| Excluir sem buscar dá erro de número | `parseInt("")`. Checar `isBlank()` antes |
| Botão Excluir apaga um produto que não estava na tela | ID antigo não foi limpo. Acrescentar `textIdProduto.setText(null)` |
| Editar com barra de código de outro produto | `UNIQUE` recusa. Só aparece no console sem a correção de `boolean` |

---

### Referência rápida

```java
// Delete pela chave primária
String sql = "delete from produtos where idProduto = ?";
stmt.setInt(1, idProduto);
stmt.executeUpdate();

// Update de todos os campos pela chave
String sql = "update produtos set descricao = ?, precoVenda = ? where idProduto = ?";
stmt.setString(1, descricao);
stmt.setDouble(2, precoVenda);
stmt.setInt(3, idProduto);
stmt.executeUpdate();

// Confirmação antes de apagar
int conf = JOptionPane.showConfirmDialog(null, "Excluir?", "Atenção!", JOptionPane.YES_NO_OPTION);
if (conf == JOptionPane.YES_OPTION) { /* executa */ }
```

| Conceito | Função |
|---|---|
| `delete ... where idProduto = ?` | Remove um produto pela chave |
| `update ... set ... where idProduto = ?` | Altera um produto pela chave |
| `executeUpdate()` | Executa `INSERT`, `UPDATE` e `DELETE` |
| Retorno `boolean` | Permite a tela saber se a operação deu certo |
| `textIdProduto` | Guarda o ID carregado pela busca |

## Botões Editar, Deletar, Limpar e Relatório de Produtos (Projeto GB-PDV)

### Ideia principal

Esta aula adicionou os botões de ação ao `frmProduto`: **Editar**, **Deletar**, **Buscar por descrição**, **Limpar campos** e **Gerar relatório**. Cada botão usa ícones para indicar a função, e o texto ficou reduzido ao mínimo.

| Botão | Variável no projeto | Ícone | Método chamado |
|---|---|---|---|
| Editar | `btnupdateProd` | `update (1).png` | `controllerProduto.editarProduto(produto)` |
| Deletar | `btnExcluirProd` | `excluir2.png` | `controllerProduto.delete(idProduto)` |
| Buscar | `btnBuscarProd` | `BuscarProd.png` | `controllerProduto.buscarProd(descricao)` |
| Limpar | `btnLimparProdutos` | `limpar3.png` | `limparProd()` |
| Relatório | `btnRelatorioProd` | `relatorio.png` | `controllerProduto.gerarRelatorioProduto()` |

> ⚠️ **Nomes diferentes da anotação original.** A anotação usava `btnUpdate`, `btnDelete`, `btnBuscar`, `btnLimpar` e `btnRelatorio`. No projeto, os nomes são os da tabela acima. Use sempre os nomes reais: o compilador só reconhece o nome que foi declarado.

> ⚠️ **Nome do método.** A anotação chama o método de limpeza de `limparCampos()`. No projeto ele se chama `limparProd()`. O mesmo vale para `editar()` (no projeto é `editarProduto()`), `deletar()` (no projeto é `delete()`) e `buscarProduto()` (no projeto é `buscarProd()`).

---

### Editar — validação e transferência para o objeto

O botão Editar confere os campos obrigatórios em sequência. No primeiro vazio, aparece o aviso e o foco vai para o campo:

```java
if (textIdProduto.getText().isBlank()) {
    JOptionPane.showMessageDialog(null, "Busque o produto antes de atualizar");
    textBarcode.requestFocus();
} else if (textBarcode.getText().isBlank()) {
    JOptionPane.showMessageDialog(null, "Preencha o codigo de barras");
    textBarcode.requestFocus();
} else if (textDescricao.getText().isBlank()) {
    // ... demais validações: categoria, preço de custo, preço de venda,
    //     quantidade, estoque mínimo e fornecedor ...
} else {
    // transferência dos dados da tela para o objeto produto
}
```

No último `else`, os dados são copiados para o objeto `produto`:

```java
produto.setIdProduto(Integer.parseInt(textIdProduto.getText()));
produto.setCodigoBarras(textBarcode.getText());
produto.setDescricao(textDescricao.getText());
produto.setCategoria(textCategoria.getText());
produto.setPrecoCusto(Double.parseDouble(textPrecoCusto.getText().replace(",", ".")));
produto.setPrecoVenda(Double.parseDouble(textPrecoVenda.getText().replace(",", ".")));
produto.setQuantidade(Integer.parseInt(textQuantidade.getText()));   // a anotação escrevia setQuatidade
produto.setEstoqueMinimo(Integer.parseInt(textEstoqueMinimo.getText()));
produto.setIdFornecedor(Integer.parseInt(textIDFornecedor.getText()));

controllerProduto.editarProduto(produto);
JOptionPane.showMessageDialog(null, "Dados do produto alterado");
limparProd();
```

| Comando | Função |
|---|---|
| `setIdProduto()` | Informa qual registro será atualizado. O ID é a chave do `WHERE` |
| `setCodigoBarras()` ... `setIdFornecedor()` | Atualizam os demais campos do produto |
| `setPrecoCusto()` e `setPrecoVenda()` | Recebem o preço convertido para `double`, com a vírgula trocada por ponto |
| `editarProduto(produto)` | Envia o objeto ao controller, que executa o `UPDATE` |

> ⚠️ **Erro de digitação corrigido.** A anotação escreve `setQuatidade`, e o nome correto é `setQuantidade`. O mesmo erro aparece dentro de `buscarProd` na anotação de busca.

> ⚠️ **Sucesso mesmo com falha.** Hoje, `editarProduto` devolve `void` e engole a exceção. A tela mostra "Dados do produto alterado" mesmo quando o `UPDATE` não é executado (por exemplo, código de barras que já existe em outro produto). A anotação descreve um método que devolve `boolean`, mas o código do projeto ainda não faz isso. A correção está no bloco do controller, abaixo.

> ⚠️ **Campo de ID sem checagem.** Se o botão for clicado antes de uma busca, a primeira condição (`textIdProduto.getText().isBlank()`) evita o `parseInt("")`. Não remova essa condição.

---

#### Controller — editarProduto com retorno boolean

```java
public boolean editarProduto(Produto produto) {
    try {
        String sql = """
                update produtos
                set codigoBarras = ?, descricao = ?, categoria = ?, precoCusto = ?, precoVenda = ?,
                    quantidade = ?, estoqueMinimo = ?, idFornecedor = ?
                where idProduto = ?
                """;

        Connection con = database.conectar();
        PreparedStatement stmt = con.prepareStatement(sql);

        if (produto.getCodigoBarras().isBlank()) {
            stmt.setNull(1, java.sql.Types.VARCHAR);
        } else {
            stmt.setString(1, produto.getCodigoBarras());
        }
        stmt.setString(2, produto.getDescricao());
        stmt.setString(3, produto.getCategoria());
        stmt.setDouble(4, produto.getPrecoCusto());
        stmt.setDouble(5, produto.getPrecoVenda());
        stmt.setInt(6, produto.getQuantidade());
        stmt.setInt(7, produto.getEstoqueMinimo());
        stmt.setInt(8, produto.getIdFornecedor());
        stmt.setInt(9, produto.getIdProduto());

        stmt.executeUpdate();
        stmt.close();
        con.close();
        return true;

    } catch (Exception e) {
        System.out.println("Erro ao editar o produto: " + e);
        return false;
    }
}
```

Com esse método, a tela pode decidir a mensagem:

```java
if (controllerProduto.editarProduto(produto)) {
    JOptionPane.showMessageDialog(null, "Produto editado com sucesso!");
    limparProd();
} else {
    JOptionPane.showMessageDialog(null,
            "Não foi possível editar o produto.\nVerifique se o código de barras já existe em outro produto.");
    textBarcode.requestFocus();
}
```

> ⚠️ A mensagem fala só em código de barras duplicado, mas uma falha de conexão ou de outra restrição do banco também cai nesse caminho. Para diferenciar, é preciso tratar a exceção de forma separada.

---

### Deletar — exclusão com confirmação

```java
btnExcluirProd.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {
        if (textIdProduto.getText().isBlank()) {
            JOptionPane.showMessageDialog(null, "Busque o produto pelo código de barras antes de excluir");
            textBarcode.requestFocus();
        } else {
            int idProduto = Integer.parseInt(textIdProduto.getText());
            int conf = JOptionPane.showConfirmDialog(null,
                    "Deseja realmente excluir este produto?", "Atenção!", JOptionPane.YES_NO_OPTION);

            if (conf == JOptionPane.YES_OPTION) {
                controllerProduto.delete(idProduto);
                limparProd();
                JOptionPane.showMessageDialog(null, "Produto excluído com sucesso");
            }
        }
    }
});
```

No controller, o método recebe só o ID e remove a linha:

```java
public void delete(int idProduto) {
    try {
        String sql = """
                delete from produtos
                where idProduto = ?
                """;

        Connection con = database.conectar();
        PreparedStatement stmt = con.prepareStatement(sql);
        stmt.setInt(1, idProduto);
        stmt.executeUpdate();
        stmt.close();
        con.close();
    } catch (Exception e) {
        System.out.println("Erro ao excluir produto: " + e);
    }
}
```

> ⚠️ **Falha silenciosa.** O `delete` devolve `void`. Se o produto estiver ligado a uma venda (chave estrangeira em `itens_venda`), o banco recusa e a tela mostra "Produto excluído com sucesso" mesmo assim. A correção é a mesma do Editar: devolver `boolean` e mostrar a mensagem de acordo.

> ⚠️ **ID antigo continua na tela.** O `limparProd()` não apaga `textIdProduto`. Depois de excluir, o campo continua com o ID de um produto que não existe mais. Clicar de novo em Deletar gera outra mensagem de sucesso sem apagar nada. Acrescente `textIdProduto.setText(null);` ao método `limparProd()` (ver seção de limpar).

---

### Buscar por descrição

Na anotação original, a busca é feita pela descrição com comparação exata. No projeto, o método já usa `LIKE`, então a busca encontra o produto mesmo com parte do nome.

#### Controller

```java
public Produto buscarProd(String descricao) {
    try {
        String sql = """
                select idProduto, codigoBarras, descricao, categoria, precoCusto, precoVenda,
                       quantidade, estoqueMinimo, idFornecedor
                from produtos
                where descricao like ?
                """;

        Produto produto = null;
        Connection con = database.conectar();
        PreparedStatement stmt = con.prepareStatement(sql);

        stmt.setString(1, "%" + descricao.trim() + "%");
        ResultSet rs = stmt.executeQuery();

        if (rs.next()) {
            produto = new Produto();
            produto.setIdProduto(rs.getInt("idProduto"));
            produto.setCodigoBarras(rs.getString("codigoBarras"));
            produto.setDescricao(rs.getString("descricao"));
            produto.setCategoria(rs.getString("categoria"));
            produto.setPrecoCusto(rs.getDouble("precoCusto"));
            produto.setPrecoVenda(rs.getDouble("precoVenda"));
            produto.setQuantidade(rs.getInt("quantidade"));
            produto.setEstoqueMinimo(rs.getInt("estoqueMinimo"));
            produto.setIdFornecedor(rs.getInt("idFornecedor"));
        }

        rs.close();
        stmt.close();
        con.close();
        return produto;

    } catch (Exception e) {
        System.out.println("Erro em buscarProd: " + e);
        return null;
    }
}
```

| Trecho | Função |
|---|---|
| `"%" + descricao.trim() + "%"` | Busca parcial: "café" encontra "Café em pó", "Café solúvel" etc. |
| `if (rs.next())` | Pega só o primeiro resultado. Se houver mais de um, o restante é ignorado |
| `return null` | Indica "não encontrado" para a tela |

#### Botão Buscar

```java
btnBuscarProd.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {
        if (textDescricao.getText().isBlank()) {
            JOptionPane.showMessageDialog(null, "Informe o nome do produto");
            textDescricao.requestFocus();
        } else {
            Produto produtoEncontrado = controllerProduto.buscarProd(textDescricao.getText());

            if (produtoEncontrado != null) {
                produto = produtoEncontrado;
                textIdProduto.setText(String.valueOf(produtoEncontrado.getIdProduto()));
                textBarcode.setText(produtoEncontrado.getCodigoBarras() != null
                        ? produtoEncontrado.getCodigoBarras() : "");
                textCategoria.setText(produtoEncontrado.getCategoria());
                // ... demais campos com String.valueOf ...

                for (int i = 0; i < cboFornecedor.getItemCount(); i++) {
                    if (cboFornecedor.getItemAt(i).startsWith(produtoEncontrado.getIdFornecedor() + " - ")) {
                        cboFornecedor.setSelectedIndex(i);
                        break;
                    }
                }
                btnAdicionarProduto.setEnabled(false);
            } else {
                JOptionPane.showMessageDialog(null, "Produto não cadastrado");
                limparProd();
            }
        }
    }
});
```

| Comando | Função |
|---|---|
| `String.valueOf(x)` | Converte número em texto, porque `setText` só aceita `String` |
| `getItemAt(i)` / `getItemCount()` | Percorrem os itens do ComboBox |
| `startsWith(id + " - ")` | Reconhece o fornecedor pelo ID, já que cada item é "ID - Nome" |
| `setEnabled(false)` | Impede cadastrar de novo um produto que já existe |

> ⚠️ **Editar e Deletar não são controlados.** A anotação diz que, depois da busca, os botões Editar e Deletar são habilitados, e que o Limpar os desabilita. O código do projeto não faz isso: os dois botões ficam sempre ativos, mesmo sem produto carregado. Para seguir a anotação, acrescente:
> ```java
> btnupdateProd.setEnabled(true);    // dentro do if (produtoEncontrado != null)
> btnExcluirProd.setEnabled(true);
> ```
> e no `limparProd()`:
> ```java
> btnupdateProd.setEnabled(false);
> btnExcluirProd.setEnabled(false);
> ```

> ⚠️ **Variável local esconde o campo.** No listener do código de barras, a linha `Produto produto = controllerProduto.buscarCodigoBarras(barcode);` cria uma variável local com o mesmo nome do campo `produto`. Funciona, mas dentro desse bloco o campo fica inacessível. Um nome diferente, como `encontrado`, evita a confusão.

---

### Limpar campos

```java
void limparProd() {
    textBarcode.setText(null);
    textDescricao.setText(null);
    textCategoria.setText(null);
    textPrecoCusto.setText(null);
    textPrecoVenda.setText(null);
    textQuantidade.setText(null);
    textEstoqueMinimo.setText(null);
    textIDFornecedor.setText(null);
    cboFornecedor.setSelectedItem("Selecione");
    textBarcode.requestFocus();
    btnAdicionarProduto.setEnabled(true);
}
```

O botão Limpar só chama esse método:

```java
btnLimparProdutos.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {
        limparProd();
    }
});
btnLimparProdutos.setToolTipText("limparProd");
btnLimparProdutos.setIcon(new ImageIcon(frmProduto.class.getResource("/img/limpar3.png")));
btnLimparProdutos.setBounds(357, 359, 89, 76);
```

> ⚠️ **Tooltip com nome de método.** O texto que aparece ao passar o mouse é `"limparProd"`, que é o nome do método e não o que o usuário entende. Use `"Limpar campos"`.

> ⚠️ **O ID não é limpo.** A anotação diz que o método "apaga o ID do produto", mas `limparProd()` não tem `textIdProduto.setText(null);`. Essa linha precisa ser incluída, pelo mesmo motivo da seção de Deletar.

> ⚠️ **Editar e Deletar não são desabilitados.** A anotação diz que o método desabilita Editar e Deletar. O código não faz isso (ver a seção de busca).

---

### Relatório de produtos

O botão Relatório chama o método do controller:

```java
btnRelatorioProd.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {
        controllerProduto.gerarRelatorioProduto();
    }
});
btnRelatorioProd.setIcon(new ImageIcon(frmProduto.class.getResource("/img/relatorio.png")));
btnRelatorioProd.setBounds(260, 359, 89, 76);
```

> ⚠️ **Nome do método.** A anotação usa `gerarRelatorioProdutos()` (com `s`), mas o método do projeto se chama `gerarRelatorioProduto()`. Os dois nomes precisam ser idênticos na declaração e na chamada.

#### O que o método faz

O método `gerarRelatorioProduto()` consulta a tabela `produtos`, monta um PDF com OpenPDF e abre o arquivo no leitor padrão:

| Etapa | Código | Função |
|---|---|---|
| Consulta | `select ... from produtos order by descricao` | Lista os produtos em ordem alfabética |
| Documento | `new Document(PageSize.A4)` e `PdfWriter.getInstance(...)` | Cria o PDF em A4 no arquivo `produtos.pdf` |
| Título | `Paragraph("RELATÓRIO DOS PRODUTOS", fonteTitulo)` | Título centralizado e em negrito |
| Data | `DateTimeFormatter.ofPattern("dd/MM/yy HH:mm")` | Data e hora da emissão |
| Tabela | `new PdfPTable(4)` | Tabela de colunas |
| Linhas | `while (rs.next())` com `tabela.addCell(...)` | Preenche as células |
| Total | `"Total de produtos: " + quantidadeProd` | Contagem de registros, alinhada à direita |
| Abertura | `Desktop.getDesktop().open(arquivo)` | Abre o PDF |

> ⚠️ **Tabela com número de colunas errado.** O cabeçalho tem **9** títulos (`idProduto`, `codigoBarras`, `descricao`, `categoria`, `precoCusto`, `precoVenda`, `quantidade`, `estoqueMinimo`, `idFornecedor`), mas a tabela é criada com `new PdfPTable(4)` e `setWidths` com 4 valores. Com isso, as células se espalham em linhas erradas e o relatório fica desalinhado. Corrija para 9 colunas:
> ```java
> PdfPTable tabela = new PdfPTable(9);
> tabela.setWidths(new float[] {2f, 3f, 4f, 3f, 2f, 2f, 2f, 2f, 2f});
> ```

> ⚠️ **Ordem das células diferente do cabeçalho.** No `while`, as células são adicionadas na ordem `idProduto, codigoBarras, descricao, precoCusto, precoVenda, quantidade, estoqueMinimo, idFornecedor, categoria`. O cabeçalho segue `... precoCusto, precoVenda, quantidade, estoqueMinimo, idFornecedor` e termina em `categoria`. Ou seja, `categoria` aparece em posições diferentes no cabeçalho e nas linhas. Mantenha a mesma ordem nos dois. Exemplo:
> ```java
> // no cabeçalho e no while, nesta ordem:
> // idProduto, codigoBarras, descricao, categoria, precoCusto, precoVenda, quantidade, estoqueMinimo, idFornecedor
> tabela.addCell(rs.getString("idProduto"));
> tabela.addCell(rs.getString("codigoBarras"));
> tabela.addCell(rs.getString("descricao"));
> tabela.addCell(rs.getString("categoria"));
> tabela.addCell(rs.getString("precoCusto"));
> tabela.addCell(rs.getString("precoVenda"));
> tabela.addCell(rs.getString("quantidade"));
> tabela.addCell(rs.getString("estoqueMinimo"));
> tabela.addCell(rs.getString("idFornecedor"));
> ```

> ⚠️ **Nove colunas são muitas para A4 em retrato.** Com nove colunas, o texto fica apertado. Se o relatório for para impressão, considere `PageSize.A4.rotate()` (paisagem).

> ⚠️ **Arquivo fica aberto se houver erro.** O `documento.close()` está no fim do método. Se uma exceção acontecer antes, o `catch` imprime o erro e o `Document` não é fechado. Mova o fechamento para um bloco `finally`, como indica a anotação.

> ⚠️ **Caminho relativo.** `produtos.pdf` é gravado na pasta de trabalho da aplicação, que normalmente é a pasta do projeto no Eclipse. Se não encontrar o arquivo, confira essa pasta.

---

### Passo a passo de teste

```
1. Executar frmProduto (Ctrl + F11)
2. Cadastrar um produto de teste
3. Digitar o código de barras e apertar Enter → campos preenchidos
4. Alterar um preço e clicar em Editar → mensagem de alteração e campos limpos
5. Buscar pela descrição (parte do nome) e clicar em Buscar → campos preenchidos
6. Clicar em Deletar, confirmar com Sim → mensagem de sucesso
7. Clicar em Deletar de novo → deve aparecer "Busque o produto..." (depende da correção do ID)
8. Clicar em Limpar → campos vazios, ID vazio (depende da correção)
9. Clicar em Relatório → PDF abre com as 9 colunas e os produtos em ordem alfabética
```

---

### Resumo do CRUD com os nomes reais

| Operação | Método do controller | Botão | Retorno hoje | Retorno recomendado |
|---|---|---|---|---|
| Create | `adicionar(Produto)` | Adicionar | `boolean` | `boolean` ✅ |
| Read (código) | `buscarCodigoBarras(String)` | Enter no campo de código | `Produto` ou `null` | ✅ |
| Read (descrição) | `buscarProd(String)` | Buscar | `Produto` ou `null` | ✅ |
| Update | `editarProduto(Produto)` | Editar | `void` | `boolean` |
| Delete | `delete(int)` | Deletar | `void` | `boolean` |
| Relatório | `gerarRelatorioProduto()` | Relatório | `void` | — |

---

### Referência rápida

```java
// Buscar por descrição (parte do nome)
stmt.setString(1, "%" + descricao.trim() + "%");

// Atualizar pela chave
stmt.setInt(9, produto.getIdProduto());

// Apagar pela chave
stmt.setInt(1, idProduto);

// Converter número para texto na tela
textPrecoVenda.setText(String.valueOf(produto.getPrecoVenda()));

// Limpar a chave e os campos
textIdProduto.setText(null);
```

| Conceito | Função |
|---|---|
| `setEnabled(true/false)` | Liga ou desliga um botão |
| `startsWith()` | Reconhece o item do ComboBox pelo ID |
| `PdfPTable(n)` | Cria uma tabela PDF com `n` colunas |
| `Desktop.getDesktop().open()` | Abre o arquivo no programa padrão |

## Dashboard e Botão Sair na Tela Principal (Projeto GB-PDV)

### Ideia principal

Esta aula colocou três cards na tela principal (`Main`) para mostrar, de relance, a situação do estoque:

| Card | O que mostra | Método do controller | Label no Main |
|---|---|---|---|
| **Produtos** | Total de produtos cadastrados | `contarProdutos()` | `lblDashQuantidade` |
| **Estoque Baixo** | Produtos com quantidade igual ou abaixo do mínimo, mas não zerada | `contarEstoqueBaixo()` | `lblDashRepor` |
| **Sem Estoque** | Produtos com quantidade igual a zero | `contarEstoqueZerado()` | `lblDashZerado` |

Além dos cards, a aula adicionou o evento do botão **Sair**, que pede confirmação antes de fechar o programa.

---

### Controller — contagens com COUNT(*)

Cada card usa uma consulta com `count(*)`, que devolve um único número. Os três métodos seguem o mesmo padrão:

```java
public int contarProdutos() {
    try {
        String sql = """
                select count(*) as total from produtos
                """;

        Connection con = database.conectar();
        PreparedStatement stmt = con.prepareStatement(sql);
        ResultSet rs = stmt.executeQuery();

        int total = 0;
        if (rs.next()) {
            total = rs.getInt("total");
        }

        rs.close();
        stmt.close();
        con.close();
        return total;

    } catch (Exception e) {
        System.out.println("Erro ao contar produtos" + e);
        return 0;
    }
}
```

As outras duas consultas mudam só o `WHERE`:

```sql
-- Estoque baixo: abaixo ou igual ao mínimo, mas diferente de zero
select count(*) as total from produtos
where quantidade <= estoqueMinimo
and quantidade != 0

-- Sem estoque: quantidade zerada
select count(*) as total
from produtos
where quantidade = 0
```

| Trecho | Função |
|---|---|
| `count(*) as total` | Conta as linhas e dá o nome `total` ao resultado |
| `rs.next()` | Avança para a única linha devolvida pelo `count` |
| `rs.getInt("total")` | Lê o número pelo nome da coluna (o alias `total`) |
| `quantidade <= estoqueMinimo` | Compara duas colunas da mesma linha |
| `and quantidade != 0` | Separa o "estoque baixo" do "sem estoque", que têm cards próprios |
| `return 0` no `catch` | Se o banco falhar, o card mostra 0 sem travar a tela |

> ⚠️ **Texto do card não bate com a consulta.** O rótulo diz "abaixo do mínimo cadastrado", mas a consulta usa `<=`, ou seja, inclui os produtos que estão exatamente no mínimo. Se a regra for "abaixo", troque para `quantidade < estoqueMinimo`. Se a regra for "chegou ao mínimo", mantenha o `<=` e ajuste o texto do card.

> ⚠️ **Erro silencioso.** Quando a conexão falha, cada método devolve `0`. O card mostra 0 como se não houvesse problema. Vale mostrar o estado da conexão junto (o `MySQL Desconectado` do rodapé já faz isso, mas só no início).

---

### Main — atualizarDashboard()

O controller é criado no topo da classe, para estar disponível em todos os métodos:

```java
public class Main extends JFrame {
    // ...
    Database db = new Database();
    ProdutoController controllerProduto = new ProdutoController();

    private JLabel lblDashQuantidade;
    private JLabel lblDashRepor;
    private JLabel lblDashZerado;
    // ...
}
```

O método busca os três números e escreve nos labels:

```java
private void atualizarDashboard() {
    // Card quantidade de produtos
    int totalProduto = controllerProduto.contarProdutos();
    lblDashQuantidade.setText(String.valueOf(totalProduto));

    // Card produtos estoque baixo
    int estoqueBaixo = controllerProduto.contarEstoqueBaixo();
    lblDashRepor.setText(String.valueOf(estoqueBaixo));

    // Card produtos estoque zerado
    int estoqueZerado = controllerProduto.contarEstoqueZerado();
    lblDashZerado.setText(String.valueOf(estoqueZerado));
}
```

E é chamado no fim do construtor, depois de criar todos os componentes:

```java
if (db.testarConexao() == true) {
    lblMysql.setText("MySQL Conectado");
    lblStatus.setForeground(Color.GREEN);
} else {
    lblMysql.setText("MySQL Desconectado");
    lblStatus.setForeground(Color.RED);
}
atualizarData();
atualizarDashboard();
```

> ⚠️ **A ordem importa.** `atualizarDashboard()` só pode ser chamado depois que os labels `lblDashQuantidade`, `lblDashRepor` e `lblDashZerado` foram criados. Se a chamada ficar antes, o `setText` cai em `null` e a janela não abre.

> ⚠️ **O dashboard não atualiza sozinho.** Ele é calculado uma vez, quando a `Main` abre. Se você cadastrar, excluir ou editar um produto na tela de produtos, os cards continuam com os números antigos até fechar e abrir o sistema de novo. Para atualizar, a `Main` precisa ser avisada quando a janela de produtos fecha. Uma forma simples é chamar `atualizarDashboard()` quando a janela `frmProduto` é fechada:
> ```java
> btnProdutos.addActionListener(new ActionListener() {
>     public void actionPerformed(ActionEvent e) {
>         frmProduto produto = new frmProduto();
>         produto.setDefaultCloseOperation(JDialog.DISPOSE_ON_CLOSE);
>         produto.addWindowListener(new java.awt.event.WindowAdapter() {
>             @Override
>             public void windowClosed(java.awt.event.WindowEvent e) {
>                 atualizarDashboard();     // recalcula os cards ao fechar
>             }
>         });
>         produto.setVisible(true);
>     }
> });
> ```
> Para isso, o método `atualizarDashboard()` deve sair do `private` ou ser chamado de dentro da própria classe `Main`, como no exemplo.

> ⚠️ **Nome da classe da tela de fornecedores.** O `btnFornecedores` cria `new frmFonecedor()`. Nas anotações anteriores a classe se chama `FrmFornecedor`, e o nome está escrito com "Fonecedor" (sem o "r"). Use exatamente o nome do arquivo `.java` que está no pacote `view`.

---

### Botão Sair — confirmação antes de fechar

```java
btnSair = new JButton("Sair");
btnSair.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {
        int resposta = JOptionPane.showConfirmDialog(null,
                "Deseja realmente sair do sistema",
                "Confirmar saída", JOptionPane.YES_NO_OPTION);

        System.out.print(resposta);
        if (resposta == 0) {
            System.exit(0);
        }
    }
});
```

| Trecho | Função |
|---|---|
| `showConfirmDialog(..., YES_NO_OPTION)` | Mostra a pergunta com botões Sim e Não |
| `resposta == 0` | Verifica se foi escolhido "Sim" (`0` é o valor de `YES_OPTION`) |
| `System.exit(0)` | Encerra a aplicação inteira com código de saída normal |

> ⚠️ **Número mágico.** `resposta == 0` funciona porque `JOptionPane.YES_OPTION` vale `0`, mas o número não diz o que significa. Use a constante, como nas seções de exclusão:
> ```java
> if (resposta == JOptionPane.YES_OPTION) {
>     System.exit(0);
> }
> ```

> ⚠️ **`System.out.print(resposta)` é depuração.** A linha imprime um número no console sem texto, e não tem função no programa. Pode ser removida.

> 💡 `System.exit(0)` encerra a JVM inteira, inclusive as janelas abertas (`frmProduto`, `Sobre`). Se o sistema tiver algo a salvar antes de sair, faça isso antes do `exit`.

---

### Passo a passo de teste

```
1. Executar Main (Ctrl + F11) e observar os três cards
2. Conferir os números no MySQL Workbench:
```

```sql
USE gbpdv;
select count(*) from produtos;
select count(*) from produtos where quantidade <= estoqueMinimo and quantidade != 0;
select count(*) from produtos where quantidade = 0;
```

```
3. Cadastrar um produto com quantidade 0 → card "Sem Estoque" deve subir
   (depende da correção de atualização ao fechar a tela de produtos)
4. Clicar em Sair → aparecer a pergunta
5. Clicar em Não → o sistema continua aberto
6. Clicar em Sair e depois em Sim → o sistema fecha
```

---

### Erros comuns

| Erro | Causa / correção |
|---|---|
| Card mostra 0 mesmo com produtos cadastrados | Conexão falhou (o `catch` devolve 0). Ver o console |
| Card desatualizado depois de cadastrar | `atualizarDashboard()` só roda na abertura. Chamar ao fechar `frmProduto` |
| Janela não abre | `atualizarDashboard()` chamado antes de criar os labels |
| Sair não pergunta nada | Evento não está ligado ao botão (faltou `addActionListener`) |

---

### Referência rápida

```java
// Contar registros que atendem a uma condição
select count(*) as total from produtos where quantidade = 0

// Ler o número
int total = rs.getInt("total");

// Mostrar no card
lblDashZerado.setText(String.valueOf(total));

// Confirmação antes de sair
if (resposta == JOptionPane.YES_OPTION) {
    System.exit(0);
}
```

| Conceito | Função |
|---|---|
| `count(*)` | Conta linhas que atendem a uma condição |
| Alias `as total` | Dá um nome à coluna para ler com `getInt("total")` |
| `atualizarDashboard()` | Recalcula e mostra os três cards |
| `System.exit(0)` | Encerra o programa |

## CRUD de Clientes: Model Cliente, ClienteController e frmCliente (Atividade Prática do Projeto GB-PDV)

### Ideia principal

Atividade feita no mesmo projeto GB-PDV, aplicando o que foi visto com produtos e fornecedores. A estrutura segue o padrão MVC:

| Camada | Classe | Responsabilidade |
|---|---|---|
| **Model** | `Cliente` | Guarda os dados do cliente (id, nome, fone, email) |
| **Controller** | `ClienteController` | Executa o CRUD no MySQL com `PreparedStatement` |
| **View** | `frmCliente` | Tela modal com campos, validação e botões de ação |

> 💡 A tabela `clientes` precisa existir no banco `gbpdv`. Um modelo compatível com o código é:
> ```sql
> create table clientes (
>     idCliente int not null auto_increment,
>     nome varchar(50) not null,
>     fone varchar(20),
>     email varchar(50),
>     primary key (idCliente)
> ) default charset = utf8;
> ```

---

### Model — Cliente

```java
package model;

public class Cliente {

    // Atributos privados, com os mesmos nomes das colunas da tabela
    private int idCliente;
    private String nome;
    private String fone;
    private String email;

    // --- GETTERS E SETTERS ---
    public int getIdCliente() { return idCliente; }
    public void setIdCliente(int idCliente) { this.idCliente = idCliente; }

    public String getNome() { return nome; }
    public void setNome(String nome) { this.nome = nome; }

    public String getFone() { return fone; }
    public void setFone(String fone) { this.fone = fone; }

    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
}
```

> 💡 O model segue o mesmo padrão de `Produto` e `Fornecedor`: atributos privados e getters e setters gerados pelo Eclipse. Os nomes dos atributos batem com as colunas, o que facilita ler e gravar os dados.

---

### Controller — ClienteController

#### Create — adicionar

```java
public boolean adicionar(Cliente cliente) {
    try {
        String sql = """
                insert into clientes(nome, fone, email)
                values(?, ?, ?)
                """;

        Connection con = database.conectar();
        PreparedStatement stmt = con.prepareStatement(sql);

        stmt.setString(1, cliente.getNome().trim());

        if (cliente.getFone() == null || cliente.getFone().isBlank()) {
            stmt.setNull(2, Types.VARCHAR);       // campo opcional: grava NULL
        } else {
            stmt.setString(2, cliente.getFone().trim());
        }

        if (cliente.getEmail() == null || cliente.getEmail().isBlank()) {
            stmt.setNull(3, Types.VARCHAR);
        } else {
            stmt.setString(3, cliente.getEmail().trim());
        }

        stmt.executeUpdate();
        stmt.close();
        con.close();
        return true;

    } catch (Exception e) {
        System.out.println("Erro ao adicionar o cliente: " + e);
        return false;
    }
}
```

| Trecho | Função |
|---|---|
| `values(?, ?, ?)` | Três curingas, um para cada coluna gravada. O `idCliente` é gerado pelo `auto_increment` |
| `trim()` | Remove espaços no início e no fim antes de gravar |
| `setNull(2, Types.VARCHAR)` | Fone e e-mail são opcionais. Se ficarem vazios, o banco recebe `NULL` |
| `return true / false` | Informa a tela se a inclusão deu certo |

> ⚠️ **O `catch` esconde o motivo da falha.** Hoje o erro aparece só no console. Quando o banco recusar a gravação, a tela mostra apenas "Não foi possível adicionar o cliente", sem dizer o motivo. Para o operador entender, a tela pode mostrar a mensagem da exceção.

#### Read — buscarCliente

```java
public Cliente buscarCliente(String nome) {
    try {
        String sql = """
                select idCliente, nome, fone, email
                from clientes
                where nome like ?
                """;

        Cliente cliente = null;
        Connection con = database.conectar();
        PreparedStatement stmt = con.prepareStatement(sql);

        stmt.setString(1, "%" + nome.trim() + "%");
        ResultSet rs = stmt.executeQuery();

        if (rs.next()) {
            cliente = new Cliente();
            cliente.setIdCliente(rs.getInt("idCliente"));
            cliente.setNome(rs.getString("nome"));
            cliente.setFone(rs.getString("fone"));
            cliente.setEmail(rs.getString("email"));
        }

        rs.close();
        stmt.close();
        con.close();
        return cliente;

    } catch (Exception e) {
        System.out.println("Erro ao buscar o cliente: " + e);
        return null;
    }
}
```

> ⚠️ **Só o primeiro cliente é devolvido.** Com `if (rs.next())`, se houver dois clientes com "Maria" no nome, a busca traz apenas um, sem aviso. Use o `codigo` ou um campo único (como o e-mail) para identificar o cliente, ou mostre uma lista quando houver mais de um resultado.

#### Update — editarCliente

```java
public void editarCliente(Cliente cliente) {
    try {
        String sql = """
                update clientes
                set nome = ?, fone = ?, email = ?
                where idCliente = ?
                """;

        Connection con = database.conectar();
        PreparedStatement stmt = con.prepareStatement(sql);

        stmt.setString(1, cliente.getNome().trim());
        // fone e email com a mesma verificação do adicionar (setNull se vazio)
        // ...
        stmt.setInt(4, cliente.getIdCliente());   // 4º "?" -> chave do WHERE

        stmt.executeUpdate();
        stmt.close();
        con.close();
    } catch (Exception e) {
        System.out.println("Erro ao editar o cliente: " + e);
    }
}
```

> ⚠️ **Sucesso mesmo com falha.** Assim como nos produtos, `editarCliente` devolve `void`. A tela mostra "Dados do cliente alterados" mesmo quando o `UPDATE` falha. A correção é a mesma: devolver `boolean` e a tela decidir a mensagem.

#### Delete — delete

```java
public void delete(int idCliente) {
    try {
        String sql = """
                delete from clientes
                where idCliente = ?
                """;

        Connection con = database.conectar();
        PreparedStatement stmt = con.prepareStatement(sql);
        stmt.setInt(1, idCliente);
        stmt.executeUpdate();
        stmt.close();
        con.close();
    } catch (Exception e) {
        System.out.println("Erro ao excluir cliente: " + e);
    }
}
```

> ⚠️ **Mesma falha silenciosa do Delete de produtos.** O método devolve `void` e engole a exceção. Ao excluir um cliente que tenha vendas registradas (quando a tabela de vendas existir), o banco pode recusar e a tela mostra "Cliente excluído com sucesso" mesmo assim. Devolver `boolean` resolve.

---

### View — frmCliente

#### Estrutura

A tela é um `JDialog` modal com:

| Componente | Variável | Função |
|---|---|---|
| Campo ID | `textId` | Desabilitado. Preenchido pela busca |
| Campo nome | `textCliente` | Obrigatório, com `Validador(50)` |
| Campo e-mail | `textEmail` | Opcional, com `Validador(50)` |
| Campo fone | `textFone` | Opcional, com `Validador(20)` |
| Botões | `btnAdicionar`, `btnBuscarCliente`, `btnDeletarCliente`, `btnEditarCliente`, `btnLimparCliente` | Ações do CRUD |

#### Adicionar

```java
btnAdicionar.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {
        if (textCliente.getText().isBlank()) {
            JOptionPane.showMessageDialog(null, "Preencha o nome do cliente");
            textCliente.requestFocus();
        } else {
            cliente.setNome(textCliente.getText());
            cliente.setFone(textFone.getText());
            cliente.setEmail(textEmail.getText());

            boolean sucesso = controllerCliente.adicionar(cliente);
            if (sucesso) {
                JOptionPane.showMessageDialog(null, "Cliente adicionado com sucesso");
                limparClientes();
            } else {
                JOptionPane.showMessageDialog(null, "Não foi possível adicionar o cliente");
            }
        }
    }
});
```

#### Buscar

```java
Cliente clienteEncontrado = controllerCliente.buscarCliente(textCliente.getText());

if (clienteEncontrado != null) {
    cliente = clienteEncontrado;
    textId.setText(String.valueOf(clienteEncontrado.getIdCliente()));
    textCliente.setText(clienteEncontrado.getNome());
    textFone.setText(clienteEncontrado.getFone() != null ? clienteEncontrado.getFone() : "");
    textEmail.setText(clienteEncontrado.getEmail() != null ? clienteEncontrado.getEmail() : "");
    btnAdicionar.setEnabled(false);      // modo Edição: não pode duplicar
} else {
    JOptionPane.showMessageDialog(null, "Cliente não cadastrado");
    limparClientes();
}
```

| Trecho | Função |
|---|---|
| `cliente = clienteEncontrado` | Passa o objeto encontrado para o campo usado pelas outras ações |
| `getFone() != null ? ... : ""` | Evita mostrar "null" na tela quando o campo estava vazio no banco |
| `btnAdicionar.setEnabled(false)` | Impede cadastrar o mesmo cliente de novo |

#### Editar e Deletar

```java
// Editar
if (textId.getText().isBlank()) {
    JOptionPane.showMessageDialog(null, "Busque o cliente antes de editar");
    textCliente.requestFocus();
} else if (textCliente.getText().isBlank()) {
    JOptionPane.showMessageDialog(null, "Preencha o nome do cliente");
    textCliente.requestFocus();
} else {
    cliente.setIdCliente(Integer.parseInt(textId.getText()));
    // ... demais campos ...
    controllerCliente.editarCliente(cliente);
    JOptionPane.showMessageDialog(null, "Dados do cliente alterados");
    limparClientes();
}
```

```java
// Deletar
if (textId.getText().isBlank()) {
    JOptionPane.showMessageDialog(null, "Busque o cliente antes de excluir");
    textCliente.requestFocus();
} else {
    int idCliente = Integer.parseInt(textId.getText());
    int conf = JOptionPane.showConfirmDialog(null,
            "Deseja realmente excluir este cliente?", "Atenção!", JOptionPane.YES_NO_OPTION);

    if (conf == JOptionPane.YES_OPTION) {
        controllerCliente.delete(idCliente);
        limparClientes();
        JOptionPane.showMessageDialog(null, "Cliente excluído com sucesso");
    }
}
```

> ⚠️ **Editar usa o objeto `cliente` do campo.** O `cliente` é reaproveitado entre operações. Depois de uma busca, ele recebe o id do cliente encontrado. Como o editar sempre define `setIdCliente(...)` a partir de `textId`, o id fica certo. Mas depois de limpar, o objeto guarda os dados antigos até o próximo preenchimento. Isso não causa erro hoje, porque todos os campos são sobrescritos antes do uso. Crie um `Cliente` novo em cada ação para deixar o fluxo mais claro.

#### Limpar

```java
void limparClientes() {
    textId.setText(null);
    textCliente.setText(null);
    textEmail.setText(null);
    textFone.setText(null);
    textCliente.requestFocus();
    btnAdicionar.setEnabled(true);
}
```

> ✅ Este método já limpa o `textId`, diferente do `limparProd()` de produtos, que ainda não faz isso.

---

### Pontos de atenção

| Item | O que observar |
|---|---|
| `editarCliente` e `delete` com `void` | Mensagem de sucesso mesmo com falha. Devolver `boolean` |
| Busca por nome | Traz só o primeiro resultado. Clientes com nome igual se confundem |
| E-mail sem validação | O campo aceita qualquer texto. Um e-mail como `abc` é gravado sem reclamação |
| Botões Editar e Deletar | Ficam sempre ativos. Podem ser desabilitados quando não há cliente carregado, como na lógica de produtos |
| Erro sem motivo na tela | Quando o banco recusa, a tela não diz o porquê |

---

### Referência rápida

```java
// Campo opcional: NULL quando vazio
if (campo == null || campo.isBlank()) {
    stmt.setNull(2, Types.VARCHAR);
} else {
    stmt.setString(2, campo.trim());
}

// Busca parcial pelo nome
stmt.setString(1, "%" + nome.trim() + "%");
```

| Conceito | Função |
|---|---|
| `Types.VARCHAR` | Tipo SQL usado no `setNull` |
| `trim()` | Remove espaços das extremidades |
| `setNull(índice, tipo)` | Grava NULL em um campo opcional |
| `cliente = clienteEncontrado` | Reaproveita o objeto na edição e exclusão |

## Resumo do Projeto GB-PDV

### Visão geral

O GB-PDV é um sistema de ponto de venda e controle de estoque feito em **Java Swing**, com banco **MySQL** conectado por **JDBC**. Cada aula acrescentou uma parte do sistema.

| Pacote | Conteúdo |
|---|---|
| `database` | Classe `Database`, que abre a conexão com o MySQL |
| `model` | `Fornecedor`, `Produto` e `Cliente` (JavaBeans com getters e setters) |
| `controller` | `FornecedorController`, `ProdutoController` e `ClienteController`, com o SQL e o acesso ao banco |
| `view` | `Main`, `Sobre`, `frmFornecedor`, `frmProduto` e `frmCliente` |
| `utils` | `Validador`, que limita tamanho e tipo de dado nos campos |

> 💡 A separação em `model`, `controller` e `view` é o padrão **MVC**. A tela nunca escreve SQL: ela chama o controller, que fala com o banco.

---

### Banco de dados

O banco se chama `gbpdv`, com as tabelas `fornecedores`, `produtos` e `clientes`.

| Tabela | Destaques |
|---|---|
| `fornecedores` | Chave primária `idFornecedor` com `AUTO_INCREMENT` |
| `produtos` | Chave estrangeira `idFornecedor` ligando cada produto a um fornecedor. `codigoBarras` é `UNIQUE` |
| `clientes` | Telefone e e-mail opcionais, gravados como `NULL` quando vazios |

---

### Funcionalidades por módulo

| Módulo | O que o usuário faz |
|---|---|
| **Tela principal** | Navega pelo painel lateral, vê o status da conexão (verde ou vermelho), a data atual e três cards de estoque. O botão Sair pede confirmação |
| **Fornecedores** | Cadastra, busca pelo nome, edita, exclui e limpa |
| **Produtos** | CRUD completo. Busca pelo código de barras (tecla Enter) ou pela descrição. Escolhe o fornecedor em um `JComboBox`. Gera relatório em PDF |
| **Clientes** | CRUD completo com busca por nome e campos opcionais |
| **Sobre** | Janela modal com os dados do sistema e um link para o GitHub |

---

### Dashboard da tela principal

| Card | Regra | Método |
|---|---|---|
| Total de produtos | Todos os produtos cadastrados | `contarProdutos()` |
| Estoque baixo | `quantidade <= estoqueMinimo` e `quantidade != 0` | `contarEstoqueBaixo()` |
| Sem estoque | `quantidade = 0` | `contarEstoqueZerado()` |

---

### Principais aprendizados

| Tema | Onde foi usado |
|---|---|
| JDBC e `DriverManager` | `Database` e todos os controllers |
| `PreparedStatement` com `?` | Todas as operações, para evitar SQL Injection |
| `ResultSet` e `rs.next()` | Buscas e relatórios |
| `executeUpdate()` e `executeQuery()` | Create, Update, Delete e Read |
| Retorno `boolean` | `adicionar` e a comunicação entre controller e tela |
| `JOptionPane` | Avisos, confirmações e mensagens |
| `JComboBox<String>` | Lista de fornecedores |
| `Validador` (`PlainDocument`) | Limite de caracteres e tipo nos campos |
| OpenPDF | Relatório de produtos em PDF |
| `Desktop` | Abrir o PDF e o link do GitHub |

## Glossário: O que cada comando do projeto faz

Esta seção reúne, em ordem de aparição no projeto, o que cada comando faz. Os exemplos vêm dos arquivos do GB-PDV.

### Campos de texto (JTextField)

| Comando | O que faz | Exemplo no projeto |
|---|---|---|
| `getText()` | Lê o texto digitado no campo | `textCliente.getText()` |
| `isBlank()` | Verdadeiro se o texto estiver vazio ou só com espaços | `textCliente.getText().isBlank()` (checa campo obrigatório) |
| `trim()` | Remove espaços no início e no fim | `cliente.getNome().trim()` antes de gravar |
| `setText(texto)` | Escreve um texto no campo | `textDescricao.setText(produto.getDescricao())` |
| `setText(null)` | Apaga o conteúdo do campo | `textBarcode.setText(null)` dentro do `limparProd()` |
| `setEnabled(true/false)` | Liga ou desliga um campo ou botão | `btnAdicionarProduto.setEnabled(false)` depois de achar um produto |
| `requestFocus()` | Coloca o cursor no componente | `textDescricao.requestFocus()` depois de um aviso |
| `setDocument(new Validador(n))` | Aplica a regra de validação ao campo (tamanho e tipo) | `textPrecoCusto.setDocument(new Validador(10, "decimal"))` |
| `setColumns(n)` | Define a largura do campo em colunas | `textCliente.setColumns(10)` |
| `setToolTipText(texto)` | Texto que aparece ao passar o mouse | `btnAdicionarProduto.setToolTipText("Adicionar Produto")` |

---

### Conversão de tipos

| Comando | O que faz | Exemplo no projeto |
|---|---|---|
| `Integer.parseInt(texto)` | Transforma texto em `int` | `Integer.parseInt(textQuantidade.getText())` |
| `Double.parseDouble(texto)` | Transforma texto em `double` | `Double.parseDouble(textPrecoVenda.getText().replace(",", "."))` |
| `replace(",", ".")` | Troca vírgula por ponto, para o Java entender o decimal | Dentro do `parseDouble` do preço |
| `String.valueOf(valor)` | Transforma número ou objeto em `String` | `textId.setText(String.valueOf(cliente.getIdCliente()))` |
| `toFixed(2)` | Mostra o número com duas casas decimais (JavaScript) | Ver a wiki de JavaScript |

> ⚠️ `Integer.parseInt("")` lança exceção. Por isso o código checa `isBlank()` antes de converter.

---

### Textos e comparações

| Comando | O que faz | Exemplo no projeto |
|---|---|---|
| `equals(texto)` | Compara dois textos pelo conteúdo | `selecionado.equals("Selecione")` |
| `split(" - ")` | Divide um texto em partes, usando o separador | `"3 - Distribuidora".split(" - ")[0]` devolve `"3"` |
| `[0]` | Pega a primeira parte do resultado do `split` | `split(" - ")[0]` pega o ID |
| `startsWith(texto)` | Verdadeiro se o texto começar com o trecho | `item.startsWith(id + " - ")` |
| `+` | Junta textos e números | `"Total: " + quantidadeProd` |
| `? :` (ternário) | Escolhe um valor entre dois, numa linha só | `getFone() != null ? getFone() : ""` |

---

### Caixas de diálogo (JOptionPane)

| Comando | O que faz | Exemplo no projeto |
|---|---|---|
| `showMessageDialog(null, texto)` | Mostra um aviso com botão OK | `JOptionPane.showMessageDialog(null, "Preencha o nome do cliente")` |
| `showConfirmDialog(..., YES_NO_OPTION)` | Pergunta Sim ou Não e devolve a escolha | Confirmação antes de excluir |
| `YES_OPTION` | Valor que representa o "Sim" | `if (conf == JOptionPane.YES_OPTION)` |
| `NO_OPTION` | Valor que representa o "Não" | `if (resposta == JOptionPane.NO_OPTION)` |

---

### Combo box (JComboBox)

| Comando | O que faz | Exemplo no projeto |
|---|---|---|
| `addItem(item)` | Adiciona uma opção | `cboFornecedor.addItem("Selecione")` |
| `removeAllItems()` | Apaga todas as opções | Início do `carregarFornecedor()` |
| `getItemCount()` | Quantas opções existem | Limite do `for` |
| `getItemAt(i)` | Pega a opção da posição `i` | `cboFornecedor.getItemAt(i)` |
| `getSelectedItem()` | Pega a opção escolhida | `(String) cboFornecedor.getSelectedItem()` |
| `setSelectedIndex(i)` | Seleciona a opção da posição `i` | Depois de achar o fornecedor do produto |
| `setSelectedItem(item)` | Seleciona uma opção pelo texto | `cboFornecedor.setSelectedItem("Selecione")` |

---

### Janelas e eventos

| Comando | O que faz | Exemplo no projeto |
|---|---|---|
| `addActionListener(...)` | Executa código quando o botão é clicado | Eventos de todos os botões |
| `addKeyListener(new KeyAdapter(){...})` | Executa código quando uma tecla é pressionada | Campo de código de barras |
| `KeyEvent.VK_ENTER` | Código da tecla Enter | `if (e.getKeyCode() == KeyEvent.VK_ENTER)` |
| `setLocationRelativeTo(null)` | Centraliza a janela na tela | Construtor de `frmProduto` |
| `setModal(true)` | Bloqueia as outras janelas até fechar esta | Construtor das telas de cadastro |
| `setVisible(true)` | Mostra a janela | `frmProduto dialog = ...; dialog.setVisible(true)` |
| `setDefaultCloseOperation(...)` | Define o que acontece ao fechar a janela | `DISPOSE_ON_CLOSE` e `EXIT_ON_CLOSE` |
| `setEnabled(false)` em JDialog | Trava a janela | Usado com `setModal` |
| `FlatLightLaf.setup()` | Aplica o tema claro do FlatLaf | No `main` |
| `System.exit(0)` | Encerra o programa | Botão Sair |

---

### Banco de dados (JDBC)

| Comando | O que faz | Exemplo no projeto |
|---|---|---|
| `database.conectar()` | Abre a conexão com o MySQL | Início de cada método do controller |
| `prepareStatement(sql)` | Prepara o SQL com `?` para os valores | Todos os métodos |
| `setString(i, valor)` | Preenche o `?` de número `i` com texto | `stmt.setString(1, produto.getDescricao())` |
| `setInt(i, valor)` | Preenche o `?` com número inteiro | `stmt.setInt(9, produto.getIdProduto())` |
| `setDouble(i, valor)` | Preenche o `?` com decimal | `stmt.setDouble(4, produto.getPrecoCusto())` |
| `setNull(i, Types.VARCHAR)` | Grava `NULL` no `?` | Campo opcional vazio |
| `executeUpdate()` | Executa INSERT, UPDATE ou DELETE | Create, Update e Delete |
| `executeQuery()` | Executa SELECT e devolve o resultado | Read e relatórios |
| `rs.next()` | Avança para a próxima linha; `false` quando acabam | `if (rs.next())` ou `while (rs.next())` |
| `rs.getString("coluna")` | Lê o texto de uma coluna da linha atual | `rs.getString("descricao")` |
| `rs.getInt("coluna")` | Lê um inteiro de uma coluna | `rs.getInt("idProduto")` |
| `rs.getDouble("coluna")` | Lê um decimal de uma coluna | `rs.getDouble("precoVenda")` |
| `close()` | Fecha `rs`, `stmt` e `con` para liberar o banco | Fim de cada método |

---

### SQL usado no projeto

| Comando SQL | O que faz | Exemplo |
|---|---|---|
| `insert into tabela(...) values(...)` | Insere uma linha | Create de produtos e clientes |
| `select ... from tabela` | Lê linhas | Read e listagens |
| `where coluna = ?` | Filtra por valor exato | Busca pelo código de barras |
| `where coluna like ?` | Filtra por trecho (com `%`) | `"%" + nome + "%"` na busca por nome |
| `order by coluna` | Ordena o resultado | Listagens em ordem alfabética |
| `update tabela set ... where ...` | Altera linhas | Editar produto |
| `delete from tabela where ...` | Remove linhas | Excluir produto |
| `count(*) as total` | Conta as linhas | Cards do dashboard |
| `and` / `!=` / `<=` | Combinam ou comparam condições | `quantidade <= estoqueMinimo and quantidade != 0` |

---

### Relatório PDF (OpenPDF)

| Comando | O que faz | Exemplo no projeto |
|---|---|---|
| `new Document(PageSize.A4)` | Cria o documento em folha A4 | Relatório de produtos |
| `PdfWriter.getInstance(doc, new FileOutputStream(arq))` | Liga o documento a um arquivo | Grava o `produtos.pdf` |
| `document.open()` | Abre o documento para escrever | Antes de adicionar conteúdo |
| `document.add(elemento)` | Adiciona título, parágrafo ou tabela | `document.add(titulo)` |
| `new PdfPTable(n)` | Cria uma tabela com `n` colunas | `new PdfPTable(9)` |
| `tabela.addCell(texto)` | Adiciona uma célula na tabela | Cabeçalho e linhas |
| `setWidthPercentage(100)` | Faz a tabela ocupar a largura da página | Logo depois de criar a tabela |
| `document.close()` | Finaliza e grava o PDF | Fim do relatório |
| `Desktop.getDesktop().open(arq)` | Abre o arquivo no programa padrão | Depois de gerar o PDF |
| `LocalDateTime.now()` | Pega a data e a hora atuais | Data de emissão do relatório |

---

### Listas e controle de fluxo

| Comando | O que faz | Exemplo no projeto |
|---|---|---|
| `ArrayList<Tipo>` | Lista que cresce conforme se adicionam itens | `ArrayList<Fornecedor> lista` |
| `lista.add(item)` | Adiciona um item à lista | `lista.add(fornecedor)` |
| `for (Tipo x : lista)` | Percorre todos os itens de uma lista | `for (Fornecedor f : lista)` |
| `for (int i = 0; i < n; i++)` | Repete `n` vezes, com contador | Percorrer o ComboBox |
| `break` | Sai do laço na hora | Depois de achar o fornecedor |
| `if / else if / else` | Escolhe um caminho entre vários | Validação dos campos |
| `return` | Devolve um valor e encerra o método | `return true;` ou `return null;` |
| `try / catch` | Trata erros sem travar o programa | Todos os métodos do controller |
| `null` | Ausência de objeto | `Produto produto = null;` |

## Conceitos de Orientação a Objetos: Objeto, Parâmetros, Construtores e Métodos

Esta seção explica os termos básicos de POO usando as classes do GB-PDV como exemplo.

### Classe e objeto

| Conceito | O que é | Exemplo no projeto |
|---|---|---|
| **Classe** | Molde que descreve um tipo de coisa: quais dados ela tem e o que ela faz | `class Produto` (o modelo de um produto) |
| **Objeto** | Uma coisa real criada a partir da classe, com seus próprios dados | `Produto produto = new Produto();` |
| **`new`** | Cria um objeto na memória a partir da classe | `new Produto()`, `new ProdutoController()` |

> 💡 A classe é a **forma** de fazer biscoitos; o objeto é **cada biscoito** feito com ela. Você pode criar vários objetos da mesma classe, e cada um guarda seus próprios valores.

```java
Produto arroz = new Produto();    // objeto 1
Produto cafe = new Produto();     // objeto 2, separado do primeiro
arroz.setDescricao("Arroz 5kg");  // muda só o arroz
cafe.setDescricao("Café 500g");   // muda só o café
```

---

### Atributos

São as variáveis que ficam **dentro** da classe e guardam os dados de cada objeto.

```java
public class Produto {
    private int idProduto;        // atributo: número do produto
    private String descricao;     // atributo: nome do produto
    private double precoVenda;    // atributo: preço de venda
}
```

| Termo | Significado |
|---|---|
| Atributo | Variável declarada dentro da classe, fora dos métodos |
| `private` | Só a própria classe enxerga o atributo |
| Encapsulamento | Esconder os atributos e dar acesso só por métodos (getters e setters) |

---

### Métodos

São as **ações** que a classe sabe fazer. Um método tem: tipo de retorno, nome, parênteses (com ou sem parâmetros) e um bloco de código.

```java
public String getDescricao() {       // retorno String, sem parâmetros: devolve o nome
    return descricao;
}

public void setDescricao(String descricao) {   // void (não devolve nada), um parâmetro
    this.descricao = descricao;
}
```

| Parte | Função |
|---|---|
| `public` | Qualquer classe pode chamar o método |
| `String` / `void` | Tipo do que o método devolve. `void` = não devolve nada |
| `getDescricao` | Nome do método (sempre com verbo ou ação) |
| `()` | Lista de parâmetros (vazia neste caso) |
| `return` | Devolve o valor e encerra o método |

#### Como chamar um método

```java
produto.setDescricao("Arroz 5kg");        // chama o setter e passa um valor
String nome = produto.getDescricao();     // chama o getter e recebe um valor
```

---

### Parâmetros

São os valores que um método **recebe** para trabalhar. Ficam entre os parênteses da declaração.

```java
public boolean adicionar(Produto produto) {   // "produto" é o parâmetro
    // usa o produto recebido para gravar no banco
    return true;
}

// chamada: o argumento é o objeto que vai no lugar do parâmetro
controllerProduto.adicionar(produto);
```

| Termo | Significado |
|---|---|
| Parâmetro | Nome que aparece na **declaração** do método (`Produto produto`) |
| Argumento | Valor real que é passado na **chamada** (`produto`) |
| Vários parâmetros | Separados por vírgula: `delete(int idProduto)`, `buscarProd(String descricao)` |

> 💡 Parâmetros de tipo primitivo (`int`, `double`) recebem uma **cópia** do valor. Objetos recebem uma **referência**: quem recebe mexe no mesmo objeto que quem chamou.

---

### Construtores

É um método **especial**, com o mesmo nome da classe e sem tipo de retorno. Ele roda automaticamente quando o objeto é criado com `new`, e serve para dar valores iniciais.

```java
public class Produto {
    private String descricao;

    public Produto() {                      // construtor sem parâmetros
        this.descricao = "Sem descrição";   // valor inicial
    }

    public Produto(String descricao) {      // construtor com parâmetro
        this.descricao = descricao;
    }
}

Produto p1 = new Produto();                  // usa o primeiro construtor
Produto p2 = new Produto("Arroz 5kg");       // usa o segundo
```

| Pontos importantes | Detalhe |
|---|---|
| Nome | Igual ao da classe (`Produto`) |
| Retorno | Não tem tipo (nem `void`) |
| Quando roda | Ao usar `new` |
| Sobrecarga | Pode haver mais de um construtor, com parâmetros diferentes |
| Padrão | Se a classe não tiver nenhum construtor, o Java cria um sem parâmetros |

> ⚠️ No GB-PDV, as classes `Produto`, `Fornecedor` e `Cliente` usam o construtor padrão, e os valores são definidos depois pelos setters. Esse é o motivo de o código chamar `new Produto()` e depois `setDescricao(...)`.

---

### this

Dentro da classe, `this` é a palavra que se refere **ao próprio objeto**. Serve para diferenciar o atributo do parâmetro quando têm o mesmo nome.

```java
public void setDescricao(String descricao) {
    this.descricao = descricao;   // this.descricao = atributo; descricao = parâmetro
}
```

---

### Retorno

É o valor que um método devolve para quem o chamou. Usa a palavra `return`.

```java
public Produto buscarCodigoBarras(String codigo) {
    Produto produto = null;
    // ... se achar, preenche o produto ...
    return produto;          // devolve o produto encontrado, ou null
}
```

| Retorno | Quando usar |
|---|---|
| `void` | Quando o método só executa uma ação (ex.: `setDescricao`) |
| `boolean` | Quando a tela precisa saber se deu certo (ex.: `adicionar`) |
| Objeto (`Produto`) | Quando o método busca um dado (ex.: `buscarProd`) |
| `int` | Quando o método conta algo (ex.: `contarProdutos`) |

---

### null

Significa **ausência de objeto**: a variável existe, mas não aponta para nada.

```java
Produto produto = null;               // ainda não há produto
if (produto != null) {                // só usa se existir
    produto.getDescricao();
}
```

> ⚠️ Chamar um método em um objeto `null` gera `NullPointerException`. Por isso o código verifica `!= null` antes de usar o retorno das buscas.

---

### Modificadores de acesso

Controlam quem pode enxergar uma classe, atributo ou método.

| Modificador | Quem pode acessar |
|---|---|
| `public` | Qualquer classe |
| `private` | Só a própria classe |
| (sem nada) | Classes do mesmo pacote |
| `protected` | Mesmo pacote e subclasses |

---

### static

Pertence à **classe**, e não a um objeto. Pode ser usado sem `new`.

```java
public static void main(String[] args) {    // o Java chama o main sem criar objeto
    // ...
}
```

---

### Herança e polimorfismo (resumo)

| Conceito | O que é | Exemplo visto nas aulas |
|---|---|---|
| **Herança** (`extends`) | Uma classe herda atributos e métodos de outra | `class Aviao extends Carro` |
| **Polimorfismo** | Um mesmo método se comporta de forma diferente, dependendo do objeto | `@Override` para reescrever um método herdado |
| **Interface** (`implements`) | Contrato com métodos que a classe precisa ter | Vista nas aulas de POO |

---

### Resumo rápido

| Termo | Em uma frase |
|---|---|
| Classe | O molde que define os dados e as ações |
| Objeto | Uma instância criada com `new` |
| Atributo | Dado guardado dentro do objeto |
| Método | Ação que a classe sabe executar |
| Parâmetro | Valor que o método recebe |
| Argumento | Valor real passado na chamada |
| Construtor | Método especial que inicia o objeto ao ser criado |
| Retorno | Valor que o método devolve |
| `this` | Refere-se ao próprio objeto |
| `null` | Objeto que não existe |
| Getter / Setter | Métodos para ler e alterar atributos privados |

---

*Documentação produzida durante o Curso Técnico de Informática — Senac Tatuapé*
