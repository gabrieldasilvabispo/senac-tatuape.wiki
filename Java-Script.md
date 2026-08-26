> Introdução ao JavaScript: sintaxe, variáveis, tipos de dados, operadores e primeiros programas.
 
---
 
## Sumário
 
- [O que é JavaScript?](#o-que-é-javascript)
- [Sintaxe Básica](#sintaxe-básica)
- [Comentários](#comentários)
- [Métodos Essenciais](#métodos-essenciais)
- [Variáveis — var, let e const](#variáveis--var-let-e-const)
- [Tipos de Dados](#tipos-de-dados)
- [Operadores Aritméticos](#operadores-aritméticos)
- [Operadores Incrementais](#operadores-incrementais)
- [Operadores de Comparação](#operadores-de-comparação)
- [Operadores Lógicos](#operadores-lógicos)
- [Exemplos Práticos](#exemplos-práticos)
- [Configurando o Ambiente](#configurando-o-ambiente)
---
 
## O que é JavaScript?
 
JavaScript é uma linguagem de programação muito utilizada no mercado — principalmente conhecida pelo desenvolvimento **Front-end**, mas também usada no **Back-end**.
 
| Camada | O que faz | JavaScript faz o quê |
|---|---|---|
| **HTML** | Estrutura da página | — |
| **CSS** | Aparência da página | — |
| **JavaScript** | Comportamento e lógica da página | ✅ |
 
**Exemplo prático:** o HTML cria um botão, o CSS o deixa bonito, e o JavaScript faz algo acontecer quando o usuário clicar nele.
 
### Onde JavaScript pode ser usado
 
| Área | Tecnologia | Exemplo |
|---|---|---|
| **Front-end** | Navegador | Interação em páginas web |
| **Back-end** | Node.js | Servidor, APIs, banco de dados |
| **Mobile** | React Native | Apps para iOS e Android |
| **Desktop** | Electron | Aplicações desktop |
 
---
 
## Sintaxe Básica
 
**Sintaxe** é o conjunto de regras que define como escrever código para que o JavaScript o entenda — equivale à gramática de uma língua.
 
### Regras fundamentais
 
**Case-sensitive:** JavaScript diferencia maiúsculas de minúsculas.
 
```javascript
var nome = "Gabriel";
var Nome = "João";   // variável DIFERENTE de 'nome'
 
console.log(nome);   // Gabriel
console.log(Nome);   // João
```
 
> ⚠️ `console.log()` com `console` em **minúsculas** — escrever `Console.log()` resulta em erro.
 
**Ponto e vírgula `;`:** indica o fim de uma instrução. O JavaScript possui ASI (*Automatic Semicolon Insertion*) — o `;` nem sempre é obrigatório, mas usá-lo consistentemente é uma boa prática durante o aprendizado.
 
```javascript
var mensagem = "Olá Mundo";   // instrução 1
console.log(mensagem);         // instrução 2
```
 
**Execução:** as instruções são executadas de **cima para baixo**, em ordem.
 
---
 
## Comentários
 
Comentários são ignorados pelo JavaScript durante a execução — servem para documentar e organizar o código.
 
| Tipo | Sintaxe | Quando usar |
|---|---|---|
| **Uma linha** | `// texto` | Explicar uma linha específica |
| **Várias linhas** | `/* texto */` | Explicar blocos maiores de código |
 
```javascript
// Este é um comentário de uma linha
console.log("Olá Mundo!");
 
/*
   Este é um comentário
   de várias linhas.
*/
```
 
---
 
## Métodos Essenciais
 
Um **método** é uma função associada a um objeto que executa determinada ação.
 
### console.log()
 
Exibe informações no console do navegador ou terminal — ferramenta principal de debug e aprendizado.
 
```javascript
console.log("Olá Mundo!");        // texto
console.log(42);                   // número
console.log("Resultado:", 10 + 5); // múltiplos valores
```
 
### document.write()
 
Escreve conteúdo diretamente no documento HTML.
 
```javascript
document.write("Esta frase foi escrita em JavaScript");
```
 
> ⚠️ Usar `document.write()` após a página já ter sido carregada **substitui todo o conteúdo** do documento. Em aplicações reais, existem formas mais adequadas de modificar a página.
 
### document.getElementById()
 
Localiza um elemento HTML pelo atributo `id` e permite modificá-lo.
 
**HTML:**
```html
<p id="teste">Olá mundo!</p>
<button onclick="mudaTexto()">Mudar texto</button>
```
 
**JavaScript:**
```javascript
function mudaTexto() {
    document.getElementById("teste").innerHTML = "JavaScript";
}
```
 
| Parte | O que faz |
|---|---|
| `document` | Representa o documento HTML exibido |
| `.getElementById("teste")` | Localiza o elemento com `id="teste"` |
| `.innerHTML = "JavaScript"` | Substitui o conteúdo interno do elemento |
 
> **Analogia:** o `id` funciona como uma etiqueta de identificação em um objeto da casa. `getElementById("teste")` é como dizer: "Procure o objeto com a etiqueta 'teste'."
 
---
 
## Variáveis — var, let e const
 
Uma variável é um espaço nomeado na memória para armazenar um valor.
 
```
┌───────────────┐
│   mensagem    │  ← nome da variável
│  "Olá Mundo"  │  ← valor armazenado
└───────────────┘
```
 
### As três formas de declarar
 
| Palavra-chave | Pode reatribuir? | Escopo | Quando usar |
|---|---|---|---|
| `var` | ✅ | Função | Código legado — evite em código novo |
| `let` | ✅ | Bloco | Quando o valor pode mudar |
| `const` | ❌ | Bloco | Quando o valor não será reatribuído |
 
```javascript
var nome = "Gabriel";    // forma antiga
 
let idade = 18;
idade = 19;              // válido — let permite reatribuição
 
const PI = 3.14;
// PI = 3;              // ERRO — const não permite reatribuição
```
 
> 💡 **Regra prática moderna:** prefira `const` por padrão. Use `let` quando souber que o valor vai mudar. Evite `var` em código novo — seu escopo menos previsível pode causar bugs difíceis de encontrar.
 
> 💡 `const` impede a **reatribuição** da variável (trocar o que ela aponta), mas não impede modificações internas em Arrays e Objects (adicionar itens a um array, por exemplo, ainda é permitido com `const`).
 
---
 
## Tipos de Dados
 
JavaScript é uma linguagem de **tipagem dinâmica** — a variável não tem tipo fixo, o valor tem.
 
### String — Texto
 
```javascript
let nome = "Gabriel";
let cidade = 'São Paulo';   // aspas simples também funcionam
let frase = `Olá, ${nome}`; // template literal (crase) — insere variáveis no texto
```
 
### Number — Números
 
No JavaScript, números inteiros e decimais são do **mesmo tipo** — não existe separação entre `int` e `float`.
 
```javascript
let idade = 18;
let altura = 1.65;
let temperatura = -5;
```
 
### Boolean — Verdadeiro ou Falso
 
```javascript
let maiorDeIdade = true;
let logado = false;
```
 
Muito usado em condições e decisões.
 
### Array — Lista de valores
 
```javascript
let frutas = ["Maçã", "Pera", "Laranja"];
 
// Acessar pelo índice (começa em 0):
console.log(frutas[0]);   // Maçã
console.log(frutas[1]);   // Pera
```
 
```
frutas
 ├── [0] Maçã
 ├── [1] Pera
 └── [2] Laranja
```
 
### Object — Dados organizados em propriedades
 
```javascript
let pessoa = {
    nome: "Pedro",
    idade: 35
};
 
console.log(pessoa.nome);   // Pedro
console.log(pessoa.idade);  // 35
```
 
```
pessoa
├── nome  → "Pedro"
└── idade → 35
```
 
### Tabela comparativa
 
| Tipo | Exemplo | Correspondência em outras linguagens |
|---|---|---|
| `String` | `"Gabriel"` | `String` / `VARCHAR` |
| `Number` | `18`, `1.65` | `int` + `float` (unificados) |
| `Boolean` | `true`, `false` | `boolean` / `lógico` |
| `Array` | `["a", "b", "c"]` | Vetor |
| `Object` | `{ nome: "Pedro" }` | Struct / Dicionário |
 
> 💡 Para verificar o tipo de qualquer valor em JavaScript, use `typeof`:
> ```javascript
> console.log(typeof "Gabriel");  // string
> console.log(typeof 42);         // number
> console.log(typeof true);       // boolean
> ```
 
---
 
## Operadores Aritméticos
 
| Operador | Operação | Exemplo | Resultado |
|---|---|---|---|
| `+` | Adição | `10 + 5` | `15` |
| `-` | Subtração | `10 - 5` | `5` |
| `*` | Multiplicação | `10 * 5` | `50` |
| `/` | Divisão | `10 / 5` | `2` |
| `%` | Resto da divisão | `10 % 3` | `1` |
| `**` | Exponenciação | `10 ** 5` | `100000` |
 
> ⚠️ Em JavaScript, o operador de potência é `**` — o símbolo `^` tem outro significado (XOR bit a bit).
 
> 💡 O operador `%` (módulo) é muito útil para verificar **paridade**:
> ```javascript
> numero % 2 === 0   // true → número par
> numero % 2 !== 0   // true → número ímpar
> ```
 
---
 
## Operadores Incrementais
 
Permitem aumentar ou diminuir o valor de uma variável em 1.
 
| Operador | O que faz |
|---|---|
| `x++` | Pós-incremento — usa o valor atual, depois incrementa |
| `++x` | Pré-incremento — incrementa primeiro, depois usa |
| `x--` | Pós-decremento — usa o valor atual, depois decrementa |
| `--x` | Pré-decremento — decrementa primeiro, depois usa |
 
```javascript
var x = 10;
 
console.log(x++);  // exibe 10 (usa primeiro, depois x vira 11)
console.log(x);    // exibe 11
 
var y = 10;
 
console.log(++y);  // exibe 11 (incrementa primeiro, depois usa)
console.log(y);    // exibe 11
```
 
> 💡 **Como memorizar:**
> - `x++` → usa → aumenta
> - `++x` → aumenta → usa
 
---
 
## Operadores de Comparação
 
Retornam sempre um valor **booleano** (`true` ou `false`).
 
| Operador | Significado | Exemplo | Resultado |
|---|---|---|---|
| `==` | Igualdade solta (com conversão de tipo) | `5 == "5"` | `true` |
| `===` | Igualdade estrita (valor E tipo) | `5 === "5"` | `false` |
| `!=` | Diferente | `5 != 3` | `true` |
| `!==` | Diferente estrito | `5 !== "5"` | `true` |
| `>` | Maior que | `10 > 8` | `true` |
| `<` | Menor que | `10 < 8` | `false` |
| `>=` | Maior ou igual | `10 >= 10` | `true` |
| `<=` | Menor ou igual | `10 <= 9` | `false` |
 
### == vs ===
 
```javascript
console.log(5 == "5");    // true  — JavaScript converte "5" para número antes de comparar
console.log(5 === "5");   // false — tipos diferentes: Number vs String
```
 
> 💡 **Regra prática:** prefira sempre `===` (igualdade estrita) em JavaScript moderno — evita comportamentos inesperados causados pela conversão automática de tipos do `==`.
 
---
 
## Operadores Lógicos
 
Combinam ou invertem expressões booleanas.
 
| Operador | Nome | Comportamento |
|---|---|---|
| `&&` | E (AND) | `true` somente se **todas** as condições forem verdadeiras |
| `\|\|` | OU (OR) | `true` se **pelo menos uma** condição for verdadeira |
| `!` | NÃO (NOT) | Inverte o valor booleano |
 
```javascript
let idade = 20;
let habilidade = true;
 
// AND — as duas precisam ser verdadeiras
console.log(idade >= 18 && habilidade);  // true && true → true
 
// OR — pelo menos uma precisa ser verdadeira
console.log(idade >= 18 || idade == 15); // true || false → true
 
// NOT — inverte
let logado = true;
console.log(!logado);                    // !true → false
```
 
> ⚠️ **`||` vs `|`:** para OU lógico, use sempre `||` (dois pipes). O `|` é um operador bit a bit — diferente e raramente usado no dia a dia.
 
---
 
## Exemplos Práticos
 
### Primeiro programa
 
```javascript
// Declarando a variável mensagem
var mensagem = "Olá Mundo";
 
// Mostrando o conteúdo no console
console.log(mensagem);
// Saída: Olá Mundo
```
 
### Duas variáveis e operações
 
```javascript
var a = 10, b = 5;   // declarar duas variáveis na mesma linha
 
console.log(a);          // 10
console.log(b);          // 5
console.log(a + b);      // 15
console.log("O resultado de a+b é:", a + b); // O resultado de a+b é: 15
```
 
### Todos os operadores aritméticos
 
```javascript
var a = 10, b = 5;
 
console.log(a + b);   // 15
console.log(a - b);   // 5
console.log(a * b);   // 50
console.log(a / b);   // 2
console.log(a % b);   // 0
console.log(a ** b);  // 100000
```
 
### Calculando uma média
 
```javascript
const num1 = 5;
const num2 = 6;
const num3 = 2;
const num4 = 3;
 
const media = (num1 + num2 + num3 + num4) / 4;
 
console.log("A média é:", media);
// Saída: A média é: 4
```
 
> 💡 Os parênteses em `(num1 + num2 + num3 + num4) / 4` garantem que a soma aconteça **antes** da divisão — sem eles, apenas `num4` seria dividido por 4 (regra de precedência de operadores).
 
### Todos os tipos de dados em um exemplo
 
```javascript
var nome   = "Maria Aparecida";  // String
var idade  = 25;                  // Number
var ativo  = true;                // Boolean
var frutas = ["Maçã", "Pera", "Laranja"];  // Array
var pessoa = { nome: "Pedro", idade: 35 }; // Object
 
console.log(nome, idade, ativo, frutas, pessoa);
```
 
### Como tudo se conecta
 
```
VARIÁVEIS → armazenam valores
     ↓
TIPOS DE DADOS → String / Number / Boolean / Array / Object
     ↓
OPERADORES → fazem cálculos e comparações
     ↓
RESULTADOS → true / false / números / textos
     ↓
(próximo passo) ESTRUTURAS DE DECISÃO → if / else
```
 
---
 
## Configurando o Ambiente
 
### Visual Studio Code + Code Runner
 
**Editor:** Visual Studio Code
 
**Extensão:** Code Runner, de *Jun Han* — permite executar código JavaScript diretamente no VS Code.
 
### Criando o primeiro arquivo JavaScript
 
```
1. File → New File
2. Salvar como: olamundo.js  (extensão .js obrigatória)
3. Escrever o código
4. Executar: botão ▶️ Run Code  ou  Ctrl + Alt + N
```
 
> 💡 **Dica:** abra a **pasta do projeto** no VS Code (`File → Open Folder`) em vez de apenas o arquivo. Isso faz o VS Code tratar a pasta como workspace, facilitando a organização e execução dos arquivos.
 
### Referência rápida — todos os conceitos
 
| Conceito | O que faz |
|---|---|
| `//` | Comentário de uma linha |
| `/* */` | Comentário de várias linhas |
| `console.log()` | Exibe informações no console |
| `document.write()` | Escreve conteúdo no documento HTML |
| `document.getElementById()` | Localiza elemento HTML pelo `id` |
| `var` | Declara variável (forma antiga) |
| `let` | Declara variável reatribuível |
| `const` | Declara variável não reatribuível |
| `String` | Texto |
| `Number` | Números (inteiros e decimais) |
| `Boolean` | `true` ou `false` |
| `Array` | Lista de valores |
| `Object` | Dados organizados em propriedades |
| `++` / `--` | Incrementa / decrementa 1 |
| `==` / `===` | Igualdade solta / estrita |
| `!=` / `!==` | Diferente / diferente estrito |
| `+`, `-`, `*`, `/`, `%`, `**` | Operadores aritméticos |
| `&&`, `\|\|`, `!` | Operadores lógicos (E, OU, NÃO) |
 
---
 
*Documentação produzida durante o Curso Técnico de Informática — Senac Tatuapé*
 
