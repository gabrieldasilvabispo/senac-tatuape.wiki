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
> ```java
> // ❌ Sem break: se opcao == 1, executa "Clientes" E "Usuários"
> switch (opcao) {
>     case 1:
>         System.out.println("Clientes");  // falta o break aqui
>     case 2:
>         System.out.println("Usuários");
>         break;
> }
> ```
 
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
> ```java
> // ❌ Loop infinito — cont nunca muda
> while (cont <= 10) {
>     System.out.println(cont);
> }
> ```
 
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
> ```java
> // ❌ Não recomendado — pode falhar dependendo de como a String foi criada
> while (sinal == "verde") { ... }
>
> // ✅ Correto — compara o conteúdo
> while (sinal.equals("verde")) { ... }
> ```
 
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
        cc1.setClientes("Gabriel Loza");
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
 
*Documentação produzida durante o Curso Técnico de Informática — Senac Tatuapé*
 




































































































