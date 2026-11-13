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
JDK = ********
JRE = ********
JVM = ********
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
> ```java
> public boolean testarConexao() {
>     try (Connection con = conectar()) {
>         return con != null;
>     } catch (Exception e) {
>         return false;
>     }
> }
> ```
 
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
 
---
 
## Eventos de Interface, Integração com o SO, Formulário de Fornecedores e Padrão Model (Projeto GB-PDV)
 
### Ideia principal
 
Nesta aula a interface do **GB-PDV** ganhou **interatividade** e a arquitetura ganhou uma nova camada:
 
| Frente | O que foi feito |
|---|---|
| **Eventos na janela Sobre** | O botão **OK** fecha a janela com `dispose()` e o rótulo do GitHub vira um **hiperlink real** que abre o navegador padrão |
| **Integração Main ↔ Sobre** | O botão "Sobre" do menu lateral da `Main` agora instancia e exibe a janela `Sobre` |
| **Módulo de cadastros** | Criação do `JDialog` **`FrmFornecedor`** com `JTextField` e `JLabel` |
| **Padrão Model** | Novo pacote `model` e classe **JavaBean** `Fornecedor`, que espelha em memória a tabela `fornecedores` do MySQL |
 
---
 
### Programação Orientada a Eventos
 
Em interfaces gráficas o código **não roda sequencialmente** do início ao fim. O sistema entra em estado de espera (*Event Loop*) aguardando uma ação do usuário: clique, digitação, movimento da janela.
 
Quando o usuário interage com um componente, um **Evento** é disparado. Para responder, registra-se um **Listener** (ouvidor) no componente, que executa um bloco de código específico.
 
| Listener | Uso principal |
|---|---|
| `ActionListener` | Cliques em botões (`JButton`) |
| `MouseListener` / `MouseAdapter` | Interações do mouse (clique, passagem do ponteiro, clique duplo) em componentes que não são botões, como um `JLabel` |
 
---
 
### Integração com a Área de Trabalho — `java.awt.Desktop`
 
A classe `Desktop` permite que a aplicação interaja com os aplicativos nativos do sistema operacional: navegador padrão, leitor de e-mail ou gerenciador de arquivos.
 
> 💡 **Analogia da Secretária:** a aplicação Java é um executivo em uma reunião. Quando precisa abrir uma página web, ele não constrói um navegador na própria sala; pede à secretária (`Desktop.getDesktop()`) que abra o navegador já instalado e navegue até o endereço (`browse(uri)`).
 
---
 
### A camada Model no padrão MVC
 
O pacote `model` representa a **camada de dados**. A classe `Fornecedor` é um **JavaBean** (ou **DTO** — *Data Transfer Object*): não tem inteligência visual nem código de banco; é apenas um "container" (atributos privados com *getters* e *setters*) que transporta as informações entre a **view** e o **banco de dados**.
 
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
 
### Conceitos fundamentais
 
| Conceito | O que faz |
|---|---|
| `dispose()` | Libera os recursos gráficos e fecha **apenas a janela atual**. Diferente de `System.exit(0)`, que encerra o programa inteiro |
| `setLocationRelativeTo(null)` | No construtor de um `JFrame`/`JDialog`, centraliza a janela no monitor |
| `java.net.URI` | *Uniform Resource Identifier*: representa e valida a sintaxe do endereço web (ex.: `"https://github.com/gabrieldasilvabispo"`) |
| `Desktop.getDesktop().browse(uri)` | Abre o navegador padrão do SO e carrega a URI informada |
| `setEnabled(false)` | Desabilita o componente. No `FrmFornecedor`, aplicado a `textID` e `lblID`, pois a chave primária (`idFornecedor`) é gerada pelo banco via `AUTO_INCREMENT` |
 
---
 
### Código — Exemplo 1: janela de diálogo interativa (`Sobre.java`)
 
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
 * Janela de diálogo 'Sobre' com interatividade de links e modo escuro.
 * 
 * @author Gabriel Bispo
 */
public class Sobre extends JDialog {

    private static final long serialVersionUID = 1L;

    /**
     * Execução de teste individual da janela Sobre.
     */
    public static void main(String[] args) {
        // Ativa o visual escuro do FlatLaf para testes
        FlatDarkLaf.setup();

        try {
            Sobre dialog = new Sobre();
            dialog.setDefaultCloseOperation(JDialog.DISPOSE_ON_CLOSE);
            dialog.setVisible(true);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    /**
     * Construtor da janela Sobre.
     */
    public Sobre() {
        setTitle("Sobre");
        setIconImage(Toolkit.getDefaultToolkit().getImage(Sobre.class.getResource("/img/sobre.png")));
        setBounds(100, 100, 270, 370);
        getContentPane().setLayout(null);

        // Rótulos do Cabeçalho
        JLabel lblGBPDV = new JLabel("GB-PDV");
        lblGBPDV.setHorizontalAlignment(SwingConstants.CENTER);
        lblGBPDV.setFont(new Font("Arial", Font.BOLD, 15));
        lblGBPDV.setBounds(74, 11, 90, 24);
        getContentPane().add(lblGBPDV);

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

        // Ícones de Licença e Repositório
        JLabel lblMit = new JLabel("");
        lblMit.setIcon(new ImageIcon(Sobre.class.getResource("/img/mit.png")));
        lblMit.setBounds(10, 174, 32, 39);
        getContentPane().add(lblMit);

        JLabel lblGithub = new JLabel("");
        lblGithub.setIcon(new ImageIcon(Sobre.class.getResource("/img/github.png")));
        lblGithub.setBounds(10, 225, 32, 32);
        getContentPane().add(lblGithub);

        // Hiperlink do GitHub com Evento de Clique do Mouse
        JLabel lblRepositorio = new JLabel("github.com/gabrieldasilvabispo");
        lblRepositorio.setFont(new Font("Tahoma", Font.PLAIN, 11));
        lblRepositorio.setBounds(50, 233, 150, 17);
        
        // Registra o evento de clique no rótulo
        lblRepositorio.addMouseListener(new MouseAdapter() {
            @Override
            public void mouseClicked(MouseEvent e) {
                link("https://github.com/gabrieldasilvabispo");
            }
        });
        getContentPane().add(lblRepositorio);

        // Botão OK com Evento de Fechamento da Tela
        JButton btnOK = new JButton("OK");
        btnOK.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                // Descarta e fecha apenas a janela atual (Sobre)
                dispose();
            }
        });
        btnOK.setBounds(85, 285, 89, 23);
        getContentPane().add(btnOK);

        // Centraliza a janela no centro da tela ao abrir
        setLocationRelativeTo(null);
    }

    /**
     * Método utilitário para abrir URLs externas no navegador padrão do SO.
     * 
     * @param url Endereço web completo (ex: https://github.com/...)
     */
    private void link(String url) {
        Desktop desktop = Desktop.getDesktop();
        try {
            URI uri = new URI(url);
            desktop.browse(uri); // Abre a URI no navegador nativo
        } catch (Exception e) {
            System.err.println("Erro ao abrir o navegador: " + e.getMessage());
        }
    }
}
```
 
---
 
### Código — Exemplo 2: tela principal com evento (`Main.java`)
 
```java
package view;

import java.awt.Color;
import java.awt.EventQueue;
import java.awt.Font;
import java.awt.Toolkit;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;

import javax.swing.ImageIcon;
import javax.swing.JButton;
import javax.swing.JFrame;
import javax.swing.JLabel;
import javax.swing.JPanel;
import javax.swing.SwingConstants;

import com.formdev.flatlaf.FlatLightLaf;
import database.Database;

/**
 * Janela Principal conectada às janelas secundárias através de eventos.
 */
public class Main extends JFrame {

    private static final long serialVersionUID = 1L;
    private JPanel contentPane;
    private JLabel lblData;
    private JButton btnSobre; // Promovido a atributo para gerenciar propriedades

    Database db = new Database();

    public static void main(String[] args) {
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
        setTitle("GB-PDV");
        setIconImage(Toolkit.getDefaultToolkit().getImage(Main.class.getResource("/img/gbpdv.png")));
        setResizable(false);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setBounds(100, 100, 800, 600);

        contentPane = new JPanel();
        contentPane.setForeground(Color.RED);
        setContentPane(contentPane);
        contentPane.setLayout(null);

        // Painel Lateral
        JPanel panelLateral = new JPanel();
        panelLateral.setBorder(null);
        panelLateral.setBackground(new Color(72, 61, 139));
        panelLateral.setBounds(0, 0, 196, 538);
        contentPane.add(panelLateral);
        panelLateral.setLayout(null);

        JLabel lblLogo = new JLabel("");
        lblLogo.setIcon(new ImageIcon(Main.class.getResource("/img/gbpdv.png")));
        lblLogo.setBounds(10, 11, 64, 54);
        panelLateral.add(lblLogo);

        JLabel lblGBPDV = new JLabel("GB-PDV");
        lblGBPDV.setForeground(new Color(240, 248, 255));
        lblGBPDV.setFont(new Font("Arial", Font.BOLD, 25));
        lblGBPDV.setBounds(85, 23, 101, 30);
        panelLateral.add(lblGBPDV);

        JLabel lblSistema = new JLabel("Sistema de PDV");
        lblSistema.setForeground(new Color(255, 255, 255));
        lblSistema.setBounds(84, 45, 100, 30);
        panelLateral.add(lblSistema);

        JButton btnFornecedores = new JButton("Fornecedores");
        btnFornecedores.setBorderPainted(false);
        btnFornecedores.setForeground(Color.BLACK);
        btnFornecedores.setBackground(new Color(123, 104, 238));
        btnFornecedores.setFont(new Font("Arial", Font.BOLD, 15));
        btnFornecedores.setIcon(new ImageIcon(Main.class.getResource("/img/fornecedor.png")));
        btnFornecedores.setBounds(10, 102, 176, 41);
        panelLateral.add(btnFornecedores);

        JLabel lblDivisor = new JLabel("-------------------------------------");
        lblDivisor.setForeground(Color.WHITE);
        lblDivisor.setBounds(18, 457, 168, 23);
        panelLateral.add(lblDivisor);

        // Botão Sobre com evento configurado
        btnSobre = new JButton("Sobre");
        btnSobre.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                // Instancia e abre a janela de diálogo Sobre
                Sobre sobre = new Sobre();
                sobre.setVisible(true);
            }
        });
        btnSobre.setBackground(new Color(106, 90, 205));
        btnSobre.setFont(new Font("Arial", Font.BOLD, 13));
        btnSobre.setBorderPainted(false);
        btnSobre.setHorizontalAlignment(SwingConstants.LEADING);
        btnSobre.setIcon(new ImageIcon(Main.class.getResource("/img/sobre.png")));
        btnSobre.setBounds(10, 479, 176, 48);
        panelLateral.add(btnSobre);

        // Rodapé de Status do Banco
        JLabel lblDataBase = new JLabel("");
        lblDataBase.setIcon(new ImageIcon(Main.class.getResource("/img/banco.png")));
        lblDataBase.setBounds(206, 534, 20, 27);
        contentPane.add(lblDataBase);

        JLabel lblMysql = new JLabel("");
        lblMysql.setBounds(231, 534, 130, 27);
        contentPane.add(lblMysql);

        JLabel lblStatus = new JLabel("•");
        lblStatus.setHorizontalAlignment(SwingConstants.CENTER);
        lblStatus.setForeground(Color.RED);
        lblStatus.setFont(new Font("Tahoma", Font.PLAIN, 16));
        lblStatus.setBounds(365, 534, 20, 27);
        contentPane.add(lblStatus);

        // Cabeçalho de Data
        JLabel lblCalendario = new JLabel("");
        lblCalendario.setIcon(new ImageIcon(Main.class.getResource("/img/calendario.png")));
        lblCalendario.setBounds(682, 0, 24, 36);
        contentPane.add(lblCalendario);

        lblData = new JLabel("");
        lblData.setBounds(710, 0, 70, 36);
        contentPane.add(lblData);

        if (db.testarConexao()) {
            lblMysql.setText("MySQL Conectado");
            lblStatus.setForeground(Color.GREEN);
        } else {
            lblMysql.setText("MySQL Desconectado");
            lblStatus.setForeground(Color.RED);
        }

        atualizarData();
    }

    private void atualizarData() {
        DateTimeFormatter formatoData = DateTimeFormatter.ofPattern("dd/MM/yyyy");
        String data = LocalDate.now().format(formatoData);
        lblData.setText(data);
    }
}
```
 
---
 
### Código — Exemplo 3: formulário de fornecedores (`FrmFornecedor.java`)
 
```java
package view;

import java.awt.Font;
import java.awt.Toolkit;
import javax.swing.JDialog;
import javax.swing.JLabel;
import javax.swing.JTextField;

import com.formdev.flatlaf.FlatDarkLaf;

/**
 * Interface gráfica (Formulário) para o Cadastro de Fornecedores.
 */
public class FrmFornecedor extends JDialog {

    private static final long serialVersionUID = 1L;
    
    // Componentes de entrada de texto declarados como atributos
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
        setLocationRelativeTo(null); // Centraliza na tela

        // Campo ID (Desabilitado)
        JLabel lblID = new JLabel("ID");
        lblID.setEnabled(false);
        lblID.setFont(new Font("Arial", Font.BOLD, 14));
        lblID.setBounds(10, 11, 30, 17);
        getContentPane().add(lblID);

        textID = new JTextField();
        textID.setEnabled(false); // Impede edição direta do operador
        textID.setBounds(57, 10, 96, 20);
        getContentPane().add(textID);
        textID.setColumns(10);

        // Campo Nome
        JLabel lblNome = new JLabel("Nome");
        lblNome.setFont(new Font("Arial", Font.BOLD, 14));
        lblNome.setBounds(10, 44, 48, 17);
        getContentPane().add(lblNome);

        textNome = new JTextField();
        textNome.setColumns(10);
        textNome.setBounds(57, 43, 281, 20);
        getContentPane().add(textNome);

        // Campo Fone
        JLabel lblFone = new JLabel("Fone");
        lblFone.setFont(new Font("Arial", Font.BOLD, 14));
        lblFone.setBounds(10, 72, 48, 17);
        getContentPane().add(lblFone);

        textFone = new JTextField();
        textFone.setColumns(10);
        textFone.setBounds(57, 71, 150, 20);
        getContentPane().add(textFone);

        // Campo Email
        JLabel lblEmail = new JLabel("Email");
        lblEmail.setFont(new Font("Arial", Font.BOLD, 14));
        lblEmail.setBounds(10, 103, 48, 17);
        getContentPane().add(lblEmail);

        textEmail = new JTextField();
        textEmail.setColumns(10);
        textEmail.setBounds(57, 102, 281, 20);
        getContentPane().add(textEmail);

        // Campo Site
        JLabel lblSite = new JLabel("Site");
        lblSite.setFont(new Font("Arial", Font.BOLD, 14));
        lblSite.setBounds(10, 138, 32, 17);
        getContentPane().add(lblSite);

        textSite = new JTextField();
        textSite.setColumns(10);
        textSite.setBounds(57, 137, 281, 20);
        getContentPane().add(textSite);
    }
}
```
 
---
 
### Código — Exemplo 4: classe de modelo (`Fornecedor.java`)
 
```java
package model;

/**
 * JavaBean que representa o Modelo de Dados da tabela 'fornecedores'.
 * 
 * @author Gabriel Bispo
 */
public class Fornecedor {

    // Atributos privados correspondentes às colunas da tabela MySQL
    private int idFornecedor;
    private String nome;
    private String fone;
    private String email;
    private String site;

    // --- GETTERS E SETTERS ---

    public int getIdFornecedor() {
        return idFornecedor;
    }

    public void setIdFornecedor(int idFornecedor) {
        this.idFornecedor = idFornecedor;
    }

    public String getNome() {
        return nome;
    }

    public void setNome(String nome) {
        this.nome = nome;
    }

    public String getFone() {
        return fone;
    }

    public void setFone(String fone) {
        this.fone = fone;
    }

    public String getEmail() {
        return email;
    }

    public void setEmail(String email) {
        this.email = email;
    }

    public String getSite() {
        return site;
    }

    public void setSite(String site) {
        this.site = site;
    }
}
```
 
---
 
### Desmontando o código
 
#### Abertura de link web — `link(String url)`
 
```java
private void link(String url) {
    Desktop desktop = Desktop.getDesktop();
    try {
        URI uri = new URI(url);
        desktop.browse(uri);
    } catch (Exception e) {
        System.out.println(e);
    }
}
```
 
| Linha | Função |
|---|---|
| `Desktop desktop = Desktop.getDesktop();` | Obtém a instância compartilhada da área de trabalho do SO atual |
| `URI uri = new URI(url);` | Valida a `String` e constrói um objeto `URI` |
| `desktop.browse(uri);` | Pede ao SO que inicie a aplicação associada ao protocolo `https://` (o navegador padrão) |
| `try-catch` | **Obrigatório**: a conversão pode lançar `URISyntaxException` ou o SO pode não suportar a ação (`IOException`) |
 
#### Fechamento da janela com `dispose()`
 
```java
btnOK.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {
        dispose();
    }
});
```
 
| Trecho | Função |
|---|---|
| `btnOK.addActionListener(...)` | Anexa um *listener* de clique ao botão OK |
| `actionPerformed(ActionEvent e)` | Executado automaticamente no instante do clique |
| `dispose();` | Destrói a janela `Sobre` e libera a memória, deixando a `Main` aberta |
 
---
 
### Passo a passo — evento de mouse no rótulo do GitHub (WindowBuilder)
 
1. Na aba **Design** de `Sobre.java`, selecione o rótulo `lblRepositorio`.
2. Botão direito ➔ **Add event handler** ➔ **mouse** ➔ **mouseClicked**.
3. O Eclipse cria o método `mouseClicked(MouseEvent e)` no código-fonte.
4. Dentro dele, insira: `link("https://github.com/gabrieldasilvabispo");`.
 
### Passo a passo — criando o formulário `FrmFornecedor`
 
1. Botão direito no pacote `view` ➔ **New** ➔ **Other...** ➔ **WindowBuilder** ➔ **Swing Designer** ➔ **JDialog**.
2. Nomeie como `FrmFornecedor` (PascalCase).
3. Na aba **Design**:
   - dimensões da janela **680 x 480**;
   - `resizable = false` e ícone `fornecedor.png`;
   - layout do `getContentPane()` como **absolute**.
4. Adicione `lblID` e `textID`; selecione ambos e marque `enabled = false`.
5. Adicione os pares `JLabel` + `JTextField` para **Nome**, **Fone**, **Email** e **Site**.
 
### Passo a passo — criando a camada Model
 
1. No **Package Explorer**, botão direito em `src` ➔ **New** ➔ **Package**; nomeie como `model`.
2. Botão direito no pacote `model` ➔ **New** ➔ **Class**; nomeie como `Fornecedor`.
3. Declare os atributos privados com os mesmos nomes das colunas do MySQL (`idFornecedor`, `nome`, `fone`, `email`, `site`).
4. Gere os *getters* e *setters*: botão direito no editor ➔ **Source** ➔ **Generate Getters and Setters**.
 
---
 
### Tabelas comparativas
 
#### `ActionListener` vs. `MouseAdapter`
 
| Recurso | `ActionListener` | `MouseAdapter` / `MouseListener` |
|---|---|---|
| Foco de uso | Botões (`JButton`), menus (`JMenuItem`) | Componentes genéricos (`JLabel`, `JPanel`, imagens) |
| Evento principal | Clique de ação padrão (`actionPerformed`) | Vários eventos de mouse (`mouseClicked`, `mouseEntered`, `mouseExited`) |
| Uso comum no PDV | Ações de botões como "Salvar" ou "OK" | Transformar textos e imagens em links clicáveis |
 
#### Ações de encerramento de janela
 
| Comando | O que faz | Aplicação ideal |
|---|---|---|
| `dispose()` | Destrói apenas a janela atual, mantendo as demais abertas | Janelas secundárias (`JDialog`) como "Sobre" e "Cadastro" |
| `setVisible(false)` | Apenas oculta a janela, mas mantém o objeto na memória RAM | Janelas reaproveitadas rapidamente sem recalcular componentes |
| `System.exit(0)` | Encerra a JVM e mata a aplicação inteira | Botão de Sair da tela principal (`JFrame`) |
 
---
 
### Arquitetura MVC do projeto
 
Com o pacote `model`, o sistema passa a ser estruturado em camadas:
 
| Camada | Pacote / Classes | Responsabilidade |
|---|---|---|
| **View** | `Main`, `Sobre`, `FrmFornecedor` | Interface visual e interação com o usuário |
| **Model** | `Fornecedor` | Representação dos dados na memória |
| **Persistência (DAO)** | `Database` | Conversar diretamente com o servidor MySQL |
 
Essa separação impede que o código de banco fique misturado com os botões da tela, facilitando mudanças futuras sem quebrar a interface.
 
---
 
### Erros Comuns
 
| Erro | Causa / Correção |
|---|---|
| `public class frmFornecedor` | Classes Java começam com **letra maiúscula** (PascalCase). Correto: `public class FrmFornecedor extends JDialog` |
| Usar `Desktop.getDesktop().browse()` sem `try-catch` | Erro de compilação: `browse()` dispara exceções checadas (`IOException` e `URISyntaxException`) |
 
---
 
### Referência rápida — eventos, Desktop e Model
 
| Tarefa | Código |
|---|---|
| Abrir URL no navegador | `Desktop.getDesktop().browse(new URI("https://github.com/gabrieldasilvabispo"));` |
| Fechar janela secundária | `dispose();` |
| Centralizar janela na tela | `setLocationRelativeTo(null);` |
| Evento de botão | `btn.addActionListener(...)` com `actionPerformed()` |
| Evento de clique em rótulo | `lbl.addMouseListener(new MouseAdapter() { ... mouseClicked ... })` |
| Desabilitar campo de chave primária | `textID.setEnabled(false);` |
 
**Resumo relâmpago**
 
- `dispose()` fecha a janela atual sem encerrar o programa.
- Botões usam `ActionListener`; textos e imagens usam `MouseAdapter`.
- `java.awt.Desktop` abre o navegador nativo a partir de uma `URI`.
- O botão "Sobre" da `Main` instancia e exibe a janela `Sobre`.
- `FrmFornecedor` (`JDialog`) recebe os dados cadastrais de fornecedores.
- `textID` fica desabilitado por ser `AUTO_INCREMENT`.
- O pacote `model` guarda JavaBeans que mapeiam as tabelas do banco.
 
---

## Validação de Campos (PlainDocument), Camada Controller (CRUD) e Inserção de Dados via JDBC (Projeto GB-PDV)
 
### Visão Geral
 
Nesta aula, deu-se um salto fundamental na arquitetura do sistema GB-PDV: foi implementada a camada de negócio (**Controller**) e o formulário de fornecedores foi conectado ao banco de dados MySQL para realizar a primeira operação de um CRUD (*Create, Read, Update, Delete*) — a inserção de dados (**Create**).
 
Para garantir a integridade dos dados antes mesmo que cheguem ao banco, foi criada uma classe utilitária personalizada (`Validador`) que estende `PlainDocument`. Ela limita a quantidade máxima de caracteres e restringe o tipo de dado digitado nos campos de texto (`JTextField`).
 
Além disso:
 
- criação da classe `FornecedorController` no pacote `controller`, utilizando `PreparedStatement` com comandos SQL parametrizados para evitar falhas de segurança;
- conexão da tela `FrmFornecedor` à camada Controller, com validações de campos obrigatórios usando `isBlank()` e `requestFocus()`;
- janela do formulário configurada em modo modal (`setModal(true)`), bloqueando a janela principal enquanto o cadastro está aberto;
- melhoria de UX com cursor de mãozinha (`HAND_CURSOR`) e textos de dica (`ToolTipText`) nos botões;
- validação da persistência com `SELECT * FROM fornecedores;` no MySQL Workbench.
 
---
 
### Entendendo o Conceito
 
#### Validação de entrada com `PlainDocument`
 
No Java Swing, o comportamento padrão de um `JTextField` permite que o usuário digite quantos caracteres quiser. Se o campo de telefone no banco suporta no máximo 20 caracteres e o usuário digita 25, o banco dispara uma exceção de estouro de limite (*Data truncation*).
 
Para evitar isso, usamos a classe `PlainDocument`, que intercepta cada caractere antes de ele ser desenhado na tela.
 
> 💡 **Analogia da Catraca Inteligente:** o `PlainDocument` funciona como uma catraca com contador e detector de metal na entrada de um evento. Se a catraca atingir o limite de pessoas (número máximo de caracteres) ou detectar um item não permitido (letras onde só deveriam entrar números), ela simplesmente não gira e a entrada é bloqueada na hora.
 
#### O padrão MVC em ação (Model-View-Controller)
 
Nesta aula, a arquitetura em três camadas do sistema ficou totalmente funcional:
 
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
| **View** (`FrmFornecedor`) | Captura os dados digitados, valida se os obrigatórios foram preenchidos e monta o objeto `Fornecedor` |
| **Model** (`Fornecedor`) | Carrega os dados encapsulados via *getters* e *setters* |
| **Controller** (`FornecedorController`) | Recebe o objeto Model, abre a conexão com o banco, monta a query SQL parametrizada (`?`) e executa o salvamento |
 
#### Segurança no banco com `PreparedStatement`
 
Em vez de concatenar Strings diretamente no SQL (ex.: `"INSERT INTO ... VALUES ('" + nome + "')"`), utilizamos a interface `PreparedStatement` com curingas (`?`).
 
> 💡 **Analogia dos Envelopes Numerados:** imagine a instrução SQL com `?` como uma carta enviada ao banco com envelopes numerados e lacrados (?1, ?2, ?3, ?4). O banco compila o comando SQL primeiro e só depois insere o conteúdo dos envelopes nas posições certas. Isso impede que comandos maliciosos digitados pelo usuário sejam executados como código SQL (prevenção contra **SQL Injection**).
 
---
 
### Conceitos Fundamentais
 
| Conceito | O que faz |
|---|---|
| `insertString(int ofs, String str, AttributeSet a)` | Método do `PlainDocument` disparado sempre que um caractere é inserido no campo. Com `super.insertString()` o texto é aceito e exibido; com um `return` antecipado, o caractere é descartado |
| `str.matches("[0-9]+")` | RegEx que permite apenas números inteiros de 0 a 9 |
| `novoTexto.matches("[0-9]*([,.][0-9]*)?")` | RegEx que permite apenas números com no máximo um separador decimal (ponto ou vírgula) |
| `text.getText().isBlank()` | Verifica se o campo está vazio ou só tem espaços em branco (recurso do Java 11+) |
| `text.requestFocus()` | Coloca o cursor piscando diretamente no campo incorreto, agilizando o operador |
| `setModal(true)` | Em um `JDialog`, a janela assume o controle total: o usuário não consegue clicar na janela principal (`Main`) até fechar a modal |
 
---
 
### Código — Arquivo 1: classe utilitária de validação (`Validador.java`)
 
```java
package utils;

import javax.swing.text.AttributeSet;
import javax.swing.text.BadLocationException;
import javax.swing.text.PlainDocument;

/**
 * Classe utilitária para limitação de caracteres e filtro de tipos em JTextFields.
 * 
 * @author Gabriel Bispo
 */
public class Validador extends PlainDocument {

    private static final long serialVersionUID = 1L;
    private int limite;
    private String tipo;

    /**
     * Construtor para limitação simples de caracteres (tipo padrão: texto).
     * 
     * @param limite Quantidade máxima de caracteres permitidos
     */
    public Validador(int limite) {
        super();
        this.limite = limite;
        this.tipo = "texto";
    }

    /**
     * Construtor para limitação de caracteres e tipo específico.
     * 
     * @param limite Quantidade máxima de caracteres
     * @param tipo Tipo de validação ("texto", "inteiro", "decimal")
     */
    public Validador(int limite, String tipo) {
        super();
        this.limite = limite;
        this.tipo = tipo;
    }

    @Override
    public void insertString(int ofs, String str, AttributeSet a) throws BadLocationException {
        // Se o texto inserido for nulo, encerra a execução
        if (str == null) {
            return;
        }

        // Verifica se o tamanho atual + novo texto excede o limite estipulado
        if (getLength() + str.length() > limite) {
            return;
        }

        // Validação por tipo de conteúdo
        if (tipo.equals("texto")) {
            super.insertString(ofs, str, a);
            
        } else if (tipo.equals("inteiro")) {
            // Aceita somente dígitos numéricos de 0 a 9 (não aceita números negativos)
            if (str.matches("[0-9]+")) {
                super.insertString(ofs, str, a);
            }
            
        } else if (tipo.equals("decimal")) {
            // Monta o texto como ficaria após a inserção para validar a máscara
            String textoAtual = getText(0, getLength());
            String novoTexto = textoAtual.substring(0, ofs) + str + textoAtual.substring(ofs);

            // Permite dígitos e apenas um ponto ou vírgula como separador decimal
            if (novoTexto.matches("[0-9]*([,.][0-9]*)?")) {
                super.insertString(ofs, str, a);
            }
        }
    }
}
```
 
### Código — Arquivo 2: camada Controller do fornecedor (`FornecedorController.java`)
 
```java
package controller;

import java.sql.Connection;
import java.sql.PreparedStatement;

import database.Database;
import model.Fornecedor;

/**
 * Classe responsável por intermediar as regras de negócio e operações CRUD de Fornecedores.
 * 
 * @author Gabriel Bispo
 */
public class FornecedorController {

    // Instanciação da classe de banco de dados
    private Database database = new Database();

    // =========================================================================
    // MÉTODO CRUD: ADICIONAR FORNECEDOR
    // =========================================================================
    
    /**
     * Insere um novo registro de Fornecedor na tabela 'fornecedores' do MySQL.
     * 
     * @param fornecedor Objeto Model preenchido com os dados da tela
     */
    public void adicionar(Fornecedor fornecedor) {
        // SQL com parâmetros posicionais (?) para prevenção de SQL Injection
        String sql = """
            INSERT INTO fornecedores (nome, fone, email, site) VALUES (?, ?, ?, ?)
            """;

        try {
            Connection con = database.conectar();
            PreparedStatement stmt = con.prepareStatement(sql);

            // Substituição dos parâmetros ? pelos valores do objeto Model
            stmt.setString(1, fornecedor.getNome());
            stmt.setString(2, fornecedor.getFone());
            stmt.setString(3, fornecedor.getEmail());
            stmt.setString(4, fornecedor.getSite());

            // Executa o comando de inserção no banco de dados
            stmt.executeUpdate();

            // Encerra os recursos de conexão
            stmt.close();
            con.close();

        } catch (Exception e) {
            System.err.println("Erro ao adicionar fornecedor no banco: " + e.getMessage());
            e.printStackTrace();
        }
    }
}
```
 
### Código — Arquivo 3: formulário de cadastro de fornecedor (`FrmFornecedor.java`)
 
```java
package view;

import java.awt.Cursor;
import java.awt.Font;
import java.awt.Toolkit;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;

import javax.swing.ImageIcon;
import javax.swing.JButton;
import javax.swing.JDialog;
import javax.swing.JLabel;
import javax.swing.JOptionPane;
import javax.swing.JTextField;

import com.formdev.flatlaf.FlatDarkLaf;

import controller.FornecedorController;
import model.Fornecedor;
import utils.Validador;

/**
 * Formulário Modal para Cadastro de Fornecedores.
 */
public class FrmFornecedor extends JDialog {

    private static final long serialVersionUID = 1L;
    private JLabel lblID;
    private JTextField textID;
    private JTextField textNome;
    private JLabel lblNome;
    private JTextField textFone;
    private JTextField textEmail;
    private JLabel lblFone;
    private JLabel lblEmail;
    private JTextField textSite;
    private JLabel lblSite;
    private JButton btnAdicionar;

    /**
     * Teste de execução direta da janela.
     */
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

    /**
     * Construtor da tela de fornecedores.
     */
    public FrmFornecedor() {
        setModal(true); // Bloqueia a janela principal enquanto esta estiver aberta
        setResizable(false);
        setTitle("Fornecedores");
        setIconImage(Toolkit.getDefaultToolkit().getImage(FrmFornecedor.class.getResource("/img/fornecedor.png")));
        setBounds(100, 100, 680, 480);
        getContentPane().setLayout(null);
        setLocationRelativeTo(null); // Centraliza a janela na tela

        // Instanciação dos objetos da camada MVC
        FornecedorController controller = new FornecedorController();
        Fornecedor fornecedor = new Fornecedor();

        // Componentes do Campo ID
        lblID = new JLabel("ID");
        lblID.setEnabled(false);
        lblID.setFont(new Font("Arial", Font.BOLD, 14));
        lblID.setBounds(10, 11, 19, 17);
        getContentPane().add(lblID);

        textID = new JTextField();
        textID.setEnabled(false);
        textID.setBounds(29, 10, 96, 20);
        getContentPane().add(textID);
        textID.setColumns(10);

        // Componentes do Campo Nome + Validação
        lblNome = new JLabel("Nome");
        lblNome.setFont(new Font("Arial", Font.BOLD, 14));
        lblNome.setBounds(10, 44, 48, 17);
        getContentPane().add(lblNome);

        textNome = new JTextField();
        textNome.setColumns(10);
        textNome.setBounds(57, 43, 281, 20);
        getContentPane().add(textNome);
        textNome.setDocument(new Validador(50, "texto")); // Máximo 50 caracteres

        // Componentes do Campo Fone + Validação
        lblFone = new JLabel("Fone");
        lblFone.setFont(new Font("Arial", Font.BOLD, 14));
        lblFone.setBounds(10, 72, 48, 17);
        getContentPane().add(lblFone);

        textFone = new JTextField();
        textFone.setColumns(10);
        textFone.setBounds(57, 71, 121, 20);
        getContentPane().add(textFone);
        textFone.setDocument(new Validador(20)); // Máximo 20 caracteres

        // Componentes do Campo Email + Validação
        lblEmail = new JLabel("Email");
        lblEmail.setFont(new Font("Arial", Font.BOLD, 14));
        lblEmail.setBounds(10, 103, 48, 17);
        getContentPane().add(lblEmail);

        textEmail = new JTextField();
        textEmail.setColumns(10);
        textEmail.setBounds(57, 102, 281, 20);
        getContentPane().add(textEmail);
        textEmail.setDocument(new Validador(50)); // Máximo 50 caracteres

        // Componentes do Campo Site
        lblSite = new JLabel("Site");
        lblSite.setFont(new Font("Arial", Font.BOLD, 14));
        lblSite.setBounds(10, 138, 32, 17);
        getContentPane().add(lblSite);

        textSite = new JTextField();
        textSite.setColumns(10);
        textSite.setBounds(57, 137, 281, 20);
        getContentPane().add(textSite);

        // BOTÃO ADICIONAR E EVENTO DE SALVAMENTO
        btnAdicionar = new JButton("");
        btnAdicionar.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                // Validação de campos obrigatórios
                if (textNome.getText().isBlank()) {
                    JOptionPane.showMessageDialog(null, "Preencha o nome do fornecedor.");
                    textNome.requestFocus(); // Aponta o foco para o campo Nome
                } else if (textFone.getText().isBlank()) {
                    JOptionPane.showMessageDialog(null, "Preencha o telefone do fornecedor.");
                    textFone.requestFocus();
                } else {
                    // Transferência dos dados da tela para o objeto Model
                    fornecedor.setNome(textNome.getText());
                    fornecedor.setFone(textFone.getText());
                    fornecedor.setEmail(textEmail.getText());
                    fornecedor.setSite(textSite.getText());

                    // Envio do objeto Model para a camada Controller
                    controller.adicionar(fornecedor);

                    // Mensagem de confirmação
                    JOptionPane.showMessageDialog(null, "Fornecedor adicionado com sucesso.");
                }
            }
        });
        btnAdicionar.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR));
        btnAdicionar.setToolTipText("Adicionar");
        btnAdicionar.setIcon(new ImageIcon(FrmFornecedor.class.getResource("/img/adicionar.png")));
        btnAdicionar.setBounds(29, 338, 89, 73);
        getContentPane().add(btnAdicionar);
    }
}
```
 
### Código — Arquivo 4: janela principal com integração do menu (`Main.java`)
 
```java
package view;

import java.awt.Color;
import java.awt.Cursor;
import java.awt.EventQueue;
import java.awt.Font;
import java.awt.Toolkit;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;

import javax.swing.ImageIcon;
import javax.swing.JButton;
import javax.swing.JFrame;
import javax.swing.JLabel;
import javax.swing.JPanel;
import javax.swing.SwingConstants;

import com.formdev.flatlaf.FlatLightLaf;
import database.Database;

/**
 * Tela principal conectada à abertura de formulários do sistema.
 */
public class Main extends JFrame {

    private static final long serialVersionUID = 1L;
    private JPanel contentPane;
    private JLabel lblData;
    private JButton btnSobre;

    Database db = new Database();

    public static void main(String[] args) {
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
        setTitle("GB-PDV");
        setIconImage(Toolkit.getDefaultToolkit().getImage(Main.class.getResource("/img/gbpdv.png")));
        setResizable(false);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setBounds(100, 100, 800, 600);

        contentPane = new JPanel();
        contentPane.setForeground(Color.RED);
        setContentPane(contentPane);
        contentPane.setLayout(null);

        // Painel Lateral de Navegação
        JPanel panelLateral = new JPanel();
        panelLateral.setBorder(null);
        panelLateral.setBackground(new Color(72, 61, 139));
        panelLateral.setBounds(0, 0, 196, 538);
        contentPane.add(panelLateral);
        panelLateral.setLayout(null);

        JLabel lblLogo = new JLabel("");
        lblLogo.setIcon(new ImageIcon(Main.class.getResource("/img/gbpdv.png")));
        lblLogo.setBounds(10, 11, 64, 54);
        panelLateral.add(lblLogo);

        JLabel lblGBPDV = new JLabel("GB-PDV");
        lblGBPDV.setForeground(new Color(240, 248, 255));
        lblGBPDV.setFont(new Font("Arial", Font.BOLD, 25));
        lblGBPDV.setBounds(85, 23, 101, 30);
        panelLateral.add(lblGBPDV);

        // BOTÃO FORNECEDORES COM CURSOR E EVENTO DE ABERTURA
        JButton btnFornecedores = new JButton("Fornecedores");
        btnFornecedores.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                // Instancia e abre o formulário de Fornecedores em modo modal
                FrmFornecedor fornecedor = new FrmFornecedor();
                fornecedor.setVisible(true);
            }
        });
        btnFornecedores.setToolTipText("Fornecedor");
        btnFornecedores.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR));
        btnFornecedores.setBorderPainted(false);
        btnFornecedores.setForeground(Color.BLACK);
        btnFornecedores.setBackground(new Color(123, 104, 238));
        btnFornecedores.setFont(new Font("Arial", Font.BOLD, 15));
        btnFornecedores.setIcon(new ImageIcon(Main.class.getResource("/img/fornecedor.png")));
        btnFornecedores.setBounds(10, 102, 176, 41);
        panelLateral.add(btnFornecedores);

        JLabel lblSistema = new JLabel("Sistema de PDV");
        lblSistema.setForeground(Color.WHITE);
        lblSistema.setBounds(84, 45, 100, 30);
        panelLateral.add(lblSistema);

        JLabel lblDivisor = new JLabel("-------------------------------------");
        lblDivisor.setForeground(Color.WHITE);
        lblDivisor.setBounds(18, 457, 168, 23);
        panelLateral.add(lblDivisor);

        // BOTÃO SOBRE
        btnSobre = new JButton("Sobre");
        btnSobre.setToolTipText("Sobre");
        btnSobre.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR));
        btnSobre.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                Sobre sobre = new Sobre();
                sobre.setVisible(true);
            }
        });
        btnSobre.setBackground(new Color(106, 90, 205));
        btnSobre.setFont(new Font("Arial", Font.BOLD, 13));
        btnSobre.setBorderPainted(false);
        btnSobre.setHorizontalAlignment(SwingConstants.LEADING);
        btnSobre.setIcon(new ImageIcon(Main.class.getResource("/img/sobre.png")));
        btnSobre.setBounds(10, 479, 176, 48);
        panelLateral.add(btnSobre);

        // Rodapé e Cabeçalho
        JLabel lblDataBase = new JLabel("");
        lblDataBase.setIcon(new ImageIcon(Main.class.getResource("/img/banco.png")));
        lblDataBase.setBounds(206, 534, 20, 27);
        contentPane.add(lblDataBase);

        JLabel lblMysql = new JLabel("");
        lblMysql.setBounds(231, 534, 130, 27);
        contentPane.add(lblMysql);

        JLabel lblStatus = new JLabel("•");
        lblStatus.setHorizontalAlignment(SwingConstants.CENTER);
        lblStatus.setForeground(Color.RED);
        lblStatus.setFont(new Font("Tahoma", Font.PLAIN, 16));
        lblStatus.setBounds(365, 534, 20, 27);
        contentPane.add(lblStatus);

        JLabel lblCalendario = new JLabel("");
        lblCalendario.setIcon(new ImageIcon(Main.class.getResource("/img/calendario.png")));
        lblCalendario.setBounds(682, 0, 24, 36);
        contentPane.add(lblCalendario);

        lblData = new JLabel("");
        lblData.setBounds(710, 0, 70, 36);
        contentPane.add(lblData);

        if (db.testarConexao()) {
            lblMysql.setText("MySQL Conectado");
            lblStatus.setForeground(Color.GREEN);
        } else {
            lblMysql.setText("MySQL Desconectado");
            lblStatus.setForeground(Color.RED);
        }

        atualizarData();
    }

    private void atualizarData() {
        DateTimeFormatter formatoData = DateTimeFormatter.ofPattern("dd/MM/yyyy");
        String data = LocalDate.now().format(formatoData);
        lblData.setText(data);
    }
}
```
 
---
 
### Desmontando o código
 
#### `PreparedStatement` no `FornecedorController`
 
```java
String sql = "INSERT INTO fornecedores (nome, fone, email, site) VALUES (?, ?, ?, ?)";
PreparedStatement stmt = con.prepareStatement(sql);
 
stmt.setString(1, fornecedor.getNome());
stmt.setString(2, fornecedor.getFone());
stmt.setString(3, fornecedor.getEmail());
stmt.setString(4, fornecedor.getSite());
 
stmt.executeUpdate();
```
 
| Trecho | Função |
|---|---|
| `VALUES (?, ?, ?, ?)` | Os pontos de interrogação reservam espaço na instrução compilada no banco |
| `stmt.setString(1, fornecedor.getNome());` | Substitui o **primeiro `?`** pela String de `getNome()`. No JDBC, os índices começam em **1**, e não em 0 |
| `stmt.executeUpdate();` | Executa comandos que modificam a base (`INSERT`, `UPDATE`, `DELETE`). Retorna a quantidade de linhas afetadas |
| `stmt.close(); con.close();` | Libera o objeto de instrução e fecha a sessão TCP com o servidor MySQL |
 
#### Evento do botão Adicionar em `FrmFornecedor`
 
```java
if (textNome.getText().isBlank()) {
    JOptionPane.showMessageDialog(null, "Preencha o nome do fornecedor.");
    textNome.requestFocus();
} else {
    fornecedor.setNome(textNome.getText());
    // ...
    controller.adicionar(fornecedor);
    JOptionPane.showMessageDialog(null, "Fornecedor adicionado com sucesso.");
}
```
 
| Trecho | Função |
|---|---|
| `textNome.getText().isBlank()` | Impede cadastrar fornecedor sem nome ou só com espaços |
| `textNome.requestFocus()` | Coloca o cursor piscando na caixa `textNome` |
| `fornecedor.setNome(...)` | Lê os componentes da View e transfere o conteúdo para a classe Model |
| `controller.adicionar(fornecedor)` | Chama o método da camada de controle passando o modelo preenchido |
| `JOptionPane.showMessageDialog(...)` | Exibe uma caixa de diálogo avisando que a operação foi concluída |
 
---
 
### Passo a passo — teste completo de inserção e verificação no Workbench
 
1. **Executar a aplicação no Eclipse:** abra a classe `Main.java` e pressione `Ctrl + F11`.
2. **Navegar até o cadastro:** na tela principal, passe o mouse sobre o botão **Fornecedores** (o cursor muda para a mãozinha `HAND_CURSOR`) e clique.
3. **Preencher o formulário modal:**
   - tente clicar na janela principal atrás (o `FrmFornecedor` bloqueia o clique por ser modal);
   - digite o nome do fornecedor (ex.: "Distribuidora Tatuapé") e tente passar de 50 caracteres (o `Validador` impede o 51º);
   - preencha o telefone (ex.: "11 2222-3333"), e-mail e site.
4. **Confirmar o salvamento:** clique em **Adicionar** e observe a mensagem "Fornecedor adicionado com sucesso.".
5. **Validar no MySQL Workbench:** conecte-se à base local e, na aba Query, execute com `Ctrl + Shift + Enter`:
 
```sql
USE gbpdv;
SELECT * FROM fornecedores;
```
 
**Resultado esperado:** a tabela exibirá o fornecedor cadastrado com o `idFornecedor` autoincrementado (ex.: ID 1), confirmando a integração entre View, Model, Controller e Banco de Dados.
 
---
 
### Tabelas comparativas
 
#### Tipos de validação suportados pela classe `Validador`
 
| Tipo configurado | RegEx utilizada | Comportamento no campo de texto |
|---|---|---|
| `"texto"` | (sem filtro de tipo) | Permite letras, números, símbolos e acentos até o limite de caracteres |
| `"inteiro"` | `"[0-9]+"` | Apenas dígitos de 0 a 9. Rejeita letras, espaços e sinal de menos (`-`) |
| `"decimal"` | `"[0-9]*([,.][0-9]*)?"` | Dígitos e no máximo um ponto ou vírgula como separador decimal |
 
#### `executeUpdate()` vs. `executeQuery()` em JDBC
 
| Método JDBC | Para quais comandos SQL serve? | O que retorna? |
|---|---|---|
| `executeUpdate()` | `INSERT`, `UPDATE`, `DELETE` | Um `int` com a quantidade de linhas alteradas na tabela |
| `executeQuery()` | `SELECT` | Um objeto `ResultSet` com os dados consultados |
 
---
 
### Erros Comuns e Cuidados
 
#### Erro de índice em `PreparedStatement` (`SQLIndexOutOfBoundsException`)
 
No JDBC, a contagem dos parâmetros `?` começa em 1 (e não em 0, como nos vetores do Java).
 
```java
// INCORRETO (dispara exceção Parameter index out of bounds):
stmt.setString(0, fornecedor.getNome());
 
// CORRETO (primeiro parâmetro '?' da query):
stmt.setString(1, fornecedor.getNome());
```
 
| Erro | Causa / Correção |
|---|---|
| Esquecer de tratar o erro no `catch` do Controller | No rascunho original, o `catch` trazia `System.out.println(2);`, o que esconde a falha do desenvolvedor. Substitua por `e.printStackTrace();` ou `System.err.println(...)` para ver a mensagem real do SQL no console do Eclipse |
| Extensão da imagem errada (`.jpg` vs `.png`) | Ao carregar `getResource("/img/adicionar.jpg")` com o arquivo gravado como `.png`, o Java não encontra a imagem e o botão fica sem ícone. Confira a extensão exata dos arquivos na pasta `img` |
 
---
 
### Aprofundamento — limpando os campos após o cadastro
 
Após salvar um fornecedor com sucesso, uma boa prática de UX é limpar os campos e reposicionar o foco em `textNome`, permitindo um novo cadastro sem apagar o texto antigo à mão:
 
```java
// Método utilitário para incluir na classe FrmFornecedor.java:
private void limparCampos() {
    textID.setText("");
    textNome.setText("");
    textFone.setText("");
    textEmail.setText("");
    textSite.setText("");
    textNome.requestFocus(); // Coloca o cursor piscando no campo Nome
}
 
// Como chamar dentro da ação do botão Adicionar:
controller.adicionar(fornecedor);
JOptionPane.showMessageDialog(null, "Fornecedor adicionado com sucesso.");
limparCampos(); // Limpa a tela para o próximo cadastro
```
 
---
 
### Referência rápida
 
#### Inserção de dados via JDBC (`PreparedStatement`)
 
```java
String sql = "INSERT INTO tabela (c1, c2) VALUES (?, ?)";
PreparedStatement stmt = con.prepareStatement(sql);
stmt.setString(1, model.getCampo1());
stmt.setString(2, model.getCampo2());
stmt.executeUpdate();
stmt.close();
```
 
#### Aplicando validação no `JTextField`
 
```java
// Limita a 50 caracteres do tipo texto
textCampo.setDocument(new Validador(50, "texto"));
 
// Limita a 10 dígitos inteiros
textCampo.setDocument(new Validador(10, "inteiro"));
```
 
**Resumo relâmpago**
 
- A classe `Validador` estende `PlainDocument` para limitar caracteres e filtrar tipos em `JTextField`.
- A interceptação ocorre em `insertString()`, antes da exibição na tela.
- A camada `controller.FornecedorController` contém a regra de negócio e os métodos de banco (CRUD).
- `PreparedStatement` com parâmetros `?` impede ataques de SQL Injection.
- Os índices dos parâmetros `?` iniciam em 1 (`stmt.setString(1, ...)`).
- `stmt.executeUpdate()` executa `INSERT`, `UPDATE` e `DELETE`.
- `isBlank()` verifica se um campo está vazio ou só com espaços.
- `requestFocus()` posiciona o cursor diretamente no campo desejado.
- Janelas modais (`setModal(true)`) bloqueiam outras telas até o diálogo ser fechado.
- O teste final com `SELECT * FROM fornecedores;` no Workbench confirma a gravação.
 
---

## Operações CRUD: Pesquisa (Read), Edição (Update) e Limpeza de Formulário em Java Swing (Projeto GB-PDV)
 
### Visão Geral
 
Nesta aula foi dada continuidade ao módulo de fornecedores do GB-PDV, com a implementação dos métodos **Read** (busca) e **Update** (edição) do ciclo CRUD:
 
| Funcionalidade | O que faz |
|---|---|
| **`limparCampos()`** | Método utilitário acionado pelo `btnLimpar`: zera os campos e reabilita o `btnAdicionar` |
| **`buscar()`** | Consulta no MySQL com `LIKE %...%` e `ResultSet`. Se achar, preenche a tela e desabilita o `btnAdicionar` para evitar duplicidade |
| **`setDefaultButton`** | Associa a tecla **Enter** ao botão `btnBuscar` |
| **`editarFornecedor()`** | Executa `UPDATE` filtrado pela chave primária (`idFornecedor`) |
 
> Neste wiki, a partir desta aula, os códigos trazem **comentários dentro de cada linha** (`// ...`), e a explicação longa fica **fora do código**, só para as linhas mais importantes. O que já foi explicado em aulas anteriores (`PreparedStatement`, índices do JDBC, `isBlank()`, `requestFocus()`, `executeUpdate()`, `setModal()`, `Validador`) não é repetido.
 
---
 
### Entendendo o Conceito
 
#### Estados do formulário: Inserção vs. Edição
 
A tela alterna entre dois modos para evitar erros do operador:
 
| Modo | `textID` | `btnAdicionar` | O que o operador pode fazer |
|---|---|---|---|
| **Inserção** (novo registro) | Vazio | Habilitado | Digitar os dados e clicar em **Adicionar** |
| **Edição** (registro existente) | Preenchido com o código gravado | **Desabilitado** | Apenas **Editar** os dados ou **Limpar** para voltar à inserção |
 
```
                  +--------------------------+
                  |  Formulário Inicializado |
                  | (btnAdicionar Habilitado)|
                  +--------------------------+
                               |
            +------------------+------------------+
            |                                     |
    [Clique em Buscar]                    [Clique em Limpar]
            |                                     |
            v                                     v
+-----------------------+              +---------------------+
|  Fornecedor Encontrado|              |  Campos Resetados   |
| (btnAdicionar FALSE)  |              | (btnAdicionar TRUE) |
+-----------------------+              +---------------------+
```
 
#### Pesquisa flexível com `LIKE` e o coringa `%`
 
Em vez de exigir o nome exato, o SQL usa `LIKE ?` e o Java coloca `%` nas duas pontas do texto digitado. Assim, pesquisar "Tatuapé" encontra "Distribuidora Senac Tatuapé Ltda".
 
| Padrão | Significado |
|---|---|
| `'Senac%'` | Começa com "Senac" |
| `'%Senac'` | Termina com "Senac" |
| `'%Senac%'` | Contém "Senac" em qualquer posição (usado no projeto) |
 
#### `ResultSet`: a tabela temporária de resultados
 
O `executeQuery()` devolve um `ResultSet`, uma tabela temporária com as linhas encontradas. O ponteiro começa **antes** da primeira linha, e `rs.next()` o avança:
 
| Retorno de `rs.next()` | Significado |
|---|---|
| `true` | Existe um registro. Leia os valores com `rs.getInt()` e `rs.getString()` |
| `false` | A consulta não retornou nada |
 
> 💡 **Analogia do Bibliotecário:** o `ResultSet` é a pilha de fichas que o bibliotecário trouxe depois da sua pesquisa. O ponteiro começa antes da primeira ficha, e `rs.next()` é o gesto de pegar a próxima. Se a pilha estiver vazia, o `next()` responde `false`.
 
---
 
### Conceitos Fundamentais
 
| Conceito | O que faz |
|---|---|
| `getRootPane().setDefaultButton(btn)` | Define o botão padrão do `JDialog`: o **Enter** em qualquer campo aciona esse botão |
| `UPDATE ... WHERE idFornecedor = ?` | A cláusula `WHERE` é **obrigatória**. Sem ela, o banco altera **todos** os registros da tabela |
| `String.valueOf(int)` | Converte o ID numérico do banco em `String` para exibir no `JTextField` |
| `Integer.parseInt(String)` | Converte o ID textual da tela de volta para `int` antes de enviar ao SQL |
| `stmt.setInt(5, ...)` | Parâmetro numérico (inteiro) do `PreparedStatement`, usado na chave primária do `WHERE` |
| `rs.close()` | Fecha o `ResultSet`. A ordem de fechamento é sempre: `rs`, depois `stmt`, depois `con` |
 
---
 
### Código — Arquivo 1: camada Controller (`FornecedorController.java`)
 
```java
package controller; // Pacote da camada Controller (regras de negócio)

import java.sql.Connection; // Representa a conexão aberta com o MySQL
import java.sql.PreparedStatement; // Comando SQL parametrizado
import java.sql.ResultSet; // NOVO: tabela de resultados devolvida pelo SELECT

import database.Database; // Classe que abre a conexão (conectar())
import model.Fornecedor; // Model que transporta os dados

/**
 * Controller responsável pelo processamento de regras de negócio e operações CRUD de Fornecedores.
 * 
 * @author Gabriel Bispo
 */
public class FornecedorController {

    private Database database = new Database(); // Objeto usado para obter a conexão

    // =========================================================================
    // 1. CRUD CREATE - ADICIONAR FORNECEDOR
    // =========================================================================
    public void adicionar(Fornecedor fornecedor) { // Recebe o Model já preenchido pela View
        String sql = """
            INSERT INTO fornecedores (nome, fone, email, site) VALUES (?, ?, ?, ?)
            """; // Text block: SQL em várias linhas; os "?" são os curingas

        try {
            Connection con = database.conectar(); // Abre a conexão com o banco
            PreparedStatement stmt = con.prepareStatement(sql); // Compila o SQL

            stmt.setString(1, fornecedor.getNome()); // 1º "?" -> nome
            stmt.setString(2, fornecedor.getFone()); // 2º "?" -> fone
            stmt.setString(3, fornecedor.getEmail()); // 3º "?" -> email
            stmt.setString(4, fornecedor.getSite()); // 4º "?" -> site

            stmt.executeUpdate(); // Executa o INSERT

            stmt.close(); // Libera o comando
            con.close(); // Fecha a conexão com o servidor

        } catch (Exception e) {
            System.err.println("Erro ao adicionar fornecedor: " + e.getMessage()); // Mensagem curta do erro
            e.printStackTrace(); // Detalhes completos no console
        }
    }

    // =========================================================================
    // 2. CRUD READ - BUSCAR FORNECEDOR POR NOME
    // =========================================================================
    public Fornecedor buscar(String nome) { // Devolve um Fornecedor, ou null se não achar
        String sql = """
            SELECT idFornecedor, nome, fone, email, site
            FROM fornecedores
            WHERE nome LIKE ?
            """; // LIKE permite busca parcial pelo nome
        
        Fornecedor fornecedor = null; // Começa como "não encontrado"

        try {
            Connection con = database.conectar(); // Abre a conexão
            PreparedStatement stmt = con.prepareStatement(sql); // Compila o SELECT

            // Adiciona os caracteres coringa % para busca parcial
            stmt.setString(1, "%" + nome + "%"); // "Senac" vira "%Senac%"

            ResultSet rs = stmt.executeQuery(); // Executa o SELECT e guarda as linhas em rs

            // Se encontrar ao menos um registro correspondente
            if (rs.next()) { // Move o ponteiro para a 1ª linha; false se vazio
                fornecedor = new Fornecedor(); // Cria o Model para receber os dados
                fornecedor.setIdFornecedor(rs.getInt("idFornecedor")); // Coluna inteira (int)
                fornecedor.setNome(rs.getString("nome")); // Coluna de texto
                fornecedor.setFone(rs.getString("fone")); // Coluna de texto
                fornecedor.setEmail(rs.getString("email")); // Coluna de texto
                fornecedor.setSite(rs.getString("site")); // Coluna de texto
            }

            // Encerramento ordenado dos recursos de banco
            rs.close(); // 1º fecha o ResultSet
            stmt.close(); // 2º fecha o comando
            con.close(); // 3º fecha a conexão

            return fornecedor; // Preenchido se achou; null se não achou

        } catch (Exception e) {
            System.err.println("Erro ao buscar fornecedor: " + e.getMessage()); // Mensagem curta do erro
            e.printStackTrace(); // Detalhes completos no console
            return null; // Em caso de erro, trata como "não encontrado"
        }
    }

    // =========================================================================
    // 3. CRUD UPDATE - EDITAR FORNECEDOR EXISTENTE
    // =========================================================================
    public void editarFornecedor(Fornecedor fornecedor) { // Recebe o Model com os dados novos
        String sql = """
            UPDATE fornecedores
            SET nome = ?, fone = ?, email = ?, site = ?
            WHERE idFornecedor = ?
            """; // O WHERE limita a alteração a UM registro

        try {
            Connection con = database.conectar(); // Abre a conexão
            PreparedStatement stmt = con.prepareStatement(sql); // Compila o UPDATE

            // Preenchimento dos parâmetros ordenados (1 a 5)
            stmt.setString(1, fornecedor.getNome()); // 1º "?" -> nome
            stmt.setString(2, fornecedor.getFone()); // 2º "?" -> fone
            stmt.setString(3, fornecedor.getEmail()); // 3º "?" -> email
            stmt.setString(4, fornecedor.getSite()); // 4º "?" -> site
            stmt.setInt(5, fornecedor.getIdFornecedor()); // 5º "?" -> id do WHERE (inteiro)

            // Executa a alteração na tabela
            stmt.executeUpdate(); // Executa o UPDATE

            stmt.close(); // Libera o comando
            con.close(); // Fecha a conexão

        } catch (Exception e) {
            System.err.println("Erro ao editar fornecedor: " + e.getMessage()); // Mensagem curta do erro
            e.printStackTrace(); // Detalhes completos no console
        }
    }
}
```
 
#### Explicação das linhas importantes do Controller
 
**`stmt.setString(1, "%" + nome + "%");`** — é aqui que nasce a busca parcial. O `%` não vai no SQL, vai **no valor do parâmetro**. Se o usuário digitar `Senac`, o banco recebe `WHERE nome LIKE '%Senac%'` e devolve qualquer nome que contenha essa palavra, em qualquer posição.
 
**`ResultSet rs = stmt.executeQuery();`** — `executeQuery()` é o método do `SELECT` e devolve um `ResultSet`. Já o `executeUpdate()` (visto antes) serve para `INSERT`, `UPDATE` e `DELETE` e devolve só a quantidade de linhas alteradas.
 
**`if (rs.next())`** — ao mesmo tempo **avança o ponteiro** e **responde se existe linha**. Sem esse `next()` chamado ao menos uma vez, o `rs.getInt()` dispara erro, pois o ponteiro ainda está antes da primeira linha. Como é um `if` (e não um `while`), só o **primeiro** registro é lido.
 
**`rs.getInt("idFornecedor")` / `rs.getString("nome")`** — buscam o valor pelo **nome da coluna** da tabela SQL. O tipo do método precisa combinar com o tipo da coluna: `getInt` para número inteiro e `getString` para texto.
 
**`stmt.setInt(5, fornecedor.getIdFornecedor());`** — o último `?` pertence ao `WHERE`. Ele garante que **somente** o fornecedor selecionado seja atualizado. Os índices seguem a ordem dos `?` no SQL:
 
| Índice | Campo | Posição no SQL |
|---|---|---|
| 1 | `nome` | `SET nome = ?` |
| 2 | `fone` | `fone = ?` |
| 3 | `email` | `email = ?` |
| 4 | `site` | `site = ?` |
| 5 | `idFornecedor` | `WHERE idFornecedor = ?` |
 
**`return null` dentro do `catch`** — se der erro, o método devolve `null`, e a tela interpreta como "não cadastrado". Por isso o `e.printStackTrace()` é importante: sem ele o erro real fica escondido.
 
---
 
### Código — Arquivo 2: formulário modal (`FrmFornecedor.java`)
 
```java
package view; // Pacote da camada View (telas)

import java.awt.Cursor; // Permite trocar o cursor do mouse (mãozinha)
import java.awt.Font; // Fonte dos rótulos
import java.awt.Toolkit; // Carrega o ícone da janela
import java.awt.event.ActionEvent; // Evento de clique
import java.awt.event.ActionListener; // Ouvinte de clique

import javax.swing.ImageIcon; // Ícone dos botões
import javax.swing.JButton; // Botão
import javax.swing.JDialog; // Janela de diálogo
import javax.swing.JLabel; // Rótulo de texto
import javax.swing.JOptionPane; // Caixas de mensagem
import javax.swing.JTextField; // Campo de texto

import com.formdev.flatlaf.FlatDarkLaf; // Tema escuro da biblioteca FlatLaf

import controller.FornecedorController; // Camada Controller
import model.Fornecedor; // Camada Model
import utils.Validador; // Limita caracteres e tipo de dado

/**
 * Interface Gráfica de Cadastro, Consulta, Edição e Limpeza de Fornecedores.
 */
public class FrmFornecedor extends JDialog { // JDialog: janela secundária

    private static final long serialVersionUID = 1L; // Versão da classe (exigência do Swing)
    private JLabel lblID; // Rótulo "ID"
    private JTextField textID; // Campo do ID (somente leitura)
    private JTextField textNome; // Campo do nome
    private JLabel lblNome; // Rótulo "Nome"
    private JTextField textFone; // Campo do telefone
    private JTextField textEmail; // Campo do e-mail
    private JLabel lblFone; // Rótulo "Fone"
    private JLabel lblEmail; // Rótulo "Email"
    private JTextField textSite; // Campo do site
    private JLabel lblSite; // Rótulo "Site"
    
    // Botões de Ação
    private JButton btnAdicionar; // Create
    private JButton btnLimpar; // Limpa a tela
    private JButton btnBuscar; // Read
    private JButton btnEditar; // Update

    public static void main(String[] args) { // Permite testar só esta tela
        FlatDarkLaf.setup(); // Aplica o tema escuro

        try {
            FrmFornecedor dialog = new FrmFornecedor(); // Cria a janela
            dialog.setDefaultCloseOperation(JDialog.DISPOSE_ON_CLOSE); // Fechar libera a janela
            dialog.setVisible(true); // Exibe
        } catch (Exception e) {
            e.printStackTrace(); // Mostra o erro no console
        }
    }

    public FrmFornecedor() { // Construtor: monta a tela inteira
        setModal(true); // Bloqueia a janela principal
        setResizable(false); // Tamanho fixo
        setTitle("Fornecedores"); // Título da janela
        setIconImage(Toolkit.getDefaultToolkit().getImage(FrmFornecedor.class.getResource("/img/fornecedor.png"))); // Ícone da barra de título
        setBounds(100, 100, 680, 480); // x, y, largura, altura
        getContentPane().setLayout(null); // Layout absoluto (posição por coordenadas)
        setLocationRelativeTo(null); // Centraliza no monitor

        // Instanciação da camada MVC
        FornecedorController controller = new FornecedorController(); // Camada Controller
        Fornecedor fornecedor = new Fornecedor(); // Camada Model

        // --- CAMPOS DO FORMULÁRIO ---
        lblID = new JLabel("ID"); // Cria o rótulo
        lblID.setEnabled(false); // Desabilitado (acinzentado)
        lblID.setFont(new Font("Arial", Font.BOLD, 14)); // Arial negrito 14
        lblID.setBounds(10, 11, 19, 17); // Posição e tamanho
        getContentPane().add(lblID); // Adiciona à janela

        textID = new JTextField(); // Campo do ID
        textID.setEnabled(false); // Gerado pelo banco, o usuário não digita
        textID.setBounds(29, 10, 96, 20); // Posição e tamanho
        getContentPane().add(textID); // Adiciona à janela
        textID.setColumns(10); // Largura em colunas

        lblNome = new JLabel("Nome"); // Rótulo "Nome"
        lblNome.setFont(new Font("Arial", Font.BOLD, 14)); // Fonte
        lblNome.setBounds(10, 44, 48, 17); // Posição e tamanho
        getContentPane().add(lblNome); // Adiciona à janela

        textNome = new JTextField(); // Campo do nome
        textNome.setColumns(10); // Largura em colunas
        textNome.setBounds(57, 43, 281, 20); // Posição e tamanho
        getContentPane().add(textNome); // Adiciona à janela
        textNome.setDocument(new Validador(50, "texto")); // Máx. 50 caracteres, tipo texto

        lblFone = new JLabel("Fone"); // Rótulo "Fone"
        lblFone.setFont(new Font("Arial", Font.BOLD, 14)); // Fonte
        lblFone.setBounds(10, 72, 48, 17); // Posição e tamanho
        getContentPane().add(lblFone); // Adiciona à janela

        textFone = new JTextField(); // Campo do telefone
        textFone.setColumns(10); // Largura em colunas
        textFone.setBounds(57, 71, 121, 20); // Posição e tamanho
        getContentPane().add(textFone); // Adiciona à janela
        textFone.setDocument(new Validador(20)); // Máx. 20 caracteres

        lblEmail = new JLabel("Email"); // Rótulo "Email"
        lblEmail.setFont(new Font("Arial", Font.BOLD, 14)); // Fonte
        lblEmail.setBounds(10, 103, 48, 17); // Posição e tamanho
        getContentPane().add(lblEmail); // Adiciona à janela

        textEmail = new JTextField(); // Campo do e-mail
        textEmail.setColumns(10); // Largura em colunas
        textEmail.setBounds(57, 102, 281, 20); // Posição e tamanho
        getContentPane().add(textEmail); // Adiciona à janela
        textEmail.setDocument(new Validador(50)); // Máx. 50 caracteres

        lblSite = new JLabel("Site"); // Rótulo "Site"
        lblSite.setFont(new Font("Arial", Font.BOLD, 14)); // Fonte
        lblSite.setBounds(10, 138, 32, 17); // Posição e tamanho
        getContentPane().add(lblSite); // Adiciona à janela

        textSite = new JTextField(); // Campo do site
        textSite.setColumns(10); // Largura em colunas
        textSite.setBounds(57, 137, 281, 20); // Posição e tamanho
        getContentPane().add(textSite); // Adiciona à janela

        // --- BOTÃO BUSCAR (CRUD READ) ---
        btnBuscar = new JButton("Buscar"); // Cria o botão com texto
        btnBuscar.addActionListener(new ActionListener() { // Ouvinte do clique
            public void actionPerformed(ActionEvent e) { // Roda ao clicar (ou ao apertar Enter)
                if (textNome.getText().isBlank()) { // Nome vazio?
                    JOptionPane.showMessageDialog(null, "Informe o nome do fornecedor"); // Avisa
                    textNome.requestFocus(); // Cursor no campo Nome
                } else {
                    String nome = textNome.getText(); // Lê o que foi digitado
                    Fornecedor f = controller.buscar(nome); // Pede a busca ao Controller

                    if (f != null) { // Achou o fornecedor
                        textID.setText(String.valueOf(f.getIdFornecedor())); // int -> String
                        textNome.setText(f.getNome()); // Preenche o nome completo
                        textFone.setText(f.getFone()); // Preenche o fone
                        textEmail.setText(f.getEmail()); // Preenche o e-mail
                        textSite.setText(f.getSite()); // Preenche o site

                        // Bloqueia adição de duplicados
                        btnAdicionar.setEnabled(false); // Entra no modo Edição
                    } else { // Não achou
                        JOptionPane.showMessageDialog(null, "Fornecedor não cadastrado"); // Avisa
                        limparCampos(); // Volta ao modo Inserção
                    }
                }
            }
        });
        btnBuscar.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)); // Cursor de mãozinha
        btnBuscar.setIcon(new ImageIcon(FrmFornecedor.class.getResource("/img/buscar.png"))); // Ícone
        btnBuscar.setBounds(350, 37, 126, 33); // Posição e tamanho
        getContentPane().add(btnBuscar); // Adiciona à janela

        // Associa a tecla Enter ao botão Buscar
        getRootPane().setDefaultButton(btnBuscar); // Enter em qualquer campo aciona o Buscar

        // --- BOTÃO ADICIONAR (CRUD CREATE) ---
        btnAdicionar = new JButton(""); // Botão só com ícone
        btnAdicionar.addActionListener(new ActionListener() { // Ouvinte do clique
            public void actionPerformed(ActionEvent e) { // Roda ao clicar
                if (textNome.getText().isBlank()) { // Nome obrigatório
                    JOptionPane.showMessageDialog(null, "Preencha o nome do fornecedor."); // Avisa
                    textNome.requestFocus(); // Cursor no campo Nome
                } else if (textFone.getText().isBlank()) { // Fone obrigatório
                    JOptionPane.showMessageDialog(null, "Preencha o telefone do fornecedor."); // Avisa
                    textFone.requestFocus(); // Cursor no campo Fone
                } else {
                    fornecedor.setNome(textNome.getText()); // Tela -> Model
                    fornecedor.setFone(textFone.getText()); // Tela -> Model
                    fornecedor.setEmail(textEmail.getText()); // Tela -> Model
                    fornecedor.setSite(textSite.getText()); // Tela -> Model

                    controller.adicionar(fornecedor); // Model -> Controller -> Banco
                    JOptionPane.showMessageDialog(null, "Fornecedor adicionado com sucesso."); // Confirma
                    limparCampos(); // Prepara novo cadastro
                }
            }
        });
        btnAdicionar.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)); // Cursor de mãozinha
        btnAdicionar.setToolTipText("Adicionar"); // Dica ao passar o mouse
        btnAdicionar.setIcon(new ImageIcon(FrmFornecedor.class.getResource("/img/adicionar.png"))); // Ícone
        btnAdicionar.setBounds(29, 338, 89, 73); // Posição e tamanho
        getContentPane().add(btnAdicionar); // Adiciona à janela

        // --- BOTÃO EDITAR (CRUD UPDATE) ---
        btnEditar = new JButton(""); // Botão só com ícone
        btnEditar.addActionListener(new ActionListener() { // Ouvinte do clique
            public void actionPerformed(ActionEvent e) { // Roda ao clicar
                if (textNome.getText().isBlank()) { // Nome obrigatório
                    JOptionPane.showMessageDialog(null, "Preencha o nome do fornecedor"); // Avisa
                    textNome.requestFocus(); // Cursor no campo Nome
                } else if (textFone.getText().isBlank()) { // Fone obrigatório
                    JOptionPane.showMessageDialog(null, "Preencha o telefone do fornecedor"); // Avisa
                    textFone.requestFocus(); // Cursor no campo Fone
                } else if (textEmail.getText().isBlank()) { // E-mail obrigatório na edição
                    JOptionPane.showMessageDialog(null, "Preencha o email do fornecedor"); // Avisa
                    textEmail.requestFocus(); // Cursor no campo Email
                } else if (textSite.getText().isBlank()) { // Site obrigatório na edição
                    JOptionPane.showMessageDialog(null, "Preencha o site do fornecedor"); // Avisa
                    textSite.requestFocus(); // Cursor no campo Site
                } else {
                    fornecedor.setIdFornecedor(Integer.parseInt(textID.getText())); // String -> int (chave do WHERE)
                    fornecedor.setNome(textNome.getText()); // Tela -> Model
                    fornecedor.setFone(textFone.getText()); // Tela -> Model
                    fornecedor.setEmail(textEmail.getText()); // Tela -> Model
                    fornecedor.setSite(textSite.getText()); // Tela -> Model

                    controller.editarFornecedor(fornecedor); // Model -> Controller -> UPDATE
                    JOptionPane.showMessageDialog(null, "Dados do fornecedor alterados com sucesso."); // Confirma
                    limparCampos(); // Volta ao modo Inserção
                }
            }
        });
        btnEditar.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)); // Cursor de mãozinha
        btnEditar.setToolTipText("Editar"); // Dica ao passar o mouse
        btnEditar.setIcon(new ImageIcon(FrmFornecedor.class.getResource("/img/editar.png"))); // Ícone
        btnEditar.setBounds(135, 338, 89, 73); // Posição e tamanho
        getContentPane().add(btnEditar); // Adiciona à janela

        // --- BOTÃO LIMPAR CAMPOS ---
        btnLimpar = new JButton(""); // Botão só com ícone
        btnLimpar.addActionListener(new ActionListener() { // Ouvinte do clique
            public void actionPerformed(ActionEvent e) { // Roda ao clicar
                limparCampos(); // Reseta o formulário
            }
        });
        btnLimpar.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)); // Cursor de mãozinha
        btnLimpar.setToolTipText("Limpar campos"); // Dica ao passar o mouse
        btnLimpar.setIcon(new ImageIcon(FrmFornecedor.class.getResource("/img/limpar.png"))); // Ícone
        btnLimpar.setBounds(241, 338, 89, 73); // Posição e tamanho
        getContentPane().add(btnLimpar); // Adiciona à janela
    }

    /**
     * Reseta todos os campos de texto do formulário e reabilita o botão Adicionar.
     */
    void limparCampos() { // Sem "private": acessível dentro do pacote view
        textID.setText(null); // Apaga o ID
        textNome.setText(null); // Apaga o nome
        textFone.setText(null); // Apaga o fone
        textEmail.setText(null); // Apaga o e-mail
        textSite.setText(null); // Apaga o site
        btnAdicionar.setEnabled(true); // Reabilita o Adicionar (volta ao modo Inserção)
        textNome.requestFocus(); // Cursor no campo Nome
    }
}
```
 
#### Explicação das linhas importantes do formulário
 
**`getRootPane().setDefaultButton(btnBuscar);`** — o `JRootPane` é a camada raiz do `JDialog`. Ao definir o botão padrão, o **Enter** dispara o `actionPerformed` do `btnBuscar` mesmo com o cursor em qualquer campo. O operador digita o nome e aperta Enter, sem pegar o mouse.
 
**`textID.setText(String.valueOf(f.getIdFornecedor()));`** — o `setText()` só aceita `String`, mas o ID do Model é `int`. O `String.valueOf()` faz a conversão para exibir na tela.
 
**`btnAdicionar.setEnabled(false);`** — é o que coloca a tela no **modo Edição**. Como o fornecedor já existe, impedir o clique no Adicionar evita cadastrar o mesmo registro duas vezes.
 
**`fornecedor.setIdFornecedor(Integer.parseInt(textID.getText()));`** — faz o caminho inverso: o ID que está na tela como texto volta a ser `int` para alimentar o `WHERE idFornecedor = ?`. É a linha mais sensível do botão Editar (veja o erro `NumberFormatException` mais abaixo).
 
**`limparCampos()` chamado depois de adicionar, editar e quando a busca falha** — centraliza o retorno ao **modo Inserção**. Sem ele, o botão Adicionar continuaria desabilitado depois de uma busca.
 
**`textNome.setText(null)`** — passar `null` apaga o conteúdo do campo, equivalente a `setText("")`.
 
---
 
### Passo a passo — testando o ciclo de busca, edição e limpeza
 
1. **Iniciar a aplicação e abrir o cadastro:** execute `Main.java` e clique no botão **Fornecedores**.
2. **Buscar por nome (Read):**
   - No campo **Nome**, digite o nome de um fornecedor já cadastrado (ou parte dele) e pressione **Enter** (aciona o `btnBuscar`).
   - Os campos ID, Fone, Email e Site são preenchidos automaticamente.
   - O botão **Adicionar** fica desabilitado (cinza), impedindo duplicidades.
3. **Editar os dados (Update):**
   - Altere o telefone no `textFone` ou o e-mail no `textEmail`.
   - Clique no botão **Editar** (`btnEditar`).
   - Confirme a mensagem "Dados do fornecedor alterados com sucesso.".
   - O `limparCampos()` é chamado automaticamente, limpando a tela e reabilitando o **Adicionar**.
4. **Confirmar as alterações no MySQL Workbench:**
 
```sql
USE gbpdv;
SELECT * FROM fornecedores;
```
 
Verifique se as alterações foram gravadas na linha correspondente ao `idFornecedor`.
 
---
 
### Tabelas comparativas
 
#### Métodos CRUD implementados até o momento
 
| Operação CRUD | Comando SQL | Método no Controller | Método no JDBC | Ação na interface |
|---|---|---|---|---|
| **Create** (criar) | `INSERT INTO` | `adicionar(fornecedor)` | `executeUpdate()` | Botão `btnAdicionar` |
| **Read** (ler) | `SELECT ... WHERE` | `buscar(nome)` | `executeQuery()` | Botão `btnBuscar` / tecla Enter |
| **Update** (editar) | `UPDATE ... WHERE` | `editarFornecedor(fornecedor)` | `executeUpdate()` | Botão `btnEditar` |
 
#### Controle da interface conforme o estado da busca
 
| Estado da tela | `textID` | `btnAdicionar` | `btnEditar` / `btnLimpar` |
|---|---|---|---|
| Inicial / após limpar | Vazio | Habilitado (`true`) | Disponíveis para uso |
| Após busca com sucesso | Preenchido com o ID | Desabilitado (`false`) | Prontos para editar ou limpar |
 
---
 
### Erros Comuns e Cuidados
 
#### Esquecer a cláusula `WHERE` no `UPDATE`
 
```sql
-- PERIGO EXTREMO (atualiza TODOS os fornecedores da base com os mesmos dados!):
UPDATE fornecedores SET nome = 'Empresa X', fone = '11 0000-0000';

-- CORRETO (filtra apenas o fornecedor selecionado pelo ID):
UPDATE fornecedores SET nome = ?, fone = ? WHERE idFornecedor = ?;
```
 
#### `NumberFormatException` na edição
 
Se o usuário clicar em **Editar** com o formulário em branco (sem ter feito uma busca antes), o `textID` estará vazio. O `Integer.parseInt("")` dispara a exceção `NumberFormatException`.
 
**Solução:** só preencher o modelo com o ID quando o `textID` não estiver vazio, ou validar antes:
 
```java
if (textID.getText().isBlank()) { // Nenhum fornecedor foi buscado
    JOptionPane.showMessageDialog(null, "Busque um fornecedor antes de editar."); // Avisa o operador
    textNome.requestFocus(); // Leva o cursor ao campo Nome
    return; // Sai do método sem executar o parseInt
}
```
 
#### Extensões das imagens dos botões
 
Mantenha nomes e extensões padronizados na pasta `img`: `adicionar.png`, `buscar.png`, `editar.png`, `limpar.png`. Misturar `.jpg` e `.png` (ex.: `limpeza.jpg` vs `limpar.jpg`) faz o `getResource()` não encontrar o arquivo.
 
---
 
### Aprofundamento — a busca com vários resultados
 
O `LIKE "%" + nome + "%"` pode devolver mais de um fornecedor (ex.: "Distribuidora A" e "Distribuidora B"). Como o código usa `if (rs.next())`, **apenas o primeiro** registro é lido. Em módulos futuros, esse trecho será evoluído para exibir uma lista de seleção ou uma tabela (`JTable`) quando houver mais de um resultado.
 
---
 
### Referência rápida
 
#### Consulta parcial (Read)
 
```java
String sql = "SELECT * FROM fornecedores WHERE nome LIKE ?"; // LIKE aceita busca parcial
stmt.setString(1, "%" + nome + "%"); // Coringas nas duas pontas
ResultSet rs = stmt.executeQuery(); // Executa o SELECT
if (rs.next()) { /* Carrega dados */ } // true se achou ao menos uma linha
```
 
#### Alteração por ID (Update)
 
```java
String sql = "UPDATE fornecedores SET nome=?, fone=?, email=?, site=? WHERE idFornecedor=?"; // WHERE obrigatório
PreparedStatement stmt = con.prepareStatement(sql); // Compila o comando
stmt.setString(1, f.getNome()); // 1º "?" -> nome
// ...
stmt.setInt(5, f.getIdFornecedor()); // 5º "?" -> id do WHERE
stmt.executeUpdate(); // Executa o UPDATE
```
 
**Resumo relâmpago**
 
- `limparCampos()` apaga os textos do formulário e reabilita o `btnAdicionar`.
- A busca usa `LIKE ?` com `%` concatenado no valor, para pesquisa parcial.
- `executeQuery()` executa o `SELECT` e devolve um `ResultSet`.
- `rs.next()` avança o ponteiro e informa se há resultado.
- `getRootPane().setDefaultButton(btnBuscar)` vincula a tecla Enter ao botão Buscar.
- Ao localizar um fornecedor, o `btnAdicionar` é desabilitado para evitar duplicidade.
- `UPDATE ... WHERE idFornecedor = ?` altera os dados de um único registro.
- A chave primária é convertida com `Integer.parseInt(textID.getText())`.
- O `WHERE` é obrigatório no `UPDATE`, senão todas as linhas da tabela são alteradas.
- O teste final no Workbench com `SELECT * FROM fornecedores;` confirma a gravação.
 
---

## Conclusão do CRUD: Exclusão de Registros (Delete) com Confirmação Visual em Java Swing (Projeto GB-PDV)
 
### Visão Geral
 
Nesta aula foi finalizado o ciclo completo do CRUD (*Create, Read, Update, Delete*) no cadastro de fornecedores do GB-PDV, com a funcionalidade de **Exclusão de Registros (Delete)**:
 
| Item | O que foi feito |
|---|---|
| **`btnExcluir`** | Botão de exclusão em `FrmFornecedor.java`, com caixa de confirmação (`JOptionPane.showConfirmDialog()`) |
| **`excluir(int idFornecedor)`** | Método em `FornecedorController.java` que executa `DELETE FROM fornecedores WHERE idFornecedor = ?` via `PreparedStatement` |
| **Validação end-to-end** | Teste do fluxo View ➔ Controller ➔ Banco: busca, confirmação, limpeza da tela e conferência no MySQL Workbench |
 
> O que já foi explicado nas aulas anteriores (`PreparedStatement`, `setInt`, `executeUpdate()`, `WHERE` obrigatório, `isBlank()`, `Integer.parseInt()`, `limparCampos()`, `ResultSet`) não é repetido aqui. Os comentários dentro do código seguem o padrão curto, e a explicação longa fica só para as linhas novas.
 
---
 
### Entendendo o Conceito
 
#### Operações destrutivas e caixas de confirmação
 
A exclusão física de um registro é **irreversível**. Se o operador clicar em "Excluir" por engano, o dado se perde para sempre. Por isso nunca executamos o `DELETE` direto no clique: usamos uma caixa de confirmação, e o sistema só envia o comando ao banco se o usuário escolher explicitamente **Sim** (`YES_OPTION`).
 
> 💡 **Analogia da Lixeira do Sistema Operacional:** ao apertar `Delete` em um arquivo importante, o sistema pergunta "Tem certeza que deseja mover este arquivo para a lixeira?". O `JOptionPane.showConfirmDialog` faz o mesmo papel desse aviso.
 
```
              [Clique em Excluir]
                      |
       textID ou textNome vazio?
          /                    \
        SIM                    NAO
         |                      |
   Avisa "Selecione..."   Abre showConfirmDialog
   e para aqui                  |
                      +---------+---------+
                      |                   |
                  [ SIM ]         [ NAO / X da janela ]
                      |                   |
            controller.excluir()    Nada acontece
            limparCampos()          (nenhum SQL enviado)
            Mensagem de sucesso
```
 
---
 
### Conceitos Fundamentais
 
| Conceito | O que faz |
|---|---|
| `JOptionPane.showConfirmDialog(parent, mensagem, titulo, tipoOpcao, tipoMensagem)` | Exibe um pop-up de decisão e **devolve um `int`** com a escolha do usuário |
| `JOptionPane.YES_NO_OPTION` | Tipo de opção: mostra os botões **Sim** e **Não** |
| `JOptionPane.QUESTION_MESSAGE` | Tipo de mensagem: mostra o ícone de interrogação na caixa |
| `JOptionPane.YES_OPTION` | Constante que representa o clique em **Sim**. É o valor que comparamos com a resposta |
| `DELETE FROM tabela WHERE ...` | Comando SQL que remove linhas. O `WHERE` pelo `idFornecedor` garante que apenas **um** registro seja apagado |
| Exclusão pela chave primária | Diferente da busca (que usa o nome), a exclusão usa o **ID**, garantindo que só o registro exato carregado na tela seja removido |
 
---
 
### Código — Arquivo 1: camada Controller com CRUD completo (`FornecedorController.java`)
 
```java
package controller; // Pacote da camada Controller

import java.sql.Connection; // Conexão com o MySQL
import java.sql.PreparedStatement; // Comando SQL parametrizado
import java.sql.ResultSet; // Resultado do SELECT

import database.Database; // Abre a conexão
import model.Fornecedor; // Model com os dados

/**
 * Controller responsável pelo processamento do CRUD completo da tabela 'fornecedores'.
 * 
 * @author Gabriel Bispo
 */
public class FornecedorController {

    private Database database = new Database(); // Fornece a conexão

    // =========================================================================
    // 1. CRUD CREATE - ADICIONAR FORNECEDOR
    // =========================================================================
    public void adicionar(Fornecedor fornecedor) { // Recebe o Model preenchido
        String sql = """
            INSERT INTO fornecedores (nome, fone, email, site) VALUES (?, ?, ?, ?)
            """; // INSERT com 4 curingas

        try {
            Connection con = database.conectar(); // Abre a conexão
            PreparedStatement stmt = con.prepareStatement(sql); // Compila o SQL

            stmt.setString(1, fornecedor.getNome()); // 1º "?" -> nome
            stmt.setString(2, fornecedor.getFone()); // 2º "?" -> fone
            stmt.setString(3, fornecedor.getEmail()); // 3º "?" -> email
            stmt.setString(4, fornecedor.getSite()); // 4º "?" -> site

            stmt.executeUpdate(); // Executa o INSERT

            stmt.close(); // Libera o comando
            con.close(); // Fecha a conexão

        } catch (Exception e) {
            System.err.println("Erro ao adicionar fornecedor: " + e.getMessage()); // Mensagem curta
            e.printStackTrace(); // Detalhes no console
        }
    }

    // =========================================================================
    // 2. CRUD READ - BUSCAR FORNECEDOR POR NOME
    // =========================================================================
    public Fornecedor buscar(String nome) { // Devolve o Fornecedor ou null
        String sql = """
            SELECT idFornecedor, nome, fone, email, site
            FROM fornecedores
            WHERE nome LIKE ?
            """; // Busca parcial pelo nome
        
        Fornecedor fornecedor = null; // Começa como "não encontrado"

        try {
            Connection con = database.conectar(); // Abre a conexão
            PreparedStatement stmt = con.prepareStatement(sql); // Compila o SELECT

            stmt.setString(1, "%" + nome + "%"); // Coringas nas duas pontas

            ResultSet rs = stmt.executeQuery(); // Executa o SELECT

            if (rs.next()) { // Achou ao menos uma linha
                fornecedor = new Fornecedor(); // Cria o Model
                fornecedor.setIdFornecedor(rs.getInt("idFornecedor")); // Coluna inteira
                fornecedor.setNome(rs.getString("nome")); // Coluna de texto
                fornecedor.setFone(rs.getString("fone")); // Coluna de texto
                fornecedor.setEmail(rs.getString("email")); // Coluna de texto
                fornecedor.setSite(rs.getString("site")); // Coluna de texto
            }

            rs.close(); // 1º fecha o ResultSet
            stmt.close(); // 2º fecha o comando
            con.close(); // 3º fecha a conexão

            return fornecedor; // Preenchido ou null

        } catch (Exception e) {
            System.err.println("Erro ao buscar fornecedor: " + e.getMessage()); // Mensagem curta
            e.printStackTrace(); // Detalhes no console
            return null; // Erro = "não encontrado"
        }
    }

    // =========================================================================
    // 3. CRUD UPDATE - EDITAR FORNECEDOR EXISTENTE
    // =========================================================================
    public void editarFornecedor(Fornecedor fornecedor) { // Recebe os dados novos
        String sql = """
            UPDATE fornecedores
            SET nome = ?, fone = ?, email = ?, site = ?
            WHERE idFornecedor = ?
            """; // WHERE limita a UM registro

        try {
            Connection con = database.conectar(); // Abre a conexão
            PreparedStatement stmt = con.prepareStatement(sql); // Compila o UPDATE

            stmt.setString(1, fornecedor.getNome()); // 1º "?" -> nome
            stmt.setString(2, fornecedor.getFone()); // 2º "?" -> fone
            stmt.setString(3, fornecedor.getEmail()); // 3º "?" -> email
            stmt.setString(4, fornecedor.getSite()); // 4º "?" -> site
            stmt.setInt(5, fornecedor.getIdFornecedor()); // 5º "?" -> id do WHERE

            stmt.executeUpdate(); // Executa o UPDATE

            stmt.close(); // Libera o comando
            con.close(); // Fecha a conexão

        } catch (Exception e) {
            System.err.println("Erro ao editar fornecedor: " + e.getMessage()); // Mensagem curta
            e.printStackTrace(); // Detalhes no console
        }
    }

    // =========================================================================
    // 4. CRUD DELETE - EXCLUIR FORNECEDOR POR ID
    // =========================================================================
    public void excluir(int idFornecedor) { // NOVO: recebe só a chave primária (int)
        String sql = """
            DELETE FROM fornecedores
            WHERE idFornecedor = ?
            """; // Apaga somente a linha com esse ID

        try {
            Connection con = database.conectar(); // Abre a conexão
            PreparedStatement stmt = con.prepareStatement(sql); // Compila o DELETE

            // Define a chave primária a ser removida
            stmt.setInt(1, idFornecedor); // 1º "?" -> id do registro

            // Executa a instrução DELETE no MySQL
            stmt.executeUpdate(); // Remove a linha

            // Encerra os recursos de banco de dados
            stmt.close(); // Libera o comando
            con.close(); // Fecha a conexão

        } catch (Exception e) {
            System.err.println("Erro ao excluir fornecedor: " + e.getMessage()); // Mensagem curta
            e.printStackTrace(); // Detalhes no console
        }
    }
}
```
 
#### Explicação das linhas importantes do Controller
 
**`public void excluir(int idFornecedor)`** — diferente de `adicionar` e `editarFornecedor`, que recebem o objeto `Fornecedor` inteiro, o `excluir` recebe **só um `int`**. Para apagar, o banco só precisa saber *quem* apagar, e essa identidade é a chave primária. Receber o objeto inteiro seria desnecessário e abriria espaço para enviar dados que não serão usados.
 
**`DELETE FROM fornecedores WHERE idFornecedor = ?`** — o `?` é preenchido pelo `setInt(1, idFornecedor)`. Como o `WHERE` filtra pela chave primária (valor único), o comando remove no máximo uma linha.
 
---
 
### Código — Arquivo 2: formulário modal com CRUD completo (`FrmFornecedor.java`)
 
```java
package view; // Pacote da camada View

import java.awt.Cursor; // Cursor do mouse
import java.awt.Font; // Fonte dos rótulos
import java.awt.Toolkit; // Ícone da janela
import java.awt.event.ActionEvent; // Evento de clique
import java.awt.event.ActionListener; // Ouvinte de clique

import javax.swing.ImageIcon; // Ícone dos botões
import javax.swing.JButton; // Botão
import javax.swing.JDialog; // Janela de diálogo
import javax.swing.JLabel; // Rótulo
import javax.swing.JOptionPane; // Caixas de mensagem e confirmação
import javax.swing.JTextField; // Campo de texto

import com.formdev.flatlaf.FlatDarkLaf; // Tema escuro

import controller.FornecedorController; // Camada Controller
import model.Fornecedor; // Camada Model
import utils.Validador; // Limita caracteres e tipo

/**
 * Interface Gráfica com Suporte Completo ao CRUD de Fornecedores.
 */
public class FrmFornecedor extends JDialog { // Janela secundária

    private static final long serialVersionUID = 1L; // Versão da classe
    private JLabel lblID; // Rótulo "ID"
    private JTextField textID; // Campo do ID (somente leitura)
    private JTextField textNome; // Campo do nome
    private JLabel lblNome; // Rótulo "Nome"
    private JTextField textFone; // Campo do telefone
    private JTextField textEmail; // Campo do e-mail
    private JLabel lblFone; // Rótulo "Fone"
    private JLabel lblEmail; // Rótulo "Email"
    private JTextField textSite; // Campo do site
    private JLabel lblSite; // Rótulo "Site"

    // Botões de Ação do CRUD
    private JButton btnAdicionar; // Create
    private JButton btnLimpar; // Limpa a tela
    private JButton btnBuscar; // Read
    private JButton btnEditar; // Update
    private JButton btnExcluir; // NOVO: Delete

    public static void main(String[] args) { // Testa só esta tela
        FlatDarkLaf.setup(); // Tema escuro

        try {
            FrmFornecedor dialog = new FrmFornecedor(); // Cria a janela
            dialog.setDefaultCloseOperation(JDialog.DISPOSE_ON_CLOSE); // Fechar libera a janela
            dialog.setVisible(true); // Exibe
        } catch (Exception e) {
            e.printStackTrace(); // Mostra o erro
        }
    }

    public FrmFornecedor() { // Construtor: monta a tela
        setModal(true); // Bloqueia a janela principal
        setResizable(false); // Tamanho fixo
        setTitle("Fornecedores"); // Título
        setIconImage(Toolkit.getDefaultToolkit().getImage(FrmFornecedor.class.getResource("/img/fornecedor.png"))); // Ícone da barra
        setBounds(100, 100, 680, 480); // x, y, largura, altura
        getContentPane().setLayout(null); // Layout absoluto
        setLocationRelativeTo(null); // Centraliza no monitor

        // Instanciação da camada de controle e modelo
        FornecedorController controller = new FornecedorController(); // Controller
        Fornecedor fornecedor = new Fornecedor(); // Model

        // --- COMPONENTES VISUAIS DA TELA ---
        lblID = new JLabel("ID"); // Rótulo
        lblID.setEnabled(false); // Desabilitado
        lblID.setFont(new Font("Arial", Font.BOLD, 14)); // Fonte
        lblID.setBounds(10, 11, 19, 17); // Posição e tamanho
        getContentPane().add(lblID); // Adiciona à janela

        textID = new JTextField(); // Campo do ID
        textID.setEnabled(false); // Gerado pelo banco
        textID.setBounds(29, 10, 96, 20); // Posição e tamanho
        getContentPane().add(textID); // Adiciona à janela
        textID.setColumns(10); // Largura em colunas

        lblNome = new JLabel("Nome"); // Rótulo
        lblNome.setFont(new Font("Arial", Font.BOLD, 14)); // Fonte
        lblNome.setBounds(10, 44, 48, 17); // Posição e tamanho
        getContentPane().add(lblNome); // Adiciona à janela

        textNome = new JTextField(); // Campo do nome
        textNome.setColumns(10); // Largura em colunas
        textNome.setBounds(57, 43, 281, 20); // Posição e tamanho
        getContentPane().add(textNome); // Adiciona à janela
        textNome.setDocument(new Validador(50, "texto")); // Máx. 50, tipo texto

        lblFone = new JLabel("Fone"); // Rótulo
        lblFone.setFont(new Font("Arial", Font.BOLD, 14)); // Fonte
        lblFone.setBounds(10, 72, 48, 17); // Posição e tamanho
        getContentPane().add(lblFone); // Adiciona à janela

        textFone = new JTextField(); // Campo do telefone
        textFone.setColumns(10); // Largura em colunas
        textFone.setBounds(57, 71, 121, 20); // Posição e tamanho
        getContentPane().add(textFone); // Adiciona à janela
        textFone.setDocument(new Validador(20)); // Máx. 20

        lblEmail = new JLabel("Email"); // Rótulo
        lblEmail.setFont(new Font("Arial", Font.BOLD, 14)); // Fonte
        lblEmail.setBounds(10, 103, 48, 17); // Posição e tamanho
        getContentPane().add(lblEmail); // Adiciona à janela

        textEmail = new JTextField(); // Campo do e-mail
        textEmail.setColumns(10); // Largura em colunas
        textEmail.setBounds(57, 102, 281, 20); // Posição e tamanho
        getContentPane().add(textEmail); // Adiciona à janela
        textEmail.setDocument(new Validador(50)); // Máx. 50

        lblSite = new JLabel("Site"); // Rótulo
        lblSite.setFont(new Font("Arial", Font.BOLD, 14)); // Fonte
        lblSite.setBounds(10, 138, 32, 17); // Posição e tamanho
        getContentPane().add(lblSite); // Adiciona à janela

        textSite = new JTextField(); // Campo do site
        textSite.setColumns(10); // Largura em colunas
        textSite.setBounds(57, 137, 281, 20); // Posição e tamanho
        getContentPane().add(textSite); // Adiciona à janela

        // --- BOTÃO BUSCAR (CRUD READ) ---
        btnBuscar = new JButton("Buscar"); // Botão com texto
        btnBuscar.addActionListener(new ActionListener() { // Ouvinte do clique
            public void actionPerformed(ActionEvent e) { // Roda ao clicar ou Enter
                if (textNome.getText().isBlank()) { // Nome vazio?
                    JOptionPane.showMessageDialog(null, "Informe o nome do fornecedor"); // Avisa
                    textNome.requestFocus(); // Cursor no Nome
                } else {
                    String nome = textNome.getText(); // Lê o nome
                    Fornecedor f = controller.buscar(nome); // Pede a busca

                    if (f != null) { // Achou
                        textID.setText(String.valueOf(f.getIdFornecedor())); // int -> String
                        textNome.setText(f.getNome()); // Preenche o nome
                        textFone.setText(f.getFone()); // Preenche o fone
                        textEmail.setText(f.getEmail()); // Preenche o e-mail
                        textSite.setText(f.getSite()); // Preenche o site

                        // Bloqueia adição de registros duplicados
                        btnAdicionar.setEnabled(false); // Modo Edição
                    } else { // Não achou
                        JOptionPane.showMessageDialog(null, "Fornecedor não cadastrado"); // Avisa
                        limparCampos(); // Modo Inserção
                    }
                }
            }
        });
        getRootPane().setDefaultButton(btnBuscar); // Tecla Enter associada à Busca
        btnBuscar.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)); // Mãozinha
        btnBuscar.setIcon(new ImageIcon(FrmFornecedor.class.getResource("/img/buscar.png"))); // Ícone
        btnBuscar.setBounds(368, 37, 126, 33); // Posição e tamanho
        getContentPane().add(btnBuscar); // Adiciona à janela

        // --- BOTÃO ADICIONAR (CRUD CREATE) ---
        btnAdicionar = new JButton(""); // Só ícone
        btnAdicionar.addActionListener(new ActionListener() { // Ouvinte do clique
            public void actionPerformed(ActionEvent e) { // Roda ao clicar
                if (textNome.getText().isBlank()) { // Nome obrigatório
                    JOptionPane.showMessageDialog(null, "Preencha o nome do fornecedor."); // Avisa
                    textNome.requestFocus(); // Cursor no Nome
                } else if (textFone.getText().isBlank()) { // Fone obrigatório
                    JOptionPane.showMessageDialog(null, "Preencha o telefone do fornecedor."); // Avisa
                    textFone.requestFocus(); // Cursor no Fone
                } else {
                    fornecedor.setNome(textNome.getText()); // Tela -> Model
                    fornecedor.setFone(textFone.getText()); // Tela -> Model
                    fornecedor.setEmail(textEmail.getText()); // Tela -> Model
                    fornecedor.setSite(textSite.getText()); // Tela -> Model

                    controller.adicionar(fornecedor); // Grava no banco
                    JOptionPane.showMessageDialog(null, "Fornecedor adicionado com sucesso."); // Confirma
                    limparCampos(); // Novo cadastro
                }
            }
        });
        btnAdicionar.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)); // Mãozinha
        btnAdicionar.setToolTipText("Adicionar"); // Dica
        btnAdicionar.setIcon(new ImageIcon(FrmFornecedor.class.getResource("/img/adicionar.png"))); // Ícone
        btnAdicionar.setBounds(29, 338, 89, 73); // Posição e tamanho
        getContentPane().add(btnAdicionar); // Adiciona à janela

        // --- BOTÃO EDITAR (CRUD UPDATE) ---
        btnEditar = new JButton(""); // Só ícone
        btnEditar.addActionListener(new ActionListener() { // Ouvinte do clique
            public void actionPerformed(ActionEvent e) { // Roda ao clicar
                if (textNome.getText().isBlank()) { // Nome obrigatório
                    JOptionPane.showMessageDialog(null, "Preencha o nome do fornecedor"); // Avisa
                    textNome.requestFocus(); // Cursor no Nome
                } else if (textFone.getText().isBlank()) { // Fone obrigatório
                    JOptionPane.showMessageDialog(null, "Preencha o telefone do fornecedor"); // Avisa
                    textFone.requestFocus(); // Cursor no Fone
                } else {
                    fornecedor.setIdFornecedor(Integer.parseInt(textID.getText())); // String -> int
                    fornecedor.setNome(textNome.getText()); // Tela -> Model
                    fornecedor.setFone(textFone.getText()); // Tela -> Model
                    fornecedor.setEmail(textEmail.getText()); // Tela -> Model
                    fornecedor.setSite(textSite.getText()); // Tela -> Model

                    controller.editarFornecedor(fornecedor); // UPDATE no banco
                    JOptionPane.showMessageDialog(null, "Dados do fornecedor alterados com sucesso."); // Confirma
                    limparCampos(); // Modo Inserção
                }
            }
        });
        btnEditar.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)); // Mãozinha
        btnEditar.setToolTipText("Editar"); // Dica
        btnEditar.setIcon(new ImageIcon(FrmFornecedor.class.getResource("/img/editar.png"))); // Ícone
        btnEditar.setBounds(135, 338, 89, 73); // Posição e tamanho
        getContentPane().add(btnEditar); // Adiciona à janela

        // --- BOTÃO EXCLUIR (CRUD DELETE) ---
        btnExcluir = new JButton(""); // NOVO: só ícone
        btnExcluir.addActionListener(new ActionListener() { // Ouvinte do clique
            public void actionPerformed(ActionEvent e) { // Roda ao clicar
                // Validação: Garante que um fornecedor foi selecionado/buscado previamente
                if (textNome.getText().isBlank() || textID.getText().isBlank()) { // Falta nome OU id?
                    JOptionPane.showMessageDialog(null, "Selecione ou busque um fornecedor para excluir."); // Avisa
                    textNome.requestFocus(); // Cursor no Nome
                } else {
                    // Resgata a chave primária
                    int idFornecedor = Integer.parseInt(textID.getText()); // String -> int

                    // Caixa de confirmação de exclusão
                    int resposta = JOptionPane.showConfirmDialog( // Pop-up Sim/Não; guarda a escolha
                        null, // Sem janela "pai" fixa
                        "Deseja realmente excluir este fornecedor?", // Pergunta exibida
                        "Atenção!", // Título do pop-up
                        JOptionPane.YES_NO_OPTION, // Botões Sim e Não
                        JOptionPane.QUESTION_MESSAGE // Ícone de interrogação
                    );

                    // Executa a exclusão somente se a confirmação for positiva
                    if (resposta == JOptionPane.YES_OPTION) { // Clicou em Sim?
                        controller.excluir(idFornecedor); // DELETE no banco
                        limparCampos(); // Limpa a tela
                        JOptionPane.showMessageDialog(null, "Fornecedor excluído com sucesso."); // Confirma
                    }
                }
            }
        });
        btnExcluir.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)); // Mãozinha
        btnExcluir.setToolTipText("Excluir"); // Dica
        btnExcluir.setIcon(new ImageIcon(FrmFornecedor.class.getResource("/img/excluir.png"))); // Ícone
        btnExcluir.setBounds(241, 338, 89, 73); // Posição e tamanho
        getContentPane().add(btnExcluir); // Adiciona à janela

        // --- BOTÃO LIMPAR CAMPOS ---
        btnLimpar = new JButton(""); // Só ícone
        btnLimpar.addActionListener(new ActionListener() { // Ouvinte do clique
            public void actionPerformed(ActionEvent e) { // Roda ao clicar
                limparCampos(); // Reseta o formulário
            }
        });
        btnLimpar.setCursor(Cursor.getPredefinedCursor(Cursor.HAND_CURSOR)); // Mãozinha
        btnLimpar.setToolTipText("Limpar campos"); // Dica
        btnLimpar.setIcon(new ImageIcon(FrmFornecedor.class.getResource("/img/limpar.png"))); // Ícone
        btnLimpar.setBounds(347, 338, 89, 73); // Posição e tamanho (deslocado para abrir espaço ao Excluir)
        getContentPane().add(btnLimpar); // Adiciona à janela
    }

    /**
     * Reseta os campos do formulário e restaura a interface para o modo Inserção.
     */
    void limparCampos() { // Volta ao modo Inserção
        textID.setText(null); // Apaga o ID
        textNome.setText(null); // Apaga o nome
        textFone.setText(null); // Apaga o fone
        textEmail.setText(null); // Apaga o e-mail
        textSite.setText(null); // Apaga o site
        btnAdicionar.setEnabled(true); // Reabilita o Adicionar
        textNome.requestFocus(); // Cursor no Nome
    }
}
```
 
#### Explicação das linhas importantes do formulário
 
**`if (textNome.getText().isBlank() || textID.getText().isBlank())`** — o operador `||` (OU) faz o aviso aparecer se **qualquer um** dos dois campos estiver vazio. Checar o `textID` é o que impede o `NumberFormatException`: um ID vazio significa que nenhum fornecedor foi buscado antes. Esse é o mesmo problema da aula anterior, que aqui já nasce resolvido.
 
**`int resposta = JOptionPane.showConfirmDialog(...)`** — o método **pausa a execução** até o usuário responder e devolve um `int` com a escolha. Os 5 parâmetros, na ordem:
 
| Posição | Valor usado | Função |
|---|---|---|
| 1 | `null` | Janela "pai" sobre a qual o pop-up aparece (`null` centraliza na tela) |
| 2 | `"Deseja realmente excluir este fornecedor?"` | Pergunta exibida |
| 3 | `"Atenção!"` | Título da janelinha |
| 4 | `JOptionPane.YES_NO_OPTION` | Quais botões aparecem (Sim e Não) |
| 5 | `JOptionPane.QUESTION_MESSAGE` | Ícone exibido (interrogação) |
 
**`if (resposta == JOptionPane.YES_OPTION)`** — a linha de segurança de toda a funcionalidade. Se o usuário clicar em **Não** ou fechar no **X**, o `if` é ignorado e nada é apagado. Compare sempre com a constante, nunca com o número (`== 0`).
 
**Ordem `excluir` ➔ `limparCampos` ➔ mensagem** — a tela é limpa **antes** da mensagem de sucesso, para impedir que o operador tente editar ou excluir de novo um registro que já não existe no banco.
 
**`btnLimpar.setBounds(347, 338, ...)`** — o `x` do Limpar passou de `241` para `347`, porque o `btnExcluir` ocupou a posição `241`. Cada botão tem 89 de largura e um espaço de 17 entre eles.
 
---
 
### Passo a passo — testando a exclusão completa
 
1. **Iniciar o sistema:** execute `Main.java` (`Ctrl + F11`) e clique em **Fornecedores**.
2. **Localizar o fornecedor:** digite o nome de um fornecedor de teste no campo **Nome** e pressione **Enter**. Confirme que os dados e o código em `textID` foram carregados.
3. **Disparar a exclusão:** clique em **Excluir** e leia a pergunta "Deseja realmente excluir este fornecedor?".
4. **Testar o cancelamento:** clique em **Não**. Os dados continuam na tela e nenhum SQL foi enviado.
5. **Confirmar a exclusão:** clique em **Excluir** de novo e agora em **Sim**. Aparece "Fornecedor excluído com sucesso.", os campos são limpos e o **Adicionar** volta a ficar ativo.
6. **Validar no MySQL Workbench:**
 
```sql
USE gbpdv;
SELECT * FROM fornecedores;
```
 
**Resultado esperado:** o registro com o `idFornecedor` removido não aparece mais na tabela.
 
---
 
### Tabelas comparativas
 
#### Quadro resumo do CRUD completo do GB-PDV
 
| Operação | Método no Controller | Comando SQL | Método JDBC | Ação na View |
|---|---|---|---|---|
| **Create** (criar) | `adicionar(fornecedor)` | `INSERT INTO fornecedores ...` | `executeUpdate()` | Botão `btnAdicionar` |
| **Read** (ler) | `buscar(nome)` | `SELECT ... WHERE nome LIKE ?` | `executeQuery()` | Botão `btnBuscar` / Enter |
| **Update** (editar) | `editarFornecedor(fornecedor)` | `UPDATE ... WHERE idFornecedor = ?` | `executeUpdate()` | Botão `btnEditar` |
| **Delete** (excluir) | `excluir(idFornecedor)` | `DELETE FROM ... WHERE idFornecedor = ?` | `executeUpdate()` | Botão `btnExcluir` |
 
#### Tipos de caixas de mensagem do `JOptionPane`
 
| Método | Objetivo | Retorno |
|---|---|---|
| `showMessageDialog(...)` | Exibe um aviso informativo ou mensagem de erro simples | `void` (fecha ao clicar em OK) |
| `showConfirmDialog(...)` | Pede uma decisão ao usuário (Sim, Não, Cancelar) | `int` (`YES_OPTION`, `NO_OPTION`, `CANCEL_OPTION`) |
| `showInputDialog(...)` | Pede a digitação de um texto | `String` (texto digitado ou `null`) |
 
---
 
### Erros Comuns e Cuidados
 
| Erro | Causa / Correção |
|---|---|
| `DELETE FROM fornecedores;` sem `WHERE` | Apaga **todos** os registros da tabela. Use sempre `WHERE idFornecedor = ?` |
| Excluir com `textID` vazio | `Integer.parseInt("")` gera `NumberFormatException`. Valide `textID.getText().isBlank()` antes de converter |
| `if (resposta == 0)` | Número fixo deixa o código frágil. Use a constante `JOptionPane.YES_OPTION` |
| Executar o `DELETE` direto no clique | Sem confirmação, um clique acidental apaga o dado para sempre. Sempre use o `showConfirmDialog` |
 
---
 
### Aprofundamento — Exclusão Física (Hard Delete) vs. Exclusão Lógica (Soft Delete)
 
Neste módulo foi implementada a **Exclusão Física (Hard Delete)**: a linha é removida de fato do servidor MySQL pelo `DELETE`.
 
Em sistemas corporativos é comum a **Exclusão Lógica (Soft Delete)**:
 
1. A tabela ganha uma coluna indicadora `ativo` (`TINYINT` / `BOOLEAN`).
2. Em vez de `DELETE`, a aplicação roda `UPDATE fornecedores SET ativo = false WHERE idFornecedor = ?`.
3. O registro deixa de aparecer para o operador, mas o histórico financeiro e fiscal da empresa é preservado.
 
| Característica | Hard Delete | Soft Delete |
|---|---|---|
| Comando SQL | `DELETE` | `UPDATE ... SET ativo = false` |
| Dado no banco | Removido | Mantido, marcado como inativo |
| Reversível | Não | Sim |
| Histórico | Perdido | Preservado |
 
---
 
### Referência rápida
 
#### Exclusão SQL com `PreparedStatement`
 
```java
String sql = "DELETE FROM fornecedores WHERE idFornecedor = ?"; // WHERE obrigatório
PreparedStatement stmt = con.prepareStatement(sql); // Compila o comando
stmt.setInt(1, idFornecedor); // 1º "?" -> chave primária
stmt.executeUpdate(); // Executa o DELETE
stmt.close(); // Libera o comando
```
 
#### Caixa de confirmação em Java Swing
 
```java
int resposta = JOptionPane.showConfirmDialog(null, "Deseja excluir?", "Atenção", JOptionPane.YES_NO_OPTION); // Pergunta Sim/Não
if (resposta == JOptionPane.YES_OPTION) { // Só continua se clicou em Sim
    // Executa a exclusão
}
```
 
**Resumo relâmpago**
 
- O ciclo CRUD foi concluído com o método de exclusão (Delete).
- A exclusão exige caixa de confirmação (`JOptionPane.showConfirmDialog`).
- A constante `JOptionPane.YES_OPTION` valida se o usuário confirmou.
- O método `excluir(int idFornecedor)` recebe apenas a chave primária.
- O `DELETE FROM fornecedores WHERE idFornecedor = ?` remove a linha no banco.
- A omissão do `WHERE` em um `DELETE` apaga toda a tabela.
- `stmt.executeUpdate()` dispara o `DELETE` no MySQL.
- Depois da exclusão, `limparCampos()` reseta a interface.
- O `SELECT * FROM fornecedores;` no Workbench confirma a remoção.
 
---

*Documentação produzida durante o Curso Técnico de Informática — Senac Tatuapé*
