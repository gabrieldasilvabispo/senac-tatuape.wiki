# Introdução ao Java: História, Configuração do Ambiente e Fundamentos da Linguagem

> Introdução ao Java, sua história, arquitetura, configuração do ambiente de desenvolvimento, variáveis, tipos de dados, operadores e primeiros programas.

---

## Sumário

- [Visão Geral](#visão-geral)
- [Entendendo o Conceito](#entendendo-o-conceito)
- [A Arquitetura do Java e a JVM](#a-arquitetura-do-java-e-a-jvm)
- [Conceitos Fundamentais](#conceitos-fundamentais)
- [JDK vs. JVM vs. IDE](#jdk-vs-jvm-vs-ide)
- [Variáveis e Tipos de Dados](#variáveis-e-tipos-de-dados)
- [Regras para Nomear Variáveis](#regras-para-nomear-variáveis)
- [Códigos e Exemplos Práticos](#códigos-e-exemplos-práticos)
- [Desmontando o Código](#desmontando-o-código)
- [Passo a Passo](#passo-a-passo)
- [Compilando e Executando Java Manualmente](#compilando-e-executando-java-manualmente)
- [Criando um Projeto Java no Eclipse](#criando-um-projeto-java-no-eclipse)
- [Tabelas Comparativas](#tabelas-comparativas)
- [Erros Comuns e Cuidados](#erros-comuns-e-cuidados)
- [Conteúdo Complementar e Aprofundamento](#conteúdo-complementar-e-aprofundamento)
- [Resumo Relâmpago](#resumo-relâmpago)
- [Guia Rápido de Memorização](#guia-rápido-de-memorização)

---

## Visão Geral

Nesta aula, iniciei meus estudos em **Java**, uma das linguagens de programação mais populares, robustas e utilizadas no mercado de tecnologia.

A linguagem nasceu na década de 1990 dentro da empresa **Sun Microsystems**, criada por uma equipe liderada por **James Gosling**, conhecida como *Green Team*.

A ideia inicial era desenvolver um dispositivo portátil sem fio, com tela sensível ao toque, capaz de controlar eletrodomésticos e equipamentos eletrônicos. Esse projeto ficou conhecido como **Star7**.

Como a tecnologia estava muito à frente do seu tempo e não teve sucesso comercial, a equipe retrabalhou o projeto.

Em 1995, com o crescimento da Internet, o Java passou a ser direcionado para aplicações Web. Nesse período surgiu o navegador **HotJava**, capaz de executar pequenos programas chamados **Applets** diretamente na Web.

Anos depois, a **Sun Microsystems** foi adquirida pela **Oracle**, que passou a ser responsável pelo desenvolvimento e manutenção do Java.

---

### WORA — Write Once, Run Anywhere

Um dos principais diferenciais do Java é o conceito:

> **WORA — Write Once, Run Anywhere**  
> *Escreva uma vez, execute em qualquer lugar.*

Isso significa que um programa escrito em Java pode ser executado em diferentes sistemas operacionais sem precisar ter seu código-fonte reescrito para cada plataforma.

---

### Onde o Java é utilizado hoje?

| Área | Utilização |
|---|---|
| **Back-end de Aplicações Web** | Muito utilizado em sistemas corporativos e bancários, incluindo tecnologias como Servlets e JSP |
| **Desenvolvimento Android** | Utilizado no desenvolvimento de aplicativos para Android |
| **Sistemas Desktop** | Softwares locais e corporativos, como aplicações utilizadas em empresas |
| **Games** | Desenvolvimento de jogos, tendo o *Minecraft* como um dos exemplos mais conhecidos |
| **Dispositivos Embarcados e Robótica** | Smartcards, robôs, sistemas eletrônicos e outros dispositivos |

---

## Entendendo o Conceito

## A Arquitetura do Java e a JVM

O grande segredo por trás do conceito **WORA** está na camada intermediária utilizada pelo Java entre o código-fonte e o sistema operacional:

> **JVM — Java Virtual Machine**

Em linguagens como C e C++, o código normalmente é compilado diretamente para instruções específicas do processador e do sistema operacional.

No Java, o processo ocorre de maneira diferente.

### Processo de Compilação e Execução

O funcionamento acontece em duas etapas principais:

1. **Compilação com `javac`**
2. **Execução pela JVM**

---

### 1. Compilação — `javac`

O código-fonte Java é escrito em um arquivo:

```text
.java
```

Exemplo:

```text
Hello.java
```

O compilador:

```text
javac
```

transforma esse código em uma linguagem intermediária chamada **Bytecode**.

O resultado é um arquivo:

```text
.class
```

Exemplo:

```text
Hello.class
```

---

### 2. Execução — `java`

Depois da compilação, a **JVM** lê o Bytecode e traduz as instruções durante a execução para o sistema operacional em que está instalada.

Fluxo:

```text
Aplicação Java
Arquivo .java
      ↓
Compilador
javac
      ↓
Bytecode
Arquivo .class
      ↓
JVM
Java Virtual Machine
      ↓
Sistema Operacional
Windows / Linux / macOS
```

Uma representação mais completa:

```text
+---------------------+
| Aplicação Java      |
| Arquivo .java       |
+---------------------+
          |
          v
+---------------------+
| Compilador javac    |
+---------------------+
          |
          v
+---------------------+
| Bytecode .class     |
+---------------------+
          |
          v
+---------------------+
| JVM                 |
| Java Virtual Machine|
+---------------------+
          |
          v
+---------------------+
| Sistema Operacional |
| Windows/Linux/macOS |
+---------------------+
```

---

### Analogia do Tradutor Universal

Imagine que o Bytecode seja um **idioma universal**.

Em vez de reescrever o mesmo conteúdo para vários idiomas, existe um tradutor diferente em cada país.

No Java:

```text
Código Java
    ↓
Bytecode universal
    ↓
JVM do Windows
ou
JVM do Linux
ou
JVM do macOS
```

Cada sistema operacional possui sua própria JVM capaz de interpretar o mesmo Bytecode.

---

## Conceitos Fundamentais

### JDK vs. JVM vs. IDE

Para começar a programar em Java, é importante entender a diferença entre as principais ferramentas do ecossistema.

| Ferramenta | Significado | Função |
|---|---|---|
| **JDK** | Java Development Kit | Kit completo utilizado pelo desenvolvedor |
| **JVM** | Java Virtual Machine | Máquina virtual responsável por executar o Bytecode |
| **IDE** | Integrated Development Environment | Ambiente utilizado para escrever, organizar e executar o código |

---

### JDK — Java Development Kit

O **JDK** é o kit de desenvolvimento Java.

Ele contém ferramentas importantes, como:

- compilador `javac`;
- utilitários de desenvolvimento;
- ferramentas auxiliares;
- componentes necessários para desenvolver aplicações Java.

> 💡 Se o objetivo é **programar em Java**, precisamos do JDK.

---

### JVM — Java Virtual Machine

A **JVM** é responsável por executar o Bytecode produzido durante a compilação.

```text
Arquivo .class
     ↓
JVM
     ↓
Programa executado
```

---

### IDE — Integrated Development Environment

A IDE é o ambiente em que escrevemos e organizamos nossos projetos.

Ela oferece recursos como:

- editor de código;
- destaque de sintaxe;
- autocompletar;
- organização de projetos;
- compilação;
- execução;
- identificação de erros.

Exemplos:

```text
Eclipse
NetBeans
IntelliJ IDEA
VS Code
```

---

## Variáveis e Tipos de Dados

Em Java, uma **variável** é um espaço reservado na memória RAM utilizado para armazenar uma informação que pode ser utilizada ou alterada durante a execução do programa.

Java é uma linguagem **fortemente tipada**.

Isso significa que precisamos informar qual tipo de dado será armazenado na variável.

Exemplo:

```java
int idade = 19;
```

Nesse caso:

```text
int
↓
tipo da variável

idade
↓
nome da variável

19
↓
valor armazenado
```

---

### Os Tipos de Dados em Java

Os tipos podem ser divididos em dois grupos principais:

| Grupo | Descrição |
|---|---|
| **Tipos Primitivos** | Tipos nativos da linguagem que armazenam valores simples |
| **Tipos Não Primitivos / Referência** | Objetos e estruturas mais complexas |

---

### Tabela de Tipos de Dados

| Grupo | Tipo | Tamanho | Faixa / Descrição | Exemplo |
|---|---|---:|---|---|
| **Inteiros** | `byte` | 1 byte | -128 até 127 | `byte idade = 25;` |
| **Inteiros** | `short` | 2 bytes | -32.768 até 32.767 | `short ano = 2026;` |
| **Inteiros** | `int` | 4 bytes | -2.147.483.648 até 2.147.483.647 | `int populacao = 50000;` |
| **Inteiros** | `long` | 8 bytes | Valores inteiros maiores; utiliza `L` | `long distancia = 999999999L;` |
| **Decimais** | `float` | 4 bytes | Precisão simples; utiliza `f` | `float nota = 8.5f;` |
| **Decimais** | `double` | 8 bytes | Precisão dupla | `double preco = 29.90;` |
| **Booleano** | `boolean` | — | `true` ou `false` | `boolean ativo = true;` |
| **Caractere** | `char` | 2 bytes | Um único caractere Unicode | `char sexo = 'M';` |
| **Não Primitivo** | `String` | Variável | Cadeia de caracteres | `String nome = "Bruss";` |

---

### Exemplos

```java
String nome = "Bruss Loza";
int idade = 19;
char sexo = 'M';
double temperatura = 30.5;
boolean arCondicionado = false;
```

> 💡 `String` não é um tipo primitivo. Ele representa uma cadeia de caracteres, ou seja, um texto.

---

## Regras para Nomear Variáveis

Para evitar erros e manter o código organizado, algumas regras e boas práticas devem ser seguidas.

### Principais Regras

1. O nome deve ser claro e representar o conteúdo da variável.
2. Não deve conter espaços.
3. Evite caracteres especiais e acentos.
4. Não utilize palavras reservadas da linguagem.
5. Utilize **camelCase** para nomes compostos.
6. Inicialize a variável antes de utilizá-la quando necessário.

---

### camelCase

No padrão `camelCase`:

- a primeira palavra começa com letra minúscula;
- as próximas palavras começam com letra maiúscula.

Exemplos:

```java
double temperaturaAmbiente = 30.5;

boolean arCondicionado = false;
```

---

### Palavras Reservadas

Alguns exemplos:

```text
public
class
static
int
double
```

Essas palavras fazem parte da sintaxe do Java e não devem ser utilizadas como nomes comuns de variáveis.

---

## Códigos e Exemplos Práticos

### Exemplo 1 — Primeiro Programa em Java

Arquivo:

```text
Hello.java
```

```java
/**
 * Programa Hello World simples para testes de compilação manual.
 *
 * @author Bruss Loza
 */
public class Hello {

    public static void main(String[] args) {

        System.out.println("Hello World!");
    }
}
```

---

### Exemplo 2 — Estrutura com Pacote no Eclipse

Arquivo:

```text
Hello.java
```

```java
package cursojava;

/**
 * Exemplo de estrutura de classe Java utilizando pacote.
 *
 * @author Bruss Loza
 */
public class Hello {

    public static void main(String[] args) {

        System.out.println("Hello World!");
    }
}
```

A instrução:

```java
package cursojava;
```

indica que a classe pertence ao pacote:

```text
cursojava
```

---

### Exemplo 3 — Variáveis de Texto e Atribuições

Arquivo:

```text
Fundamentos.java
```

```java
package cursojava;

public class Fundamentos {

    public static void main(String[] args) {

        // Declaração e inicialização direta
        String nome = "Bruss Loza";

        System.out.println(nome);

        // Declaração primeiro
        String nome1;

        // Atribuição depois
        nome1 = "Bruss Loza Carrasco";

        // Concatenação de texto
        System.out.println("Nome: " + nome1);
    }
}
```

Podemos declarar e inicializar na mesma linha:

```java
String nome = "Bruss Loza";
```

Ou separar as etapas:

```java
String nome;

nome = "Bruss Loza Carrasco";
```

---

### Exemplo 4 — Trabalhando com Diferentes Tipos

Arquivo:

```text
FundamentosTipos.java
```

```java
package cursojava;

public class FundamentosTipos {

    public static void main(String[] args) {

        String nome = "Bruss Loza";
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

---

### Exemplo 5 — Operadores Aritméticos, Atribuição e Incremento

Arquivo:

```text
Operadores.java
```

```java
package cursojava;

public class Operadores {

    public static void main(String[] args) {

        double i = 10;

        System.out.println("Operadores Aritméticos e Atribuições\n");
        System.out.println("Exemplos:\n");

        // Valor inicial
        System.out.println("i = " + i);

        // Operadores aritméticos
        System.out.println(i + " + 5 | i = " + (i + 5));
        System.out.println(i + " - 5 | i = " + (i - 5));
        System.out.println(i + " * 5 | i = " + (i * 5));
        System.out.println(i + " / 5 | i = " + (i / 5));
        System.out.println(i + " % 5 | i = " + (i % 5));

        System.out.println("------------------------");

        // Operadores de atribuição
        System.out.println(i + " += 5 | i = " + (i += 5));
        System.out.println(i + " -= 5 | i = " + (i -= 5));
        System.out.println(i + " *= 5 | i = " + (i *= 5));
        System.out.println(i + " /= 5 | i = " + (i /= 5));

        System.out.println("------------------------");

        // Incremento
        i++;

        System.out.println("i++ | " + i);

        // Decremento
        i--;

        System.out.println("i-- | " + i);
    }
}
```

---

## Desmontando o Código

Vamos analisar o programa básico:

```java
public class Hello {

    public static void main(String[] args) {

        System.out.println("Hello World!");
    }
}
```

---

### `public class Hello`

```java
public class Hello
```

| Parte | Função |
|---|---|
| **`public`** | Modificador de acesso |
| **`class`** | Palavra-chave utilizada para declarar uma classe |
| **`Hello`** | Nome da classe |

> ⚠️ **Regra importante:** se a classe for pública, o nome da classe deve corresponder ao nome do arquivo.

Exemplo:

```text
Arquivo:
Hello.java

Classe:
public class Hello
```

---

### `public static void main(String[] args)`

```java
public static void main(String[] args)
```

Esse método representa o **ponto de entrada** da aplicação.

| Parte | Função |
|---|---|
| **`public`** | Permite que o método seja acessado |
| **`static`** | Permite executar o método sem criar um objeto |
| **`void`** | Indica que o método não devolve valor |
| **`main`** | Nome padronizado do método principal |
| **`String[] args`** | Recebe argumentos da linha de comando |

A JVM inicia a execução do programa através desse método.

---

### `System.out.println()`

```java
System.out.println("Hello World!");
```

| Parte | Função |
|---|---|
| **`System`** | Classe nativa do Java |
| **`out`** | Representa a saída padrão |
| **`println`** | Imprime uma informação e pula para a próxima linha |

---

### Ponto e Vírgula

```java
;
```

O ponto e vírgula é utilizado para finalizar instruções em Java.

Exemplo:

```java
int idade = 19;
```

---

## Passo a Passo

## Compilando e Executando Java Manualmente

Este processo permite visualizar como o Java funciona sem depender diretamente dos recursos automáticos de uma IDE.

### 1. Criar uma pasta para o projeto

Crie uma pasta onde será armazenado o código.

---

### 2. Criar o arquivo

```text
Hello.java
```

O nome precisa corresponder à classe pública.

---

### 3. Escrever o código

```java
public class Hello {

    public static void main(String[] args) {

        System.out.println("Hello World!");
    }
}
```

Salve o arquivo.

---

### 4. Abrir o Terminal

No VS Code:

```text
Ctrl + J
```

Também pode ser utilizado o Prompt de Comando ou outro terminal.

---

### 5. Listar os arquivos

No Windows:

```bash
dir
```

No Linux ou macOS:

```bash
ls
```

A ideia é confirmar que o arquivo está na pasta correta.

---

### 6. Compilar

```bash
javac Hello.java
```

O compilador:

```text
javac
```

verifica o código e cria:

```text
Hello.class
```

Agora existem:

```text
Hello.java
Hello.class
```

---

### 7. Executar

```bash
java Hello
```

> ⚠️ No comando `java`, não utilizamos `.class`.

Correto:

```bash
java Hello
```

Incorreto:

```bash
java Hello.class
```

---

### Fluxo Completo

```text
Hello.java
    ↓
javac Hello.java
    ↓
Hello.class
    ↓
java Hello
    ↓
JVM
    ↓
Hello World!
```

---

## Criando um Projeto Java no Eclipse

### 1. Abrir o Eclipse

Abra o Eclipse e feche a tela inicial de *Welcome*, caso esteja aberta.

---

### 2. Abrir a Perspectiva Java

Acesse:

```text
Window
→ Perspective
→ Open Perspective
→ Java
```

Isso organiza a interface para desenvolvimento Java.

---

### 3. Criar o Projeto

Acesse:

```text
File
→ New
→ Java Project
```

Exemplo:

```text
CursoJava
```

> ⚠️ Evite espaços no nome do projeto.

Nas anotações também foi utilizada a opção de desmarcar:

```text
Create module-info.java file
```

para manter os primeiros projetos mais simples.

---

### 4. Criar um Package

Clique com o botão direito em:

```text
src
```

Depois:

```text
New
→ Package
```

Exemplo:

```text
cursojava
```

Pacotes normalmente são escritos em letras minúsculas.

---

### 5. Criar a Classe

Clique com o botão direito no pacote:

```text
New
→ Class
```

Nome:

```text
Hello
```

Marque a opção:

```text
public static void main(String[] args)
```

Também pode ser utilizada:

```text
Generate comments
```

Depois clique em:

```text
Finish
```

---

### 6. Executar

Use o botão verde de **Play** ou:

```text
Ctrl + F11
```

O resultado aparecerá na aba:

```text
Console
```

---

## Tabelas Comparativas

### Tipos de Operadores em Java

| Categoria | Operadores | Função Principal | Exemplo |
|---|---|---|---|
| **Aritméticos** | `+`, `-`, `*`, `/`, `%` | Realizam cálculos matemáticos | `i + 5` |
| **Atribuição Combinada** | `+=`, `-=`, `*=`, `/=` | Executam a operação e atualizam a variável | `i += 5` |
| **Incremento / Decremento** | `++`, `--` | Adicionam ou retiram uma unidade | `i++` |
| **Comparativos** | `>`, `>=`, `<`, `<=`, `==`, `!=` | Comparam dois valores | `idade >= 18` |
| **Lógicos** | `&&`, `||`, `!` | Trabalham com condições booleanas | `idade >= 18 && ativo` |

---

### Operadores Aritméticos

```text
+ → Soma
- → Subtração
* → Multiplicação
/ → Divisão
% → Resto da divisão
```

---

### Operadores de Atribuição

```java
i += 5;
i -= 5;
i *= 5;
i /= 5;
```

Exemplo:

```java
i += 5;
```

equivale a:

```java
i = i + 5;
```

---

### Incremento e Decremento

```java
i++;
```

equivale a:

```java
i = i + 1;
```

E:

```java
i--;
```

equivale a:

```java
i = i - 1;
```

---

### Operadores Lógicos

```text
&& → AND → E
|| → OR  → OU
!  → NOT → NÃO
```

#### AND — `&&`

Retorna `true` quando as condições necessárias são verdadeiras.

#### OR — `||`

Retorna `true` quando pelo menos uma das condições é verdadeira.

#### NOT — `!`

Inverte o valor booleano.

```text
true  → false
false → true
```

---

### Tabela Verdade

| Condição 1 | Condição 2 | AND `&&` | OR `||` | NOT da Condição 1 `!` |
|---|---|---|---|---|
| `false` | `false` | `false` | `false` | `true` |
| `false` | `true` | `false` | `true` | `true` |
| `true` | `false` | `false` | `true` | `false` |
| `true` | `true` | `true` | `true` | `false` |

---

## Erros Comuns e Cuidados

### Aglutinação de Palavras Reservadas

O Java precisa que cada palavra reservada seja escrita corretamente e separadamente.

**Incorreto:**

```java
publicclass Operadores {

    publicstaticvoid main(String[] args) {
    }
}
```

**Correto:**

```java
public class Operadores {

    public static void main(String[] args) {
    }
}
```

---

### Aspas Duplas x Aspas Simples

Em Java:

```text
" " → String
' ' → char
```

#### Incorreto

```java
char sexo = "M";

String nome = 'Bruss';
```

#### Correto

```java
char sexo = 'M';

String nome = "Bruss";
```

---

### Nome do Arquivo x Nome da Classe

Se o arquivo se chama:

```text
Hello.java
```

a classe pública deve ser:

```java
public class Hello {
}
```

#### Incorreto

```java
public class HelloWorld {
}
```

#### Correto

```java
public class Hello {
}
```

> ⚠️ Java diferencia letras maiúsculas e minúsculas.

---

## Conteúdo Complementar e Aprofundamento

### JDK, JRE e JVM

Uma forma simples de visualizar a relação é:

```text
JDK
└── JRE
    └── JVM
```

---

### JVM

A **JVM — Java Virtual Machine** é responsável por executar o Bytecode.

```text
.class
  ↓
JVM
```

---

### JRE

O **JRE — Java Runtime Environment** representa o ambiente necessário para executar aplicações Java.

```text
JRE
=
JVM
+
Bibliotecas Padrão
```

---

### JDK

O **JDK — Java Development Kit** contém as ferramentas necessárias para desenvolver aplicações Java.

```text
JDK
=
JRE
+
Ferramentas de Desenvolvimento
+
javac
```

---

### Relação entre os Componentes

| Componente | Função |
|---|---|
| **JVM** | Executa o Bytecode |
| **JRE** | Ambiente necessário para execução |
| **JDK** | Ferramentas utilizadas para desenvolvimento |

---

## Resumo Relâmpago

1. O Java foi criado na década de 1990 dentro da Sun Microsystems.
2. James Gosling liderou a equipe conhecida como *Green Team*.
3. O projeto inicial estava relacionado ao controle de dispositivos eletrônicos.
4. Posteriormente, o Java foi direcionado para aplicações na Internet.
5. O Java utiliza o conceito **WORA — Write Once, Run Anywhere**.
6. O código-fonte Java utiliza arquivos `.java`.
7. O compilador `javac` transforma o código em Bytecode.
8. O Bytecode fica armazenado em arquivos `.class`.
9. A JVM executa o Bytecode.
10. O JDK contém ferramentas utilizadas para desenvolver em Java.
11. IDEs como Eclipse facilitam a criação e execução dos projetos.
12. Java é uma linguagem fortemente tipada.
13. Variáveis precisam possuir um tipo definido.
14. Tipos importantes incluem `byte`, `short`, `int`, `long`, `float`, `double`, `boolean` e `char`.
15. `String` representa textos.
16. O método `main` é o ponto de entrada da aplicação.
17. `System.out.println()` imprime informações no console.
18. Operadores aritméticos realizam cálculos.
19. Operadores de atribuição modificam o valor da variável.
20. `++` e `--` incrementam ou decrementam uma unidade.
21. O nome da classe pública deve corresponder ao nome do arquivo.
22. `String` utiliza aspas duplas e `char` utiliza aspas simples.

---

## Guia Rápido de Memorização

### Compilar

```bash
javac Arquivo.java
```

### Executar

```bash
java Arquivo
```

---

### Estrutura Básica

```java
public class Hello {

    public static void main(String[] args) {

        System.out.println("Hello World!");
    }
}
```

---

### Convenções de Nomenclatura

| Elemento | Padrão | Exemplo |
|---|---|---|
| **Classes** | PascalCase | `MinhaClasse` |
| **Variáveis e Métodos** | camelCase | `meuNome` |
| **Pacotes** | lowercase | `meupacote` |

---

### Tipos de Dados

```java
byte idade = 25;

short ano = 2026;

int populacao = 50000;

long distancia = 999999999L;

float nota = 8.5f;

double preco = 29.90;

boolean ativo = true;

char sexo = 'M';

String nome = "Bruss";
```

---

### Operadores

```java
i + 5;
i - 5;
i * 5;
i / 5;
i % 5;
```

---

### Atribuições

```java
i += 5;
i -= 5;
i *= 5;
i /= 5;
```

---

### Incremento e Decremento

```java
i++;

i--;
```

Equivalências:

```text
i = i + 1
↓
i += 1
↓
i++

i = i - 1
↓
i -= 1
↓
i--
```

---

*Documentação produzida durante o Curso Técnico de Informática — Senac Tatuapé*