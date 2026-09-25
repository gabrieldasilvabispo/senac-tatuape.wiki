

Wiki java v2 · MD
# ☕ Java — Curso Técnico de Informática | Senac Tatuapé
 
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
        String nome = "Gabriel Loza";
        System.out.println(nome);
 
        // Declaração e atribuição separadas
        String nome1;
        nome1 = "Gabriel Loza Carrasco";
 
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
        String nome = "Gabriel Loza";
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
 
*Documentação produzida durante o Curso Técnico de Informática — Senac Tatuapé*
 


















































































