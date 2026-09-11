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

Esses conceitos permitem que o programa compare valores, faça cálculos e tome decisões de acordo com determinadas condições.

---

### Operadores Comparativos na Prática

Os **operadores comparativos** servem para comparar dois valores.

O resultado de uma comparação é um valor booleano:

```text
true  → verdadeiro
false → falso
```

Exemplo:

```javascript
1 == 1   // true
1 == 2   // false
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

Os elementos `<p>` possuem IDs diferentes para que o JavaScript possa mostrar cada resultado em um local específico da página.

#### Variáveis utilizadas

| Variável | Valor | Tipo |
|---|---:|---|
| `a` | `1` | Number |
| `b` | `1` | Number |
| `c` | `'1'` | String |
| `d` | `2` | Number |

Apesar de `1` e `'1'` parecerem iguais visualmente, são tipos diferentes.

#### `==` — igualdade simples

```javascript
1 == '1'   // true
```

O `==` compara os valores e pode realizar **conversão de tipo** durante a comparação.

#### `===` — igualdade estrita

```javascript
1 === '1'   // false
```

O `===` compara **valor e tipo**.

```text
==  → compara valor
=== → compara valor + tipo
```

> 💡 Em JavaScript moderno, prefira `===` quando quiser evitar conversões automáticas de tipo.

#### Principais operadores comparativos

| Operador | Significado |
|---|---|
| `==` | Igual em valor |
| `===` | Igual em valor e tipo |
| `!=` | Diferente em valor |
| `!==` | Diferente em valor ou tipo |
| `>` | Maior que |
| `<` | Menor que |
| `>=` | Maior ou igual |
| `<=` | Menor ou igual |

---

### Operadores Aritméticos na Prática

Os **operadores aritméticos** são utilizados para realizar cálculos.

Neste exercício, também foi observado que o operador `+` pode representar **adição** ou **concatenação**, dependendo dos tipos envolvidos.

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

Exemplos:

| Expressão | Resultado | Explicação |
|---|---|---|
| `1 + 2` | `3` | Adição de números |
| `true + 1` | `2` | `true` é convertido para `1` |
| `false + false` | `0` | `0 + 0` |
| `false + true` | `1` | `0 + 1` |
| `true + true` | `2` | `1 + 1` |
| `5 + 'Senac'` | `'5Senac'` | Concatenação |
| `'Senac' + 'JavaScript'` | `'SenacJavaScript'` | Concatenação |
| `'Senac ' + false` | `'Senac false'` | Concatenação |

> 💡 Quando o operador `+` envolve uma `String`, o JavaScript pode transformar os outros valores em texto e realizar concatenação.

---

### Operadores Lógicos na Prática

Os operadores lógicos trabalham com condições e valores que podem ser interpretados como verdadeiros ou falsos.

| Operador | Nome | Significado |
|---|---|---|
| `&&` | AND | E |
| `||` | OR | OU |
| `!` | NOT | NÃO |

#### `&&` — E

O `&&` exige que as condições sejam verdadeiras para que o resultado lógico seja verdadeiro.

```javascript
true && true    // true
false && true   // false
```

| A | B | A `&&` B |
|---|---|---|
| `true` | `true` | `true` |
| `true` | `false` | `false` |
| `false` | `true` | `false` |
| `false` | `false` | `false` |

O `&&` também pode trabalhar com outros valores:

```javascript
'Senac' && 'JavaScript';   // 'JavaScript'
false && 'Senac';          // false
```

Nesse caso, o operador não precisa retornar apenas `true` ou `false`: ele pode retornar um dos próprios valores da expressão.

#### Valores truthy e falsy

JavaScript possui valores tratados como verdadeiros ou falsos em contextos lógicos.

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

> 💡 `truthy` e `falsy` não são novos tipos de dados. São formas de descrever como um valor se comporta quando usado em uma condição.

#### `||` — OU

O `||` precisa que pelo menos uma condição seja verdadeira.

```javascript
true || false    // true
false || false   // false
```

| A | B | A `||` B |
|---|---|---|
| `true` | `true` | `true` |
| `true` | `false` | `true` |
| `false` | `true` | `true` |
| `false` | `false` | `false` |

Com Strings:

```javascript
'Senac' || 'JavaScript';   // 'Senac'
```

Uma forma simples de lembrar:

```text
&& → procura um valor falsy
|| → procura um valor truthy
```

#### `!` — NÃO

O operador `!` inverte o valor lógico.

```javascript
!true       // false
!false      // true
!'Senac'    // false
```

---

### Estruturas Condicionais

As estruturas condicionais permitem que o programa **tome decisões**.

A ideia básica é:

```text
Se uma condição for verdadeira:
    execute determinada ação
```

---

### Condicional Simples — `if`

O `if` significa **se**.

A estrutura básica é:

```javascript
if (condicao) {
    // código executado se a condição for verdadeira
}
```

#### Exemplo — aprovado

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

> **Se** a média for maior ou igual a 7...

Se a condição for verdadeira, o bloco entre `{ }` será executado.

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
7 ou mais          → Aprovado(a)
6 até menos de 7   → Recuperação
menos de 6         → Reprovado(a)
```

---

### Condicional Ternário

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

Podemos interpretar:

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

> ⚠️ O ternário aninhado funciona, mas quando existem muitas condições, `if...else if...else` normalmente fica mais fácil de ler.

---

### Condicional de Escolha — `switch`

O `switch` é utilizado quando precisamos escolher entre vários valores específicos.

Neste exercício, o programa recebe um número de `1` a `7` e mostra o respectivo dia da semana.

```javascript
var dia = 0;
var resposta = '';

dia = parseInt(prompt('Digite um número entre 1 e 7', ''));
```

#### `prompt()`

O `prompt()` abre uma caixa de diálogo no navegador e solicita uma informação ao usuário.

Por padrão, o valor recebido é uma `String`.

Por isso foi utilizado:

```javascript
parseInt('5');   // 5
```

para converter o valor em número inteiro.

> 💡 `prompt()` é um recurso do navegador. Ele não está disponível diretamente em programas executados apenas pelo Node.js.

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

#### `case`

Cada `case` representa um valor possível.

```javascript
case 1:
    resposta = 'Domingo';
    break;
```

#### `break`

O `break` interrompe o `switch` depois que o caso correspondente foi executado.

> ⚠️ Sem o `break`, o JavaScript pode continuar executando os próximos `case`.

#### `default`

O `default` é executado quando nenhum `case` corresponde ao valor informado.

```javascript
default:
    resposta = 'Dia da semana não existe.';
```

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
| `if` | Quando precisamos verificar uma condição |
| `if...else` | Quando existem dois caminhos |
| `if...else if...else` | Quando existem várias condições |
| Ternário | Para decisões simples e curtas |
| `switch` | Quando existem vários valores específicos para comparar |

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

Esse processo ajuda a transformar um problema escrito em linguagem natural em código.

---

### Referência rápida — Operadores e Condicionais

| Conceito | Função |
|---|---|
| `==` | Compara valores com possível conversão de tipo |
| `===` | Compara valor e tipo |
| `>`, `<`, `>=`, `<=` | Fazem comparações |
| `+` | Soma números ou concatena valores |
| `&&` | Operador lógico E |
| `||` | Operador lógico OU |
| `!` | Inverte um valor lógico |
| `if` | Executa um bloco quando a condição é verdadeira |
| `else` | Executa outro bloco quando a condição é falsa |
| `else if` | Adiciona novas condições |
| `? :` | Operador ternário |
| `switch` | Escolhe entre vários valores específicos |
| `case` | Define uma opção dentro do `switch` |
| `break` | Interrompe a execução do `switch` |
| `default` | Executa quando nenhum `case` corresponde |
| **`prompt()`** | Solicita um valor ao usuário no navegador |
| `parseInt()` | Converte um valor para número inteiro |

---

### Resumo Relâmpago

1. **Operadores comparativos** comparam valores e produzem resultados lógicos.
2. `==` compara valores com possível conversão de tipo, enquanto `===` compara **valor e tipo**.
3. O `+` pode fazer **adição** ou **concatenação**, dependendo dos valores envolvidos.
4. Em operações numéricas, `true` pode ser convertido para `1` e `false` para `0`.
5. `&&` significa **E**, `||` significa **OU** e `!` significa **NÃO**.
6. Valores também podem se comportar como `truthy` ou `falsy` em condições.
7. `if`, `else if` e `else` permitem criar decisões.
8. O ternário é uma forma curta de representar decisões simples.
9. `switch`, `case`, `break` e `default` permitem escolher uma ação entre vários valores possíveis.

---

---

## Laços de Repetição e Variáveis Acumuladoras


Nesta parte da aula foram estudados os **laços de repetição** e as **variáveis acumuladoras**.

Os principais laços estudados foram:

- **`for`** — início, condição e incremento definidos;
- **`while`** — verifica a condição antes de executar;
- **`do...while`** — executa primeiro e verifica depois.

Também foi praticado o uso de:

- contador;
- acumulador;
- `prompt()`;
- `parseInt()`;
- `parseFloat()`;
- `alert()`;
- `innerHTML`;
- repetição para gerar tabuadas;
- repetição para somar valores digitados pelo usuário.

---

### Laços de repetição


Um **laço de repetição** permite executar o mesmo bloco de código várias vezes sem precisar escrever o código repetidamente.

Imagine que precisamos mostrar os números de `1` até `50`.

Sem um laço, seria necessário escrever:

```javascript
document.write(1);
document.write(2);
document.write(3);
// ...
document.write(50);
```


Isso seria trabalhoso e pouco eficiente.

Com um laço, podemos dizer:

> "Comece no 1 e continue enquanto não chegar ao 50."

O JavaScript fará as repetições automaticamente.

Os três principais laços estudados possuem a mesma finalidade geral, mas funcionam de maneiras diferentes.

---

### Laço `for`


O `for` é utilizado quando normalmente sabemos ou conseguimos definir claramente:

- onde a repetição começa;
- qual é a condição para continuar;
- como o contador será alterado.

A estrutura básica é:

```javascript
for (início; condição; incremento) {
    // código que será repetido
}
```


Podemos imaginar:

```text
INÍCIO
   ↓
VERIFICA CONDIÇÃO
   ↓
Executa o código
   ↓
Incrementa
   ↓
Volta para a condição

```


---

### Exemplo: tabuada utilizando `for`


Foi criado o arquivo:

```javascript
laco-for.html

```


Estrutura inicial:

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


---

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

            // Esse laço repete de 1 até 10
            resposta += num + ' x ' + cont + ' = ' + (num * cont) + '<br>';
        }

        // Mostrar o resultado da tabuada
        document.getElementById('tabuada').innerHTML = resposta;
    </script>

</body>
</html>
```


---

**Entendendo o ****`for`**

A parte mais importante é:

```javascript
for (cont = 1; cont <= 10; cont++) {
```


Essa linha possui **três partes principais**:

#### Primeira parte — Início

```text
cont = 1
```


O contador começa com `1`.

---

#### Segunda parte — Condição

```javascript
cont <= 10
```


Enquanto essa **condição** for verdadeira, o bloco de código será executado.

Ou seja:

```text
cont = 1 → executa
cont = 2 → executa
cont = 3 → executa
...
cont = 10 → executa
cont = 11 → para

```


---

#### Terceira parte — Incremento

```javascript
cont++
```


Depois de cada repetição, o **contador aumenta em 1**.

É equivalente a:

```text
cont = cont + 1;
```


---

#### Gerando a tabuada

Dentro do `for` temos:

```javascript
resposta += num + ' x ' + cont + ' = ' + (num * cont) + '<br>';
```


A variável:

```text
num
```


vale:

```text
5

```


Enquanto:

```text
cont
```


vai de `1` até `10`.

Na primeira repetição:

```text
5 x 1 = 5

```


Na segunda:

```text
5 x 2 = 10

```


E assim por diante.

No final:

```text
5 x 10 = 50

```


A variável `resposta` vai acumulando todas essas linhas.

---

**O operador ****`+=`**

Aqui:

```javascript
resposta += ...
```


estamos adicionando um novo conteúdo ao que já existe na variável.

É equivalente a:

```text
resposta = resposta + ...
```


- **Por exemplo:**

```javascript
var texto = '';

texto += 'Olá';
texto += ' mundo';
```


Resultado:

```text
Olá mundo

```


Portanto, `+=` é muito útil quando precisamos **acumular informações** durante um laço.

---

#### Exibindo o resultado

Depois que o laço termina:

```javascript
document.getElementById('tabuada').innerHTML = resposta;
```


O JavaScript:

1. procura o elemento que possui `id="tabuada"`;
2. acessa seu `innerHTML`;
3. coloca dentro dele todo o conteúdo armazenado em `resposta`.

Como `resposta` contém várias linhas com `<br>`, a tabuada aparece organizada na página.

---

### Laço `do...while`


Foi criado o arquivo:

```javascript
laco-do.html

```


O `do...while` possui uma característica muito importante:

> **O código dentro do `do` é executado pelo menos uma vez.**

Sua estrutura é:

```javascript
do {
    // código
} while (condição);
```


A ordem é:

```text
Executa o código
       ↓
Verifica a condição
       ↓
Verdadeira? → repete
       ↓
Falsa? → encerra

```


---

#### Tabuada utilizando `do...while`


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
        // Criando as variáveis
        var num = 5;       // Número da tabuada
        var cont = 1;      // Contador do loop
        var resposta = ''; // String que vai armazenar o resultado

        // Criando a tabuada
        do {
            resposta += num + ' x ' + cont + ' = ' + (num * cont) + '<br>';

            cont++;
        } while (cont <= 10);

        // Exibir a tabuada
        document.getElementById('tabuada').innerHTML = resposta;
    </script>

</body>
</html>
```


---

**Diferença entre **`for` e ****`do...while`**

No `for`, normalmente colocamos início, condição e incremento na mesma linha:

```javascript
for (cont = 1; cont <= 10; cont++) {
    // código
}
```


No `do...while`, essas partes ficam separadas:

```javascript
do {
    // código
    cont++;
} while (cont <= 10);
```


A principal diferença é **quando a condição é verificada**.

**`for`**

Primeiro verifica a condição:

```text
Verifica → executa → incrementa

```


**`do...while`**

Primeiro executa:

```text
Executa → incrementa → verifica

```


---

#### Uma diferença importante

Considere:

```javascript
var cont = 11;

for (cont; cont <= 10; cont++) {
    console.log('Executando: ' + cont);
}
```


A condição:

```javascript
cont <= 10
```


é:

```javascript
11 <= 10

```


Resultado:

```text
false

```


Então o `for` não executa nenhuma vez.

Agora:

```javascript
var cont = 11;

do {
    console.log('Executando: ' + cont);

    cont++;
} while (cont <= 10);
```


O `do` executa primeiro:

```text
Executando: 11

```


Somente depois o JavaScript verifica:

```javascript
12 <= 10

```


Como é falso, o laço termina.

**Regra para memorizar**

```text
FOR
→ verifica antes de executar.

WHILE
→ verifica antes de executar.

DO...WHILE
→ executa antes de verificar.

```


---

### Quando utilizar `do...while`?

O `do...while` é especialmente útil quando precisamos que uma ação aconteça **pelo menos uma vez**.

Um exemplo clássico é solicitar uma informação ao usuário.

```javascript
do {
    // pede uma informação
} while (informação inválida);
```


Nesse caso, o usuário precisa receber a primeira solicitação antes que o programa possa verificar se a informação está correta.

---

### Laço `while`


Foi criado o arquivo:

```javascript
laco-while.html

```


O `while` significa:

> **enquanto**

Sua estrutura é:

```javascript
while (condição) {
    // código repetido
}
```


A condição é verificada **antes** da execução.

---

#### Tabuada utilizando `while`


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
        // Criando as variáveis
        var num = 5;       // Número da tabuada
        var cont = 1;      // Contador do loop
        var resposta = ''; // String que vai armazenar o resultado

        while (cont <= 10) {

            resposta += num + ' x ' + cont + ' = ' + (num * cont) + '<br>';

            cont++;
        }

        // Mostrar o resultado
        document.getElementById('tabuada').innerHTML = resposta;
    </script>

</body>
</html>
```


---

**Entendendo o ****`while`**

A linha:

```javascript
while (cont <= 10) {
```


significa:

> Enquanto `cont` for menor ou igual a `10`, execute o código.

Dentro do bloco:

```javascript
cont++;
```


é fundamental.

Isso faz o contador aumentar:

```text
1 → 2 → 3 → 4 → ... → 10 → 11

```


Quando chegar em `11`:

```javascript
11 <= 10
```


será:

```text
false

```


e o laço terminará.

---

#### Cuidado com o loop infinito

É muito importante **alterar a variável utilizada na condição** para que o laço consiga terminar.

- **Por exemplo:**

```javascript
var cont = 1;

while (cont <= 10) {
    console.log(cont);
}
```


Esse código possui um problema.

`cont` nunca muda.

Ela continua sendo:

```text
1

```


Então:

```javascript
1 <= 10

```


continua sendo verdadeiro para sempre.

Resultado: **loop infinito**.

O correto seria:

```javascript
var cont = 1;

while (cont <= 10) {
    console.log(cont);
    cont++;
}
```


Agora o contador avança até a condição ficar falsa.

---

### Comparação dos três laços

Os três laços possuem a mesma finalidade geral, mas a **ordem de verificação da condição** muda entre eles.


| Laço | Verifica a condição | Estrutura | Executa pelo menos uma vez? |
|---|---|---|---|
| **`for`** | Antes | Início + condição + incremento | ❌ Não |
| **`while`** | Antes | Condição separada | ❌ Não |
| **`do...while`** | Depois | Código + condição | ✅ Sim |

Uma forma simples de lembrar:

```javascript
FOR
"Sei a estrutura da repetição."

WHILE
"Enquanto isso for verdadeiro, continue."

DO...WHILE
"Faça primeiro; depois veja se continua."

```


---

#### Atividade 1 — Mostrar números de 1 até 50 com `for`


A proposta foi:

> Fazer um algoritmo em JavaScript para exibir os números de 1 até 50 utilizando `for`.

Código corrigido:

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
        /*
            Faça um algoritmo em JavaScript para exibir
            os números de 1 até 50 usando for.
        */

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


---

**Como funciona**

O `for` começa:

```text
cont = 1
```


Depois verifica:

```javascript
cont <= 50
```


Enquanto for verdadeiro:

```javascript
num += cont + '<br>';
```


adiciona o número à String.

Depois:

```javascript
cont++;
```


aumenta o contador.

O resultado será:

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

#### Atividade 2 — Mostrar números de 1 até 50 com `do...while`


Código:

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
        /*
            Faça um algoritmo em JavaScript para exibir
            os números de 1 até 50 usando do...while.
        */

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


A diferença está na estrutura:

```javascript
do {
    // executa primeiro
} while (condição);
```


---

#### Atividade 3 — Mostrar números de 1 até 50 com `while`


Código:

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
        /*
            Faça um algoritmo em JavaScript para exibir
            os números de 1 até 50 usando while.
        */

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

### Variável acumuladora


Agora foi introduzido um conceito muito importante:

> **Variável acumuladora.**

Uma **variável acumuladora** é utilizada para guardar e atualizar um resultado ao longo de várias repetições.

- **Por exemplo, queremos somar:**

```text
1 + 2 + 3 + 4 + 5

```


Podemos começar com:

```javascript
var total = 0;
```


Depois:

```text
total = total + 1;
```


Agora:

```text
total = 1

```


Depois:

```text
total = total + 2;
```


Agora:

```text
total = 3

```


Depois:

```text
3 + 3 = 6

```


E assim por diante.

É como uma **caixa** onde vamos colocando os resultados anteriores junto com o próximo valor.

---

### Acumulador x contador


É importante não confundir **contador** e **acumulador**.

#### Contador

Normalmente serve para controlar quantas vezes o laço foi executado.

```javascript
cont++;
```


- **Exemplo:**

```text
1 → 2 → 3 → 4 → 5

```


#### Acumulador

Serve para acumular um resultado.

```text
total = total + numero;
```


- **Exemplo:**

```text
0
0 + 5 = 5
5 + 3 = 8
8 + 7 = 15

```


**Resumindo**

```text
CONTADOR
→ conta.

ACUMULADOR
→ soma/acumula.

```


---

### Atividade — Somar 10 números


Foi criado o arquivo:

```text
acumuladora.html

```


Estrutura:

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


---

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
        // Contador do loop
        var cont = 1;

        // Acumulador da soma
        var total = 0;

        // Variável para armazenar cada número digitado
        var numero = 0;

        // Informar ao usuário o que ele precisa fazer
        alert('Digite 10 números aleatórios');

        // Criando o laço de repetição
        for (cont = 1; cont <= 10; cont++) {

            numero = parseInt(
                prompt('Digite o ' + cont + 'º número', '')
            );

            total = total + numero;
        }

        // Mostrando o resultado
        document.getElementById('teste').innerHTML += total;
    </script>

</body>
</html>
```


---

**Entendendo o programa passo a passo**

#### Contador

```javascript
var cont = 1;
```


O **contador** controla o número da repetição.

O `for` fará:

```text
1ª repetição
2ª repetição
3ª repetição
...
10ª repetição

```


---

#### Acumulador

```javascript
var total = 0;
```


O **acumulador** começa com `0` porque ainda não existe nenhum número somado.

---

#### Variável temporária

```javascript
var numero = 0;
```


Essa variável guarda apenas o **número digitado na repetição atual**.

Ela não é o acumulador.

- **Por exemplo:**

```text
numero = 10
total = 25

```


O `numero` representa apenas o valor atual.

O `total` representa tudo que já foi acumulado.

---

#### `alert()`

```javascript
alert('Digite 10 números aleatórios');
```


Mostra uma caixa de alerta no navegador.

Serve para informar ao usuário o que ele deve fazer.

---

#### `prompt()`

```javascript
prompt('Digite o ' + cont + 'º número', '')
```


Abre uma caixa para o usuário digitar um valor.

Como `cont` muda a cada repetição, a mensagem também muda:

```text
Digite o 1º número
Digite o 2º número
Digite o 3º número
...
Digite o 10º número

```


---

#### `parseInt()`

O valor recebido pelo `prompt()` é uma String.

Por isso utilizamos:

```javascript
parseInt(...)
```


para transformar o texto recebido em um **número inteiro**.

- **Exemplo:**

```javascript
parseInt('25')
```


resulta em:

```text
25

```


---

#### Acumulando a soma

A linha principal é:

```text
total = total + numero;
```


Imagine que o usuário digite:

```text
10
20
5

```


O programa fará:

```text
total = 0

total = 0 + 10
total = 10

total = 10 + 20
total = 30

total = 30 + 5
total = 35

```


Esse processo continua até os 10 números serem digitados.

---

#### Exibindo o resultado

Depois que o `for` termina:

```javascript
document.getElementById('teste').innerHTML += total;
```


O valor final de `total` é colocado no parágrafo:

```html
<p id="teste">
    A soma de todos os números é:
</p>
```


O `+=` é utilizado porque queremos **manter o texto que já existe** e acrescentar o resultado.

---

### Segundo exercício — Total de vendas


Agora o conceito de acumulador foi aplicado a uma situação mais próxima de um problema real.

O programa deverá:

1. perguntar quantas vendas foram feitas;
2. pedir o valor de cada venda;
3. somar todas as vendas;
4. mostrar o total.

---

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
        /*
            Código exemplo de controle de quantidade de entradas.

            O usuário informa quantas vendas foram feitas no dia.
            Depois digita os valores de cada venda,
            e o programa calcula o total das vendas.
        */

        // Contador do loop
        var cont = 1;

        // Acumulador das vendas
        var total = 0;

        // Valor de cada venda
        var venda = 0;

        // Quantidade de vendas
        var fim = 0;

        // Solicitar ao usuário a quantidade de vendas do dia
        fim = parseInt(
            prompt('Digite a quantidade de vendas', '')
        );

        // Criando o laço de repetição
        for (cont = 1; cont <= fim; cont++) {

            venda = parseFloat(
                prompt('Digite o valor da ' + cont + 'ª venda', '')
            );

            total = total + venda;
        }

        // Exibir o resultado
        document.getElementById('teste').innerHTML += total;
    </script>

</body>
</html>
```


---

#### Entendendo o exercício de vendas

Aqui temos quatro variáveis:

```javascript
var cont = 1;
var total = 0;
var venda = 0;
var fim = 0;
```


Cada uma possui uma função diferente.

| Variável | Função |
|---|---|
| **`cont`** | Controla as repetições |
| **`total`** | Acumula os valores das vendas |
| **`venda`** | Guarda a venda atual |
| `fim` | Informa quantas vendas existem |

---

#### Quantidade de vendas

```javascript
fim = parseInt(
    prompt('Digite a quantidade de vendas', '')
);
```


O usuário informa, por exemplo:

```text
3

```


Então:

```text
fim = 3

```


O `for` será executado três vezes.

---

#### Valor de cada venda

Dentro do `for`:

```javascript
venda = parseFloat(
    prompt('Digite o valor da ' + cont + 'ª venda', '')
);
```


Aqui usamos `parseFloat()` porque uma venda pode possuir casas decimais.

- **Exemplo:**

```text
25.50
10.75
8.90

```


`parseFloat()` converte o texto recebido para um número decimal.

---

**Por que **`parseFloat()` e não **`parseInt()`?**

`parseInt()` trabalha com números inteiros.

- **Exemplo:**

```javascript
parseInt('25')
```


→ `25`

Já `parseFloat()` permite valores com casas decimais:

```javascript
parseFloat('25.50')
```


→ `25.50`

Por isso `parseFloat()` é mais adequado para valores monetários nesse exercício.

---

#### Acumulando as vendas

Suponha que o usuário informe:

```text
Quantidade de vendas: 3

Venda 1: 10.50
Venda 2: 20.00
Venda 3: 5.50

```


O programa fará:

```text
total = 0

total = 0 + 10.50
total = 10.50

total = 10.50 + 20.00
total = 30.50

total = 30.50 + 5.50
total = 36.00

```


Resultado:

```text
O total de vendas foi: 36

```


---

#### Estrutura geral de um acumulador

Um **padrão importante de acumulador** é:

```javascript
var total = 0;

for (...) {
    total = total + valor;
}
```


Também podemos escrever:

```javascript
total += valor;
```


As duas formas representam a mesma ideia:

```text
total = total + valor;
```


e:

```javascript
total += valor;
```


---

#### Padrão mental para exercícios com repetição

Quando um exercício pedir para repetir alguma ação, procurar estas quatro perguntas:

**1. O que controla a repetição?**

Normalmente será o **contador**:

```javascript
var cont = 1;
```


**2. Até quando repetir?**

É a **condição**:

```javascript
cont <= 10
```


**3. O que será feito em cada repetição?**

- **Por exemplo:**

```javascript
numero = parseInt(prompt(...));
```


**4. Preciso guardar/acumular algum resultado?**

Se sim, criar um **acumulador**:

```javascript
var total = 0;
```


e atualizar:

```javascript
total += numero;
```


---

#### Contador e acumulador juntos

É muito comum os dois aparecerem no mesmo programa:

```javascript
var cont = 1;
var total = 0;

for (cont = 1; cont <= 10; cont++) {
    total += numero;
}
```


Nesse caso:

```text
cont
↓
controla quantas vezes o código executa

total
↓
guarda o resultado acumulado

```


Essa combinação de **contador + acumulador** aparece constantemente em exercícios de programação.

---

### `for`, `while` e `do...while` — visão final


**`for`**

```javascript
for (cont = 1; cont <= 10; cont++) {
    // código
}
```


Ideal quando a estrutura do contador já está bem definida.

---

**`while`**

```javascript
while (condicao) {
    // código
}
```


Verifica a condição **antes** de executar.

Pode executar zero vezes.

---

**`do...while`**

```javascript
do {
    // código
} while (condicao);
```


Executa primeiro e verifica depois.

Executa **pelo menos uma vez**.

---

**Resumo Relâmpago**

1. **Laços de repetição** permitem executar um bloco de código várias vezes.
2. `for` reúne início, condição e incremento na mesma estrutura.
3. `while` verifica a condição antes de executar o bloco.
4. `do...while` executa o bloco primeiro e verifica a condição depois.
5. Por isso, `do...while` sempre executa pelo menos uma vez.
6. Um **contador** controla quantas vezes o laço será executado.
7. Um **acumulador** guarda e atualiza um resultado durante as repetições.
8. `+=` pode ser usado para acumular valores ou textos.
9. `parseInt()` converte entradas para números inteiros e `parseFloat()` permite números decimais.
10. O padrão **contador + condição + acumulador** é uma das bases para resolver exercícios de repetição.

---

---

## Vetores (Arrays) — Manipulação, Iteração e Métodos Principais


---

### Visão Geral

Nesta aula, entrei em um dos tópicos mais fundamentais de toda a ciência da computação: os **Vetores (Arrays)**. Aprendi como armazenar múltiplos valores dentro de uma única variável e como utilizar métodos nativos do JavaScript para manipular essas listas.

- **O que é:** Um Vetor (ou Array) é uma estrutura de dados linear que permite guardar uma coleção ordenada de elementos (textos, números, booleanos, objetos ou até outros arrays) sob um único nome de variável.
- **Para que serve:** Evita a necessidade de criar dezenas de variáveis isoladas para guardar dados do mesmo tipo. Em vez de ter `cor1`, `cor2`, `cor3`, agrupamos tudo em um único vetor `cores`.
- **Por que é importante:** Na vida real, os sistemas tratam dados em listas: listas de produtos no carrinho, lista de usuários cadastrados, lista de mensagens de um chat. O domínio de vetores é importante para trabalhar com listas e coleções de dados.
- **Ideia principal da aula:** Aprender a criar vetores (com sintaxe literal e construtores), acessar posições específicas via índice, utilizar a propriedade `.length`, percorrer vetores dinamicamente com laços `for` para montar estruturas HTML e utilizar os métodos `.concat()`, `.unshift()` e `.push()`.

---

### Entendendo o Conceito

Pense em um vetor como uma **caixa organizadora com várias divisórias numeradas**.

```text
Vetor 'cores':
 Index:    [ 0 ]       [ 1 ]       [ 2 ]       [ 3 ]
        ┌───────────┬───────────┬───────────┬───────────┐
Valor:  │ 'Verde'   │ 'Amarelo' │  'Azul'   │ 'Branco'  │
        └───────────┴───────────┴───────────┴───────────┘


```


1. **O Nome do Vetor:** É a etiqueta colada na caixa inteira (`cores`).
2. **Os Elementos:** São os itens guardados dentro de cada divisória (`'Verde'`, `'Amarelo'`).
3. **O Índice (Index):** É o número impresso em cima de cada divisória. **No JavaScript, a contagem de índices sempre começa no número 0**.
4. **O Tamanho (****`length`****):** É a quantidade total de divisórias existentes na caixa (neste exemplo, 4).

#### Analogia do Cotidiano

Imagine um **porta-comprimidos semanal**:

- A caixa inteira é o **Array**.
- Cada gavetinha é uma **posição do vetor**.
- A primeira gavetinha é a posição `0` (Domingo), a segunda é a posição `1` (Segunda), e assim por diante.
- Se você quer tomar o remédio da terça-feira (3º dia), você abre a gaveta de **índice 2**.

---

### Conceitos Fundamentais


**A. Formas de Criar um Vetor**

Existem duas maneiras de declarar um array em JavaScript:

1. **Sintaxe Literal (Recomendada):** Utiliza colchetes `[]`. É a forma mais simples, limpa e performática.

```javascript
   let cores = ['Verde', 'Amarelo', 'Azul'];

```


2. **Sintaxe Construtora:** Utiliza a instrução `new Array()`.

```javascript
   let cores = new Array('Verde', 'Amarelo', 'Azul');

```


---

**B. Acessando Elementos e a Propriedade ****`.length`**

Para acessar um item individual do vetor, passamos o índice desejado dentro de colchetes ao lado do nome do vetor:

- **Primeiro elemento:** Sempre estará no índice `0` (`cores[0]`).
- **Tamanho total:** A propriedade `.length` informa quantos itens o vetor contém.
- **Último elemento:** Como o índice começa em `0`, o último elemento sempre estará na posição **`tamanho - 1`** (`cores[cores.length - 1]`).

---

**C. Métodos Principais de Manipulação de Vetores**

**1. ****`.concat()`**** — Unindo Vetores (Imutável)**

O método `.concat()` junta dois ou mais vetores em uma nova lista.

- **Importante:** Ele **não altera** os arrays originais; ele retorna um **novo** array resultante da fusão.

**2. ****`.unshift()`**** — Adicionando no Início (Mutável)**

O método `.unshift()` insere um ou mais elementos no **começo** (índice 0) do vetor.

- **Efeito colateral:** Ele reindexa todos os elementos antigos para a direita (o que era 0 vira 1, o que era 1 vira 2, etc.) e **modifica o vetor original**.

**3. ****`.push()`**** — Adicionando no Final (Mutável)**

O método `.push()` insere um ou mais elementos no **final** do vetor.

- **Efeito colateral:** Aumenta o tamanho do vetor adicionando os itens após o último elemento existente e **modifica o vetor original**.

---

### Código / Exemplos Práticos


#### Exemplo 1: Declaração e Acesso Direto por Índice


Demonstração das duas formas de declaração e acesso individual a posições do vetor.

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
        // Criando vetor com a sintaxe literal (colchetes)
        let cores1 = ['Verde', 'Amarelo', 'Azul', 'Branco'];

        // Criando vetor com o construtor new Array()
        let cores2 = new Array('Laranja', 'Vermelho', 'Preto', 'Cinza');

        // Exibindo todo o conteúdo do vetor (JavaScript converte para texto separado por vírgulas)
        document.getElementById('teste1').innerHTML += cores1;
        document.getElementById('teste2').innerHTML += cores2;

        // Acessando posições específicas via índice [i]
        document.getElementById('teste3').innerHTML += cores1[1]; // Exibe: Amarelo (2º item)
        document.getElementById('teste4').innerHTML += cores2[2]; // Exibe: Preto (3º item)
    </script>
</body>
</html>
```


---

#### Exemplo 2: Descobrindo o Tamanho e Acessando Limites (`.length`)


Como calcular dinamicamente o total de itens e acessar o primeiro e o último elemento sem saber o tamanho fixo do array.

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

        // Exibindo o tamanho total (quantidade de itens)
        document.getElementById('teste1').innerHTML += cores.length; // Exibe: 4

        // Primeiro item (sempre índice 0)
        document.getElementById('teste2').innerHTML += cores[0]; // Exibe: Verde

        // Último item (tamanho - 1 = índice 3)
        document.getElementById('teste3').innerHTML += cores[cores.length - 1]; // Exibe: Branco
    </script>
</body>
</html>
```


---

#### Exemplo 3: Percorrendo Vetores com `for` para Gerar HTML Dinâmico


Uso do laço de repetição `for` para varrer todos os elementos de um vetor e montar uma lista não ordenada (`<ul><li>...</li></ul>`).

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
        let fim = cores.length; // Armazena a quantidade de elementos (4)
        let resultado = '<ul>';  // Abre a tag da lista HTML

        // O laço inicia em 0 e roda enquanto cont for menor que o tamanho (0, 1, 2, 3)
        for (let cont = 0; cont < fim; cont++) {
            resultado += '<li>' + cores[cont] + '</li>';
        }

        resultado += '</ul>'; // Fecha a tag da lista HTML

        // Injeta a estrutura completa de uma só vez no DOM
        document.getElementById('teste').innerHTML = resultado;
    </script>
</body>
</html>
```


---

#### Exemplo 4: Unindo Vetores com `.concat()`


Unificação de três vetores distintos em um novo vetor sem alterar as variáveis originais.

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

        // Cria um NOVO array unindo vetor1, vetor2 e vetor3
        let resultado = vetor1.concat(vetor2, vetor3);

        // Exibe: 1,2,3,4,5,6,7,8,9
        document.getElementById('teste').innerHTML = resultado;
    </script>
</body>
</html>
```


---

#### Exemplo 5: Adicionando Elementos no Início com `.unshift()`


Inserção de novos elementos no começo do vetor, alterando a estrutura do array original.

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

        document.getElementById('teste1').innerHTML += vetor; // Exibe: 2,3,4,5,6

        // Adiciona 0 e 1 no início do array
        vetor.unshift(0, 1);

        document.getElementById('teste2').innerHTML += vetor; // Exibe: 0,1,2,3,4,5,6
    </script>
</body>
</html>
```


---

#### Exemplo 6: Adicionando Elementos no Final com `.push()`


Inserção de novos elementos no final do vetor.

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

        document.getElementById('teste1').innerHTML += vetor; // Exibe: 1,2,3,4,5

        // Adiciona 6 e 7 no final do array
        vetor.push(6, 7);

        document.getElementById('teste2').innerHTML += vetor; // Exibe: 1,2,3,4,5,6,7
    </script>
</body>
</html>
```


---

#### Exemplo 7: Atividade Prática — Gerenciador de Times de Futebol


Exercício integrando a declaração de vetores e a aplicação combinada dos métodos `.unshift()` e `.push()`.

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
        // 1. Criar vetor inicial com 4 times de futebol
        let times = ['Corinthians', 'Palmeiras', 'Grêmio', 'Vasco'];
        document.getElementById('timesi').innerHTML += times.join(', ');

        // 2. Inserir 2 times no início do vetor
        times.unshift('Flamengo', 'Ceará');
        document.getElementById('timec').innerHTML += times.join(', ');

        // 3. Inserir 2 times no final do vetor
        times.push('Fortaleza', 'Internacional');
        document.getElementById('timef').innerHTML += times.join(', ');
    </script>
</body>
</html>
```


---

### Desmontando o Código

**A. Desmontando a Fórmula do Último Elemento: ****`cores[cores.length - 1]`**

1. Suponha que o vetor `cores` possua 4 elementos: `['Verde', 'Amarelo', 'Azul', 'Branco']`.
2. A propriedade `cores.length` retorna **`4`** (quantidade total de itens).
3. As posições válidas dos índices são: `0`, `1`, `2` e `3`.
4. Se tentássemos acessar `cores[4]`, o JavaScript retornaria `undefined`, pois a posição 4 não existe!
5. Subtraindo `1` do tamanho total (`4 - 1`), obtemos o índice exato **`3`**, que corresponde à última posição (`'Branco'`).

---

**B. Desmontando a Iteração do Laço ****`for`**** com Array:**

```javascript
for (let cont = 0; cont < fim; cont++) {
    resultado += '<li>' + cores[cont] + '</li>';
}
```


- **`let cont = 0`**: O contador começa obrigatoriamente em `0`, porque o primeiro índice de um array é `0`.
- **`cont < fim`**: A condição usa o operador estritamente menor `<` (e não `<=`). Se `fim = 4`, o laço vai rodar para `cont` valendo `0`, `1`, `2` e `3`. Quando `cont` virar `4`, o teste `4 < 4` resulta em `false` e o laço para, evitando acessar um índice inexistente.
- **`cores[cont]`**: A cada volta, a variável `cont` assume o valor do índice atual, resgatando a cor daquela posição exata.

---

**C. Desmontando a diferença entre ****`.concat()`****, ****`.unshift()`**** e ****`.push()`****:**

- `let novo = v1.concat(v2)` ➔ Preserva `v1` e `v2` intactos. Cria uma terceira variável `novo` na memória RAM.
- `v1.unshift('X')` ➔ Pega o vetor `v1` existente, empurra todos os itens uma casa para a direita e grava `'X'` no índice `0`.
- `v1.push('Y')` ➔ Pega o vetor `v1` existente e pendura `'Y'` logo após o último item.

---

### Passo a Passo: Construindo uma Lista HTML a partir de um Array


```javascript
1. Declarar o Vetor:
   Crie o vetor com os dados brutos (ex: let produtos = ['Arroz', 'Feijão', 'Batata']).

2. Criar a Variável Acumuladora de HTML:
   Inicialize uma string com a tag de abertura da lista: let html = '<ul>';

3. Medir o Tamanho do Vetor:
   Armazene o tamanho em uma variável para evitar reavaliar a propriedade a cada volta: let total = produtos.length;

4. Percorrer o Vetor com o Laço For:
   Crie um laço que vai de index = 0 até index < total.
   A cada volta, concatene a tag <li>: html += `<li>${produtos[index]}</li>`;

5. Fechar a Tag da Lista:
   Após a saída do laço, adicione a tag de fechamento: html += '</ul>';

6. Injetar no DOM:
   Use document.getElementById('id').innerHTML = html para renderizar a lista na tela de uma só vez.


```


---

### Tabelas Comparativas


#### Comparativo de Métodos de Arrays

| Método | Onde adiciona / une? | Altera o Array original? | O que retorna? |
|---|---|---|---|
| **`.concat()`** | Une múltiplos Arrays | ❌ **Não** | Um **novo Array** |
| **`.unshift()`** | Adiciona no **início** | ✅ **Sim** | O novo `length` |
| **`.push()`** | Adiciona no **final** | ✅ **Sim** | O novo `length` | Adiciona no **final**             | ✅ **Sim** (Mutável)  | Retorna o **novo tamanho** (`length`) do array. |

---

#### Formas de Declaração de Vetores

| **SintaxeExemploRecomendaçãoMotivo** |                               |                             |                                                                                                       |
| ------------------------------------ | ----------------------------- | --------------------------- | ----------------------------------------------------------------------------------------------------- |
| \*\*Literal `[]**`                   | `let a = [1, 2, 3];`          | ⭐ **Altamente Recomendado** | Sintaxe mais rápida, enxuta e padrão da indústria.                                                    |
| \*\*Construtor `new Array()**`       | `let a = new Array(1, 2, 3);` | ⚠️ **Evitar**               | Mais verboso e pode gerar comportamentos confusos se passado apenas um número inteiro `new Array(5)`. |

---

### Erros Comuns e Cuidados


**1. Tentar Acessar o Último Elemento Usando ****`array[array.length]`**

- **Incorreto:** `let ultimo = cores[cores.length];`
- **Resultado:** Retorna `undefined`.
- **Motivo:** Se um array tem 4 elementos, seus índices são `0, 1, 2, 3`. A propriedade `.length` vale `4`. Tentar acessar `cores[4]` busca uma posição que não existe.
- **Correto:** `let ultimo = cores[cores.length - 1];`

**2. Acreditar que ****`.concat()`**** Altera o Vetor Original**

- **Incorreto:**

```javascript
  let v1 = [1, 2];
  let v2 = [3, 4];
  v1.concat(v2); // Tenta concatenar sem guardar a resposta
  console.log(v1); // Exibe [1, 2] - O vetor não mudou!

```


- **Correto:**

```javascript
  let resultado = v1.concat(v2); // O retorno precisa ser armazenado numa variável

```


**3. Usar ****`<=`**** no Laço ****`for`**** com ****`.length`**

- **Incorreto:** `for (let i = 0; i <= cores.length; i++)`
- **Sintoma:** O laço tenta dar uma volta a mais do que a quantidade de itens, gerando uma tag `<li>undefined</li>` no final da lista.
- **Correto:** Usar obrigatoriamente `<` (`i < cores.length`) ou subtrair 1 (`i <= cores.length - 1`).

---

### Correções Técnicas das Anotações

Foram feitas as seguintes correções diretas nos trechos fornecidos do rascunho original:

1. **Ortografia de Nomes de Times e Variáveis:** Corrigida a grafia de `'Corinthias'` para `'Corinthians'` na Atividade 4 e separados todos os nomes de variáveis colados (`varcores`, `varvetor`, `varresultado`).
2. **Uso de ****`.join(', ')`**** na Exibição:** Ao exibir o array no DOM em tarefas textuais, é boa prática utilizar o método `.join(', ')` para adicionar espaço entre as vírgulas, melhorando a legibilidade na tela do navegador (ex: `Corinthians, Palmeiras` em vez de `Corinthians,Palmeiras`).
3. **Comentário sobre ****`new Array()`****:** Na anotação original constava que `new Array` *"pode ser sobrescrito"*. A explicação foi ajustada tecnicamente: o método construtor cria uma instância da classe `Array`, mas pode apresentar comportamentos ambíguos quando invocado com um único argumento numérico `new Array(5)` (que cria um array vazio de 5 posições, e não um array com o número 5).
4. **Substituição de ****`var`**** por ****`let`****:** Todas as declarações de vetores foram atualizadas para a sintaxe moderna `let` / `const`.

---

### Aprofundamento e Boas Práticas

**A. O Método Moderno ****`.at()`**** para Índices Negativos**

No JavaScript moderno (ES2022+), existe um método alternativo para acessar o último elemento sem precisar escrever `array[array.length - 1]`. É o método **`.at()`**:

```javascript
let cores = ['Verde', 'Amarelo', 'Azul', 'Branco'];

// Acessa o último elemento passando índice negativo
console.log(cores.at(-1)); // Exibe: 'Branco'
console.log(cores.at(-2)); // Exibe: 'Azul' (penúltimo)
```


**B. O Operador Spread (****`...`****) como alternativa ao ****`.concat()`**** e ****`.push()`**

Em projetos modernos com ES6+, costuma-se usar o **Operador Spread (****`...`****)** para unificar vetores. Ele "desempacota" os itens de um array dentro de outro:

```javascript
let v1 = [1, 2, 3];
let v2 = [4, 5, 6];

// Unindo vetores com Spread operator
let juncao = [...v1, ...v2]; // Resulta em [1, 2, 3, 4, 5, 6]

// Adicionando item no início sem unshift
let novoInicio = ['Zero', ...v1]; // Resulta em ['Zero', 1, 2, 3]
```


---

### Resumo Relâmpago

1. Vetores (Arrays) armazenam múltiplos valores organizados sob um único nome de variável.
2. A criação de vetores deve ser feita preferencialmente pela sintaxe literal de colchetes `[]`.
3. A contagem de índices no JavaScript sempre inicia na posição `0`.
4. A propriedade `.length` retorna a quantidade total de elementos presentes no vetor.
5. O último elemento do vetor é acessado dinamicamente através da fórmula `array[array.length - 1]`.
6. Para percorrer um vetor com laços `for`, a condição de parada deve ser `índice < array.length`.
7. O método `.concat()` une dois ou mais vetores em um novo array sem alterar os originais.
8. O método `.unshift()` insere elementos no início do vetor e altera o array original.
9. O método `.push()` insere elementos no final do vetor e altera o array original.
10. Injetar o HTML gerado pelo laço `for` de uma só vez no DOM evita lentidão na página web.

---

---

### Referência rápida — Arrays

| Conceito / Método | Função |
|---|---|
| **Array `[]`** | Armazena vários valores em uma única variável |
| **Índice** | Identifica a posição de um elemento; começa em `0` |
| **`.length`** | Retorna a quantidade de elementos |
| **`array[array.length - 1]`** | Acessa o último elemento |
| **`.concat()`** | Une Arrays sem alterar os originais |
| **`.unshift()`** | Adiciona elementos no início |
| **`.push()`** | Adiciona elementos no final |
| **`.at(-1)`** | Acessa o último elemento usando índice negativo |
| **`for`** | Percorre os elementos do Array |
| **Spread `...`** | Expande os elementos de um Array |

### Guia Rápido de Memorização


- **Criar Array:** `let lista = ['A', 'B', 'C'];`
- **Primeiro Item:** `lista[0]`
- **Último Item:** `lista[lista.length - 1]` ou `lista.at(-1)`
- **Tamanho do Array:** `lista.length`
- **Adicionar no Início (Começo):** `lista.unshift('Item')`
- **Adicionar no Final (Fim):** `lista.push('Item')`
- **Juntar dois Arrays:** `let novo = array1.concat(array2)`
- **Estrutura para Percorrer Array:**

```javascript
  for (let i = 0; i < array.length; i++) {
      console.log(array[i]);
  }
```

---

*Documentação produzida durante o Curso Técnico de Informática — Senac Tatuapé*
