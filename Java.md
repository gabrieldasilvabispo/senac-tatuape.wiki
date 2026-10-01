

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
- [Estruturas Condicionais e Laços de Repetição](#estruturas-condicionais-e-laços-de-repetição)
- [POO — Abstração, Classes e Objetos](#poo--abstração-classes-e-objetos)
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
 
*Documentação produzida durante o Curso Técnico de Informática — Senac Tatuapé*
 

























































































