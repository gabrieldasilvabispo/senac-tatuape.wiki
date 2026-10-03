

Wiki javascript v2 · MD
# ⚡ JavaScript — Curso Técnico de Informática | Senac Tatuapé
 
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
- [Vetores (Arrays) — Manipulação e Métodos](#vetores-arrays--manipulação-e-métodos)
- [Controle de Fluxo (break/continue), Funções e Modularização](#controle-de-fluxo-breakcontinue-funções-e-modularização)
- [Funções com Condicional, Validação de Formulários e Objetos](#funções-com-condicional-validação-de-formulários-e-objetos)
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
 
## Operadores e Estruturas Condicionais
 
### Operadores Comparativos na Prática
 
Toda comparação em JavaScript retorna um valor booleano (`true` ou `false`).
 
```javascript
var a = 1;
var b = 1;
var c = '1';   // String, não Number
var d = 2;
 
a == b    // true  — mesmo valor
a === c   // false — valores "iguais" mas tipos diferentes (Number vs String)
a === b   // true  — mesmo valor e mesmo tipo
a >= b    // true
a >= d    // false
a <= c    // true  — compara valor após conversão
```
 
| Operador | Significado |
|---|---|
| `==` | Igual em valor (permite conversão de tipo) |
| `===` | Igual em valor **e** tipo |
| `!=` | Diferente em valor |
| `!==` | Diferente em valor ou tipo |
| `>`, `<`, `>=`, `<=` | Comparações numéricas |
 
> 💡 Em JavaScript moderno, prefira sempre `===` para evitar conversões automáticas inesperadas.
 
---
 
### Operadores Aritméticos — Conversões Automáticas
 
O operador `+` pode significar **adição** ou **concatenação**, dependendo dos tipos envolvidos.
 
```javascript
// Número + número = adição
1 + 2           // 3
 
// Booleano + número = adição (true vira 1, false vira 0)
true + 1        // 2
 
// Booleano + Booleano = adição
false + false   // 0
false + true    // 1
true + true     // 2
 
// Número + String = concatenação
5 + 'Senac'          // '5Senac'
 
// String + String = concatenação
'Senac' + 'JavaScript'   // 'SenacJavaScript'
 
// String + Booleano = concatenação
'Senac ' + false     // 'Senac false'
```
 
| Expressão | Resultado | Regra |
|---|---|---|
| `1 + 2` | `3` | Ambos números → soma |
| `true + 1` | `2` | Booleano vira número (`true`=1, `false`=0) |
| `5 + 'Senac'` | `'5Senac'` | Qualquer valor + String → concatenação |
 
> 💡 **Regra prática:** se um dos operandos do `+` for `String`, o JavaScript converte o outro valor em texto e concatena. Só realiza soma numérica quando **nenhum** dos dois lados é `String`.
 
---
 
### Operadores Lógicos — Além de true/false
 
| Operador | Nome | Comportamento |
|---|---|---|
| `&&` | AND (E) | Retorna o **primeiro valor falsy**, ou o último valor se todos forem truthy |
| `\|\|` | OR (OU) | Retorna o **primeiro valor truthy**, ou o último valor se todos forem falsy |
| `!` | NOT (NÃO) | Inverte o valor lógico |
 
```javascript
true && true     // true
false && true    // false
 
'Senac' && 'JavaScript'   // 'JavaScript' — ambos truthy, retorna o último
false && 'Senac'          // false — já é falsy, para aí
 
true || false    // true
'Senac' || 'JavaScript'   // 'Senac' — primeiro já é truthy
 
!true       // false
!'Senac'    // false (String não vazia é truthy)
```
 
> 💡 **Importante:** `&&` e `||` não retornam necessariamente `true`/`false` — podem retornar um dos próprios valores da expressão. Isso é muito usado em JavaScript para definir valores padrão.
 
#### Valores truthy e falsy
 
Em contextos lógicos (condições, `&&`, `||`), todo valor em JavaScript é tratado como verdadeiro (*truthy*) ou falso (*falsy*):
 
| Truthy | Falsy |
|---|---|
| `true` | `false` |
| `'Senac'` (string não vazia) | `''` (string vazia) |
| `1`, `-1`, qualquer número ≠ 0 | `0` |
| objetos e arrays | `null` |
| — | `undefined` |
| — | `NaN` |
 
> 💡 **Como lembrar:** `&&` "procura um valor falsy" (para no primeiro que encontrar); `||` "procura um valor truthy" (para no primeiro que encontrar).
 
---
 
### Estrutura Condicional Simples — if
 
```javascript
var media = 7;
var resposta = '';
 
if (media >= 7) {
    resposta = 'Aprovado(a)';
}
```
 
Se a condição for verdadeira, o bloco `{ }` é executado. Se for falsa, nada acontece.
 
---
 
### Condicional Composta — if...else
 
```javascript
var media = 6;
var resposta = '';
 
if (media >= 7) {
    resposta = 'Aprovado(a)';
} else {
    resposta = 'Reprovado(a)';
}
```
 
Dois caminhos: se verdadeiro, executa um bloco; se falso, executa outro.
 
---
 
### if...else if...else — Múltiplas condições
 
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
 
O JavaScript verifica as condições **de cima para baixo** e para na primeira verdadeira:
 
```
7 ou mais         → Aprovado(a)
6 até menos de 7  → Recuperação
menos de 6        → Reprovado(a)
```
 
---
 
### Condicional Ternário — Forma curta
 
```javascript
condicao ? valorSeVerdadeiro : valorSeFalso;
```
 
```javascript
var media = 7;
var resultado = (media >= 7) ? 'Aprovado(a)' : 'Reprovado(a)';
```
 
#### Ternário aninhado
 
```javascript
var media = 6;
var resultado = (media >= 7)
    ? 'Aprovado(a)'
    : (media >= 6)
        ? 'Recuperação'
        : 'Reprovado(a)';
```
 
> ⚠️ Ternário aninhado funciona, mas com muitas condições, `if...else if...else` costuma ser mais legível.
 
---
 
### Condicional de Escolha — switch
 
Usado quando existem vários valores específicos a comparar.
 
```javascript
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
    // ... demais casos
    default:
        resposta = 'Dia da semana não existe.';
}
```
 
| Palavra-chave | Função |
|---|---|
| `case valor:` | Define uma opção possível |
| `break` | Interrompe o `switch` após o caso executado |
| `default` | Executado quando nenhum `case` corresponde |
 
> ⚠️ **Sem `break`, o JavaScript continua executando os próximos `case`** ("fall-through") — um dos erros mais comuns com `switch`.
 
#### prompt() e parseInt()
 
```javascript
dia = parseInt(prompt('Digite um número entre 1 e 7', ''));
```
 
| Função | O que faz |
|---|---|
| `prompt('texto', '')` | Abre uma caixa de diálogo do navegador pedindo uma informação — retorna sempre `String` |
| `parseInt(valor)` | Converte texto para número inteiro |
 
> 💡 `prompt()` é um recurso do **navegador** — não funciona em programas executados apenas pelo Node.js (que usa `readline` em vez disso).
 
---
 
### Comparando as Estruturas Condicionais
 
| Estrutura | Quando usar |
|---|---|
| `if` | Verificar uma única condição |
| `if...else` | Dois caminhos possíveis |
| `if...else if...else` | Várias condições em sequência |
| Ternário `? :` | Decisões simples e curtas |
| `switch` | Vários valores específicos para comparar |
 
### Fluxo mental para resolver exercícios
 
```
1. Quais são os dados?
2. Quais são os tipos desses dados?
3. Preciso fazer algum cálculo?
4. Preciso comparar valores?
5. Preciso tomar uma decisão?
6. Tenho duas possibilidades ou várias?
7. Escolho a estrutura adequada
8. Exibo o resultado
```
 
### Referência rápida — Operadores e Condicionais
 
| Conceito | Função |
|---|---|
| `==` / `===` | Compara valor / compara valor e tipo |
| `>`, `<`, `>=`, `<=` | Comparações |
| `+` | Soma números ou concatena valores |
| `&&`, `\|\|`, `!` | E, OU, NÃO lógicos |
| `if` / `else` / `else if` | Estruturas de decisão |
| `? :` | Operador ternário |
| `switch` / `case` / `break` / `default` | Escolha entre valores específicos |
| `prompt()` | Solicita valor ao usuário (navegador) |
| `parseInt()` | Converte para número inteiro |
 
---
 
## Laços de Repetição e Variáveis Acumuladoras
 
### Por que usar laços?
 
Sem laço, mostrar números de 1 a 50 exigiria 50 linhas repetidas de `document.write()`. Com um laço, o JavaScript repete automaticamente.
 
### Os três laços principais
 
| Laço | Verifica condição | Estrutura | Executa ao menos 1 vez? |
|---|---|---|---|
| `for` | Antes | Início + condição + incremento juntos | ❌ Não |
| `while` | Antes | Condição separada | ❌ Não |
| `do...while` | Depois | Código + condição no final | ✅ Sim |
 
---
 
### Laço for
 
```javascript
for (início; condição; incremento) {
    // código repetido
}
```
 
**Exemplo — tabuada:**
 
```javascript
var num = 5;
var cont = 1;
var resposta = '';
 
for (cont = 1; cont <= 10; cont++) {
    resposta += num + ' x ' + cont + ' = ' + (num * cont) + '<br>';
}
 
document.getElementById('tabuada').innerHTML = resposta;
```
 
| Parte | Função |
|---|---|
| `cont = 1` | Início — contador começa em 1 |
| `cont <= 10` | Condição — repete enquanto verdadeira |
| `cont++` | Incremento — executado ao fim de cada repetição |
 
#### O operador +=
 
```javascript
resposta += 'texto';
// equivale a:
resposta = resposta + 'texto';
```
 
Acrescenta ao conteúdo já existente — essencial para acumular resultados durante um laço.
 
---
 
### Laço do...while
 
```javascript
do {
    // código — executa PRIMEIRO
} while (condição);
```
 
```javascript
var num = 5, cont = 1, resposta = '';
 
do {
    resposta += num + ' x ' + cont + ' = ' + (num * cont) + '<br>';
    cont++;
} while (cont <= 10);
```
 
> 💡 O `do...while` executa o bloco **antes** de verificar a condição — por isso sempre roda pelo menos uma vez, mesmo que a condição já comece falsa.
 
**Exemplo da diferença:**
 
```javascript
var cont = 11;
 
for (cont; cont <= 10; cont++) {
    console.log('Executando: ' + cont);   // NUNCA executa — 11 <= 10 é falso
}
 
var cont2 = 11;
do {
    console.log('Executando: ' + cont2);  // executa 1 vez, mesmo com condição falsa
    cont2++;
} while (cont2 <= 10);
```
 
> 💡 **Quando usar `do...while`:** quando uma ação precisa acontecer pelo menos uma vez antes de checar a condição — como pedir uma informação ao usuário e só depois validar se ela está correta.
 
---
 
### Laço while
 
```javascript
while (condição) {
    // código repetido
}
```
 
```javascript
var num = 5, cont = 1, resposta = '';
 
while (cont <= 10) {
    resposta += num + ' x ' + cont + ' = ' + (num * cont) + '<br>';
    cont++;
}
```
 
> ⚠️ **Cuidado com loop infinito:** se a variável usada na condição nunca for alterada dentro do laço, a condição nunca se torna falsa e o programa trava.
 
```javascript
// ERRADO — loop infinito (cont nunca muda)
var cont = 1;
while (cont <= 10) {
    console.log(cont);
}
 
// CORRETO
var cont = 1;
while (cont <= 10) {
    console.log(cont);
    cont++;
}
```
 
---
 
### Comparação final dos três laços
 
```
FOR        → "Sei a estrutura da repetição."
WHILE      → "Enquanto isso for verdadeiro, continue."
DO...WHILE → "Faça primeiro; depois veja se continua."
```
 
---
 
### Variável Acumuladora
 
Uma variável acumuladora guarda e **atualiza um resultado ao longo de várias repetições**.
 
```javascript
var total = 0;
 
total = total + 1;   // total = 1
total = total + 2;   // total = 3
total = total + 3;   // total = 6
```
 
#### Contador vs Acumulador
 
| | Contador | Acumulador |
|---|---|---|
| Função | Controla quantas vezes o laço executou | Guarda um resultado acumulado |
| Exemplo | `cont++` → 1, 2, 3, 4... | `total += numero` → soma crescente |
 
> 💡 É muito comum os dois aparecerem juntos no mesmo programa: o contador controla **quantas vezes** repetir, o acumulador guarda **o que foi calculado**.
 
---
 
### Exercício — Somar 10 números digitados
 
```javascript
var cont = 1;
var total = 0;
var numero = 0;
 
alert('Digite 10 números aleatórios');
 
for (cont = 1; cont <= 10; cont++) {
    numero = parseInt(prompt('Digite o ' + cont + 'º número', ''));
    total = total + numero;
}
 
document.getElementById('teste').innerHTML += total;
```
 
| Função | O que faz |
|---|---|
| `alert('texto')` | Mostra uma caixa de alerta no navegador |
| `prompt('texto', '')` | Pede um valor ao usuário — retorna `String` |
| `parseInt(valor)` | Converte para número inteiro |
 
---
 
### Exercício — Total de vendas (parseFloat)
 
```javascript
var cont = 1, total = 0, venda = 0, fim = 0;
 
fim = parseInt(prompt('Digite a quantidade de vendas', ''));
 
for (cont = 1; cont <= fim; cont++) {
    venda = parseFloat(prompt('Digite o valor da ' + cont + 'ª venda', ''));
    total = total + venda;
}
 
document.getElementById('teste').innerHTML += total;
```
 
#### parseInt() vs parseFloat()
 
| Função | Converte para | Exemplo |
|---|---|---|
| `parseInt('25')` | Número inteiro | `25` |
| `parseFloat('25.50')` | Número decimal | `25.50` |
 
> 💡 Use `parseFloat()` sempre que o valor puder ter casas decimais — como preços e medidas. `parseInt()` descartaria a parte decimal.
 
---
 
### Padrão mental para exercícios de repetição
 
```
1. O que controla a repetição?       → var cont = 1;
2. Até quando repetir?                → cont <= 10
3. O que é feito em cada repetição?   → numero = parseInt(prompt(...));
4. Preciso acumular algo?             → total += numero;
```
 
### Referência rápida — Laços e Acumuladores
 
| Conceito | Função |
|---|---|
| `for (init; cond; incr)` | Laço com estrutura completa em uma linha |
| `while (cond) { }` | Verifica antes, pode não executar |
| `do { } while (cond)` | Executa antes, sempre roda 1+ vez |
| `contador` | Controla quantas repetições ocorreram |
| `acumulador` | Guarda resultado somado ao longo do laço |
| `+=` | Acumula valor ou texto |
| `alert()` | Exibe aviso no navegador |
| `prompt()` | Pede entrada ao usuário (navegador) |
| `parseInt()` | Converte para inteiro |
| `parseFloat()` | Converte para decimal |
 
---
 
## Vetores (Arrays) — Manipulação e Métodos
 
### O que é um Array?
 
Um **Array** é uma estrutura que guarda uma coleção ordenada de elementos sob um único nome de variável — evita criar `cor1`, `cor2`, `cor3` separadamente.
 
```
Vetor 'cores':
 Índice:   [0]         [1]          [2]        [3]
        ┌───────────┬───────────┬───────────┬───────────┐
Valor:  │ 'Verde'   │ 'Amarelo' │  'Azul'   │ 'Branco'  │
        └───────────┴───────────┴───────────┴───────────┘
```
 
> **Analogia:** um porta-comprimidos semanal — a caixa inteira é o Array, cada gavetinha é uma posição. A primeira gaveta é o índice `0` (Domingo), a segunda é `1` (Segunda)...
 
### Criando um Array
 
```javascript
// Sintaxe literal — recomendada
let cores = ['Verde', 'Amarelo', 'Azul'];
 
// Sintaxe construtora — evitar
let cores2 = new Array('Verde', 'Amarelo', 'Azul');
```
 
> ⚠️ `new Array(5)` com um único número não cria um array com o valor `5` — cria um array **vazio com 5 posições**. Esse comportamento ambíguo é uma das razões para preferir a sintaxe literal `[]`.
 
---
 
### Acessando Elementos e .length
 
```javascript
let cores = ['Verde', 'Amarelo', 'Azul', 'Branco'];
 
cores[0]              // 'Verde' — primeiro elemento (sempre índice 0)
cores.length           // 4 — quantidade total de elementos
cores[cores.length - 1] // 'Branco' — último elemento
```
 
> ⚠️ **Erro comum:** `cores[cores.length]` (sem o `-1`) tenta acessar uma posição que **não existe** e retorna `undefined`. Com 4 elementos, os índices válidos são `0, 1, 2, 3` — não `4`.
 
---
 
### Percorrendo um Array com for
 
```javascript
let cores = ['Verde', 'Amarelo', 'Azul', 'Branco'];
let fim = cores.length;
let resultado = '<ul>';
 
for (let cont = 0; cont < fim; cont++) {
    resultado += '<li>' + cores[cont] + '</li>';
}
 
resultado += '</ul>';
document.getElementById('teste').innerHTML = resultado;
```
 
> ⚠️ **Erro comum:** usar `cont <= cores.length` (com `<=`) faz o laço rodar uma vez a mais que o array tem posições, gerando `cores[4]` → `undefined`. Use sempre `<` (estritamente menor) na condição.
 
---
 
### Métodos de Manipulação
 
| Método | Onde adiciona/une | Altera o original? | Retorna |
|---|---|---|---|
| `.concat()` | Une múltiplos arrays | ❌ Não | Um **novo** array |
| `.unshift()` | Adiciona no início | ✅ Sim | O novo `.length` |
| `.push()` | Adiciona no final | ✅ Sim | O novo `.length` |
 
#### .concat() — Unindo arrays (imutável)
 
```javascript
let vetor1 = [1, 2, 3];
let vetor2 = [4, 5, 6];
let vetor3 = [7, 8, 9];
 
let resultado = vetor1.concat(vetor2, vetor3);
// resultado: [1,2,3,4,5,6,7,8,9]
// vetor1, vetor2 e vetor3 permanecem intactos
```
 
> ⚠️ **Erro comum:** chamar `v1.concat(v2)` sem guardar o retorno em variável não altera `v1` — o resultado precisa ser armazenado: `let novo = v1.concat(v2)`.
 
#### .unshift() — Adicionando no início (mutável)
 
```javascript
let vetor = [2, 3, 4, 5, 6];
vetor.unshift(0, 1);
// vetor agora: [0, 1, 2, 3, 4, 5, 6]
```
 
Reindexa todos os elementos existentes para a direita.
 
#### .push() — Adicionando no final (mutável)
 
```javascript
let vetor = [1, 2, 3, 4, 5];
vetor.push(6, 7);
// vetor agora: [1, 2, 3, 4, 5, 6, 7]
```
 
---
 
### Exercício — Gerenciador de times
 
```javascript
let times = ['Corinthians', 'Palmeiras', 'Grêmio', 'Vasco'];
 
times.unshift('Flamengo', 'Ceará');
// ['Flamengo', 'Ceará', 'Corinthians', 'Palmeiras', 'Grêmio', 'Vasco']
 
times.push('Fortaleza', 'Internacional');
// [...'Grêmio', 'Vasco', 'Fortaleza', 'Internacional']
 
document.getElementById('teste').innerHTML += times.join(', ');
```
 
> 💡 `.join(', ')` transforma o array em texto com um separador legível — sem ele, o array vira texto separado só por vírgulas coladas (`Flamengo,Ceará,...`).
 
---
 
### Passo a passo — Array para lista HTML
 
```
1. Declarar o vetor com os dados
2. Criar uma variável acumuladora de HTML: let html = '<ul>';
3. Guardar o tamanho: let total = vetor.length;
4. Percorrer com for (índice < total) e concatenar <li>
5. Fechar a tag: html += '</ul>';
6. Injetar no DOM de uma vez: elemento.innerHTML = html;
```
 
> 💡 Montar toda a string primeiro e injetar no DOM **uma única vez** ao final é mais eficiente do que atualizar o `innerHTML` a cada volta do laço.
 
---
 
### Aprofundamento — Recursos modernos
 
#### .at() — Índices negativos (ES2022+)
 
```javascript
let cores = ['Verde', 'Amarelo', 'Azul', 'Branco'];
 
cores.at(-1)   // 'Branco' — último elemento
cores.at(-2)   // 'Azul'   — penúltimo
```
 
Alternativa mais legível a `cores[cores.length - 1]`.
 
#### Spread operator (...) — alternativa a concat/push
 
```javascript
let v1 = [1, 2, 3];
let v2 = [4, 5, 6];
 
let juncao = [...v1, ...v2];       // [1,2,3,4,5,6] — como concat()
let novoInicio = ['Zero', ...v1];  // ['Zero',1,2,3] — como unshift()
```
 
---
 
### Erros Comuns
 
| Erro | Correção |
|---|---|
| `array[array.length]` | Use `array[array.length - 1]` |
| `v1.concat(v2)` sem guardar retorno | `let novo = v1.concat(v2)` |
| `for (i = 0; i <= array.length; i++)` | Use `i < array.length` |
| Achar que `.concat()` altera o original | `.concat()` é imutável — só `.unshift()` e `.push()` alteram |
 
---
 
### Referência rápida — Arrays
 
| Conceito / Método | Função |
|---|---|
| `let a = [1, 2, 3]` | Cria array (sintaxe literal — recomendada) |
| Índice | Posição do elemento — começa em `0` |
| `.length` | Quantidade de elementos |
| `array[array.length - 1]` | Acessa o último elemento |
| `.at(-1)` | Acessa o último elemento (sintaxe moderna) |
| `.concat()` | Une arrays sem alterar os originais |
| `.unshift()` | Adiciona elementos no início (altera o original) |
| `.push()` | Adiciona elementos no final (altera o original) |
| `.join(', ')` | Transforma o array em texto legível |
| Spread `...` | Expande os elementos de um array |
| `for (let i = 0; i < array.length; i++)` | Estrutura padrão para percorrer um array |
 
---
 
## Controle de Fluxo (break/continue), Funções e Modularização
 
### Ideia principal
 
Três pontos de organização de código: **controle de fluxo** dentro de laços (`break`/`continue`), **funções** reutilizáveis (com e sem parâmetros) e **modularização** (separar JS do HTML em arquivos `.js` externos).
 
> 💡 **DRY — Don't Repeat Yourself:** funções existem justamente para evitar repetir o mesmo código em vários lugares.
 
---
 
### break — Interrompendo o laço
 
```javascript
for (let cont = 0; cont <= 10; cont++) {
    if (cont === 8) {
        break;
    }
    // resto do código
}
```
 
Quando `cont` chega a 8, o laço é **encerrado completamente** — as iterações restantes (8, 9, 10) nunca acontecem.
 
```
0 → 1 → 2 → 3 → 4 → 5 → 6 → 7 → break (laço termina aqui)
```
 
> ⚠️ Após o `break`, nenhuma iteração seguinte é executada — o laço simplesmente acaba.
 
---
 
### continue — Pulando uma iteração
 
```javascript
for (let cont = 0; cont <= 10; cont++) {
    if (cont === 8) {
        continue;
    }
    // resto do código
}
```
 
O valor 8 é **ignorado**, mas o laço continua normalmente para 9 e 10.
 
```
0 → 1 → 2 → 3 → 4 → 5 → 6 → 7 → (pula o 8) → 9 → 10
```
 
### break vs continue
 
| | `break` | `continue` |
|---|---|---|
| Ação | Encerra o laço completamente | Pula somente a iteração atual |
| O laço continua? | ❌ Não | ✅ Sim |
| Uso comum | Parar uma busca ao encontrar algo | Ignorar um valor específico e seguir processando |
 
> 💡 **Como lembrar:** `break` → PARA o laço. `continue` → PULA apenas uma volta.
 
---
 
### Funções em JavaScript
 
Uma função é um **bloco de código reutilizável** criado para executar uma tarefa — pode receber dados, processá-los e devolver um resultado.
 
```
ENTRADAS (parâmetros)
        ↓
   [ FUNÇÃO ]
   processa a lógica
        ↓
SAÍDA (return)
```
 
> **Analogia do micro-ondas:** o micro-ondas é a função; o prato e o tempo configurado são os parâmetros; o aquecimento é o corpo da função; o alimento pronto é o `return`. Um botão de "Pipoca" pré-configurado é como uma função **sem parâmetros** — já tem um comportamento definido.
 
### Anatomia de uma função
 
```javascript
function nomeDaFuncao(parametro1, parametro2) {
    let resultado = parametro1 + parametro2;
    return resultado;
}
```
 
| Parte | Significado |
|---|---|
| `function` | Palavra-chave para declarar a função |
| `nomeDaFuncao` | Identifica a função para poder chamá-la depois |
| Parâmetros | Variáveis locais que recebem os dados enviados |
| Corpo | Instruções executadas pela função |
| `return` | Devolve um resultado **e encerra** a execução da função |
 
> 💡 Se uma função não tiver `return`, ela ainda executa suas instruções, mas o valor retornado será `undefined`.
 
### Parâmetros vs Argumentos
 
```javascript
function Soma(a, b) {
    return a + b;
}
 
Soma(num1, num2);
```
 
| Conceito | Exemplo | O que é |
|---|---|---|
| **Parâmetros** | `a`, `b` | Variáveis declaradas na definição da função |
| **Argumentos** | `num1`, `num2` | Valores enviados quando a função é chamada |
 
```
num1 ──→ a
num2 ──→ b
```
 
---
 
### Função sem parâmetros disparada por botão
 
```html
<button type="button" onclick="mostraTexto();">Mostrar Dados</button>
 
<script>
    function mostraTexto() {
        let texto = 'Linguagem JavaScript<br/>';
        let media = ((2 + 5 + 8) / 3) + '<br/>';
        let resposta = true;
 
        document.getElementById('teste').innerHTML = texto + media + resposta;
    }
</script>
```
 
| Elemento | Função |
|---|---|
| `onclick="mostraTexto();"` | Executa a função quando o botão é clicado |
| `function mostraTexto()` | Parênteses vazios — não recebe parâmetros externos |
 
---
 
### Modularização — separando HTML e JavaScript
 
Em vez de manter todo o JS dentro de `<script>`, é possível criar um arquivo externo `.js`:
 
```
projeto/
├── pagina.html
└── script.js
```
 
No HTML:
 
```html
<script src="script.js"></script>
```
 
| Parte | Função |
|---|---|
| `<script src="...">` | Carrega um arquivo JS externo |
| `src` | Caminho do arquivo |
 
> ⚠️ Um arquivo `.js` contém **somente** código JavaScript — nunca coloque `<script>` dentro dele.
 
#### Criando um .js rapidamente no VS Code
 
```
1. Escrever no HTML: <script src="arquivo.js"></script>
2. Segurar Ctrl e clicar sobre "arquivo.js"
3. O VS Code mostra: Create File
4. Clicar para criar o arquivo
```
 
---
 
### Função com parâmetros + arquivo externo
 
**HTML:**
```html
<p id="teste">A soma dos números é: </p>
<script src="02-funcao-com-parametros.js"></script>
```
 
**JS (02-funcao-com-parametros.js):**
```javascript
function Soma(a, b) {
    return a + b;
}
 
let num1 = parseInt(prompt('Digite o 1º número:', '0')) || 0;
let num2 = parseInt(prompt('Digite o 2º número:', '0')) || 0;
 
document.getElementById('teste').innerHTML += Soma(num1, num2);
```
 
> 💡 `|| 0` é um padrão de **valor de fallback** — se `parseInt()` retornar `NaN` (texto inválido ou cancelado), o `||` substitui por `0`. Isso evita que o resultado final vire `NaN`.
 
---
 
### Calculadora com quatro funções
 
```javascript
function Soma(a, b) { return a + b; }
function Sub(a, b)  { return a - b; }
function Mult(a, b) { return a * b; }
function Div(a, b)  { return a / b; }
```
 
```html
<button onclick="document.getElementById('teste1').innerHTML += Soma(num1, num2);">Soma</button>
```
 
Cada botão chama uma função específica e injeta o retorno diretamente no elemento correspondente.
 
---
 
### Sistema de média escolar
 
```javascript
function Media(a, b, c, d) {
    return (a + b + c + d) / 4;
}
 
let nota1 = parseFloat(prompt('Digite a 1ª nota:', '0')) || 0;
// ... nota2, nota3, nota4
 
document.getElementById('teste').innerHTML +=
    Media(nota1, nota2, nota3, nota4).toFixed(1);
```
 
> 💡 `.toFixed(1)` formata o número com **1 casa decimal** — método nativo de `Number`, equivalente ao `%.1f` do `printf` em outras linguagens.
 
---
 
### Função sem parâmetro vs com parâmetros
 
| Tipo | Recebe dados externos? | Flexibilidade | Exemplo |
|---|---|---|---|
| Sem parâmetro | ❌ Não | Menor | Exibir um texto fixo |
| Com parâmetros | ✅ Sim | Maior | Somar valores, calcular médias |
 
### Script interno vs externo
 
| Abordagem | Onde fica o JS | Vantagem | Cuidado |
|---|---|---|---|
| Interno | Dentro de `<script>` no HTML | Simples para exemplos pequenos | HTML fica extenso |
| Externo | Arquivo `.js` separado | Organização e reutilização | O caminho em `src` precisa estar correto |
 
---
 
### Erros Comuns
 
```javascript
// ❌ <script> dentro de um arquivo .js
<script>
    let x = 10;
</script>
 
// ✅ Correto — .js contém só JavaScript
let x = 10;
```
 
```javascript
// Parâmetros (a, b) vs Argumentos (num1, num2) — não confundir
function Soma(a, b) { return a + b; }
Soma(num1, num2);
```
 
> ⚠️ Nome de arquivo com dupla extensão (`funcao.html.html`) é um erro comum — sempre confira a extensão exibida pelo VS Code.
 
---
 
### Funções puras e Arrow Functions
 
```javascript
// Função pura — recebe, processa, retorna (não mexe no HTML diretamente)
function Soma(a, b) {
    return a + b;
}
 
let resultado = Soma(10, 20);  // quem chamou decide o que fazer com o resultado
```
 
> 💡 Uma **função pura** não altera nada fora dela mesma — só recebe dados e devolve um resultado. Isso a torna mais fácil de reutilizar e testar.
 
#### Arrow Function — sintaxe moderna
 
```javascript
// Tradicional
function Soma(a, b) {
    return a + b;
}
 
// Arrow Function equivalente
const Soma = (a, b) => a + b;
```
 
| Forma | Característica |
|---|---|
| Função tradicional | Usa `function` |
| Arrow Function | Usa `=>` — mais curta para expressões simples |
 
---
 
### Referência rápida — Funções e Controle de Fluxo
 
| Conceito | Função |
|---|---|
| `break` | Encerra completamente um laço |
| `continue` | Pula somente a iteração atual |
| `function` | Declara uma função |
| Parâmetro | Variável que recebe dados na função |
| Argumento | Valor enviado na chamada da função |
| `return` | Devolve resultado e encerra a função |
| `onclick` | Executa código ao clicar em um botão |
| `src` | Caminho do arquivo JS externo |
| `.js` | Extensão de arquivo JavaScript |
| `parseInt()` / `parseFloat()` | Converte para inteiro / decimal |
| `.toFixed(1)` | Exibe número com casas decimais controladas |
| Arrow Function | Forma alternativa e curta de declarar função |
 
---
 
## Funções com Condicional, Validação de Formulários e Objetos
 
### Ideia principal
 
Três pontos para aplicações web mais interativas: **funções com lógica condicional** (if/else retornando resultados diferentes), **validação de formulários no DOM** (impedir envio de dados inválidos) e **objetos** (agrupar propriedades e métodos relacionados).
 
---
 
### Funções com lógica condicional
 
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
 
```
recebe as notas → calcula a média → media >= 7 ? → sim: Aprovado | não: Reprovado → return
```
 
> ⚠️ Assim que a execução encontra um `return`, a função é **encerrada imediatamente** — o restante do código dentro da função não executa.
 
---
 
### Validação de Formulários no DOM
 
Quando o usuário envia um formulário, o JavaScript pode **interceptar** esse momento com o evento `onsubmit`.
 
```html
<form name="form1" action="#" method="post"
      onsubmit="return VerificaForm(this);">
```
 
```
Usuário clica "Enviar" → onsubmit → VerificaForm(this)
                                          ↓
                              inválido ←──┴──→ válido
                                 ↓               ↓
                        alert() + focus()   return true
                           return false          ↓
                              ↓            formulário enviado
                        envio bloqueado
```
 
| Parte | Função |
|---|---|
| `onsubmit` | Executa quando o formulário tenta ser enviado |
| `return` | Usa o retorno da função para decidir se o envio continua |
| `this` | Envia uma referência do próprio `<form>` para a função |
 
#### return false vs return true
 
```javascript
if (frm.nome.value.trim() === '') {
    alert('O campo Nome é obrigatório!');
    frm.nome.focus();
    return false;   // cancela o envio
}
 
// ... outras validações
 
return true;   // libera o envio
```
 
| Retorno | Efeito |
|---|---|
| `false` | Cancela o envio — a página não prossegue |
| `true` | Permite que o formulário seja enviado normalmente |
 
---
 
### Métodos de validação por tipo de campo
 
#### .trim() — removendo espaços
 
```javascript
frm.nome.value.trim() === ''
```
 
Remove espaços do início/fim — evita que um campo preenchido só com espaços seja considerado válido.
 
```
"      " → .trim() → ""
```
 
#### .focus() — posicionando o cursor
 
```javascript
frm.nome.focus();
```
 
Leva o cursor diretamente ao campo que precisa de correção.
 
#### .checked — Radio Buttons e Checkboxes
 
```javascript
// Radio: pelo menos uma opção marcada
if (!frm.sexo[0].checked && !frm.sexo[1].checked) {
    alert('Por favor, selecione o Sexo!');
    return false;
}
 
// Checkbox: pelo menos uma opção marcada
if (!frm.soft1.checked && !frm.soft2.checked && !frm.soft3.checked) {
    alert('Selecione pelo menos um software que você conhece!');
    return false;
}
```
 
#### .value — Select
 
```javascript
if (frm.navegador.value === 'Selecione') {
    alert('Selecione um navegador preferido!');
    frm.navegador.focus();
    return false;
}
```
 
### Como validar cada tipo de campo
 
| Tipo | Como acessar | Como verificar |
|---|---|---|
| Texto / Email / Textarea | `frm.nomeCampo` | `.value.trim() === ''` |
| Radio Button | `frm.nomeGrupo[0]`, `[1]` | `.checked` |
| Checkbox | `frm.nomeBox` | `.checked` |
| Select | `frm.nomeSelect` | Comparar `.value` com a opção padrão |
 
---
 
### Validação completa — exemplo integrado
 
```javascript
function VerificaForm(frm) {
 
    if (frm.nome.value.trim() === '') {
        alert('O campo Nome é obrigatório!');
        frm.nome.focus();
        return false;
    }
 
    if (frm.email.value.trim() === '') {
        alert('O campo E-mail é obrigatório!');
        frm.email.focus();
        return false;
    }
 
    if (!frm.sexo[0].checked && !frm.sexo[1].checked) {
        alert('Por favor, selecione o Sexo!');
        return false;
    }
 
    if (!frm.soft1.checked && !frm.soft2.checked && !frm.soft3.checked) {
        alert('Selecione pelo menos um software que você conhece!');
        return false;
    }
 
    if (frm.navegador.value === 'Selecione') {
        alert('Selecione um navegador preferido!');
        frm.navegador.focus();
        return false;
    }
 
    alert('Formulário preenchido com sucesso! Enviando dados...');
    return true;
}
```
 
> 💡 A função testa **um campo por vez**, em sequência. No primeiro campo inválido, já retorna `false` e para — os campos seguintes só são testados se os anteriores passarem. Esse padrão é chamado de **guard clauses** (cláusulas de guarda).
 
---
 
### Objetos em JavaScript
 
Em vez de manter várias variáveis relacionadas soltas, é possível agrupá-las em um **objeto**.
 
```
Objeto: pessoa
│
├── Propriedades (nome, idade, cidade...)
└── Métodos (nomeCompleto(), endCompleto()...)
```
 
> **Analogia do documento de identidade:** o documento inteiro é o objeto; nome, data de nascimento e CPF são propriedades; ações relacionadas aos dados são métodos.
 
### Objeto literal
 
```javascript
let pessoa = {
    nome: 'Gabriel',
    idade: 34,
    cidade: 'São Paulo'
};
```
 
Estrutura em pares `chave: valor`.
 
### Propriedades vs Métodos
 
| Conceito | O que é | Sintaxe | Como usar |
|---|---|---|---|
| **Propriedade** | Informação armazenada | `chave: valor` | `objeto.propriedade` |
| **Método** | Função pertencente ao objeto | `chave: function() {...}` | `objeto.metodo()` |
 
> ⚠️ Métodos **precisam** dos parênteses `()` para serem executados. Sem eles, você acessa a função em si, não o resultado dela.
 
---
 
### this dentro de objetos
 
Dentro de um método, `this` referencia o **próprio objeto**.
 
```javascript
let pessoa = {
    nome: 'Gabriel',
    sobrenome: 'Loza',
 
    nomeCompleto: function() {
        return this.nome + ' ' + this.sobrenome;
    }
};
 
pessoa.nomeCompleto();  // "Gabriel Loza"
```
 
`this.nome` significa "a propriedade `nome` pertencente a este mesmo objeto" — permite que o método acesse os dados do objeto sem precisar repetir o nome `pessoa` toda vez.
 
---
 
### Exemplo completo — objeto pessoa
 
```javascript
let pessoa = {
    nome: 'Gabriel',
    sobrenome: 'Loza',
    idade: 34,
    endereco: 'Avenida Penha de França',
    numero: 67,
    bairro: 'Penha',
    cidade: 'São Paulo',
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
 
document.write('<strong>Nome:</strong> ' + pessoa.nomeCompleto());
document.write('<strong>Endereço:</strong><br/>' + pessoa.endCompleto());
```
 
---
 
### Desmontando `this` em dois contextos diferentes
 
| Contexto | O que `this` representa |
|---|---|
| `onsubmit="return VerificaForm(this);"` | O próprio elemento `<form>` |
| Método de um objeto literal | O próprio objeto onde o método está definido |
 
> 💡 `this` sempre se refere a "quem está chamando" — no formulário, é o form; no objeto, é o objeto. O significado de `this` **depende do contexto** em que ele é usado.
 
---
 
### Erros Comuns
 
#### Esquecer o return no onsubmit
 
```javascript
// ❌ Incorreto — o retorno da função é ignorado
onsubmit="VerificaForm(this);"
 
// ✅ Correto
onsubmit="return VerificaForm(this);"
```
 
#### Usar .value em vez de .checked
 
```javascript
// ❌ Incorreto — .value não diz se está marcado
if (frm.sexo[0].value === '') { }
 
// ✅ Correto
if (!frm.sexo[0].checked) { }
```
 
#### Esquecer parênteses ao chamar método
 
```javascript
// ❌ Incorreto — acessa a função, não executa
document.write(pessoa.nomeCompleto);
 
// ✅ Correto
document.write(pessoa.nomeCompleto());
```
 
---
 
### Validação HTML5 vs JavaScript
 
| Validação | Uso |
|---|---|
| **HTML5** (`required`, `type="email"`, `minlength`, `pattern`) | Regras simples diretamente no elemento |
| **JavaScript** | Regras específicas ou complexas (confirmar senha, validar CPF, combinações de checkboxes) |
 
> 💡 Boa prática: usar a validação nativa do HTML como primeira camada, e JavaScript apenas quando regras adicionais forem necessárias.
 
### Por que evitar document.write() em projetos reais
 
`document.write()` funciona bem em exercícios simples, mas pode **sobrescrever toda a página** se executado depois que ela já carregou. Alternativas mais seguras:
 
```javascript
document.getElementById('resultado').innerHTML = '...';
document.getElementById('resultado').textContent = '...';
```
 
---
 
### Referência rápida — Validação e Objetos
 
| Conceito | Função |
|---|---|
| `if/else` | Define respostas diferentes dentro da função |
| `onsubmit` | Intercepta a tentativa de envio do formulário |
| `return false` / `return true` | Cancela / permite o envio |
| `this` (no form) | Representa o próprio `<form>` |
| `.focus()` | Posiciona o cursor no campo |
| `.trim()` | Remove espaços no início/fim |
| `.checked` | Verifica Radio/Checkbox marcado |
| `.value` | Obtém o valor de um campo |
| `Objeto {}` | Agrupa propriedades e métodos |
| `this` (no objeto) | Referencia o próprio objeto |
| `objeto.propriedade` | Acessa uma propriedade |
| `objeto.metodo()` | Executa um método (com parênteses!) |
 
---
 
*Documentação produzida durante o Curso Técnico de Informática — Senac Tatuapé*
 
























































































