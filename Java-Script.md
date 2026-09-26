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
- [Entrada de Dados pelo Usuário (readline)](#entrada-de-dados-pelo-usuário-readline)
- [HTML e JavaScript — Integração Básica](#html-e-javascript--integração-básica)
- [Operadores e Estruturas Condicionais](#operadores-e-estruturas-condicionais)
- [Laços de Repetição e Variáveis Acumuladoras](#laços-de-repetição-e-variáveis-acumuladoras)
- [Vetores (Arrays) — Manipulação, Iteração e Métodos Principais](#vetores-arrays--manipulação-iteração-e-métodos-principais)
- [Controle de Fluxo (`break` / `continue`), Funções e Modularização](#controle-de-fluxo-break--continue-funções-e-modularização)
- [Funções com Lógica Condicional, Validação de Formulários no DOM e Objetos](#funções-com-lógica-condicional-validação-de-formulários-no-dom-e-objetos)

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
 
## Entrada de Dados pelo Usuário (readline)
 
### Por que usar readline?
 
Até aqui, os valores ficavam escritos diretamente no código (`let a = 10`). Com o módulo `readline` do Node.js, o usuário pode digitar os valores durante a execução — tornando o programa interativo.
 
```
Programa → pergunta → Usuário digita → Programa recebe → processa → exibe resultado
```
 
---
 
### Estrutura padrão — módulo readline
 
Todo programa com entrada de dados segue essa estrutura de 8 passos:
 
```javascript
// 1. Importar o módulo
const readline = require('readline');
 
// 2. Criar a interface de comunicação com o terminal
const rl = readline.createInterface({
    input: process.stdin,   // entrada: teclado
    output: process.stdout  // saída: terminal
});
 
// 3-7. Perguntar → receber → converter → calcular → exibir
rl.question('Pergunta: ', (resposta) => {
    // 'resposta' contém o que o usuário digitou (sempre como String)
    console.log(`Você digitou: ${resposta}`);
 
    // 8. Fechar a interface
    rl.close();
});
```
 
### Entendendo cada parte
 
| Parte | O que faz |
|---|---|
| `require('readline')` | Carrega o módulo nativo do Node.js para entrada/saída interativa |
| `readline.createInterface()` | Cria a ponte entre o programa e o terminal |
| `process.stdin` | Entrada padrão — representa o teclado |
| `process.stdout` | Saída padrão — representa o terminal |
| `rl.question('texto', callback)` | Exibe a pergunta e aguarda o usuário digitar |
| `(resposta) => { }` | Função de callback — executada após o usuário pressionar Enter |
| `rl.close()` | Encerra a interface (sempre necessário ao final) |
 
---
 
### ⚠️ Entrada sempre chega como String
 
Dados recebidos via `rl.question()` são sempre `String` — mesmo que o usuário digite um número.
 
```javascript
// Usuário digita: 10
// valor1 = "10" (String, não Number)
 
"10" + "5"           // → "105"  (concatenação de strings)
Number("10") + Number("5")  // → 15    (soma numérica)
```
 
> 💡 Sempre use `Number(valor)` antes de fazer cálculos com valores recebidos do usuário. Sem a conversão, o operador `+` concatena strings em vez de somar números.
 
---
 
### Executando pelo terminal
 
```bash
node nomearquivo.js
```
 
No VS Code, abra o terminal integrado com `Ctrl + J`.
 
---
 
### Exercício 1 — Primeiro programa com entrada
 
```javascript
const readline = require('readline');
 
const rl = readline.createInterface({
    input: process.stdin,
    output: process.stdout
});
 
rl.question('Digite o seu nome: ', (nome) => {
    console.log(`Nome: ${nome}`);
    rl.close();
});
```
 
---
 
### Exercício 2 — Somar dois valores
 
```javascript
const readline = require('readline');
 
const rl = readline.createInterface({
    input: process.stdin,
    output: process.stdout
});
 
rl.question('Digite o seu nome: ', (nome) => {
    rl.question('Digite o primeiro valor: ', (valor1) => {
        rl.question('Digite o segundo valor: ', (valor2) => {
 
            const soma = Number(valor1) + Number(valor2);
 
            console.log(`Nome: ${nome}`);
            console.log(`Soma dos valores: ${soma}`);
 
            rl.close();
        });
    });
});
```
 
> 💡 Múltiplas perguntas são feitas **aninhando callbacks** — cada `rl.question()` fica dentro do callback do anterior. Isso garante que as perguntas apareçam em sequência, uma após a outra.
 
---
 
### Exercício 3 — Calculadora completa
 
```javascript
const readline = require('readline');
 
const rl = readline.createInterface({
    input: process.stdin,
    output: process.stdout
});
 
rl.question('Digite o primeiro valor: ', (valor1) => {
    rl.question('Digite o segundo valor: ', (valor2) => {
 
        let soma          = Number(valor1) + Number(valor2);
        let subtracao     = Number(valor1) - Number(valor2);
        let multiplicacao = Number(valor1) * Number(valor2);
        let divisao       = Number(valor1) / Number(valor2);
 
        console.log('===== RESULTADO =====');
        console.log(`Soma: ${soma}`);
        console.log(`Subtração: ${subtracao}`);
        console.log(`Multiplicação: ${multiplicacao}`);
        console.log(`Divisão: ${divisao}`);
 
        rl.close();
    });
});
```
 
---
 
### Exercícios de Geometria
 
#### Área do quadrado (`A = lado × lado`)
 
```javascript
rl.question('Digite o lado: ', (l) => {
    const area = Number(l) * Number(l);
    console.log(`A área do quadrado é: ${area} m²`);
    rl.close();
});
```
 
#### Área do retângulo (`A = base × altura`)
 
```javascript
rl.question('Digite a base: ', (b) => {
    rl.question('Digite a altura: ', (h) => {
        const area = Number(b) * Number(h);
        console.log(`A área do retângulo é: ${area} m²`);
        rl.close();
    });
});
```
 
#### Área do triângulo (`A = (base × altura) / 2`)
 
```javascript
rl.question('Digite a base: ', (b) => {
    rl.question('Digite a altura: ', (h) => {
        const area = (Number(b) * Number(h)) / 2;
        console.log(`A área do triângulo é: ${area} m²`);
        rl.close();
    });
});
```
 
**Exemplo:** base = 10, altura = 5 → `(10 × 5) / 2 = 25 m²`
 
#### Área do trapézio (`A = ((B + b) × h) / 2`)
 
```javascript
rl.question('Digite a base maior: ', (B) => {
    rl.question('Digite a base menor: ', (b) => {
        rl.question('Digite a altura: ', (h) => {
            const area = ((Number(B) + Number(b)) * Number(h)) / 2;
            console.log(`A área do trapézio é: ${area} m²`);
            rl.close();
        });
    });
});
```
 
**Exemplo:** B = 10, b = 6, h = 5 → `((10 + 6) × 5) / 2 = 40 m²`
 
#### Área do losango (`A = (D × d) / 2`)
 
```javascript
rl.question('Digite a diagonal maior: ', (D) => {
    rl.question('Digite a diagonal menor: ', (d) => {
        const area = (Number(D) * Number(d)) / 2;
        console.log(`A área do losango é: ${area} m²`);
        rl.close();
    });
});
```
 
**Exemplo:** D = 10, d = 6 → `(10 × 6) / 2 = 30 m²`
 
---
 
### Exercícios Financeiros
 
#### Juros simples (`J = C × i × t`)
 
```javascript
rl.question('Capital: ', (c) => {
    rl.question('Taxa (%): ', (i) => {
        rl.question('Tempo (meses): ', (t) => {
 
            const juros    = Number(c) * (Number(i) / 100) * Number(t);
            const montante = Number(c) + juros;
 
            console.log(`Juros: ${juros}`);
            console.log(`Montante: ${montante}`);
 
            rl.close();
        });
    });
});
```
 
> 💡 A taxa é informada em porcentagem (ex: `2` para 2%). A divisão por 100 converte para decimal antes do cálculo: `Number(i) / 100`.
 
**Exemplo:** C = 1000, i = 2%, t = 5 meses → J = 100, M = 1100
 
#### Juros compostos (`M = C × (1 + i)ᵗ`)
 
```javascript
rl.question('Capital: ', (c) => {
    rl.question('Taxa (%): ', (i) => {
        rl.question('Tempo (meses): ', (t) => {
 
            const montante = Number(c) * (1 + Number(i) / 100) ** Number(t);
            const juros    = montante - Number(c);
 
            console.log(`Montante: ${montante}`);
            console.log(`Juros compostos: ${juros}`);
 
            rl.close();
        });
    });
});
```
 
| | Juros Simples | Juros Compostos |
|---|---|---|
| Fórmula | `J = C × i × t` | `M = C × (1 + i)ᵗ` |
| Base de cálculo | Sempre sobre o capital inicial | Sobre o montante acumulado (juros sobre juros) |
| Operador JS | `*` | `**` (exponenciação) |
 
**Exemplo:** C = 1000, i = 2%, t = 5 meses → M ≈ 1104,08, J ≈ 104,08
 
---
 
### Referência rápida — readline
 
| Elemento | Função |
|---|---|
| `require('readline')` | Carrega o módulo |
| `readline.createInterface({input, output})` | Cria a interface terminal |
| `process.stdin` | Entrada padrão (teclado) |
| `process.stdout` | Saída padrão (terminal) |
| `rl.question('texto', callback)` | Faz uma pergunta e aguarda resposta |
| `Number(valor)` | Converte String para Number |
| `` `texto ${variavel}` `` | Template string — insere variável no texto |
| `rl.close()` | Encerra a interface |
| `node arquivo.js` | Executa o arquivo no terminal |
 
---
 
## HTML e JavaScript — Integração Básica
 
### Contexto
 
Até aqui o JavaScript rodava no terminal (Node.js). Agora começa a rodar **dentro de uma página web**, interagindo com elementos HTML.
 
### As três camadas do desenvolvimento web
 
| Camada | Tecnologia | Responsabilidade |
|---|---|---|
| Estrutura | HTML | Cria os elementos da página (textos, botões, parágrafos) |
| Aparência | CSS | Define cores, fontes, layout |
| Comportamento | JavaScript | Adiciona interação e lógica |
 
---
 
### Estrutura básica de um arquivo HTML
 
```html
<!DOCTYPE html>
<html lang="pt-br">
 
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Primeira página em JavaScript</title>
</head>
 
<body>
    <h1>Primeira página em JavaScript</h1>
    <p id="texto"></p>
 
    <script>
        // Código JavaScript aqui
    </script>
</body>
 
</html>
```
 
#### Explicação das tags e atributos
 
| Tag / Atributo | Função |
|---|---|
| `<!DOCTYPE html>` | Informa ao navegador que o documento usa HTML5 |
| `<html lang="pt-br">` | Início do documento; define idioma como português do Brasil |
| `<head>` | Configurações da página (não aparecem para o usuário) |
| `<meta charset="utf-8">` | Permite acentos, cedilha e caracteres especiais |
| `<meta name="viewport"...>` | Adapta a página para diferentes tamanhos de tela |
| `<title>` | Texto que aparece na aba do navegador |
| `<body>` | Conteúdo visível da página |
| `<h1>` | Título de nível 1 |
| `<p id="texto">` | Parágrafo com identificador único `texto` |
| `<script>` | Bloco de código JavaScript dentro do HTML |
 
> 💡 **`<head>` vs `<body>`:** o `<head>` guarda configurações que o navegador usa mas o usuário não vê diretamente. O `<body>` contém tudo que é exibido na página.
 
---
 
### document.write() e document.getElementById()
 
```html
<script>
    document.write('Meu primeiro texto em JavaScript');
 
    document.getElementById('texto').innerHTML =
        'Segundo texto em JavaScript';
</script>
```
 
| Método | O que faz |
|---|---|
| `document.write('...')` | Escreve conteúdo diretamente no documento |
| `document.getElementById('id')` | Localiza o elemento com aquele `id` |
| `.innerHTML = '...'` | Substitui o conteúdo interno do elemento |
| `.innerHTML += '...'` | **Acrescenta** ao conteúdo existente (sem apagar) |
 
> ⚠️ `document.write()` executado **após** o carregamento completo da página apaga todo o conteúdo existente. Em páginas modernas, prefira `getElementById` + `innerHTML`.
 
#### Fluxo HTML → JavaScript
 
```
HTML cria: <p id="texto"></p>
                    ↓
JavaScript localiza: document.getElementById("texto")
                    ↓
JavaScript modifica: .innerHTML = "novo conteúdo"
                    ↓
Resultado na página: <p id="texto">novo conteúdo</p>
```
 
---
 
### Tipos de dados visualizados no HTML
 
```html
<script>
    var a;                                          // undefined
    var b = 1;                                      // Number
    var c = [1, 2, 3, 4, 5];                       // Array
    var d = ['Verde', 'Amarelo', 'Azul', 'Branco']; // Array de strings
    var e = 'JavaScript';                           // String
    var f = false;                                  // Boolean
    var g = null;                                   // null
 
    document.getElementById("teste1").innerHTML += a;      // undefined
    document.getElementById("teste2").innerHTML += b;      // 1
    document.getElementById("teste3").innerHTML += c[2];   // 3 (índice 2)
    document.getElementById("teste4").innerHTML += d;      // Verde,Amarelo,Azul,Branco
    document.getElementById("teste5").innerHTML += e;      // JavaScript
    document.getElementById("teste6").innerHTML += f;      // false
    document.getElementById("teste7").innerHTML += g;      // null
</script>
```
 
#### undefined vs null
 
| | `undefined` | `null` |
|---|---|---|
| Como surge | Variável declarada sem valor atribuído | Atribuído intencionalmente pelo programador |
| Significado | "Ainda não foi atribuído um valor" | "Eu defini que não há valor aqui" |
| Exemplo | `var a;` | `var g = null;` |
 
#### Índices de Array
 
```
c = [1, 2, 3, 4, 5]
     ↑  ↑  ↑  ↑  ↑
     0  1  2  3  4   ← índices (começam em 0)
 
c[2] → 3   (terceira posição, mas índice 2)
```
 
---
 
### Objeto — agrupando propriedades
 
```javascript
var meuCarro = new Object();
meuCarro.fabrica = 'Volkswagen';
meuCarro.modelo  = 'Jetta';
meuCarro.cor     = 'Azul';
meuCarro.ano     = 2026;
 
document.getElementById('dados').innerHTML +=
    meuCarro.fabrica + ' - ' +
    meuCarro.modelo  + ' - ' +
    meuCarro.cor     + ' - ' +
    meuCarro.ano;
// Resultado: Volkswagen - Jetta - Azul - 2026
```
 
> 💡 A mesma estrutura pode ser criada de forma mais compacta com a notação literal de objeto: `var meuCarro = { fabrica: 'Volkswagen', modelo: 'Jetta', cor: 'Azul', ano: 2026 };` — ambas são equivalentes.
 
---
 
### For — estrutura de repetição no JavaScript
 
O `for` repete um bloco enquanto uma condição for verdadeira. Possui três partes:
 
```javascript
for (var cont = 1; cont <= 3; cont++) {
    c = c + cont;
}
```
 
| Parte | Código | Função |
|---|---|---|
| Inicialização | `var cont = 1` | Define o valor inicial do contador |
| Condição | `cont <= 3` | Enquanto for verdadeira, o bloco executa |
| Incremento | `cont++` | Executado ao final de cada iteração |
 
**Rastreando a execução:**
 
| cont | c antes | c + cont | c depois |
|---|---|---|---|
| 1 | 1 | 1 + 1 | 2 |
| 2 | 2 | 2 + 2 | 4 |
| 3 | 4 | 4 + 3 | 7 |
| 4 | — | 4 > 3 → para | — |
 
---
 
### Pré-incremento vs Pós-incremento — a pegadinha
 
```javascript
var a = 1;
var b = 1;
 
a = ++a;   // pré: incrementa ANTES de atribuir → a = 2
b = b++;   // pós: b++ retorna 1 (valor antigo), depois incrementaria,
           // mas a atribuição sobrescreve → b = 1 (não muda!)
```
 
> ⚠️ `b = b++` é uma armadilha clássica — o pós-incremento retorna o valor **antes** do incremento, e a atribuição sobrescreve o resultado. Para simplesmente incrementar, use `b++` sem atribuição.
 
#### Resultado do exercício completo
 
```javascript
var a = 1, b = 1, c = 1, d = 5;
 
a = ++a;              // a = 2
b = b++;              // b = 1 (não muda)
d = --d;              // d = 4
 
for (var cont = 1; cont <= 3; cont++) {
    c = c + cont;     // c: 1→2→4→7
}
 
// Resultados: a=2, b=1, c=7, d=4
```
 
---
 
### Referência rápida — HTML + JavaScript
 
| Elemento | Função |
|---|---|
| `<script>` | Bloco de JavaScript dentro do HTML |
| `id="nome"` | Identificador único de um elemento HTML |
| `document.getElementById('id')` | Localiza elemento pelo id |
| `.innerHTML = '...'` | Substitui o conteúdo do elemento |
| `.innerHTML += '...'` | Acrescenta ao conteúdo existente |
| `document.write('...')` | Escreve diretamente no documento |
| `c[2]` | Acessa o índice 2 do array `c` (terceiro elemento) |
| `objeto.propriedade` | Acessa uma propriedade do objeto |
| `for (init; cond; incr)` | Repete um bloco enquanto a condição for verdadeira |
| `undefined` | Variável declarada sem valor |
| `null` | Ausência intencional de valor |
 
---

---

## Operadores e Estruturas Condicionais

Nesta parte foram estudados os **operadores comparativos, aritméticos e lógicos**, além das principais **estruturas condicionais** do JavaScript.

Esses recursos permitem comparar valores, realizar cálculos e fazer o programa **tomar decisões** de acordo com determinadas condições.

### Visão Geral

| Tema | Para que serve |
|---|---|
| **Operadores Comparativos** | Comparam valores |
| **Operadores Aritméticos** | Realizam cálculos |
| **Operadores Lógicos** | Combinam ou invertem condições |
| **`if`** | Executa um bloco quando uma condição é verdadeira |
| **`if...else`** | Cria dois caminhos possíveis |
| **`else if`** | Permite testar várias condições |
| **Ternário `? :`** | Forma curta de escrever uma decisão simples |
| **`switch`** | Escolhe entre vários valores específicos |

---

### Operadores Comparativos

Os **operadores comparativos** servem para comparar dois valores.

O resultado de uma comparação pode ser:

```text
true  → verdadeiro
false → falso
```

Exemplo:

```javascript
1 == 1;  // true
1 == 2;  // false
```

#### Arquivo `comparativos.html`

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Operadores comparativos</title>
</head>
<body>

    <h1>Operadores comparativos</h1>

    <p id="teste1">O valor de a é: </p>
    <p id="teste2">O valor de a é: </p>
    <p id="teste3">O valor de a é: </p>
    <p id="teste4">O valor de a é: </p>
    <p id="teste5">O valor de a é: </p>
    <p id="teste6">O valor de a é: </p>

    <script>
        var a = 1;
        var b = 1;
        var c = '1';
        var d = 2;

        document.getElementById('teste1').innerHTML += a == b;
        document.getElementById('teste2').innerHTML += a === c;
        document.getElementById('teste3').innerHTML += a === b;
        document.getElementById('teste4').innerHTML += a >= b;
        document.getElementById('teste5').innerHTML += a >= d;
        document.getElementById('teste6').innerHTML += a <= c;
    </script>

</body>
</html>
```

#### Variáveis utilizadas

| Variável | Valor | Tipo |
|---|---:|---|
| **`a`** | `1` | Number |
| **`b`** | `1` | Number |
| **`c`** | `'1'` | String |
| **`d`** | `2` | Number |

Apesar de `1` e `'1'` parecerem iguais visualmente, são valores de **tipos diferentes**.

#### `==` — Igualdade simples

```javascript
1 == '1'; // true
```

O `==` compara os valores e pode realizar **conversão automática de tipo**.

#### `===` — Igualdade estrita

```javascript
1 === '1'; // false
```

O `===` compara **valor e tipo**.

```text
==  → compara o valor
=== → compara o valor + o tipo
```

> 💡 Quando for importante evitar conversões automáticas, o `===` deixa a comparação mais explícita.

#### Principais operadores comparativos

| Operador | Significado |
|---|---|
| **`==`** | Igual em valor |
| **`===`** | Igual em valor e tipo |
| **`!=`** | Diferente em valor |
| **`!==`** | Diferente em valor ou tipo |
| **`>`** | Maior que |
| **`<`** | Menor que |
| **`>=`** | Maior ou igual |
| **`<=`** | Menor ou igual |

---

### Operadores Aritméticos na Prática

Os **operadores aritméticos** são utilizados para realizar cálculos.

Neste exercício também foi observado que o operador `+` pode representar **adição** ou **concatenação**, dependendo dos tipos envolvidos.

#### Arquivo `aritmeticos.html`

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Operadores aritméticos</title>
</head>
<body>

    <h1>Operadores aritméticos</h1>

    <script>
        // Número + número = adição
        var resposta = 1 + 2;
        document.write(resposta + '<br>');

        // Booleano + número = adição
        resposta = true + 1;
        document.write(resposta + '<br>');

        // Booleano + Booleano = adição
        var resposta1 = false + false;
        var resposta2 = false + true;
        var resposta3 = true + true;

        document.write(resposta1 + '<br>');
        document.write(resposta2 + '<br>');
        document.write(resposta3 + '<br>');

        // Número + String = concatenação
        resposta = 5 + 'Senac';
        document.write(resposta + '<br>');

        // String + String = concatenação
        resposta = 'Senac' + 'JavaScript';
        document.write(resposta + '<br>');

        // String + Booleano = concatenação
        resposta = 'Senac ' + false;
        document.write(resposta + '<br>');
    </script>

</body>
</html>
```

O `<br>` cria uma **quebra de linha** no HTML.

#### Conversões observadas

Em operações numéricas:

```text
true  → 1
false → 0
```

| Expressão | Resultado | Explicação |
|---|---|---|
| **`1 + 2`** | `3` | Adição de números |
| **`true + 1`** | `2` | `true` é convertido para `1` |
| **`false + false`** | `0` | `0 + 0` |
| **`false + true`** | `1` | `0 + 1` |
| **`true + true`** | `2` | `1 + 1` |
| **`5 + 'Senac'`** | `'5Senac'` | Concatenação |
| **`'Senac' + 'JavaScript'`** | `'SenacJavaScript'` | Concatenação |
| **`'Senac ' + false`** | `'Senac false'` | Concatenação |

> 💡 Quando o operador `+` envolve uma `String`, o JavaScript pode converter os outros valores em texto e realizar concatenação.

---

### Operadores Lógicos

Os operadores lógicos trabalham com condições e valores interpretados como verdadeiros ou falsos.

| Operador | Nome | Significado |
|---|---|---|
| **`&&`** | AND | E |
| **`||`** | OR | OU |
| **`!`** | NOT | NÃO |

#### `&&` — E

O `&&` exige que as condições sejam verdadeiras para que o resultado lógico seja verdadeiro.

```javascript
true && true;   // true
false && true;  // false
```

| A | B | A `&&` B |
|---|---|---|
| `true` | `true` | `true` |
| `true` | `false` | `false` |
| `false` | `true` | `false` |
| `false` | `false` | `false` |

O `&&` também pode trabalhar com outros valores:

```javascript
'Senac' && 'JavaScript'; // 'JavaScript'
false && 'Senac';        // false
```

Nesse caso, o operador pode retornar um dos próprios valores da expressão.

#### Valores `truthy` e `falsy`

Alguns valores são interpretados como verdadeiros ou falsos quando usados em condições.

```text
true        → truthy
'Senac'     → truthy
1           → truthy

false       → falsy
''          → falsy
0           → falsy
null        → falsy
undefined   → falsy
NaN         → falsy
```

> 💡 `truthy` e `falsy` não são novos tipos de dados. Eles descrevem como um valor se comporta em uma condição.

#### `||` — OU

O `||` precisa que pelo menos uma condição seja verdadeira.

```javascript
true || false;   // true
false || false;  // false
```

| A | B | A `||` B |
|---|---|---|
| `true` | `true` | `true` |
| `true` | `false` | `true` |
| `false` | `true` | `true` |
| `false` | `false` | `false` |

Com Strings:

```javascript
'Senac' || 'JavaScript'; // 'Senac'
```

Uma forma simples de lembrar:

```text
&& → procura um valor falsy
|| → procura um valor truthy
```

#### `!` — NÃO

O operador `!` inverte o valor lógico.

```javascript
!true;      // false
!false;     // true
!'Senac';   // false
```

---

### Estruturas Condicionais

As **estruturas condicionais** permitem que o programa tome decisões.

A ideia básica é:

```text
CONDIÇÃO
   ↓
verdadeira?
   ├── sim → executa uma ação
   └── não → segue outro caminho
```

---

### Condicional Simples — `if`

O `if` significa **se**.

Estrutura:

```javascript
if (condicao) {
    // código executado se a condição for verdadeira
}
```

#### Exemplo — Aprovado

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Estrutura condicional simples</title>
</head>
<body>

    <h1>Estrutura condicional simples</h1>

    <p id="teste"></p>

    <script>
        var media = 7;
        var resposta = '';

        if (media >= 7) {
            resposta = 'Aprovado(a)';
        }

        document.getElementById('teste').innerHTML = resposta;
    </script>

</body>
</html>
```

A condição:

```javascript
media >= 7
```

pode ser lida como:

> **Se** a média for maior ou igual a `7`, execute o bloco.

---

### Condicional Composta — `if...else`

A condicional composta possui dois caminhos:

```text
SE for verdadeiro → execute uma ação
SENÃO             → execute outra
```

```javascript
var media = 6;
var resposta = '';

if (media >= 7) {
    resposta = 'Aprovado(a)';
} else {
    resposta = 'Reprovado(a)';
}
```

Como `media = 6`, a condição `media >= 7` é falsa e o `else` será executado.

#### `if...else if...else`

Quando existem mais de duas possibilidades, podemos utilizar `else if`.

```javascript
var media = 6;
var resposta = '';

if (media >= 7) {
    resposta = 'Aprovado(a)';
} else if (media >= 6) {
    resposta = 'Recuperação';
} else {
    resposta = 'Reprovado(a)';
}
```

O JavaScript verifica as condições **de cima para baixo** e para quando encontra uma condição verdadeira.

```text
7 ou mais        → Aprovado(a)
6 até menos de 7 → Recuperação
menos de 6       → Reprovado(a)
```

---

### Operador Ternário

O **operador ternário** permite escrever uma condição simples de forma mais curta.

Estrutura:

```javascript
condicao ? valorSeVerdadeiro : valorSeFalso;
```

Exemplo:

```javascript
var media = 7;
var resultado = '';

resultado = (media >= 7)
    ? 'Aprovado(a)'
    : 'Reprovado(a)';
```

Podemos interpretar assim:

```text
media >= 7 ?
    SIM → Aprovado(a)
    NÃO → Reprovado(a)
```

Também é possível aninhar ternários:

```javascript
var media = 6;
var resultado = '';

resultado = (media >= 7)
    ? 'Aprovado(a)'
    : (media >= 6)
        ? 'Recuperação'
        : 'Reprovado(a)';
```

> ⚠️ O ternário aninhado funciona, mas quando existem muitas condições, `if...else if...else` costuma ficar mais fácil de ler.

---

### Condicional de Escolha — `switch`

O `switch` é utilizado quando precisamos escolher entre **vários valores específicos**.

Neste exercício, o programa recebe um número de `1` a `7` e mostra o dia da semana correspondente.

#### Entrada do usuário

```javascript
var dia = 0;
var resposta = '';

dia = parseInt(prompt('Digite um número entre 1 e 7', ''));
```

#### `prompt()`

O `prompt()` abre uma caixa de diálogo no navegador e solicita uma informação ao usuário.

Por padrão, o valor recebido é uma `String`.

#### `parseInt()`

O `parseInt()` converte o valor recebido para número inteiro.

```javascript
parseInt('5'); // 5
```

> 💡 `prompt()` é um recurso do navegador e não está disponível diretamente em programas executados apenas pelo Node.js.

#### Estrutura do `switch`

```javascript
switch (dia) {
    case 1:
        resposta = 'Domingo';
        break;

    case 2:
        resposta = 'Segunda-Feira';
        break;

    case 3:
        resposta = 'Terça-Feira';
        break;

    case 4:
        resposta = 'Quarta-Feira';
        break;

    case 5:
        resposta = 'Quinta-Feira';
        break;

    case 6:
        resposta = 'Sexta-Feira';
        break;

    case 7:
        resposta = 'Sábado';
        break;

    default:
        resposta = 'Dia da semana não existe.';
}
```

| Palavra | Função |
|---|---|
| **`switch`** | Analisa o valor informado |
| **`case`** | Representa uma opção possível |
| **`break`** | Interrompe o `switch` após executar o caso |
| **`default`** | Executa quando nenhum `case` corresponde |

> ⚠️ Sem o `break`, o JavaScript pode continuar executando os próximos `case`.

#### Código completo

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Estrutura condicional escolha</title>
</head>
<body>

    <h1>Estrutura condicional escolha</h1>

    <p id="teste"></p>

    <script>
        var dia = 0;
        var resposta = '';

        dia = parseInt(prompt('Digite um número entre 1 e 7', ''));

        switch (dia) {
            case 1:
                resposta = 'Domingo';
                break;

            case 2:
                resposta = 'Segunda-Feira';
                break;

            case 3:
                resposta = 'Terça-Feira';
                break;

            case 4:
                resposta = 'Quarta-Feira';
                break;

            case 5:
                resposta = 'Quinta-Feira';
                break;

            case 6:
                resposta = 'Sexta-Feira';
                break;

            case 7:
                resposta = 'Sábado';
                break;

            default:
                resposta = 'Dia da semana não existe.';
        }

        document.getElementById('teste').innerHTML = resposta;
    </script>

</body>
</html>
```

---

### Comparando as Estruturas Condicionais

| Estrutura | Quando usar |
|---|---|
| **`if`** | Quando precisamos verificar uma condição |
| **`if...else`** | Quando existem dois caminhos |
| **`if...else if...else`** | Quando existem várias condições |
| **Ternário `? :`** | Para decisões simples e curtas |
| **`switch`** | Quando existem vários valores específicos |

---

### Fluxo Mental para Resolver Exercícios

```text
1. Quais são os dados?
        ↓
2. Quais são os tipos desses dados?
        ↓
3. Preciso fazer algum cálculo?
        ↓
4. Preciso comparar valores?
        ↓
5. Preciso tomar uma decisão?
        ↓
6. Tenho duas possibilidades ou várias?
        ↓
7. Escolho a estrutura adequada:
   if / else / else if / ternário / switch
        ↓
8. Exibo o resultado
```

---

### Referência Rápida — Operadores e Condicionais

| Conceito | Função |
|---|---|
| **`==`** | Compara valores com possível conversão de tipo |
| **`===`** | Compara valor e tipo |
| **`>`, `<`, `>=`, `<=`** | Fazem comparações |
| **`+`** | Soma números ou concatena valores |
| **`&&`** | Operador lógico E |
| **`||`** | Operador lógico OU |
| **`!`** | Inverte um valor lógico |
| **`if`** | Executa um bloco quando a condição é verdadeira |
| **`else`** | Executa outro bloco quando a condição é falsa |
| **`else if`** | Adiciona novas condições |
| **`? :`** | Operador ternário |
| **`switch`** | Escolhe entre vários valores específicos |
| **`case`** | Define uma opção dentro do `switch` |
| **`break`** | Interrompe a execução do `switch` |
| **`default`** | Executa quando nenhum `case` corresponde |
| **`prompt()`** | Solicita um valor ao usuário no navegador |
| **`parseInt()`** | Converte um valor para número inteiro |

---

### Resumo Relâmpago

1. **Operadores comparativos** comparam valores.
2. `==` compara valores com possível conversão de tipo, enquanto `===` compara **valor e tipo**.
3. O `+` pode realizar **adição** ou **concatenação**.
4. Em operações numéricas, `true` pode ser convertido para `1` e `false` para `0`.
5. `&&` significa **E**, `||` significa **OU** e `!` significa **NÃO**.
6. Valores podem se comportar como `truthy` ou `falsy`.
7. `if`, `else if` e `else` permitem criar decisões.
8. O ternário é uma forma curta de representar decisões simples.
9. `switch`, `case`, `break` e `default` permitem escolher uma ação entre vários valores possíveis.

---

## Laços de Repetição e Variáveis Acumuladoras

Nesta parte da aula foram estudados os **laços de repetição** e as **variáveis acumuladoras**.

Os laços permitem executar um bloco de código várias vezes, enquanto os acumuladores guardam e atualizam resultados durante essas repetições.

### Visão Geral

| Conceito | Função |
|---|---|
| **`for`** | Repetição com início, condição e incremento definidos |
| **`while`** | Repete enquanto a condição for verdadeira |
| **`do...while`** | Executa primeiro e verifica a condição depois |
| **Contador** | Controla quantas vezes o laço será executado |
| **Acumulador** | Guarda e atualiza um resultado |
| **`+=`** | Acrescenta um valor ao conteúdo existente |
| **`prompt()`** | Solicita uma entrada ao usuário |
| **`parseInt()`** | Converte para número inteiro |
| **`parseFloat()`** | Converte para número decimal |
| **`alert()`** | Exibe uma mensagem no navegador |

---

### O que é um Laço de Repetição?

Um **laço de repetição** permite executar o mesmo bloco de código várias vezes sem precisar escrever as mesmas instruções repetidamente.

Imagine que precisamos mostrar os números de `1` até `50`.

Sem um laço:

```javascript
document.write(1);
document.write(2);
document.write(3);
// ...
document.write(50);
```

Com um laço, definimos uma regra para que o JavaScript faça as repetições automaticamente.

```text
INÍCIO
  ↓
VERIFICA A CONDIÇÃO
  ↓
EXECUTA O CÓDIGO
  ↓
ALTERA O CONTADOR
  ↓
VOLTA PARA A CONDIÇÃO
```

---

### Laço `for`

O `for` é utilizado quando conseguimos definir claramente:

- onde a repetição começa;
- qual é a condição para continuar;
- como o contador será alterado.

Estrutura:

```javascript
for (inicio; condicao; incremento) {
    // código que será repetido
}
```

#### As três partes do `for`

```javascript
for (cont = 1; cont <= 10; cont++) {
```

| Parte | Código | Função |
|---|---|---|
| **Início** | `cont = 1` | Define o valor inicial |
| **Condição** | `cont <= 10` | Define até quando repetir |
| **Incremento** | `cont++` | Aumenta o contador em `1` |

O contador percorre:

```text
1 → 2 → 3 → ... → 10 → 11
```

Quando `cont` chegar a `11`:

```javascript
11 <= 10; // false
```

o laço termina.

---

### Exemplo — Tabuada utilizando `for`

Arquivo utilizado:

```text
laco-for.html
```

#### Estrutura inicial

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Laço de repetição FOR</title>
</head>
<body>

    <h1>Laço de repetição FOR</h1>

    <p id="tabuada"></p>

    <script>
    </script>

</body>
</html>
```

#### Código completo

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Laço de repetição FOR</title>
</head>
<body>

    <h1>Laço de repetição FOR</h1>

    <p id="tabuada"></p>

    <script>
        // Criando as variáveis
        var num = 5;       // Número da tabuada
        var cont = 1;      // Contador do loop
        var resposta = ''; // String que vai armazenar o resultado

        // Criando a tabuada
        for (cont = 1; cont <= 10; cont++) {
            resposta += num + ' x ' + cont + ' = ' + (num * cont) + '<br>';
        }

        // Mostrar o resultado da tabuada
        document.getElementById('tabuada').innerHTML = resposta;
    </script>

</body>
</html>
```

#### Gerando a tabuada

A linha principal é:

```javascript
resposta += num + ' x ' + cont + ' = ' + (num * cont) + '<br>';
```

Neste exemplo:

```text
num  → 5
cont → varia de 1 até 10
```

Resultado:

```text
5 x 1 = 5
5 x 2 = 10
5 x 3 = 15
...
5 x 10 = 50
```

A variável `resposta` vai acumulando todas as linhas.

---

### Operador `+=`

O operador `+=` adiciona um novo valor ao conteúdo que já existe na variável.

```javascript
resposta += 'novo conteúdo';
```

É equivalente a:

```javascript
resposta = resposta + 'novo conteúdo';
```

Exemplo:

```javascript
var texto = '';

texto += 'Olá';
texto += ' mundo';
```

Resultado:

```text
Olá mundo
```

> 💡 O `+=` pode acumular tanto números quanto textos, dependendo do tipo de valor utilizado.

---

### Exibindo o Resultado com `innerHTML`

Depois que o laço termina:

```javascript
document.getElementById('tabuada').innerHTML = resposta;
```

O JavaScript:

1. localiza o elemento com `id="tabuada"`;
2. acessa seu `innerHTML`;
3. coloca dentro dele todo o conteúdo armazenado em `resposta`.

Como `resposta` contém `<br>`, a tabuada aparece organizada em linhas.

---

### Laço `do...while`

O `do...while` possui uma característica importante:

> **O bloco é executado pelo menos uma vez.**

Estrutura:

```javascript
do {
    // código
} while (condicao);
```

Fluxo:

```text
EXECUTA O CÓDIGO
      ↓
ALTERA O CONTADOR
      ↓
VERIFICA A CONDIÇÃO
      ↓
verdadeira → repete
falsa      → encerra
```

#### Tabuada utilizando `do...while`

Arquivo utilizado:

```text
laco-do.html
```

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Laço de repetição DO</title>
</head>
<body>

    <h1>Laço de repetição DO</h1>

    <p id="tabuada"></p>

    <script>
        var num = 5;
        var cont = 1;
        var resposta = '';

        do {
            resposta += num + ' x ' + cont + ' = ' + (num * cont) + '<br>';
            cont++;
        } while (cont <= 10);

        document.getElementById('tabuada').innerHTML = resposta;
    </script>

</body>
</html>
```

---

### Diferença entre `for`, `while` e `do...while`

A principal diferença é **quando a condição é verificada**.

| Laço | Verifica a condição | Executa pelo menos uma vez? |
|---|---|---|
| **`for`** | Antes | ❌ Não |
| **`while`** | Antes | ❌ Não |
| **`do...while`** | Depois | ✅ Sim |

```text
FOR
→ verifica → executa → incrementa

WHILE
→ verifica → executa → incrementa

DO...WHILE
→ executa → incrementa → verifica
```

#### Exemplo com contador iniciando em `11`

Com `for`:

```javascript
var cont = 11;

for (cont; cont <= 10; cont++) {
    console.log('Executando: ' + cont);
}
```

A condição inicial já é falsa:

```javascript
11 <= 10; // false
```

Por isso, o bloco não executa nenhuma vez.

Com `do...while`:

```javascript
var cont = 11;

do {
    console.log('Executando: ' + cont);
    cont++;
} while (cont <= 10);
```

Resultado:

```text
Executando: 11
```

Depois:

```javascript
12 <= 10; // false
```

e o laço termina.

---

### Quando utilizar `do...while`?

O `do...while` é útil quando uma ação precisa acontecer **pelo menos uma vez**.

Exemplo:

```javascript
do {
    // pede uma informação
} while (informacaoInvalida);
```

A primeira solicitação acontece antes da verificação da condição.

---

### Laço `while`

O `while` significa **enquanto**.

Estrutura:

```javascript
while (condicao) {
    // código repetido
}
```

A condição é verificada **antes** da execução.

#### Tabuada utilizando `while`

Arquivo utilizado:

```text
laco-while.html
```

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Laço de repetição WHILE</title>
</head>
<body>

    <h1>Laço de repetição WHILE</h1>

    <p id="tabuada"></p>

    <script>
        var num = 5;
        var cont = 1;
        var resposta = '';

        while (cont <= 10) {
            resposta += num + ' x ' + cont + ' = ' + (num * cont) + '<br>';
            cont++;
        }

        document.getElementById('tabuada').innerHTML = resposta;
    </script>

</body>
</html>
```

#### Como funciona

```javascript
while (cont <= 10) {
```

significa:

> Enquanto `cont` for menor ou igual a `10`, execute o bloco.

Dentro do laço:

```javascript
cont++;
```

faz o contador avançar:

```text
1 → 2 → 3 → ... → 10 → 11
```

Ao chegar em `11`:

```javascript
11 <= 10; // false
```

o laço termina.

---

### Cuidado com o Loop Infinito

Um **loop infinito** acontece quando a condição nunca deixa de ser verdadeira.

Exemplo incorreto:

```javascript
var cont = 1;

while (cont <= 10) {
    console.log(cont);
}
```

Nesse caso, `cont` nunca muda.

```javascript
1 <= 10; // sempre true
```

Resultado: o laço continua executando indefinidamente.

Forma correta:

```javascript
var cont = 1;

while (cont <= 10) {
    console.log(cont);
    cont++;
}
```

> ⚠️ Sempre verifique se a variável utilizada na condição está sendo atualizada corretamente.

---

### Atividade 1 — Mostrar Números de 1 até 50 com `for`

Proposta:

> Fazer um algoritmo em JavaScript para exibir os números de `1` até `50` utilizando `for`.

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Atividade 1 - For</title>
</head>
<body>

    <h1>Atividade 1 - For</h1>

    <p id="repetir"></p>

    <script>
        var cont = 1;
        var num = '';

        for (cont = 1; cont <= 50; cont++) {
            num += cont + '<br>';
        }

        document.getElementById('repetir').innerHTML = num;
    </script>

</body>
</html>
```

Resultado:

```text
1
2
3
4
5
...
50
```

---

### Atividade 2 — Mostrar Números de 1 até 50 com `do...while`

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Atividade 2 - Do...while</title>
</head>
<body>

    <h1>Atividade 2 - Do...while</h1>

    <p id="repetir"></p>

    <script>
        var cont = 1;
        var num = '';

        do {
            num += cont + '<br>';
            cont++;
        } while (cont <= 50);

        document.getElementById('repetir').innerHTML = num;
    </script>

</body>
</html>
```

---

### Atividade 3 — Mostrar Números de 1 até 50 com `while`

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Atividade 3 - While</title>
</head>
<body>

    <h1>Atividade 3 - While</h1>

    <p id="repetir"></p>

    <script>
        var cont = 1;
        var num = '';

        while (cont <= 50) {
            num += cont + '<br>';
            cont++;
        }

        document.getElementById('repetir').innerHTML = num;
    </script>

</body>
</html>
```

---

### Variável Acumuladora

Uma **variável acumuladora** guarda e atualiza um resultado ao longo das repetições.

Exemplo:

```text
1 + 2 + 3 + 4 + 5
```

Começamos com:

```javascript
var total = 0;
```

Depois:

```text
total = 0 + 1 → 1
total = 1 + 2 → 3
total = 3 + 3 → 6
...
```

É como uma caixa que guarda o resultado anterior e recebe um novo valor a cada repetição.

---

### Contador x Acumulador

| Conceito | Função | Exemplo |
|---|---|---|
| **Contador** | Controla a quantidade de repetições | `cont++` |
| **Acumulador** | Guarda e atualiza um resultado | `total += numero` |

```text
CONTADOR
→ controla as repetições

ACUMULADOR
→ guarda o resultado acumulado
```

---

### Atividade — Somar 10 Números

Arquivo utilizado:

```text
acumuladora.html
```

#### Estrutura inicial

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Variável acumuladora</title>
</head>
<body>

    <h1>Variável acumuladora</h1>

    <p id="teste">A soma de todos os números é: </p>

    <script>
    </script>

</body>
</html>
```

#### Código completo

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Variável acumuladora</title>
</head>
<body>

    <h1>Variável acumuladora</h1>

    <p id="teste">A soma de todos os números é: </p>

    <script>
        var cont = 1;
        var total = 0;
        var numero = 0;

        alert('Digite 10 números aleatórios');

        for (cont = 1; cont <= 10; cont++) {
            numero = parseInt(
                prompt('Digite o ' + cont + 'º número', '')
            );

            total = total + numero;
        }

        document.getElementById('teste').innerHTML += total;
    </script>

</body>
</html>
```

#### Entendendo as variáveis

| Variável | Função |
|---|---|
| **`cont`** | Controla o número da repetição |
| **`total`** | Acumula a soma |
| **`numero`** | Guarda o valor digitado na repetição atual |

Exemplo:

```text
numero = 10
total  = 25
```

`numero` representa apenas o valor atual.

`total` representa tudo que já foi acumulado.

#### `alert()`

```javascript
alert('Digite 10 números aleatórios');
```

Exibe uma mensagem para orientar o usuário.

#### `prompt()`

```javascript
prompt('Digite o ' + cont + 'º número', '');
```

A mensagem muda a cada repetição:

```text
Digite o 1º número
Digite o 2º número
Digite o 3º número
...
Digite o 10º número
```

#### `parseInt()`

O valor recebido pelo `prompt()` é uma `String`.

```javascript
parseInt('25'); // 25
```

O `parseInt()` converte o texto para número inteiro.

#### Acumulando a soma

A linha principal é:

```javascript
total = total + numero;
```

Também pode ser escrita como:

```javascript
total += numero;
```

Exemplo:

```text
total = 0

usuário digita 10
total = 0 + 10
total = 10

usuário digita 20
total = 10 + 20
total = 30

usuário digita 5
total = 30 + 5
total = 35
```

#### Exibindo o resultado

```javascript
document.getElementById('teste').innerHTML += total;
```

O `+=` mantém o texto existente e acrescenta o valor final.

---

### Segundo Exercício — Total de Vendas

O programa deve:

1. perguntar quantas vendas foram feitas;
2. pedir o valor de cada venda;
3. somar todas as vendas;
4. mostrar o total.

#### Código completo

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Variável acumuladora</title>
</head>
<body>

    <h1>Variável acumuladora</h1>

    <p id="teste">O total de vendas foi: </p>

    <script>
        var cont = 1;
        var total = 0;
        var venda = 0;
        var fim = 0;

        fim = parseInt(
            prompt('Digite a quantidade de vendas', '')
        );

        for (cont = 1; cont <= fim; cont++) {
            venda = parseFloat(
                prompt('Digite o valor da ' + cont + 'ª venda', '')
            );

            total = total + venda;
        }

        document.getElementById('teste').innerHTML += total;
    </script>

</body>
</html>
```

#### Função de cada variável

| Variável | Função |
|---|---|
| **`cont`** | Controla as repetições |
| **`total`** | Acumula os valores das vendas |
| **`venda`** | Guarda o valor da venda atual |
| **`fim`** | Guarda a quantidade de vendas |

#### Quantidade de vendas

```javascript
fim = parseInt(
    prompt('Digite a quantidade de vendas', '')
);
```

Se o usuário informar:

```text
3
```

o `for` será executado três vezes.

#### Valor de cada venda

```javascript
venda = parseFloat(
    prompt('Digite o valor da ' + cont + 'ª venda', '')
);
```

Foi utilizado `parseFloat()` porque uma venda pode possuir casas decimais.

Exemplo:

```text
25.50
10.75
8.90
```

#### `parseInt()` x `parseFloat()`

| Função | Uso |
|---|---|
| **`parseInt()`** | Números inteiros |
| **`parseFloat()`** | Números com casas decimais |

```javascript
parseInt('25');      // 25
parseFloat('25.50'); // 25.5
```

#### Acumulando as vendas

Suponha:

```text
Quantidade de vendas: 3

Venda 1: 10.50
Venda 2: 20.00
Venda 3: 5.50
```

O acumulador fará:

```text
total = 0
total = 0 + 10.50  → 10.50
total = 10.50 + 20 → 30.50
total = 30.50 + 5.50 → 36.00
```

Resultado:

```text
O total de vendas foi: 36
```

---

### Estrutura Geral de um Acumulador

Um padrão muito comum é:

```javascript
var total = 0;

for (...) {
    total = total + valor;
}
```

Forma reduzida:

```javascript
var total = 0;

for (...) {
    total += valor;
}
```

As duas formas representam a mesma ideia.

---

### Padrão Mental para Exercícios com Repetição

Ao resolver um exercício, procure responder:

```text
1. O que controla a repetição?
   → contador

2. Até quando repetir?
   → condição

3. O que será feito em cada repetição?
   → ação

4. Preciso guardar algum resultado?
   → acumulador
```

Exemplo:

```javascript
var cont = 1;
var total = 0;

for (cont = 1; cont <= 10; cont++) {
    total += numero;
}
```

```text
cont
↓
controla quantas vezes o código executa

total
↓
guarda o resultado acumulado
```

---

### Referência Rápida — Laços e Acumuladores

| Conceito | Função |
|---|---|
| **`for`** | Repete com início, condição e incremento definidos |
| **`while`** | Repete enquanto uma condição for verdadeira |
| **`do...while`** | Executa primeiro e verifica depois |
| **`cont++`** | Incrementa o contador em `1` |
| **`+=`** | Acrescenta ao valor existente |
| **Contador** | Controla as repetições |
| **Acumulador** | Guarda e atualiza o resultado |
| **`prompt()`** | Solicita um valor ao usuário |
| **`alert()`** | Exibe uma mensagem |
| **`parseInt()`** | Converte para número inteiro |
| **`parseFloat()`** | Converte para número decimal |
| **`innerHTML`** | Insere ou altera conteúdo HTML |

---

### Resumo Relâmpago

1. **Laços de repetição** executam um bloco de código várias vezes.
2. `for` reúne início, condição e incremento na mesma estrutura.
3. `while` verifica a condição antes de executar.
4. `do...while` executa primeiro e verifica depois.
5. Por isso, `do...while` executa pelo menos uma vez.
6. Um **contador** controla quantas vezes o laço será executado.
7. Um **acumulador** guarda e atualiza um resultado.
8. `+=` pode acumular valores ou textos.
9. `parseInt()` converte para número inteiro.
10. `parseFloat()` permite valores com casas decimais.
11. O padrão **contador + condição + acumulador** é uma base importante para exercícios de repetição.

---

## Vetores (Arrays) — Manipulação, Iteração e Métodos Principais

Os **Vetores (Arrays)** permitem armazenar vários valores dentro de uma única variável.

Nesta aula foram estudados a criação de Arrays, acesso por índice, propriedade `.length`, percurso com `for` e os métodos `.concat()`, `.unshift()` e `.push()`.

### Visão Geral

| Conceito | Explicação |
|---|---|
| **Array / Vetor** | Estrutura que armazena vários valores em uma única variável |
| **Elemento** | Cada valor armazenado dentro do Array |
| **Índice** | Posição de um elemento dentro do Array |
| **`.length`** | Quantidade total de elementos |
| **Primeiro índice** | Sempre começa em `0` |
| **Último índice** | Sempre será `array.length - 1` |

> 💡 Arrays são muito utilizados em sistemas reais para armazenar listas de produtos, usuários, mensagens, cores, números e diversos outros conjuntos de dados.

---

### Entendendo o Conceito

Pense em um Array como uma **caixa organizadora com várias divisórias numeradas**.

```text
Vetor 'cores'

Índice:    [ 0 ]       [ 1 ]       [ 2 ]       [ 3 ]
         ┌───────────┬───────────┬───────────┬───────────┐
Valor:   │ 'Verde'   │ 'Amarelo' │ 'Azul'    │ 'Branco'  │
         └───────────┴───────────┴───────────┴───────────┘
```

Nesse exemplo:

| Parte | Significado |
|---|---|
| **Nome do vetor** | `cores` |
| **Elementos** | `'Verde'`, `'Amarelo'`, `'Azul'`, `'Branco'` |
| **Índices** | `0`, `1`, `2`, `3` |
| **Tamanho** | `4` elementos |

> ⚠️ **Importante:** no JavaScript, o índice de um Array sempre começa em `0`.

#### Analogia do cotidiano

Imagine um **porta-comprimidos semanal**:

- a caixa inteira representa o **Array**;
- cada gaveta representa uma **posição**;
- a primeira gaveta possui índice `0`;
- a segunda possui índice `1`;
- a terceira possui índice `2`.

Por isso, mesmo sendo o terceiro item, ele está no **índice `2`**.

---

### Formas de Criar um Array

Existem duas formas estudadas para criar um Array.

#### Sintaxe literal `[]`

É a forma mais simples e recomendada.

```javascript
let cores = ['Verde', 'Amarelo', 'Azul'];
```

#### Construtor `new Array()`

Também é possível utilizar o construtor `Array`.

```javascript
let cores = new Array('Verde', 'Amarelo', 'Azul');
```

| Forma | Exemplo | Recomendação |
|---|---|---|
| **Literal `[]`** | `let a = [1, 2, 3];` | ✅ Recomendada |
| **`new Array()`** | `let a = new Array(1, 2, 3);` | ⚠️ Usar com atenção |

> 💡 A sintaxe literal `[]` é mais simples e evita ambiguidades como `new Array(5)`, que cria um Array com **5 posições vazias**, e não um Array contendo o número `5`.

---

### Acessando Elementos pelo Índice

Para acessar um elemento específico, usamos o nome do Array seguido do índice entre colchetes.

```javascript
let cores = ['Verde', 'Amarelo', 'Azul', 'Branco'];

cores[0]; // Verde
cores[1]; // Amarelo
cores[2]; // Azul
cores[3]; // Branco
```

#### Primeiro elemento

O primeiro elemento sempre está no índice `0`.

```javascript
cores[0];
```

#### Propriedade `.length`

A propriedade `.length` informa a **quantidade total de elementos** do Array.

```javascript
cores.length;
```

Resultado:

```text
4
```

#### Último elemento

Como os índices começam em `0`, o último elemento está sempre em:

```javascript
cores[cores.length - 1];
```

Se `cores.length` for `4`:

```text
4 - 1 = 3
```

Portanto:

```javascript
cores[3]; // Branco
```

---

### Métodos Principais de Manipulação

#### `.concat()` — Unindo Arrays

O método `.concat()` une dois ou mais Arrays e retorna um **novo Array**.

```javascript
let vetor1 = [1, 2, 3];
let vetor2 = [4, 5, 6];

let resultado = vetor1.concat(vetor2);
```

> 💡 O `.concat()` **não altera os Arrays originais**.

#### `.unshift()` — Adicionando no Início

O método `.unshift()` adiciona um ou mais elementos no **início** do Array.

```javascript
let vetor = [2, 3, 4];

vetor.unshift(0, 1);
```

Resultado:

```text
0, 1, 2, 3, 4
```

Como os novos valores entram no início, os índices antigos são deslocados para a direita.

#### `.push()` — Adicionando no Final

O método `.push()` adiciona um ou mais elementos no **final** do Array.

```javascript
let vetor = [1, 2, 3];

vetor.push(4, 5);
```

Resultado:

```text
1, 2, 3, 4, 5
```

#### Comparativo dos métodos

| Método | O que faz | Altera o Array original? | Retorno |
|---|---|---|---|
| **`.concat()`** | Une Arrays | ❌ Não | Novo Array |
| **`.unshift()`** | Adiciona no início | ✅ Sim | Novo `.length` |
| **`.push()`** | Adiciona no final | ✅ Sim | Novo `.length` |

---

### Exemplos Práticos

#### Exemplo 1 — Declaração e Acesso por Índice

Demonstra as duas formas de declaração e o acesso a posições específicas.

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Exemplo de Vetor - Declaração e Acesso</title>
</head>
<body>

    <h1>Exemplo de Vetor</h1>

    <p id="teste1">Conteúdo do vetor 1: </p>
    <p id="teste2">Conteúdo do vetor 2: </p>
    <p id="teste3">Segunda posição do vetor 1 (índice 1): </p>
    <p id="teste4">Terceira posição do vetor 2 (índice 2): </p>

    <script>
        // Criando vetor com a sintaxe literal
        let cores1 = ['Verde', 'Amarelo', 'Azul', 'Branco'];

        // Criando vetor com o construtor new Array()
        let cores2 = new Array('Laranja', 'Vermelho', 'Preto', 'Cinza');

        // Exibindo todo o conteúdo dos vetores
        document.getElementById('teste1').innerHTML += cores1;
        document.getElementById('teste2').innerHTML += cores2;

        // Acessando posições específicas
        document.getElementById('teste3').innerHTML += cores1[1];
        document.getElementById('teste4').innerHTML += cores2[2];
    </script>

</body>
</html>
```

**Resultados principais:**

```text
cores1[1] → Amarelo
cores2[2] → Preto
```

---

#### Exemplo 2 — `.length`, Primeiro e Último Elemento

Este exemplo utiliza `.length` para descobrir o tamanho do Array e acessar seus limites.

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Exemplo de Vetor - Propriedade Length</title>
</head>
<body>

    <h1>Exemplo de Vetor - Propriedades</h1>

    <p id="teste1">Quantidade de itens do vetor: </p>
    <p id="teste2">Primeiro item do vetor: </p>
    <p id="teste3">Último item do vetor: </p>

    <script>
        let cores = ['Verde', 'Amarelo', 'Azul', 'Branco'];

        // Quantidade total de elementos
        document.getElementById('teste1').innerHTML += cores.length;

        // Primeiro elemento
        document.getElementById('teste2').innerHTML += cores[0];

        // Último elemento
        document.getElementById('teste3').innerHTML += cores[cores.length - 1];
    </script>

</body>
</html>
```

| Expressão | Resultado |
|---|---|
| `cores.length` | `4` |
| `cores[0]` | `Verde` |
| `cores[cores.length - 1]` | `Branco` |

---

#### Exemplo 3 — Percorrendo um Array com `for`

O laço `for` pode percorrer todas as posições de um Array.

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Exemplo de Vetor - Iteração com For</title>
</head>
<body>

    <h1>Lista Dinâmica de Cores</h1>

    <div id="teste"></div>

    <script>
        let cores = ['Verde', 'Amarelo', 'Azul', 'Branco'];
        let fim = cores.length;
        let resultado = '<ul>';

        for (let cont = 0; cont < fim; cont++) {
            resultado += '<li>' + cores[cont] + '</li>';
        }

        resultado += '</ul>';

        document.getElementById('teste').innerHTML = resultado;
    </script>

</body>
</html>
```

A parte principal é:

```javascript
for (let cont = 0; cont < fim; cont++) {
    resultado += '<li>' + cores[cont] + '</li>';
}
```

| Parte | Função |
|---|---|
| **`let cont = 0`** | Começa no primeiro índice |
| **`cont < fim`** | Continua enquanto existir uma posição válida |
| **`cont++`** | Avança para o próximo índice |
| **`cores[cont]`** | Acessa o elemento da posição atual |

> ⚠️ Ao percorrer um Array usando `.length`, normalmente utilizamos **`<` e não `<=`**, pois o último índice é `length - 1`.

---

#### Exemplo 4 — Unindo Arrays com `.concat()`

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Exemplo de Vetor - Método Concat</title>
</head>
<body>

    <h1>Unindo Vetores com concat()</h1>

    <p id="teste"></p>

    <script>
        let vetor1 = [1, 2, 3];
        let vetor2 = [4, 5, 6];
        let vetor3 = [7, 8, 9];

        // Cria um novo Array
        let resultado = vetor1.concat(vetor2, vetor3);

        document.getElementById('teste').innerHTML = resultado;
    </script>

</body>
</html>
```

Resultado:

```text
1,2,3,4,5,6,7,8,9
```

Os Arrays `vetor1`, `vetor2` e `vetor3` continuam intactos.

---

#### Exemplo 5 — Adicionando Elementos no Início com `.unshift()`

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Exemplo de Vetor - Método Unshift</title>
</head>
<body>

    <h1>Adicionando Elementos no Início (unshift)</h1>

    <p id="teste1">Vetor original: </p>
    <p id="teste2">Vetor após unshift: </p>

    <script>
        let vetor = [2, 3, 4, 5, 6];

        document.getElementById('teste1').innerHTML += vetor;

        // Adiciona 0 e 1 no início
        vetor.unshift(0, 1);

        document.getElementById('teste2').innerHTML += vetor;
    </script>

</body>
</html>
```

```text
Antes  → 2,3,4,5,6
Depois → 0,1,2,3,4,5,6
```

---

#### Exemplo 6 — Adicionando Elementos no Final com `.push()`

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Exemplo de Vetor - Método Push</title>
</head>
<body>

    <h1>Adicionando Elementos no Final (push)</h1>

    <p id="teste1">Vetor original: </p>
    <p id="teste2">Vetor após push: </p>

    <script>
        let vetor = [1, 2, 3, 4, 5];

        document.getElementById('teste1').innerHTML += vetor;

        // Adiciona 6 e 7 no final
        vetor.push(6, 7);

        document.getElementById('teste2').innerHTML += vetor;
    </script>

</body>
</html>
```

```text
Antes  → 1,2,3,4,5
Depois → 1,2,3,4,5,6,7
```

---

#### Exemplo 7 — Atividade Prática: Times de Futebol

Este exercício combina `.unshift()` e `.push()`.

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Atividade Prática - Manipulação de Times</title>
</head>
<body>

    <h1>Atividade Prática - Vetores (unshift e push)</h1>

    <p id="timesi">Times iniciais: </p>
    <p id="timec">Times após inserção no começo: </p>
    <p id="timef">Times após inserção no final: </p>

    <script>
        // Vetor inicial com 4 times
        let times = ['Corinthians', 'Palmeiras', 'Grêmio', 'Vasco'];
        document.getElementById('timesi').innerHTML += times.join(', ');

        // Inserindo 2 times no início
        times.unshift('Flamengo', 'Ceará');
        document.getElementById('timec').innerHTML += times.join(', ');

        // Inserindo 2 times no final
        times.push('Fortaleza', 'Internacional');
        document.getElementById('timef').innerHTML += times.join(', ');
    </script>

</body>
</html>
```

O método `.join(', ')` foi utilizado apenas para deixar a exibição dos nomes mais organizada:

```text
Corinthians, Palmeiras, Grêmio, Vasco
```

---

### Entendendo os Pontos Principais

#### Último elemento — `cores[cores.length - 1]`

Suponha:

```javascript
let cores = ['Verde', 'Amarelo', 'Azul', 'Branco'];
```

O Array possui `4` elementos:

```javascript
cores.length; // 4
```

Mas os índices válidos são:

```text
0, 1, 2, 3
```

Por isso:

```javascript
cores[cores.length - 1];
```

é equivalente a:

```javascript
cores[4 - 1];
cores[3];
```

Resultado:

```text
Branco
```

Se tentarmos acessar:

```javascript
cores[4];
```

o resultado será:

```text
undefined
```

porque o índice `4` não existe nesse Array.

---

#### Percorrendo o Array com `for`

```javascript
for (let cont = 0; cont < fim; cont++) {
    resultado += '<li>' + cores[cont] + '</li>';
}
```

**Como funciona:**

1. `let cont = 0` → começa no primeiro índice;
2. `cont < fim` → verifica se ainda existe uma posição válida;
3. `cores[cont]` → acessa o elemento atual;
4. `cont++` → passa para o próximo índice.

Se `fim = 4`, o contador percorre:

```text
0 → 1 → 2 → 3
```

Quando chegar em `4`:

```javascript
4 < 4 // false
```

o laço termina.

---

#### `.concat()` x `.unshift()` x `.push()`

```javascript
let novo = v1.concat(v2);
```

Cria um **novo Array** e mantém `v1` e `v2` intactos.

```javascript
v1.unshift('X');
```

Adiciona `'X'` no **índice `0`** e desloca os outros elementos.

```javascript
v1.push('Y');
```

Adiciona `'Y'` **após o último elemento**.

---

### Passo a Passo — Criando uma Lista HTML a partir de um Array

#### 1. Criar o Array

```javascript
let produtos = ['Arroz', 'Feijão', 'Batata'];
```

#### 2. Criar a variável acumuladora de HTML

```javascript
let html = '<ul>';
```

#### 3. Descobrir o tamanho do Array

```javascript
let total = produtos.length;
```

#### 4. Percorrer os elementos

```javascript
for (let index = 0; index < total; index++) {
    html += '<li>' + produtos[index] + '</li>';
}
```

#### 5. Fechar a lista

```javascript
html += '</ul>';
```

#### 6. Exibir no HTML

```javascript
document.getElementById('id').innerHTML = html;
```

Fluxo completo:

```text
ARRAY
  ↓
.length
  ↓
for
  ↓
acessa array[index]
  ↓
monta <li>
  ↓
innerHTML
  ↓
lista exibida na página
```

---

### Erros Comuns e Cuidados

#### 1. Usar `array[array.length]` para acessar o último elemento

**Incorreto:**

```javascript
let ultimo = cores[cores.length];
```

Resultado:

```text
undefined
```

**Motivo:** se o Array possui `4` elementos, os índices válidos são `0`, `1`, `2` e `3`.

**Correto:**

```javascript
let ultimo = cores[cores.length - 1];
```

---

#### 2. Acreditar que `.concat()` altera o Array original

**Incorreto:**

```javascript
let v1 = [1, 2];
let v2 = [3, 4];

v1.concat(v2);

console.log(v1); // [1, 2]
```

O Array `v1` continua igual.

**Correto:**

```javascript
let resultado = v1.concat(v2);
```

O retorno precisa ser armazenado em uma variável.

---

#### 3. Usar `<=` no `for` com `.length`

**Incorreto:**

```javascript
for (let i = 0; i <= cores.length; i++) {
    // ...
}
```

Esse laço executa uma vez além do último índice válido e pode gerar:

```html
<li>undefined</li>
```

**Correto:**

```javascript
for (let i = 0; i < cores.length; i++) {
    // ...
}
```

Outra possibilidade:

```javascript
for (let i = 0; i <= cores.length - 1; i++) {
    // ...
}
```

> 💡 A forma `i < cores.length` é mais simples e comum.

---

### Observações e Correções Técnicas das Anotações

Durante a organização das anotações, foram mantidos os exemplos originais e ajustados alguns detalhes técnicos e de escrita.

| Ajuste | Explicação |
|---|---|
| **Nome do time** | A grafia `Corinthias` foi corrigida para `Corinthians` |
| **Nomes de variáveis** | Variáveis que estavam coladas no rascunho foram separadas corretamente |
| **`.join(', ')`** | Utilizado para mostrar os elementos com espaço após a vírgula |
| **`new Array()`** | A explicação foi ajustada para mostrar o comportamento de `new Array(5)` |
| **`let` / `const`** | As declarações foram organizadas usando a sintaxe moderna mostrada nas anotações |

#### `new Array(5)`

```javascript
let exemplo = new Array(5);
```

Esse código cria um Array com **5 posições vazias**.

Ele não cria:

```javascript
[5]
```

---

### Aprofundamento e Boas Práticas

#### Método `.at()` — Índices Negativos

No JavaScript moderno, `.at()` permite acessar elementos usando índices negativos.

```javascript
let cores = ['Verde', 'Amarelo', 'Azul', 'Branco'];

console.log(cores.at(-1)); // Branco
console.log(cores.at(-2)); // Azul
```

| Expressão | Resultado |
|---|---|
| `cores.at(-1)` | Último elemento |
| `cores.at(-2)` | Penúltimo elemento |

Assim, o último elemento também pode ser acessado com:

```javascript
cores.at(-1);
```

em vez de:

```javascript
cores[cores.length - 1];
```

---

#### Operador Spread `...`

O **Spread Operator** desempacota os elementos de um Array.

```javascript
let v1 = [1, 2, 3];
let v2 = [4, 5, 6];

let juncao = [...v1, ...v2];
```

Resultado:

```text
1, 2, 3, 4, 5, 6
```

Também pode ser utilizado para adicionar elementos:

```javascript
let novoInicio = ['Zero', ...v1];
```

Resultado:

```text
Zero, 1, 2, 3
```

O Spread pode ser utilizado como alternativa moderna em algumas situações envolvendo `.concat()` e manipulação de Arrays.

---

### Referência Rápida — Arrays

| Conceito / Método | Função |
|---|---|
| **`[]`** | Cria um Array usando sintaxe literal |
| **Índice** | Identifica a posição de um elemento |
| **`array[0]`** | Acessa o primeiro elemento |
| **`.length`** | Retorna a quantidade de elementos |
| **`array[array.length - 1]`** | Acessa o último elemento |
| **`.at(-1)`** | Acessa o último elemento com índice negativo |
| **`.concat()`** | Une Arrays e retorna um novo |
| **`.unshift()`** | Adiciona elementos no início |
| **`.push()`** | Adiciona elementos no final |
| **`.join(', ')`** | Junta os elementos em uma String |
| **`for`** | Percorre os índices do Array |
| **`...`** | Spread Operator — expande os elementos |

---

### Resumo Relâmpago

1. **Arrays** armazenam vários valores em uma única variável.
2. A sintaxe literal `[]` é a forma mais simples de criar um Array.
3. Os índices começam sempre em `0`.
4. `.length` retorna a quantidade total de elementos.
5. O último elemento pode ser acessado com `array[array.length - 1]`.
6. Ao percorrer um Array com `for`, normalmente usamos `indice < array.length`.
7. `.concat()` une Arrays sem alterar os originais.
8. `.unshift()` adiciona elementos no início.
9. `.push()` adiciona elementos no final.
10. `.join(', ')` melhora a exibição dos elementos em formato de texto.
11. `.at(-1)` permite acessar o último elemento de forma direta.
12. O Spread Operator `...` pode ser utilizado para expandir e unir Arrays.

---

### Guia Rápido de Memorização

```javascript
// Criar Array
let lista = ['A', 'B', 'C'];

// Primeiro elemento
lista[0];

// Último elemento
lista[lista.length - 1];

// Último elemento com .at()
lista.at(-1);

// Tamanho
lista.length;

// Adicionar no início
lista.unshift('Item');

// Adicionar no final
lista.push('Item');

// Unir Arrays
let novo = array1.concat(array2);

// Percorrer Array
for (let i = 0; i < lista.length; i++) {
    console.log(lista[i]);
}
```

```text
ARRAY
├── índice começa em 0
├── .length → quantidade de elementos
├── .concat() → une Arrays
├── .unshift() → adiciona no início
├── .push() → adiciona no final
└── for → percorre os elementos
```

---

---


## Controle de Fluxo (`break` / `continue`), Funções e Modularização

Nesta aula foram estudados três pontos importantes da lógica e da organização de código em JavaScript:

- **controle de fluxo em laços**, utilizando `break` e `continue`;
- **funções**, com e sem parâmetros;
- **modularização**, separando o JavaScript da estrutura HTML em arquivos externos `.js`.

A ideia principal é aprender a controlar melhor as repetições, evitar código duplicado e organizar o projeto de forma mais clara.

> 💡 **DRY — Don't Repeat Yourself:** funções ajudam a evitar a repetição desnecessária do mesmo código.

---

### Visão Geral

| Conceito | Função |
|---|---|
| **`break`** | Interrompe e encerra um laço imediatamente |
| **`continue`** | Pula apenas a iteração atual e segue para a próxima |
| **Função** | Bloco de código reutilizável criado para executar uma tarefa |
| **Parâmetro** | Variável utilizada pela função para receber um dado |
| **Argumento** | Valor enviado no momento em que a função é chamada |
| **`return`** | Devolve um resultado e encerra a execução da função |
| **Modularização** | Separação do HTML e do JavaScript em arquivos distintos |
| **Arquivo `.js`** | Arquivo externo que contém somente código JavaScript |
| **`src`** | Indica o caminho do arquivo JavaScript que será carregado pelo HTML |

---

### Controle de Fluxo em Laços

Normalmente, um laço `for` ou `while` executa todas as suas repetições até que a condição de parada deixe de ser verdadeira.

Durante a execução, porém, podemos precisar alterar esse comportamento.

Para isso foram estudados:

```text
break
continue
```

---

### `break` — Interrompendo o Laço

O comando `break` funciona como uma interrupção imediata do laço.

```javascript
for (let cont = 0; cont <= 10; cont++) {

    if (cont === 8) {
        break;
    }
}
```

Neste exemplo, o laço poderia percorrer os valores de `0` até `10`, mas será encerrado quando `cont` chegar a `8`.

```text
0 → 1 → 2 → 3 → 4 → 5 → 6 → 7 → break
```

Fluxo:

```text
início do laço
      ↓
cont === 8 ?
   ├── não → continua normalmente
   └── sim → break
                ↓
          encerra o laço
```

> ⚠️ Quando `break` é executado, o laço termina completamente. As próximas iterações não acontecem.

---

### `continue` — Pulando uma Iteração

O `continue` não encerra o laço inteiro.

Ele apenas ignora o restante da **iteração atual** e passa para a próxima.

```javascript
for (let cont = 0; cont <= 10; cont++) {

    if (cont === 8) {
        continue;
    }
}
```

Nesse caso, o valor `8` é ignorado, mas o laço continua para `9` e `10`.

```text
0 → 1 → 2 → 3 → 4 → 5 → 6 → 7 → pula o 8 → 9 → 10
```

Fluxo:

```text
início do laço
      ↓
cont === 8 ?
   ├── não → executa normalmente
   └── sim → continue
                 ↓
          pula esta volta
                 ↓
          próxima iteração
```

---

### `break` vs `continue`

| Característica | `break` | `continue` |
|---|---|---|
| **Ação** | Encerra o laço completamente | Pula somente a iteração atual |
| **O laço continua?** | ❌ Não | ✅ Sim |
| **Próxima execução** | Primeira linha após o laço | Próxima repetição |
| **Uso comum** | Parar uma busca quando algo é encontrado | Ignorar um valor e continuar o processamento |

Uma forma simples de lembrar:

```text
break
↓
PARA o laço

continue
↓
PULA apenas uma volta
```

---

### Exemplo 1 — Interrompendo o Laço com `break`

Arquivo:

```text
break.html
```

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Controle de Fluxo - break</title>
</head>
<body>

    <h1>Controle de Fluxo - break</h1>

    <p id="teste"></p>

    <script>
        let resposta = '';

        for (let cont = 0; cont <= 10; cont++) {

            // Quando a variável atinge 8,
            // o laço é encerrado imediatamente
            if (cont === 8) {
                break;
            }

            resposta += 'Valor da variável é: ' + cont + '<br/>';
        }

        // Exibe os valores de 0 até 7
        document.getElementById('teste').innerHTML = resposta;
    </script>

</body>
</html>
```

#### Desmontando o funcionamento

1. O `for` inicia com `cont = 0`.
2. A cada repetição, a condição `cont <= 10` é verificada.
3. O programa verifica:

```javascript
if (cont === 8)
```

4. Enquanto `cont` for diferente de `8`, a linha abaixo é executada:

```javascript
resposta += 'Valor da variável é: ' + cont + '<br/>';
```

5. Quando `cont` chega a `8`, o `if` resulta em `true`.
6. O `break` é executado.
7. O laço é encerrado antes que o número `8` seja acrescentado em `resposta`.

Resultado:

```text
Valor da variável é: 0
Valor da variável é: 1
Valor da variável é: 2
Valor da variável é: 3
Valor da variável é: 4
Valor da variável é: 5
Valor da variável é: 6
Valor da variável é: 7
```

---

### Exemplo 2 — Pulando uma Iteração com `continue`

Arquivo:

```text
continue.html
```

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Controle de Fluxo - continue</title>
</head>
<body>

    <h1>Controle de Fluxo - continue</h1>

    <p id="teste"></p>

    <script>
        let resposta = '';

        for (let cont = 0; cont <= 10; cont++) {

            // Quando cont é 8,
            // esta iteração é ignorada
            if (cont === 8) {
                continue;
            }

            resposta += 'Valor da variável é: ' + cont + '<br/>';
        }

        // Exibe todos os valores, exceto o 8
        document.getElementById('teste').innerHTML = resposta;
    </script>

</body>
</html>
```

Quando `cont` chega a `8`, o `continue` faz o programa pular esta linha:

```javascript
resposta += 'Valor da variável é: ' + cont + '<br/>';
```

Depois, o laço segue normalmente.

Resultado:

```text
0
1
2
3
4
5
6
7
9
10
```

---

## Funções em JavaScript

Uma **função** é um bloco de código reutilizável criado para executar uma tarefa específica.

Uma função pode:

- receber informações;
- processar essas informações;
- executar uma tarefa;
- devolver um resultado.

### O conceito de função

Uma forma simples de imaginar uma função é como uma máquina:

```text
ENTRADAS / PARÂMETROS
         ↓
┌─────────────────────────┐
│         FUNÇÃO          │
│                         │
│   processa a lógica     │
│                         │
└─────────────────────────┘
         ↓
     SAÍDA / RETURN
```

### Analogia do Micro-ondas

Imagine um micro-ondas:

| Elemento | Na programação |
|---|---|
| **Micro-ondas** | Função |
| **Prato e tempo** | Parâmetros |
| **Processo de aquecimento** | Corpo da função |
| **Resultado final** | `return` |

Também existem funções que não precisam receber informações externas.

Um botão de **Pipoca**, por exemplo, já pode ter um comportamento previamente definido.

Isso pode ser comparado a uma **função sem parâmetros**.

---

## Anatomia de uma Função

Estrutura básica:

```javascript
function nomeDaFuncao(parametro1, parametro2) {

    let resultado = parametro1 + parametro2;

    return resultado;
}
```

| Parte | Significado |
|---|---|
| **`function`** | Palavra-chave utilizada para declarar uma função |
| **`nomeDaFuncao`** | Nome utilizado para identificar e chamar a função |
| **Parâmetros** | Variáveis que recebem os dados enviados para a função |
| **Corpo da função** | Instruções executadas pela função |
| **`return`** | Devolve um resultado para quem chamou a função |

### `function`

```javascript
function
```

É a palavra-chave utilizada para declarar uma função.

### Nome da função

O nome deve representar claramente o que a função executa.

Exemplos:

```text
Soma
CalcularMedia
mostraTexto
```

### Parâmetros

```javascript
function Soma(a, b) {
```

Nesse exemplo:

```text
a
b
```

são parâmetros.

Eles funcionam como variáveis locais que recebem os valores enviados para a função.

### `return`

```javascript
return a + b;
```

O `return`:

1. produz o resultado;
2. devolve esse resultado;
3. encerra a execução da função.

Exemplo:

```javascript
function Soma(a, b) {
    return a + b;
}

Soma(10, 20);
```

Dentro da função:

```text
a = 10
b = 20
```

Resultado:

```text
30
```

> 💡 Se uma função não possuir `return`, ela ainda pode executar suas instruções, mas o valor retornado será `undefined`.

---

## Parâmetros vs Argumentos

Os conceitos são relacionados, mas possuem funções diferentes.

```javascript
function Soma(a, b) {
    return a + b;
}

Soma(num1, num2);
```

| Conceito | Exemplo | O que representa |
|---|---|---|
| **Parâmetros** | `a`, `b` | Variáveis declaradas na definição da função |
| **Argumentos** | `num1`, `num2` | Valores enviados quando a função é chamada |

Fluxo:

```text
num1 ─────► a
num2 ─────► b
```

---

### Exemplo 3 — Função sem Parâmetros Disparada por Botão

Arquivo:

```text
funcao-sem-parametro.html
```

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Função sem Parâmetro</title>
</head>
<body>

    <h1>Função sem Parâmetro</h1>

    <p id="teste"></p>

    <button type="button" onclick="mostraTexto();">
        Mostrar Dados
    </button>

    <script>
        function mostraTexto() {

            let texto = 'Linguagem JavaScript<br/>';

            let media = ((2 + 5 + 8) / 3) + '<br/>';

            let resposta = true;

            document.getElementById('teste').innerHTML =
                texto + media + resposta;
        }
    </script>

</body>
</html>
```

### Evento `onclick`

A instrução:

```html
onclick="mostraTexto();"
```

significa:

> Quando o usuário clicar no botão, execute a função `mostraTexto()`.

### Função sem parâmetros

```javascript
function mostraTexto() {
```

Os parênteses estão vazios:

```text
()
```

Isso significa que a função não recebe parâmetros externos.

---

## Modularização — HTML e JavaScript Separados

Uma forma de organizar melhor o projeto é separar:

```text
HTML
↓
estrutura da página

JavaScript
↓
comportamento e lógica
```

Em vez de manter todo o JavaScript dentro da tag `<script>`, podemos criar um arquivo externo com extensão:

```text
.js
```

Estrutura:

```text
projeto/
├── pagina.html
└── script.js
```

No arquivo HTML, fazemos a ligação utilizando:

```html
<script src="script.js"></script>
```

| Parte | Função |
|---|---|
| **`script`** | Tag HTML utilizada para carregar JavaScript |
| **`src`** | Informa o caminho do arquivo externo |
| **`script.js`** | Arquivo que contém o código JavaScript |

> ⚠️ Um arquivo `.js` contém somente código JavaScript. Não coloque `<script>` e `</script>` dentro dele.

---

## Criando um Arquivo `.js` pelo VS Code

Uma forma rápida utilizada na aula:

1. Escreva no HTML:

```html
<script src="nomeDoArquivo.js"></script>
```

2. Segure a tecla:

```text
Ctrl
```

3. Clique sobre:

```text
nomeDoArquivo.js
```

4. O VS Code mostrará a opção:

```text
Create File
```

5. Clique na opção para criar o arquivo.

Fluxo:

```text
<script src="arquivo.js"></script>
              ↓
        Ctrl + clique
              ↓
         Create File
              ↓
         arquivo.js
```

---

### Exemplo 4 — Função com Parâmetros e JavaScript Externo

Foram utilizados dois arquivos:

```text
funcao-com-parametros.html
02-funcao-com-parametros.js
```

#### Arquivo HTML — `funcao-com-parametros.html`

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Função com Parâmetros</title>
</head>
<body>

    <h1>Função com Parâmetros</h1>

    <p id="teste">A soma dos números é: </p>

    <script src="02-funcao-com-parametros.js"></script>

</body>
</html>
```

#### Arquivo JavaScript — `02-funcao-com-parametros.js`

```javascript
// Função com dois parâmetros
function Soma(a, b) {
    return a + b;
}

// Variáveis
let num1 = 0;
let num2 = 0;

// Entrada de dados
num1 = parseInt(prompt('Digite o 1º número:', '0')) || 0;
num2 = parseInt(prompt('Digite o 2º número:', '0')) || 0;

// Chamada da função
document.getElementById('teste').innerHTML += Soma(num1, num2);
```

### Fluxo do programa

```text
Usuário informa os números
          ↓
       prompt()
          ↓
      parseInt()
          ↓
     num1 e num2
          ↓
  Soma(num1, num2)
          ↓
       a + b
          ↓
       return
          ↓
Resultado exibido no HTML
```

---

### Exemplo 5 — Calculadora com Quatro Funções

Neste exercício foram criadas quatro funções matemáticas:

```text
Soma()
Sub()
Mult()
Div()
```

#### Arquivo HTML — `calculadora-botoes.html`

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Calculadora com Funções e Botões</title>
</head>
<body>

    <h1>Calculadora com Funções e Parâmetros</h1>

    <p id="teste1">A soma dos números é: </p>
    <p id="teste2">A subtração dos números é: </p>
    <p id="teste3">A multiplicação dos números é: </p>
    <p id="teste4">A divisão dos números é: </p>

    <button type="button"
        onclick="document.getElementById('teste1').innerHTML += Soma(num1, num2);">
        Soma
    </button>

    <button type="button"
        onclick="document.getElementById('teste2').innerHTML += Sub(num1, num2);">
        Subtração
    </button>

    <button type="button"
        onclick="document.getElementById('teste3').innerHTML += Mult(num1, num2);">
        Multiplicação
    </button>

    <button type="button"
        onclick="document.getElementById('teste4').innerHTML += Div(num1, num2);">
        Divisão
    </button>

    <script src="03-funcao-com-parametros.js"></script>

</body>
</html>
```

#### Arquivo JavaScript — `03-funcao-com-parametros.js`

```javascript
function Soma(a, b) {
    return a + b;
}

function Sub(a, b) {
    return a - b;
}

function Mult(a, b) {
    return a * b;
}

function Div(a, b) {
    return a / b;
}

let num1 = 0;
let num2 = 0;

num1 = parseInt(prompt('Digite o 1º número:', '0')) || 0;
num2 = parseInt(prompt('Digite o 2º número:', '0')) || 0;
```

### Função de cada operação

| Função | Operação |
|---|---|
| **`Soma(a, b)`** | `a + b` |
| **`Sub(a, b)`** | `a - b` |
| **`Mult(a, b)`** | `a * b` |
| **`Div(a, b)`** | `a / b` |

Cada botão chama uma função específica e coloca o retorno no elemento HTML correspondente.

---

### Exemplo 6 — Sistema de Média Escolar

A função `Media()` recebe quatro notas e calcula a média aritmética.

Arquivos:

```text
media-aluno.html
04-funcao-com-parametros.js
```

#### Arquivo HTML — `media-aluno.html`

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Cálculo de Média do Aluno</title>
</head>
<body>

    <h1>Cálculo de Média Escolar</h1>

    <p id="teste">A média do(a) aluno(a) é: </p>

    <script src="04-funcao-com-parametros.js"></script>

</body>
</html>
```

#### Arquivo JavaScript — `04-funcao-com-parametros.js`

```javascript
// Função que recebe 4 notas
function Media(a, b, c, d) {
    return (a + b + c + d) / 4;
}

// Variáveis para armazenar as notas
let nota1 = 0;
let nota2 = 0;
let nota3 = 0;
let nota4 = 0;

alert('Informe as 4 notas do(a) aluno(a)');

// Entrada das notas
nota1 = parseFloat(prompt('Digite a 1ª nota:', '0')) || 0;
nota2 = parseFloat(prompt('Digite a 2ª nota:', '0')) || 0;
nota3 = parseFloat(prompt('Digite a 3ª nota:', '0')) || 0;
nota4 = parseFloat(prompt('Digite a 4ª nota:', '0')) || 0;

// Exibição do resultado
document.getElementById('teste').innerHTML +=
    Media(nota1, nota2, nota3, nota4).toFixed(1);
```

### Desmontando `Media(nota1, nota2, nota3, nota4)`

Suponha que o usuário digite:

```text
8
7
6
9
```

A função será chamada assim:

```javascript
Media(8, 7, 6, 9);
```

Os argumentos são associados aos parâmetros:

```text
a = 8
b = 7
c = 6
d = 9
```

O cálculo será:

```text
(8 + 7 + 6 + 9) / 4
        ↓
      30 / 4
        ↓
        7.5
```

Depois:

```javascript
return 7.5;
```

devolve o resultado para o ponto onde a função foi chamada.

O método:

```javascript
.toFixed(1)
```

faz a exibição com uma casa decimal.

---

## Função sem Parâmetro vs Função com Parâmetros

| Tipo | Recebe dados externos? | Flexibilidade | Exemplo |
|---|---|---|---|
| **Sem parâmetro** | ❌ Não | Menor | Exibir um aviso ou texto fixo |
| **Com parâmetros** | ✅ Sim | Maior | Somar valores ou calcular médias |

---

## Script Interno vs Script Externo

| Abordagem | Onde fica o JavaScript? | Vantagem | Cuidado |
|---|---|---|---|
| **Script interno** | Dentro de `<script>` no HTML | Simples para exemplos pequenos | Pode deixar o HTML extenso |
| **Script externo** | Em um arquivo `.js` separado | Organização e reutilização | O caminho informado em `src` precisa estar correto |

---

## Erros Comuns e Cuidados

### Colocar `<script>` dentro de um arquivo `.js`

**Incorreto:**

```javascript
<script>
    let x = 10;
</script>
```

**Correto:**

```javascript
let x = 10;
```

> ⚠️ As tags `<script>` pertencem ao HTML. O arquivo `.js` deve conter somente JavaScript.

---

### Confundir Parâmetros e Argumentos

```javascript
function Soma(a, b) {
    return a + b;
}

Soma(num1, num2);
```

```text
a e b
↓
parâmetros

num1 e num2
↓
argumentos
```

---

### Nome de Arquivo com Dupla Extensão

Exemplo incorreto:

```text
funcao.html.html
```

O correto seria:

```text
funcao.html
```

ou:

```text
script.js
```

Verifique sempre a extensão mostrada pelo VS Code.

---

## Aprofundamento e Boas Práticas

### Funções Puras

Observe a função:

```javascript
function Soma(a, b) {
    return a + b;
}
```

Ela apenas:

```text
recebe dados
     ↓
faz o cálculo
     ↓
retorna o resultado
```

Ela não altera diretamente o HTML.

Quem chamou a função decide o que fazer com o resultado:

```javascript
let resultado = Soma(10, 20);
```

O valor pode ser utilizado em outra parte do programa.

Isso ajuda a deixar a função mais reutilizável.

---

### Separação de Responsabilidades

Uma forma de visualizar a organização:

```text
HTML
↓
estrutura

JavaScript
↓
lógica

Função
↓
processamento

DOM
↓
exibição
```

A separação ajuda a manter o código organizado e facilita o reaproveitamento da lógica.

---

## Arrow Functions

O JavaScript moderno também permite escrever funções utilizando **Arrow Functions**.

### Função tradicional

```javascript
function Soma(a, b) {
    return a + b;
}
```

### Arrow Function equivalente

```javascript
const Soma = (a, b) => a + b;
```

Para uma função simples de uma única expressão, a Arrow Function permite escrever o mesmo comportamento de forma mais curta.

| Forma | Característica |
|---|---|
| **Função tradicional** | Utiliza a palavra-chave `function` |
| **Arrow Function** | Utiliza `=>` |

---

## Referência Rápida — Funções e Controle de Fluxo

| Conceito | Função |
|---|---|
| **`break`** | Encerra completamente um laço |
| **`continue`** | Pula somente a iteração atual |
| **`function`** | Declara uma função |
| **Parâmetro** | Variável utilizada para receber dados na função |
| **Argumento** | Valor enviado quando a função é chamada |
| **`return`** | Devolve o resultado e encerra a função |
| **`onclick`** | Executa código quando o botão é clicado |
| **`src`** | Informa o arquivo JavaScript externo |
| **`.js`** | Extensão de um arquivo JavaScript |
| **`parseInt()`** | Converte um valor para número inteiro |
| **`parseFloat()`** | Converte um valor para número decimal |
| **`.toFixed(1)`** | Exibe um número com uma casa decimal |
| **Arrow Function** | Forma alternativa de declarar uma função |

---

## Resumo Relâmpago

1. `break` encerra um laço imediatamente.
2. `continue` ignora somente a iteração atual e segue para a próxima.
3. Funções são blocos de código reutilizáveis.
4. Uma função pode existir com ou sem parâmetros.
5. Parâmetros são definidos na declaração da função.
6. Argumentos são os valores enviados quando a função é chamada.
7. `return` devolve um resultado e encerra a função.
8. Funções ajudam a evitar repetição de código.
9. JavaScript pode ser separado do HTML utilizando arquivos `.js`.
10. O atributo `src` informa o caminho do arquivo JavaScript externo.
11. Arquivos `.js` não devem possuir tags `<script>`.
12. `onclick` pode chamar uma função quando um botão é clicado.
13. `parseInt()` é utilizado para números inteiros.
14. `parseFloat()` permite trabalhar com números decimais.
15. `.toFixed(1)` permite exibir uma casa decimal.
16. Funções que apenas recebem, processam e retornam dados podem ser reutilizadas em diferentes partes do sistema.
17. Arrow Functions são uma forma alternativa de declarar funções no JavaScript moderno.

---

## Guia Rápido de Memorização

### Declarar uma função

```javascript
function nome(p1, p2) {
    return p1 + p2;
}
```

### Chamar uma função

```javascript
let resultado = nome(valor1, valor2);
```

### Interromper um laço

```javascript
break;
```

### Pular uma iteração

```javascript
continue;
```

### Ligar um arquivo JavaScript externo

```html
<script src="script.js"></script>
```

### Criar rapidamente um arquivo `.js` no VS Code

```text
<script src="script.js"></script>
              ↓
         Ctrl + clique
              ↓
         Create File
              ↓
          script.js
```

### Estrutura mental de uma função

```text
DADOS
  ↓
PARÂMETROS
  ↓
FUNÇÃO
  ↓
PROCESSAMENTO
  ↓
RETURN
  ↓
RESULTADO
```

---

## Funções com Lógica Condicional, Validação de Formulários no DOM e Objetos

Nesta aula foram estudados três pontos importantes para a construção de aplicações Web mais interativas e organizadas:

- **funções com lógica condicional**, utilizando `if/else` para retornar resultados diferentes;
- **validação de formulários no DOM**, verificando os dados antes do envio;
- **objetos em JavaScript**, agrupando propriedades e métodos relacionados a uma mesma entidade.

> 💡 A ideia principal da aula foi aprender a tomar decisões dentro de funções, impedir o envio de formulários inválidos e organizar informações relacionadas dentro de objetos.

---

### Visão Geral

| Conceito | Função |
|---|---|
| **Função com condicional** | Processa dados e retorna respostas diferentes conforme uma regra |
| **`if/else`** | Define caminhos diferentes de execução |
| **`onsubmit`** | Evento disparado quando um formulário tenta ser enviado |
| **`return false`** | Cancela o envio do formulário |
| **`return true`** | Permite que o envio continue |
| **`.focus()`** | Coloca o cursor no campo que precisa ser corrigido |
| **`.checked`** | Verifica se Radio Buttons ou Checkboxes estão marcados |
| **`.trim()`** | Remove espaços extras no início e no fim de um texto |
| **Objeto** | Estrutura que agrupa propriedades e métodos |
| **Propriedade** | Informação armazenada dentro do objeto |
| **Método** | Função pertencente a um objeto |
| **`this`** | Referência ao próprio formulário ou objeto, dependendo do contexto |

---

## Funções com Lógica Condicional

Uma função pode utilizar estruturas condicionais internamente para decidir qual resultado deve ser devolvido.

Exemplo:

```javascript
function Media(a, b, c, d) {

    let media = (a + b + c + d) / 4;

    if (media >= 7) {
        return 'Aprovado(a) com a média: ' + media.toFixed(1);
    } else {
        return 'Reprovado(a) com a média: ' + media.toFixed(1);
    }
}
```

Fluxo:

```text
recebe as notas
      ↓
calcula a média
      ↓
media >= 7 ?
   ├── sim → Aprovado(a)
   └── não → Reprovado(a)
      ↓
return
```

> ⚠️ Assim que a execução encontra um `return`, a função é encerrada imediatamente.

---

### Exemplo 1 — Média com Situação do Aluno

#### Arquivo HTML — `funcao-com-parametros.html`

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Função com Parâmetros e Decisão</title>
</head>
<body>

    <h1>Média e Situação do Aluno</h1>

    <p id="teste">O resultado é: </p>

    <script src="05-funcao-com-parametros.js"></script>

</body>
</html>
```

#### Arquivo JavaScript — `05-funcao-com-parametros.js`

```javascript
// Função com parâmetros e lógica condicional
function Media(a, b, c, d) {

    let media = (a + b + c + d) / 4;

    if (media >= 7) {
        return 'Aprovado(a) com a média: ' + media.toFixed(1);
    } else {
        return 'Reprovado(a) com a média: ' + media.toFixed(1);
    }
}

// Declaração de variáveis
let nome = '';

let nota1 = 0;
let nota2 = 0;
let nota3 = 0;
let nota4 = 0;

// Entrada de dados
nome = prompt('Digite o nome do(a) aluno(a):', '');

alert('Informe as 4 notas do(a) aluno(a)');

nota1 = parseFloat(prompt('Digite a primeira nota:', '0')) || 0;
nota2 = parseFloat(prompt('Digite a segunda nota:', '0')) || 0;
nota3 = parseFloat(prompt('Digite a terceira nota:', '0')) || 0;
nota4 = parseFloat(prompt('Digite a quarta nota:', '0')) || 0;

// Exibição do resultado
document.getElementById('teste').innerHTML +=
    'O(a) aluno(a) ' + nome + ' está ' +
    Media(nota1, nota2, nota3, nota4);
```

### Como funciona

```text
Usuário informa o nome
        ↓
Informa as quatro notas
        ↓
parseFloat()
        ↓
Media(nota1, nota2, nota3, nota4)
        ↓
calcula a média
        ↓
if / else
        ↓
return
        ↓
resultado exibido no HTML
```

---

## Validação de Formulários no DOM

Quando o usuário envia um formulário, o navegador tenta executar o comportamento definido para aquele formulário.

Com JavaScript, podemos interceptar esse momento utilizando o evento:

```html
onsubmit
```

Fluxo:

```text
Usuário clica em "Enviar"
            ↓
       onsubmit
            ↓
 VerificaForm(this)
            ↓
   ┌────────┴─────────┐
   ↓                  ↓
inválido            válido
   ↓                  ↓
alert()          return true
focus()               ↓
return false      formulário enviado
   ↓
envio bloqueado
```

---

### `onsubmit="return VerificaForm(this);"`

Exemplo:

```html
<form
    name="form1"
    action="#"
    method="post"
    onsubmit="return VerificaForm(this);">
```

| Parte | Função |
|---|---|
| **`onsubmit`** | Executa quando o formulário tenta ser enviado |
| **`return`** | Usa o valor retornado pela função para decidir se o envio continua |
| **`VerificaForm(...)`** | Função responsável pela validação |
| **`this`** | Envia uma referência do próprio formulário para a função |

---

### `return false`

```javascript
return false;
```

Quando a função retorna `false`:

```text
validação encontrou erro
        ↓
return false
        ↓
onsubmit recebe false
        ↓
envio cancelado
```

A página não prossegue com o envio normal do formulário.

### `return true`

```javascript
return true;
```

Quando todas as verificações são aprovadas, o formulário pode continuar seu fluxo normal de envio.

---

### `.focus()`

O método:

```javascript
frm.nome.focus();
```

coloca o cursor diretamente no campo que precisa ser corrigido.

Exemplo:

```javascript
if (frm.nome.value.trim() === '') {

    alert('O campo Nome é obrigatório!');

    frm.nome.focus();

    return false;
}
```

---

### `.trim()`

O método `.trim()` remove espaços em branco do início e do final de uma String.

```javascript
frm.nome.value.trim()
```

Isso evita que um campo preenchido apenas com espaços seja considerado válido.

Exemplo:

```text
"      "
```

Depois de `.trim()`:

```text
""
```

---

### Validando Radio Buttons

Radio Buttons podem ser verificados pela propriedade:

```javascript
.checked
```

Exemplo:

```javascript
if (!frm.sexo[0].checked && !frm.sexo[1].checked) {

    alert('Por favor, selecione o Sexo!');

    return false;
}
```

Nesse caso:

```text
frm.sexo[0] → primeira opção
frm.sexo[1] → segunda opção
```

---

### Validando Checkboxes

Checkboxes também utilizam:

```javascript
.checked
```

Exemplo:

```javascript
if (
    !frm.soft1.checked &&
    !frm.soft2.checked &&
    !frm.soft3.checked
) {

    alert('Selecione pelo menos um software que você conhece!');

    return false;
}
```

---

### Validando `<select>`

Para uma lista de seleção, podemos verificar o valor atual.

```javascript
if (frm.navegador.value === 'Selecione') {

    alert('Selecione um navegador preferido!');

    frm.navegador.focus();

    return false;
}
```

---

### Exemplo 2 — Validação Completa de Formulário

#### Arquivo HTML — `validacao-formulario.html`

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Validação de Formulário</title>
</head>
<body>

    <h1>Validação de Formulário com JavaScript</h1>

    <form
        name="form1"
        action="#"
        method="post"
        onsubmit="return VerificaForm(this);">

        <label for="nome">Nome:</label><br>
        <input type="text" name="nome" id="nome"><br><br>

        <label for="email">E-mail:</label><br>
        <input type="email" name="email" id="email"><br><br>

        <label for="fone">Fone:</label><br>
        <input type="text" name="fone" id="fone"><br><br>

        <label>Sexo:</label><br>

        <input type="radio" name="sexo" value="masculino">
        Masculino

        <input type="radio" name="sexo" value="feminino">
        Feminino

        <br><br>

        <label>Software que conhece:</label><br>

        <input type="checkbox" name="soft1" value="Sublime">
        Sublime<br>

        <input type="checkbox" name="soft2" value="Brackets">
        Brackets<br>

        <input type="checkbox" name="soft3" value="Dreamweaver">
        Dreamweaver<br><br>

        <label for="navegador">Navegador preferido:</label><br>

        <select name="navegador" id="navegador">

            <option value="Selecione">Selecione</option>
            <option value="IE">Internet Explorer</option>
            <option value="Safari">Safari</option>
            <option value="Firefox">Firefox</option>
            <option value="Chrome">Chrome</option>

        </select>

        <br><br>

        <label for="comentario">Comentário:</label><br>

        <textarea
            name="comentario"
            id="comentario"
            rows="5">
        </textarea>

        <br><br>

        <input
            type="submit"
            name="enviar"
            value="Enviar Dados">

    </form>

    <script src="06-funcao-com-parametros.js"></script>

</body>
</html>
```

#### Arquivo JavaScript — `06-funcao-com-parametros.js`

```javascript
function VerificaForm(frm) {

    // 1. Campo Nome
    if (frm.nome.value.trim() === '') {

        alert('O campo Nome é obrigatório!');

        frm.nome.focus();

        return false;
    }

    // 2. Campo E-mail
    if (frm.email.value.trim() === '') {

        alert('O campo E-mail é obrigatório!');

        frm.email.focus();

        return false;
    }

    // 3. Campo Telefone
    if (frm.fone.value.trim() === '') {

        alert('O campo Telefone é obrigatório!');

        frm.fone.focus();

        return false;
    }

    // 4. Radio Buttons
    if (!frm.sexo[0].checked && !frm.sexo[1].checked) {

        alert('Por favor, selecione o Sexo!');

        return false;
    }

    // 5. Checkboxes
    if (
        !frm.soft1.checked &&
        !frm.soft2.checked &&
        !frm.soft3.checked
    ) {

        alert(
            'Selecione pelo menos um software que você conhece!'
        );

        return false;
    }

    // 6. Select
    if (frm.navegador.value === 'Selecione') {

        alert('Selecione um navegador preferido!');

        frm.navegador.focus();

        return false;
    }

    // 7. Textarea
    if (frm.comentario.value.trim() === '') {

        alert('O campo Comentário é obrigatório!');

        frm.comentario.focus();

        return false;
    }

    // Tudo preenchido corretamente
    alert(
        'Formulário preenchido com sucesso! Enviando dados...'
    );

    return true;
}
```

---

## Passo a Passo — Fluxo da Validação

```text
1. O usuário preenche o formulário.

2. Clica no botão de envio.

3. O evento onsubmit chama:
   VerificaForm(this)

4. O JavaScript verifica cada campo.

5. Se encontrar erro:
   → alert()
   → focus()
   → return false

6. Se nenhum erro for encontrado:
   → return true

7. O navegador recebe true
   e continua o envio.
```

---

## Como Validar Cada Tipo de Campo

| Tipo de Elemento | Como acessar | Como verificar |
|---|---|---|
| **Texto / Email / Textarea** | `frm.nomeCampo` | `frm.nomeCampo.value.trim() === ''` |
| **Radio Button** | `frm.nomeGrupo[0]`, `[1]` | Verificar `.checked` |
| **Checkbox** | `frm.nomeBox` | Verificar `.checked` |
| **Select** | `frm.nomeSelect` | Comparar `.value` com a opção padrão |

---

## Objetos em JavaScript

Em vez de manter várias variáveis relacionadas soltas no código, podemos agrupá-las dentro de uma única estrutura chamada **Objeto**.

Exemplo conceitual:

```text
Objeto: pessoa
│
├── Propriedades
│   ├── nome
│   ├── sobrenome
│   ├── idade
│   ├── cidade
│   └── telefone
│
└── Métodos
    ├── nomeCompleto()
    └── endCompleto()
```

### Propriedades

As propriedades armazenam informações relacionadas ao objeto.

Exemplo:

```javascript
nome: 'Jorge'
```

### Métodos

Métodos são funções pertencentes ao objeto.

Exemplo:

```javascript
nomeCompleto: function() {
    return this.nome + ' ' + this.sobrenome;
}
```

---

### Analogia do Documento de Identidade

Imagine um documento de identidade:

| No documento | No objeto |
|---|---|
| **Documento completo** | Objeto |
| **Nome** | Propriedade |
| **Data de nascimento** | Propriedade |
| **CPF** | Propriedade |
| **Ações relacionadas aos dados** | Métodos |

---

## Objeto Literal

Um objeto literal é criado utilizando:

```javascript
{}
```

Exemplo:

```javascript
let pessoa = {

    nome: 'Jorge',

    idade: 34,

    cidade: 'São Paulo'
};
```

A estrutura utiliza pares:

```text
chave: valor
```

---

## A Palavra-Chave `this` em Objetos

Dentro de um método de objeto, `this` faz referência ao próprio objeto.

Exemplo:

```javascript
let pessoa = {

    nome: 'Jorge',

    sobrenome: 'Savarel',

    nomeCompleto: function() {

        return this.nome + ' ' + this.sobrenome;
    }
};
```

Nesse caso:

```javascript
this.nome
```

significa:

```text
nome pertencente ao próprio objeto pessoa
```

E:

```javascript
this.sobrenome
```

significa:

```text
sobrenome pertencente ao próprio objeto pessoa
```

---

### Exemplo 3 — Objeto `pessoa`

Arquivo:

```text
objeto.html
```

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Objeto em JavaScript</title>
</head>
<body>

    <h1>Objeto em JavaScript</h1>

    <script>

        let pessoa = {

            nome: 'Jorge',

            sobrenome: 'Savarel',

            idade: 34,

            olhos: 'Azul',

            peso: 79,

            altura: 1.81,

            fone: '(11) 98765-4321',

            endereco: 'Avenida Penha de França',

            numero: 67,

            cidade: 'São Paulo',

            bairro: 'Penha',

            estado: 'SP',

            cep: '12345-678',

            nomeCompleto: function() {

                return this.nome + ' ' + this.sobrenome;
            },

            endCompleto: function() {

                return this.endereco + ', ' + this.numero + '<br>' +
                       this.bairro + '<br>' +
                       this.cidade + ' - ' + this.estado + '<br>' +
                       'CEP: ' + this.cep;
            }
        };

        document.write(
            '<strong>Nome Completo:</strong> ' +
            pessoa.nomeCompleto() +
            '<br/><br/>'
        );

        document.write(
            '<strong>Endereço Completo:</strong><br/>' +
            pessoa.endCompleto()
        );

    </script>

</body>
</html>
```

---

## Propriedades vs Métodos

| Conceito | O que é? | Sintaxe no Objeto | Como usar |
|---|---|---|---|
| **Propriedade** | Informação armazenada | `chave: valor` | `objeto.propriedade` |
| **Método** | Função pertencente ao objeto | `chave: function() { ... }` | `objeto.metodo()` |

Uma forma simples de lembrar:

```text
propriedade
↓
objeto.propriedade

método
↓
objeto.metodo()
```

> ⚠️ Métodos precisam dos parênteses `()` para serem executados.

---

## Desmontando `onsubmit="return VerificaForm(this);"`

```html
onsubmit="return VerificaForm(this);"
```

### `onsubmit`

É o evento executado quando o formulário tenta ser enviado.

### `this`

Nesse contexto, `this` representa o próprio elemento:

```html
<form>
```

Ele é enviado para a função e recebido no parâmetro:

```javascript
frm
```

### `return VerificaForm(this)`

A função retorna:

```text
false
```

ou:

```text
true
```

Se retornar `false`:

```text
envio cancelado
```

Se retornar `true`:

```text
envio permitido
```

---

## Desmontando `this` no Objeto `pessoa`

```javascript
nomeCompleto: function() {

    return this.nome + ' ' + this.sobrenome;
}
```

O JavaScript precisa saber de onde vêm:

```text
nome
sobrenome
```

Com:

```javascript
this.nome
```

e:

```javascript
this.sobrenome
```

indicamos que essas propriedades pertencem ao próprio objeto.

---

## Erros Comuns e Cuidados

### Esquecer `return` no `onsubmit`

**Incorreto:**

```html
onsubmit="VerificaForm(this);"
```

Mesmo que a função retorne `false`, esse valor não será utilizado pelo evento.

**Correto:**

```html
onsubmit="return VerificaForm(this);"
```

---

### Usar `.value` para saber se Radio ou Checkbox está marcado

**Incorreto:**

```javascript
if (frm.sexo[0].value === '') {
}
```

A propriedade `.value` representa o valor configurado no HTML e não informa se o campo está marcado.

**Correto:**

```javascript
if (!frm.sexo[0].checked) {
}
```

---

### Esquecer os Parênteses ao Chamar um Método

**Incorreto:**

```javascript
document.write(pessoa.nomeCompleto);
```

Nesse caso, o método não é executado.

**Correto:**

```javascript
document.write(pessoa.nomeCompleto());
```

---

## Aprofundamento e Boas Práticas

### Validação JavaScript vs Validação HTML5

O HTML5 possui recursos nativos para validação.

Exemplos:

```html
required
```

```html
type="email"
```

```html
minlength="3"
```

```html
pattern=""
```

| Validação | Uso |
|---|---|
| **HTML5** | Regras simples diretamente no elemento HTML |
| **JavaScript** | Regras mais específicas ou complexas |

Exemplos de regras mais complexas:

```text
Confirmar Senha = Senha
Validar CPF / CNPJ
Verificar combinações de Checkboxes
Aplicar regras específicas do sistema
```

> 💡 Uma boa prática é utilizar a validação nativa do HTML como primeira camada e JavaScript quando forem necessárias regras adicionais.

---

### Por que Evitar `document.write()`?

No exercício do objeto `pessoa`, foi utilizado:

```javascript
document.write()
```

para exibir os resultados.

Esse comando funciona para o exercício, porém pode causar problemas se utilizado após a página já ter sido carregada.

Uma alternativa é trabalhar com elementos HTML existentes:

```html
<p id="resultado"></p>
```

e atualizar o conteúdo utilizando:

```javascript
document.getElementById('resultado').innerHTML = '...';
```

ou:

```javascript
document.getElementById('resultado').textContent = '...';
```

---

## Referência Rápida — Validação e Objetos

| Conceito | Função |
|---|---|
| **`if/else`** | Define respostas diferentes dentro da função |
| **`onsubmit`** | Intercepta a tentativa de envio do formulário |
| **`return false`** | Cancela o envio |
| **`return true`** | Permite o envio |
| **`this` no formulário** | Representa o próprio `<form>` |
| **`.focus()`** | Coloca o cursor no campo |
| **`.trim()`** | Remove espaços no começo e no fim |
| **`.checked`** | Verifica se Radio ou Checkbox está marcado |
| **`.value`** | Obtém o valor de um campo |
| **Objeto `{}`** | Agrupa informações relacionadas |
| **Propriedade** | Dado pertencente ao objeto |
| **Método** | Função pertencente ao objeto |
| **`this` no objeto** | Faz referência ao próprio objeto |
| **`objeto.propriedade`** | Acessa uma propriedade |
| **`objeto.metodo()`** | Executa um método |

---

## Resumo Relâmpago

1. Funções podem utilizar `if/else` para retornar resultados diferentes.
2. O `return` encerra a função e devolve um resultado.
3. O evento `onsubmit` intercepta a tentativa de envio de um formulário.
4. `return false` cancela o envio.
5. `return true` permite que o envio continue.
6. `this` dentro de `onsubmit="return fn(this)"` representa o próprio formulário.
7. `.focus()` coloca o cursor no campo que precisa ser corrigido.
8. `.trim()` ajuda a identificar campos preenchidos apenas com espaços.
9. Radio Buttons e Checkboxes podem ser verificados com `.checked`.
10. Campos `<select>` podem ser validados pela propriedade `.value`.
11. Objetos agrupam propriedades e métodos relacionados.
12. Propriedades armazenam informações.
13. Métodos são funções pertencentes ao objeto.
14. Dentro de métodos, `this` pode fazer referência ao próprio objeto.
15. Métodos precisam ser chamados com parênteses.
16. HTML5 também oferece recursos nativos para validação.
17. JavaScript pode complementar a validação com regras mais complexas.
18. `document.write()` funciona nos exercícios, mas existem alternativas mais adequadas para atualização do DOM.

---

## Guia Rápido de Memorização

### Bloquear o envio

```javascript
return false;
```

### Permitir o envio

```javascript
return true;
```

### Colocar foco no campo

```javascript
frm.campo.focus();
```

### Remover espaços

```javascript
frm.campo.value.trim();
```

### Verificar Radio ou Checkbox

```javascript
if (!frm.campo.checked) {
}
```

### Criar objeto literal

```javascript
let objeto = {

    chave: 'valor',

    metodo: function() {

        return this.chave;
    }
};
```

### Acessar propriedade

```javascript
objeto.chave;
```

### Chamar método

```javascript
objeto.metodo();
```

---

*Documentação produzida durante o Curso Técnico de Informática — Senac Tatuapé*