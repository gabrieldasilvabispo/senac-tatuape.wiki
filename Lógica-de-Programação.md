> Base conceitual de como o computador "pensa", representa informações e processa instruções — antes de qualquer linguagem de programação.
 
---
 
## Sumário
 
- [Ideia Principal](#ideia-principal)
- [O que é Lógica de Programação?](#o-que-é-lógica-de-programação)
- [Desenvolvimento de Algoritmos](#desenvolvimento-de-algoritmos)
- [História do Computador](#história-do-computador)
- [Arquitetura de Von Neumann](#arquitetura-de-von-neumann)
- [Entrada, Processamento e Saída](#entrada-processamento-e-saída)
- [Sistemas Numéricos — Decimal e Binário](#sistemas-numéricos--decimal-e-binário)
- [Conversão entre Decimal e Binário](#conversão-entre-decimal-e-binário)
- [Ordem das Operações — PEMDAS](#ordem-das-operações--pemdas)
- [Relação entre Matemática e Programação](#relação-entre-matemática-e-programação)
- [Conceito Fundamental](#conceito-fundamental)
- [Programa de Computador](#programa-de-computador)
- [Tipos de Linguagem de Programação](#tipos-de-linguagem-de-programação)
- [Variáveis e Constantes](#variáveis-e-constantes)
- [Tipos de Dados](#tipos-de-dados)
- [Nomes de Variáveis — Boas Práticas](#nomes-de-variáveis--boas-práticas)
- [Operadores Aritméticos](#operadores-aritméticos)
- [Operadores de Atribuição](#operadores-de-atribuição)
- [Operadores de Comparação](#operadores-de-comparação)
- [Operadores Lógicos](#operadores-lógicos)
- [Teste Lógico](#teste-lógico)
- [Algoritmos — Exemplos Práticos](#algoritmos--exemplos-práticos)
- [Teste de Mesa](#teste-de-mesa)
- [VisualG — Primeiros Algoritmos em Código](#visualg--primeiros-algoritmos-em-código)
- [Exercícios Práticos no VisualG](#exercícios-práticos-no-visualg)
- [Estruturas Condicionais — SE / SENÃO](#estruturas-condicionais--se--senão)
- [Estruturas Condicionais Encadeadas — SE / SENÃO SE / SENÃO](#estruturas-condicionais-encadeadas--se--senão-se--senão)
- [Estrutura ESCOLHA...CASO (Switch Case)](#estrutura-escolhacaso-switch-case)
- [Estruturas de Repetição — Laços (Loops)](#estruturas-de-repetição--laços-loops)
- [Vetores e Matrizes](#vetores-e-matrizes)
- [Matrizes — Aprofundamento](#matrizes--aprofundamento)
- [Algoritmos Integrados — Aplicações Práticas](#algoritmos-integrados--aplicações-práticas)
---
 
## Ideia Principal
 
Antes de escrever código, é preciso entender como o computador "pensa", como ele representa informações e como organizar instruções para resolver problemas.
 
> **Ideia central:** programar é ensinar o computador a resolver problemas por meio de passos lógicos, claros e bem definidos.
 
---
 
## O que é Lógica de Programação?
 
Lógica de Programação é a forma de **organizar o pensamento** para resolver problemas usando uma sequência de instruções.
 
Antes de pensar em qual linguagem usar (JavaScript, Python, Java, C#), é preciso pensar na lógica:
 
| Pergunta | O que define |
|---|---|
| Qual é o problema? | O objetivo a resolver |
| Quais informações entram? | A entrada (input) |
| O que precisa ser feito com essas informações? | O processamento |
| Qual resultado deve sair? | A saída (output) |
| Quais passos levam até esse resultado? | O algoritmo |
 
> 💡 Programar não é decorar comandos — é aprender a **pensar de forma estruturada**. A sintaxe de uma linguagem se aprende rápido; a lógica é a habilidade que realmente importa e se transfere entre qualquer linguagem.
 
### Analogia — explicando para quem não sabe nada
 
A lógica de programação é como explicar uma tarefa para alguém sem nenhum contexto prévio.
 
Se você disser **"Faça um café"**, uma pessoa entende porque já conhece o contexto. O computador não. É preciso detalhar:
 
```
1. Pegue a água
2. Coloque a água para ferver
3. Pegue o pó de café
4. Coloque o filtro
5. Passe a água quente pelo pó
6. Coloque o café na xícara
```
 
> 💡 Essa é a diferença essencial entre comunicação humana e instrução de máquina: o computador precisa de instruções **claras, ordenadas e sem ambiguidade** — ele não interpreta intenção, apenas executa exatamente o que foi escrito.
 
---
 
## Desenvolvimento de Algoritmos
 
Um **algoritmo** é uma sequência de passos usados para resolver um problema.
 
> **Definição simples:** algoritmo é como uma receita de bolo.
 
Assim como uma receita tem ingredientes e modo de preparo, um algoritmo tem:
 
| Componente | Função |
|---|---|
| **Entrada** | Os dados fornecidos ao algoritmo |
| **Processamento** | O que será feito com esses dados |
| **Saída** | O resultado final apresentado |
 
### Exemplo — somar dois números
 
```
1. Ler o primeiro número
2. Ler o segundo número
3. Somar os dois números
4. Mostrar o resultado
```
 
Passo a passo: primeiro o algoritmo recebe os valores, depois realiza a operação matemática, e por fim apresenta o resultado ao usuário.
 
> 💡 Algoritmos podem ser representados de várias formas: **pseudocódigo** (como o exemplo acima, em linguagem natural estruturada), **fluxograma** (diagrama visual com setas e formas) ou diretamente em **código** de uma linguagem específica. A lógica por trás é a mesma — só a representação muda.
 
---
 
## História do Computador
 
A evolução da computação não começou com computadores eletrônicos — passou por instrumentos manuais, máquinas mecânicas, máquinas elétricas e só depois chegou aos computadores eletrônicos modernos.
 
### Linha do tempo
 
| Ano (aprox.) | Marco | Contribuição |
|---|---|---|
| Antiguidade | Ábaco | Representar quantidades e fazer cálculos manualmente |
| ~1617 | Bastões de Napier | Simplificar multiplicações e divisões |
| 1847 | Lógica Booleana (George Boole) | Base matemática do verdadeiro/falso |
| 1890 | Máquina de Hollerith | Processamento automatizado de dados via cartões perfurados |
| 1938 | Máquinas de Konrad Zuse | Primeiras máquinas eletromecânicas com execução automática |
| 1946 | ENIAC | Primeiro computador eletrônico digital de uso geral |
 
---
 
### Ábaco
 
O ábaco foi uma das primeiras ferramentas usadas pelo ser humano para fazer cálculos — formado por hastes e peças móveis que representavam quantidades.
 
Não era um computador como conhecemos hoje, mas trouxe uma ideia fundamental para a computação: **usar uma ferramenta física para representar números e facilitar cálculos**.
 
---
 
### John Napier e os Bastões de Napier
 
John Napier criou bastões usados para facilitar contas matemáticas, principalmente multiplicações e divisões — transformando contas difíceis em processos mais simples e organizados.
 
> 💡 Essa ideia é parecida com a lógica de programação atual: um problema grande pode ser **dividido em partes menores** mais fáceis de resolver — princípio que hoje chamamos de *decomposição*, uma das bases do pensamento computacional.
 
---
 
### George Boole e a Lógica Binária
 
Em 1847, o matemático inglês George Boole estabeleceu a base da **lógica booleana** — um sistema que trabalha com apenas dois valores: **Verdadeiro** e **Falso**.
 
Na computação, essa ideia se conecta diretamente ao sistema binário:
 
| Valor lógico | Representação binária | Estado físico |
|---|---|---|
| Verdadeiro | 1 | Ligado / presença de sinal |
| Falso | 0 | Desligado / ausência de sinal |
 
A lógica booleana é essencial para programação porque os programas tomam decisões constantemente:
 
```
Se a senha estiver correta → entrar no sistema
Senão → mostrar mensagem de erro
```
 
Por trás dessa decisão, o computador está avaliando se uma condição é **verdadeira ou falsa**.
 
> 💡 As operações lógicas booleanas básicas (`AND`, `OR`, `NOT`) são literalmente os blocos com os quais todo processador é construído fisicamente — os circuitos lógicos das CPUs (portas lógicas) implementam essas operações em hardware.
 
---
 
### Hermann Hollerith e o Computador Mecânico
 
Em 1890, Hermann Hollerith desenvolveu uma máquina eletromecânica para processar dados do censo dos Estados Unidos, usando **cartões perfurados** para armazenar e processar informações.
 
> 💡 Curiosidade: a empresa fundada por Hollerith para comercializar essa tecnologia, após fusões, se tornou a **IBM**.
 
Esse foi um avanço importante: mostrou que dados poderiam ser armazenados e processados de forma automatizada.
 
---
 
### Konrad Zuse e os Primeiros Computadores Elétricos
 
Em 1938, Konrad Zuse desenvolveu uma das primeiras máquinas computacionais eletromecânicas — já mais próximas do conceito moderno de computador, capazes de executar operações automaticamente.
 
---
 
### ENIAC
 
Em 1946, surgiu o **ENIAC** (Electronic Numerical Integrator and Computer), considerado um dos primeiros computadores eletrônicos digitais de uso geral.
 
Era enorme — ocupava uma sala inteira — e utilizava **válvulas eletrônicas** (cerca de 18 mil delas). Mesmo limitado comparado aos padrões atuais, foi um marco: mostrou que máquinas eletrônicas podiam realizar cálculos em alta velocidade.
 
> 💡 Para comparação: o ENIAC pesava cerca de 27 toneladas e consumia 150 kW de energia — um smartphone atual é bilhões de vezes mais poderoso e cabe no bolso.
 
---
 
## Arquitetura de Von Neumann
 
A Arquitetura de Von Neumann é o modelo clássico de funcionamento dos computadores, ainda usado como base na maioria dos computadores atuais.
 
Ela organiza o computador em partes principais:
 
| Componente | Função |
|---|---|
| **Memória** | Armazena dados e instruções |
| **Unidade de Processamento (CPU)** | Executa as instruções |
| **Entrada** | Recebe dados externos |
| **Saída** | Apresenta os resultados |
| **Controle** | Coordena a execução das instruções |
 
> 💡 **A grande ideia desse modelo:** o computador armazena dados e instruções **na mesma memória**. Ou seja, o computador não guarda apenas informações — ele guarda também os comandos que dizem o que fazer com essas informações. Essa unificação é o que permite que programas sejam carregados, executados e modificados dinamicamente.
 
### Modelo básico
 
```
Entrada → Processamento → Saída
```
 
Esse é o princípio fundamental da informática — e aparece em praticamente qualquer sistema computacional, do mais simples ao mais complexo.
 
---
 
## Entrada, Processamento e Saída
 
Todo sistema computacional funciona, de forma geral, com três etapas:
 
```
ENTRADA  →  PROCESSAMENTO  →  SAÍDA
```
 
### Entrada
 
Tudo aquilo que o sistema recebe.
 
| Tipo | Exemplos |
|---|---|
| Dispositivos físicos | Teclado, mouse, microfone, câmera |
| Dados digitais | Arquivo, valor digitado pelo usuário |
 
> Em programação, entrada pode ser um número, um texto, uma opção escolhida ou qualquer informação fornecida ao programa.
 
### Processamento
 
O momento em que o computador trabalha com os dados recebidos:
 
- Fazer cálculos
- Comparar informações
- Tomar decisões
- Organizar dados
- Executar comandos
```
Número 1 = 10
Número 2 = 20
Processamento = 10 + 20
```
 
### Saída
 
O resultado final depois do processamento.
 
| Tipo | Exemplos |
|---|---|
| Visual | Mensagem na tela, imagem, relatório |
| Arquivo | Arquivo gerado, documento salvo |
| Outro | Som, resultado matemático |
 
```
Resultado = 30
```
 
### Exemplo completo
 
```
Entrada:          10 e 20
Processamento:     10 + 20
Saída:             30
```
 
> 💡 Esse modelo aparece em praticamente tudo na informática — desde uma calculadora simples até sistemas complexos como bancos de dados, jogos e inteligência artificial. Identificar a entrada e a saída esperada é sempre o primeiro passo para resolver qualquer problema de programação.
 
---
 
## Sistemas Numéricos — Decimal e Binário
 
### Base Decimal
 
A base decimal é o sistema numérico usado pelos humanos no dia a dia, com **10 símbolos**: `0, 1, 2, 3, 4, 5, 6, 7, 8, 9` — por isso é chamada de **base 10**.
 
Cada posição do número tem um valor baseado em **potências de 10**:
 
```
235 = 2 centenas + 3 dezenas + 5 unidades
 
2 × 100 = 200
3 × 10  = 30
5 × 1   = 5
─────────────
Total   = 235
```
 
### Sistema Binário
 
O computador não trabalha em base decimal — ele usa o **sistema binário**, com apenas dois símbolos: `0` e `1`.
 
> 💡 Por quê binário? Porque é fácil representar dois estados eletricamente confiáveis: **presença ou ausência de tensão**. Distinguir 10 níveis diferentes de voltagem (para base decimal) seria muito mais sujeito a erros do que distinguir apenas "ligado" ou "desligado".
 
#### Bit
 
**Bit** é a menor unidade de informação do computador — pode ter apenas dois valores: `0` ou `1`.
 
| Valor | Pode representar |
|---|---|
| `0` | Desligado, falso, sem sinal, baixa tensão |
| `1` | Ligado, verdadeiro, com sinal, alta tensão |
 
#### Byte
 
Um **byte** é um conjunto de **8 bits**.
 
```
1 byte = 8 bits
 
Exemplo: 01010101  (8 posições = 1 byte)
```
 
Bytes são usados para representar dados maiores — letras, números, imagens, arquivos e comandos.
 
#### Múltiplos do byte
 
| Unidade | Equivalência | Uso típico |
|---|---|---|
| 1 byte | 8 bits | 1 caractere de texto |
| 1 KB (kilobyte) | 1.024 bytes | Arquivo de texto pequeno |
| 1 MB (megabyte) | 1.024 KB | Foto, música |
| 1 GB (gigabyte) | 1.024 MB | Vídeo, jogo |
| 1 TB (terabyte) | 1.024 GB | HD/SSD inteiro |
 
---
 
## Conversão entre Decimal e Binário
 
### Convertendo Decimal para Binário
 
**Regra:** dividir o número por 2 repetidamente, guardando o resto a cada divisão, até o quociente chegar em 0. Depois, ler os restos **de baixo para cima**.
 
#### Exemplo: converter 20 para binário
 
```
20 ÷ 2 = 10, resto 0
10 ÷ 2 = 5,  resto 0
5 ÷ 2  = 2,  resto 1
2 ÷ 2  = 1,  resto 0
1 ÷ 2  = 0,  resto 1
```
 
Lendo os restos de baixo para cima: **1 0 1 0 0**
 
```
20 em decimal = 10100 em binário
```
 
> 💡 **Por que ler de baixo para cima?** Porque o primeiro resto calculado representa a posição de **menor valor** (a mais à direita no número binário final). As posições no binário seguem potências de 2:
 
```
  2⁴   2³   2²   2¹   2⁰
  16   8    4    2    1
   1   0    1    0    0
```
 
Verificando:
 
```
1×16 + 0×8 + 1×4 + 0×2 + 0×1 = 16 + 0 + 4 + 0 + 0 = 20 ✓
```
 
---
 
### Convertendo Binário para Decimal
 
**Regra:** alinhar cada dígito binário com sua potência de 2 correspondente, multiplicar e somar tudo.
 
#### Exemplo: converter 10110 para decimal
 
```
  1    0    1    1    0
  2⁴   2³   2²   2¹   2⁰
  16   8    4    2    1
```
 
```
1 × 16 = 16
0 × 8  = 0
1 × 4  = 4
1 × 2  = 2
0 × 1  = 0
───────────
Total  = 22
```
 
```
10110 em binário = 22 em decimal
```
 
### Notação de base
 
```
10110₂ = 22₁₀
```
 
| Símbolo | Significado |
|---|---|
| `₂` (subscrito 2) | Indica que o número está em **base 2** (binário) |
| `₁₀` (subscrito 10) | Indica que o número está em **base 10** (decimal) |
 
> 💡 Essa notação evita ambiguidade — o número `10` poderia ser "dez" (decimal) ou "dois" (binário, equivalente a `10₂ = 2₁₀`). O subscrito deixa claro qual base está sendo usada.
 
---
 
## Ordem das Operações — PEMDAS
 
Existe uma ordem correta para resolver expressões matemáticas — não se resolve simplesmente da esquerda para a direita.
 
| Sigla | Operação | Prioridade |
|---|---|---|
| **P** | Parênteses | 1ª (mais alta) |
| **E** | Expoentes | 2ª |
| **M** | Multiplicação | 3ª |
| **D** | Divisão | 3ª (mesma prioridade da multiplicação) |
| **A** | Adição | 4ª |
| **S** | Subtração | 4ª (mesma prioridade da adição) |
 
> 💡 Multiplicação e divisão têm a **mesma prioridade** entre si — resolvem-se da esquerda para a direita conforme aparecem. O mesmo vale para adição e subtração.
 
### Exemplo sem parênteses
 
```
2 + 3 × 4
```
 
❌ Errado (resolvendo da esquerda para a direita sem seguir a prioridade):
 
```
2 + 3 = 5
5 × 4 = 20
```
 
✅ Correto (multiplicação tem prioridade sobre adição):
 
```
3 × 4 = 12
2 + 12 = 14
```
 
```
2 + 3 × 4 = 14
```
 
### Exemplo com parênteses
 
```
(2 + 3) × 4
```
 
Aqui os parênteses têm prioridade máxima:
 
```
2 + 3 = 5
5 × 4 = 20
```
 
```
(2 + 3) × 4 = 20
```
 
> ⚠️ Os parênteses **mudam completamente o resultado** da expressão — esse mesmo princípio se aplica em todas as linguagens de programação. Em código, escrever `2 + 3 * 4` segue a mesma ordem PEMDAS — e usar parênteses explicitamente é uma boa prática para deixar a intenção clara, mesmo quando não é estritamente necessário.
 
---
 
## Relação entre Matemática e Programação
 
Programação usa muita lógica matemática. Mesmo sem fazer contas grandes, o computador está sempre **comparando, calculando e verificando condições**.
 
| Exemplo de regra | Tipo de operação |
|---|---|
| Se `idade >= 18` → maior de idade | Comparação (maior ou igual) |
| Se `senha == senha_cadastrada` → permite login | Comparação (igualdade) |
| Se `nota >= 6` → aluno aprovado | Comparação (maior ou igual) |
 
> 💡 Os operadores de comparação (`>=`, `==`, `<`, `>`, `!=`) sempre retornam um valor booleano — **Verdadeiro ou Falso** — exatamente a lógica de George Boole aplicada diretamente no código.
 
Essas decisões dependem de **lógica, comparação e operações matemáticas** — a base de qualquer estrutura condicional (`if`/`else`) em qualquer linguagem de programação.
 
---
 
## Algoritmo como Receita de Bolo
 
A comparação do algoritmo com uma receita de bolo ilustra bem a estrutura de qualquer solução de programação.
 
| Receita de bolo | Algoritmo |
|---|---|
| Ingredientes | Entrada (dados) |
| Ordem dos passos e quantidades | Processamento (lógica) |
| Bolo pronto | Saída (resultado) |
 
### Exemplo com receita
 
```
Entrada:        Farinha, ovos, leite, açúcar e fermento
Processamento:  Misturar os ingredientes, colocar na forma e levar ao forno
Saída:          Bolo pronto
```
 
### Exemplo em programação
 
```
Entrada:        Dois números
Processamento:  Somar os dois números
Saída:          Resultado da soma
```
 
A lógica estrutural é exatamente a mesma — só o domínio do problema muda.
 
---
 
## Conceito Fundamental
 
O conceito mais importante deste módulo: o computador trabalha com **instruções claras** e **dados representados em binário**.
 
Usamos a base decimal no dia a dia, mas o computador entende apenas **sinais elétricos representados como 0 e 1**.
 
A programação serve para criar **algoritmos** — sequências de passos que transformam uma **entrada** em uma **saída** por meio de **processamento**.
 
```
ENTRADA → PROCESSAMENTO → SAÍDA
```
 
Esse ciclo, junto com a representação binária e a lógica booleana, forma a base de absolutamente tudo que vem depois no estudo de programação.
 
---
 
## Programa de Computador
 
Um programa de computador é um **conjunto de instruções** criadas para fazer o computador executar alguma tarefa. Essas instruções precisam estar em ordem lógica — o computador executa exatamente o que foi pedido, sem interpretação própria.
 
> **Analogia:** um programa é como uma lista de ordens para uma pessoa muito obediente, mas sem interpretação própria. Se uma etapa for esquecida, o computador não vai "adivinhar" — assim como uma pessoa que segue instruções ao pé da letra.
 
Dizer "Faça um bolo" é genérico demais. O programa precisa de uma sequência clara:
 
```
1. Pegue os ingredientes
2. Misture os ingredientes
3. Coloque na forma
4. Leve ao forno
5. Espere assar
6. Retire do forno
```
 
Na programação, essa **sequência lógica** é essencial. Um programa pode ser algo simples, como uma calculadora, ou complexo, como um sistema bancário, um jogo ou um sistema operacional.
 
---
 
## Tipos de Linguagem de Programação
 
As linguagens de programação são classificadas principalmente em dois grupos:
 
| Tipo | Proximidade | Facilidade para o humano | Exemplos |
|---|---|---|---|
| **Baixo nível** | Próxima da máquina | Difícil de ler | Assembly |
| **Alto nível** | Próxima do humano | Fácil de ler e escrever | Python, Java, C#, JavaScript |
 
### Linguagem de Baixo Nível
 
Conversa mais diretamente com o hardware — processador, memória e registradores.
 
**Características:**
- Mais próxima do funcionamento interno da máquina
- Mais difícil de ler para o ser humano
- Mais rápida em casos que exigem controle total do hardware
- Menos portátil (depende da arquitetura do processador)
**Usos comuns:** sistemas embarcados, drivers, firmware, programas que precisam de alto desempenho.
 
#### Assembly — exemplo
 
```asm
MOV AX, 5   ; coloca o valor 5 no registrador AX
ADD AX, 3   ; soma 3 ao valor que está em AX
```
 
> 💡 Um **registrador** é um espaço de armazenamento minúsculo e ultra-rápido dentro do próprio processador — muito mais rápido que a RAM, mas com capacidade mínima. O Assembly manipula esses registradores diretamente.
 
---
 
### Linguagem de Alto Nível
 
Possui sintaxe mais organizada, legível e próxima da linguagem humana.
 
**Exemplos:** Python, Java, JavaScript, C#, PHP, VisualG, C, C++
 
**Características:**
 
| Vantagem | Desvantagem |
|---|---|
| Código mais fácil de ler e escrever | Pode ocupar mais memória |
| Maior produtividade | Gera rotinas mais genéricas |
| Mais portátil | Depende de compilador ou interpretador |
| Mais próxima da lógica humana | Menos controle direto sobre o hardware |
 
### Sintaxe
 
**Sintaxe** é o conjunto de regras de escrita de uma linguagem — cada linguagem tem sua forma correta de escrever comandos. Escrever fora do padrão gera erro.
 
Exemplo em VisualG:
```
escreval("Digite seu nome: ")
leia(nome)
```
 
### Compilador x Interpretador
 
| Ferramenta | Como funciona |
|---|---|
| **Compilador** | Traduz o código inteiro de uma vez para linguagem de máquina antes da execução |
| **Interpretador** | Traduz e executa o código linha por linha durante a execução |
 
```
Código do programador → Compilador → Código executável pela máquina
```
 
> 💡 Python e JavaScript costumam usar interpretação ou modelos mistos. C e C++ são tipicamente compilados. O VisualG interpreta Portugol diretamente no ambiente.
 
---
 
## Variáveis e Constantes
 
### Variável
 
Uma **variável** é um espaço reservado na memória do computador para armazenar um dado. O valor pode mudar durante a execução do programa.
 
> **Analogia da caixa:** uma variável é como uma caixa com nome, tipo e conteúdo.
 
```
nome:  caractere   → caixa que guarda texto
idade: inteiro     → caixa que guarda número inteiro
```
 
**Atribuindo um valor:**
 
```
idade <- 18
```
 
Lê-se: "a variável `idade` **recebe** o valor `18`".
 
### Constante
 
Também guarda um valor na memória, mas esse valor **não muda** durante a execução.
 
```
PI = 3.14159
```
 
| | Variável | Constante |
|---|---|---|
| Valor | Pode mudar | Permanece fixo |
| Exemplo | `idade`, `nome`, `resultado` | `PI`, `TAXA_JUROS` |
 
---
 
## Tipos de Dados
 
Os tipos de dados indicam qual tipo de informação uma variável pode armazenar — o computador precisa saber como tratar cada valor.
 
| Tipo | Nome alternativo | O que armazena | Exemplos |
|---|---|---|---|
| **char** | caractere (único) | Um único símbolo | `'A'`, `'7'`, `'@'` |
| **int** | inteiro | Números inteiros sem decimal | `1`, `25`, `-8`, `0` |
| **float** | real | Números com casas decimais (precisão simples) | `7.5`, `3.14` |
| **double** | — | Números decimais com mais precisão | `3.1415926535` |
| **string** | caractere (VisualG) | Texto (sequência de caracteres) | `"Gabriel"`, `"Técnico em Informática"` |
| **boolean** | lógico | Apenas verdadeiro ou falso | `verdadeiro`, `falso` |
 
> 💡 No VisualG, o tipo `caractere` armazena tanto um único caractere quanto textos inteiros. O tipo `real` equivale ao `float`/`double` de outras linguagens.
 
> 💡 O tipo **boolean** é fundamental para estruturas de decisão (`se/senão`) — toda condição (`se nota >= 6`) resulta em um valor booleano (verdadeiro ou falso) que o programa usa para decidir o próximo passo.
 
---
 
## Nomes de Variáveis — Boas Práticas
 
### Regras obrigatórias
 
| Regra | Correto | Incorreto |
|---|---|---|
| Deve iniciar com letra | `idade`, `nome` | `1valor` (começa com número) |
| Sem espaços | `media_final` | `nome completo` (tem espaço) |
| Pode conter números (não no início) | `valor1`, `valor2` | `1valor` |
| Pode usar `_` | `media_final` | — |
| Não usar palavras reservadas | `resultado` | `inicio`, `fim`, `var` |
 
### Case sensitive
 
Em muitas linguagens, `idade`, `Idade` e `IDADE` são **três variáveis diferentes**. Manter um padrão consistente evita erros difíceis de encontrar.
 
### Nomes com significado
 
| ✅ Prefira | ❌ Evite |
|---|---|
| `media`, `idade`, `resultado` | `x`, `y`, `z` |
| `nomeAluno`, `media_final` | `a`, `b`, `c` |
 
> 💡 Nomes claros facilitam a leitura e manutenção do código — especialmente quando outra pessoa (ou você mesmo, semanas depois) precisar entender o que cada variável faz.
 
---
 
## Operadores Aritméticos
 
Usados para realizar cálculos matemáticos.
 
| Operador | Significado | Exemplo | Resultado |
|---|---|---|---|
| `+` | Soma | `5 + 2` | `7` |
| `-` | Subtração | `5 - 2` | `3` |
| `*` | Multiplicação | `5 * 2` | `10` |
| `/` | Divisão | `10 / 2` | `5` |
| `%` ou `mod` | Resto da divisão | `5 % 2` | `1` |
 
### Resto da divisão (`%` / `mod`)
 
```
5 % 2 = 1
(5 ÷ 2 = 2, sobra 1)
```
 
> 💡 O operador `mod` é muito usado para verificar paridade:
> - `numero % 2 == 0` → número **par**
> - `numero % 2 == 1` → número **ímpar**
 
---
 
## Operadores de Atribuição
 
Usados para colocar ou atualizar valores dentro de variáveis.
 
| Operador | Significado | Exemplo | Equivalente a |
|---|---|---|---|
| `=` / `<-` | Atribuição simples | `idade = 18` / `idade <- 18` | — |
| `++` | Incremento de 1 | `contador++` | `contador = contador + 1` |
| `--` | Decremento de 1 | `contador--` | `contador = contador - 1` |
| `+=` | Soma e atribui | `total += 10` | `total = total + 10` |
| `-=` | Subtrai e atribui | `total -= 5` | `total = total - 5` |
 
> 💡 No VisualG, a atribuição usa o símbolo `<-` (seta para a esquerda). Em linguagens como Python, Java e JavaScript, usa-se `=`.
 
---
 
## Operadores de Comparação
 
Usados para comparar valores. O resultado de uma comparação é sempre **verdadeiro ou falso**.
 
| Operador | Significado | Exemplo | Resultado |
|---|---|---|---|
| `==` | Igualdade | `idade == 18` | verdadeiro se idade for 18 |
| `!=` | Diferença | `senha != correta` | verdadeiro se forem diferentes |
| `>` | Maior que | `idade > 18` | verdadeiro se maior que 18 |
| `<` | Menor que | `idade < 18` | verdadeiro se menor que 18 |
| `>=` | Maior ou igual | `idade >= 18` | verdadeiro se 18 ou mais |
| `<=` | Menor ou igual | `idade <= 18` | verdadeiro se 18 ou menos |
 
> ⚠️ Em muitas linguagens, `=` é atribuição e `==` é comparação. Usar `=` onde deveria ser `==` é um dos erros mais comuns em iniciantes — o programa não dá erro de sintaxe, mas se comporta de forma inesperada.
 
---
 
## Operadores Lógicos
 
Usados para **combinar** testes lógicos. Trabalham com valores verdadeiro/falso.
 
| Operador | Comportamento | Exemplo |
|---|---|---|
| **E** (`AND`) | Verdadeiro somente se **todas** as condições forem verdadeiras | `idade >= 18 E possuiDocumento` |
| **OU** (`OR`) | Verdadeiro se **pelo menos uma** condição for verdadeira | `pagamento = dinheiro OU pagamento = cartão` |
| **NÃO** (`NOT`) | **Inverte** o resultado lógico | `NÃO aprovado` |
 
### Tabela-verdade resumida
 
| Condição A | Condição B | A E B | A OU B |
|---|---|---|---|
| verdadeiro | verdadeiro | verdadeiro | verdadeiro |
| verdadeiro | falso | **falso** | verdadeiro |
| falso | verdadeiro | **falso** | verdadeiro |
| falso | falso | **falso** | **falso** |
 
---
 
## Teste Lógico
 
Um teste lógico é uma verificação que retorna apenas **verdadeiro ou falso**.
 
```
10 > 5   → verdadeiro
3 == 8   → falso
```
 
Na programação, esses testes são a base das estruturas de decisão:
 
```
Se nota >= 6 → aluno aprovado
Caso contrário → aluno reprovado
```
 
---
 
## Algoritmos — Exemplos Práticos
 
### Boas práticas ao escrever algoritmos
 
- Resolver uma parte do problema por vez
- Usar verbos de ação no início de cada passo (`Pegar`, `Somar`, `Exibir`, `Ler`, `Guardar`)
- Evitar passos ambíguos
- Testar se a solução realmente funciona
- Melhorar o algoritmo se necessário
> 💡 Um algoritmo não precisa começar com código. Escrever a solução em linguagem natural primeiro ajuda a organizar o pensamento antes de partir para a sintaxe de uma linguagem específica.
 
---
 
### Algoritmo 1 — Trocar a Lâmpada
 
```
Algoritmo "Trocar a Lâmpada"
 
Início
  1. Pegar uma escada
  2. Posicionar a escada
  3. Subir na escada
  4. Tirar a lâmpada velha
  5. Colocar a lâmpada nova
  6. Descer da escada
  7. Acender a lâmpada nova
  8. Guardar a escada
Fim
```
 
| Passo | Por que é necessário |
|---|---|
| Pegar a escada | Sem ela, não é possível alcançar o local da lâmpada |
| Posicionar a escada | Apenas pegar não basta — precisa estar bem posicionada para segurança |
| Subir na escada | Alcançar fisicamente a lâmpada |
| Tirar a lâmpada velha | Remover para abrir espaço para a nova |
| Colocar a lâmpada nova | A substituição em si |
| Descer da escada | Segurança após o trabalho |
| Acender a lâmpada nova | Testar se a troca funcionou |
| Guardar a escada | Finalizar e organizar o ambiente |
 
---
 
### Algoritmo 2 — Somar dois valores
 
```
Algoritmo "Somar dois valores"
 
Início
  1. Criar a variável valor1
  2. Criar a variável valor2
  3. Criar a variável resultado
  4. Inserir o primeiro valor
  5. Inserir o segundo valor
  6. Somar os valores das variáveis
  7. Armazenar o resultado da soma na variável resultado
  8. Exibir o resultado
Fim
```
 
---
 
### Algoritmo 3 — Somar 3 valores e dividir por 2
 
```
Algoritmo "Somar 3 valores e dividir por 2"
 
Início
  1. Criar a variável valor1
  2. Criar a variável valor2
  3. Criar a variável valor3
  4. Criar a variável resultado
  5. Inserir o primeiro valor
  6. Inserir o segundo valor
  7. Inserir o terceiro valor
  8. Somar os valores das variáveis
  9. Dividir o valor da soma por 2
  10. Armazenar o valor na variável resultado
  11. Exibir o resultado
Fim
```
 
**Exemplo de execução:**
 
```
valor1 = 10, valor2 = 20, valor3 = 30
Soma:      10 + 20 + 30 = 60
Divisão:   60 / 2 = 30
Resultado: 30
```
 
> ⚠️ Este algoritmo **não calcula a média** de três valores — para isso, seria necessário dividir por 3. Aqui a divisão é por 2, o que produz um resultado diferente.
 
---
 
## Teste de Mesa
 
O **teste de mesa** é uma forma de testar manualmente um algoritmo — simulando o funcionamento passo a passo, como se você fosse o computador. Ajuda a descobrir erros na lógica antes mesmo de usar um programa.
 
### Exemplo
 
```
valor1 = 10
valor2 = 5
resultado = valor1 + valor2
```
 
| Variável | Valor |
|---|---|
| `valor1` | 10 |
| `valor2` | 5 |
| `resultado` | 15 |
 
**Resultado final:** `15`
 
> 💡 O teste de mesa é especialmente útil em algoritmos com estruturas de decisão e repetição — onde o fluxo do programa pode mudar dependendo dos valores. Fazer o teste com valores diferentes ajuda a cobrir mais cenários.
 
---
 
## VisualG — Primeiros Algoritmos em Código
 
O **VisualG** é um software para escrever e testar algoritmos em **Portugol** — uma linguagem didática em português, usada no início dos estudos de programação para praticar lógica sem precisar aprender de imediato uma linguagem complexa.
 
**Atalho para executar:** `F9`
 
---
 
### Código 1 — Leitor de nome e idade
 
```portugol
algoritmo "Leitor de nome e idade"
 
var
   nome: caractere
   idade: inteiro
 
inicio
   escreval("Digite o seu nome: ")
   leia(nome)
 
   escreval("Digite a sua idade: ")
   leia(idade)
 
   escreval("O nome digitado é ", nome, " e sua idade é ", idade)
 
fimalgoritmo
```
 
#### Explicação linha por linha
 
| Linha | O que faz |
|---|---|
| `algoritmo "..."` | Define o nome do algoritmo (identificação) |
| `var` | Início da área de declaração de variáveis |
| `nome: caractere` | Cria a variável `nome` para guardar texto |
| `idade: inteiro` | Cria a variável `idade` para guardar número inteiro |
| `inicio` | Marca onde começa a execução dos comandos |
| `escreval(...)` | Exibe uma mensagem na tela |
| `leia(nome)` | Lê o valor digitado pelo usuário e guarda em `nome` |
| `leia(idade)` | Lê o valor digitado e guarda em `idade` |
| `escreval("...", nome, "...", idade)` | Exibe mensagem com os valores das variáveis (**concatenação**) |
| `fimalgoritmo` | Marca o fim do algoritmo |
 
#### Concatenação
 
Concatenar significa **juntar informações** — neste caso, texto fixo com valores de variáveis.
 
```portugol
escreval("Olá, ", nome)
```
 
Se `nome` tiver o valor `Gabriel`, a saída será:
 
```
Olá, Gabriel
```
 
---
 
### Código 2 — Somar dois valores
 
```portugol
algoritmo "Somar dois valores"
 
var
   resultado, valor1, valor2: inteiro
 
inicio
   escreval("Digite o primeiro valor")
   leia(valor1)
 
   escreval("Digite o segundo valor")
   leia(valor2)
 
   resultado <- valor1 + valor2
 
   escreval("O resultado da soma dos valores é ", resultado)
 
fimalgoritmo
```
 
#### Destaques
 
- `resultado, valor1, valor2: inteiro` — declara três variáveis do mesmo tipo em uma única linha
- `resultado <- valor1 + valor2` — o símbolo `<-` significa **"recebe"**: `resultado` recebe o valor de `valor1 + valor2`
**Exemplo de execução:**
 
```
valor1 = 10, valor2 = 20
resultado = 10 + 20 = 30
 
Saída: O resultado da soma dos valores é 30
```
 
---
 
### Código 3 — Média de quatro valores
 
```portugol
algoritmo "Média de quatro valores"
 
var
   media, valor1, valor2, valor3, valor4: real
 
inicio
   escreval("Digite o primeiro valor")
   leia(valor1)
 
   escreval("Digite o segundo valor")
   leia(valor2)
 
   escreval("Digite o terceiro valor")
   leia(valor3)
 
   escreval("Digite o quarto valor")
   leia(valor4)
 
   media <- (valor1 + valor2 + valor3 + valor4) / 4
 
   escreval("O resultado da média dos valores é ", media)
 
fimalgoritmo
```
 
#### Destaques
 
- Variáveis declaradas como `real` porque a média pode ter casas decimais (ex: `7.5`)
- Os **parênteses** em `(valor1 + valor2 + valor3 + valor4) / 4` garantem que a soma aconteça **antes** da divisão — sem eles, apenas o último valor seria dividido por 4 (regra PEMDAS)
**Exemplo de execução:**
 
```
valor1 = 8, valor2 = 7, valor3 = 9, valor4 = 6
 
media = (8 + 7 + 9 + 6) / 4
media = 30 / 4
media = 7.5
 
Saída: O resultado da média dos valores é 7.5
```
 
---
 
## Exercícios Práticos no VisualG
 
Exercícios aplicando os conceitos fundamentais já vistos: entrada de dados (`leia`), saída de dados (`escreval`), variáveis, operações matemáticas, atribuição e processamento — transformando problemas do cotidiano em algoritmos que realizam cálculos automaticamente.
 
---
 
### Exercício 1 — Calculadora Simples
 
**Objetivo:** realizar as quatro operações matemáticas básicas (soma, subtração, multiplicação e divisão).
 
```portugol
algoritmo "Calculadora"
 
var
   num1, num2, resSoma, resSub, resMult, resDiv: real
 
inicio
 
// Bloco de Entrada de Dados
   escreval("Digite o primeiro número")
   leia(num1)
 
   escreval("Digite o segundo número")
   leia(num2)
 
// Bloco de Processamento de Dados
   resSoma <- num1 + num2
   resSub <- num1 - num2
   resMult <- num1 * num2
   resDiv <- num1 / num2
 
// Bloco de Saída de Dados
   escreval("A soma dos dois valores é: ", resSoma)
   escreval("A subtração dos dois valores é: ", resSub)
   escreval("A multiplicação dos dois valores é: ", resMult)
   escreval("A divisão dos dois valores é: ", resDiv)
 
fimalgoritmo
```
 
#### Variáveis declaradas
 
| Variável | Função |
|---|---|
| `num1` | Primeiro número digitado |
| `num2` | Segundo número digitado |
| `resSoma` | Resultado da soma |
| `resSub` | Resultado da subtração |
| `resMult` | Resultado da multiplicação |
| `resDiv` | Resultado da divisão |
 
> 💡 Foi usado o tipo **real** (não `inteiro`) porque o usuário pode digitar números com casas decimais (ex: `10,5`, `7,8`, `3,14`).
 
#### Estrutura utilizada
 
O código segue, de forma explícita (com comentários `//` separando cada parte), a estrutura clássica:
 
```
Entrada → Processamento → Saída
```
 
> 💡 Comentar o código dividindo em blocos (`// Bloco de Entrada`, `// Bloco de Processamento`, `// Bloco de Saída`) é uma boa prática que deixa a lógica do programa mais fácil de seguir, mesmo em algoritmos curtos.
 
---
 
### Exercício 2 — Expressão Numérica
 
**Objetivo:** resolver uma expressão matemática usando variáveis, sem entrada de dados do usuário.
 
```portugol
algoritmo "Expressao Numerica"
 
var
   num1, num2, result: real
 
inicio
 
   num1 <- 2
   num2 <- 3
 
// Processamento dos Dados
   result <- ((num1 + num2) * (num1 - num2)) / 4
 
// Saída de Dados
   escreval("Cálculo da expressão ((a+b)*(a-b))/4")
   escreval("O resultado da expressão numérica é: ", result)
 
fimalgoritmo
```
 
#### O que muda neste algoritmo
 
Não existe entrada de dados (`leia`) — os valores já vêm definidos diretamente no código pelo programador:
 
```
num1 <- 2
num2 <- 3
```
 
> 💡 Nem todo algoritmo precisa de interação com o usuário. Quando os valores são fixos e conhecidos de antemão, eles podem ser atribuídos diretamente — é o caso de muitas fórmulas e cálculos pré-definidos.
 
#### Resolvendo a expressão passo a passo
 
```
((a+b)*(a-b)) / 4
```
 
Substituindo pelos valores (`a=2`, `b=3`):
 
```
((2+3)*(2-3)) / 4
(5 × -1) / 4
-5 / 4
-1,25
```
 
#### Importância dos parênteses
 
Os parênteses controlam a ordem das operações — sem eles, o resultado seria diferente (revise a seção [Ordem das Operações — PEMDAS](#ordem-das-operações--pemdas)).
 
| Letra | Operação |
|---|---|
| **P** | Parênteses |
| **E** | Expoentes |
| **M** | Multiplicação |
| **D** | Divisão |
| **A** | Adição |
| **S** | Subtração |
 
---
 
### Exercício 3 — Cálculo da Altura de um Prédio
 
**Objetivo:** calcular a altura de um prédio usando a sombra como referência.
 
```portugol
algoritmo "Altura do Predio"
 
var
   comprimentoSombra, alturaReferencia, alturaPredio: real
 
inicio
 
   escreval("Digite o comprimento da sombra do prédio")
   leia(comprimentoSombra)
 
   escreval("Digite a altura de referência")
   leia(alturaReferencia)
 
   alturaPredio <- alturaReferencia * (comprimentoSombra / comprimentoSombra)
 
   escreval("A altura do prédio é: ", alturaPredio)
 
fimalgoritmo
```
 
> ⚠️ **Observação importante — erro de lógica neste código:**
>
> ```
> comprimentoSombra / comprimentoSombra
> ```
>
> Qualquer número dividido por ele mesmo resulta sempre em **1**:
>
> ```
> 10 ÷ 10   = 1
> 50 ÷ 50   = 1
> 100 ÷ 100 = 1
> ```
>
> Por consequência, `alturaPredio <- alturaReferencia * 1` sempre resulta exatamente na altura de referência digitada — o cálculo não usa de fato a sombra do prédio para nada. O algoritmo, como escrito, não calcula a altura real do prédio.
 
#### Como esse problema é resolvido corretamente
 
Em matemática, o cálculo correto usa **semelhança de triângulos** — são necessárias três informações:
 
- Altura de um objeto de referência
- Sombra do objeto de referência
- Sombra do prédio
```
Altura do prédio = (Altura da referência × Sombra do prédio) / Sombra da referência
```
 
Essa fórmula gera um resultado proporcional — diferente da versão com erro lógico acima, que sempre devolve o mesmo valor de entrada.
 
> 💡 Esse exercício é um bom exemplo de como um código pode **rodar sem erro de sintaxe** (compila e executa normalmente) mas estar **logicamente errado**. Testar o algoritmo com valores conhecidos (teste de mesa) ajuda a identificar esse tipo de problema antes que ele passe despercebido.
 
---
 
### Exercício 4 — Área de um Quadrado
 
**Objetivo:** calcular a área de um quadrado.
 
**Fórmula:** `Área = lado × lado` (ou `lado²`)
 
```portugol
algoritmo "Area do Quadrado"
 
var
   result, lado: real
 
inicio
 
   escreval("Cálculo da área do quadrado")
 
   escreval("Digite a medida de um dos lados do quadrado")
   leia(lado)
 
   result <- lado * lado
 
   escreval("A área do quadrado é: ", result, " m²")
 
fimalgoritmo
```
 
**Exemplo de execução:**
 
```
lado = 5
área = 5 × 5 = 25
 
Resultado: 25 m²
```
 
---
 
### Exercício 5 — Área do Retângulo
 
**Objetivo:** calcular a área de um retângulo.
 
**Fórmula:** `Área = lado maior × lado menor`
 
```portugol
algoritmo "Area do Retangulo"
 
var
   result, ladoMenor, ladoMaior: real
 
inicio
 
   escreval("Cálculo da área do retângulo")
 
   escreval("Digite o lado maior do retângulo")
   leia(ladoMaior)
 
   escreval("Digite o lado menor do retângulo")
   leia(ladoMenor)
 
   result <- ladoMaior * ladoMenor
 
   escreval("A área do retângulo é: ", result, " m²")
 
fimalgoritmo
```
 
**Exemplo de execução:**
 
```
ladoMaior = 8, ladoMenor = 4
8 × 4 = 32
 
Resultado: 32 m²
```
 
---
 
### Exercício 6 — Comissão sobre Vendas
 
**Objetivo:** calcular a comissão de um vendedor (12% sobre o total vendido).
 
```portugol
algoritmo "Comissao"
 
var
   vendas, comissao, resultado: real
 
inicio
 
   escreval("========")
   escreval("Magazine das Roupas")
   escreval("========")
   escreval("")
 
   escreval("Digite o total das vendas realizadas pelo vendedor:")
   leia(vendas)
 
   comissao <- 12/100
 
   resultado <- vendas * comissao
 
   escreval("A comissão do vendedor é de R$: ", resultado)
 
fimalgoritmo
```
 
#### Explicando o cálculo da porcentagem
 
```
comissao <- 12/100
```
 
Transforma `12%` em sua forma decimal: `0,12`.
 
> 💡 **Por que dividir por 100?** Porcentagem significa literalmente "por cem" — `12%` é `12` partes de `100`, ou seja, `12/100 = 0,12`. Multiplicar um valor por `0,12` é o mesmo que calcular 12% desse valor.
 
**Exemplo de execução:**
 
```
vendas = R$ 5.000
resultado = 5000 × 0,12 = R$ 600
```
 
---
 
### Exercício 7 — Desconto para Cliente
 
**Objetivo:** aplicar um desconto de 15% sobre o valor de uma compra.
 
```portugol
algoritmo "Desconto Cliente"
 
var
   valCompra, valFinal, desconto: real
   cliente: caractere
 
inicio
 
   escreval("Escreva o valor da compra")
   leia(valCompra)
 
   escreval("Digite o nome do cliente")
   leia(cliente)
 
   desconto <- valCompra * 15/100
 
   valFinal <- valCompra - desconto
 
   escreval("O cliente é: ", cliente)
   escreval("O valor da compra é: ", valCompra)
   escreval("O valor a ser descontado é: ", desconto)
   escreval("O valor final é: ", valFinal)
 
fimalgoritmo
```
 
#### Como o cálculo funciona
 
| Passo | Operação |
|---|---|
| 1. Calcular o desconto | `desconto <- valCompra * 15/100` |
| 2. Subtrair o desconto do valor original | `valFinal <- valCompra - desconto` |
 
**Exemplo de execução:**
 
```
Compra: R$ 1.000
Desconto: 15% de 1000 = 150
Valor final: 1000 - 150 = 850
 
Resultado: Valor final = R$ 850
```
 
> 💡 Esse exercício mistura **dois tipos de dados** na mesma declaração (`valCompra, valFinal, desconto: real` e `cliente: caractere`) — é possível declarar variáveis de tipos diferentes separadamente, mesmo dentro do mesmo bloco `var`. Também reforça o uso de `escreval` para montar um pequeno **recibo** combinando texto fixo com várias variáveis diferentes em sequência.
 
---
 
## Estruturas Condicionais — SE / SENÃO
 
### Ideia principal
 
Até agora os algoritmos executavam instruções sempre em sequência:
 
```
Início → passo 1 → passo 2 → passo 3 → Fim
```
 
Com estruturas condicionais, o programa passa a **tomar decisões**:
 
```
SE acontecer uma condição
    faça uma coisa
SENÃO
    faça outra
```
 
É exatamente assim que sistemas reais funcionam:
 
| Condição | Ação |
|---|---|
| Senha correta | Permitir acesso |
| Saldo suficiente | Realizar compra |
| Média ≥ 5 | Aprovar aluno |
| Salário < R$ 2.000 | Conceder aumento |
 
### Sintaxe no VisualG
 
```portugol
se (condição) entao
   comandos
senao
   outros comandos
fimse
```
 
> **Analogia:** imagine uma catraca de metrô. SE possuir bilhete → entrar. SENÃO → bloquear entrada. É exatamente esse raciocínio que o computador utiliza.
 
> 💡 O bloco `senao` é **opcional** — é possível ter um `se` sem `senao` quando só existe ação para o caso verdadeiro, sem nada a fazer no caso falso.
 
---
 
### Exercício 1 — Cálculo de Combustível
 
**Objetivo:** calcular o valor total a ser pago pelo abastecimento.
 
```portugol
algoritmo "Calculo Combustivel"
 
var
   valorCombustivel, litrosCombustivel, resultado: real
 
inicio
 
   escreval("Digite o valor do combustível:")
   leia(valorCombustivel)
 
   escreval("Digite a quantidade de litros abastecida:")
   leia(litrosCombustivel)
 
   escreval("")
 
   resultado <- valorCombustivel * litrosCombustivel
 
   escreval("O valor a ser pago será de R$ ", resultado)
 
fimalgoritmo
```
 
**Exemplo de execução:**
 
```
valorCombustivel = 5,89
litrosCombustivel = 40
 
resultado = 5,89 × 40 = 235,60
 
Resultado: R$ 235,60
```
 
---
 
### Exercício 2 — Consumo do Veículo
 
**Objetivo:** calcular o valor pago pelo abastecimento e o consumo médio do veículo.
 
```portugol
algoritmo "Consumo do Veiculo"
 
var
   valorCombustivel, litrosCombustivel, resultado: real
   kmPercorrido, kmLitro, consumo: real
 
inicio
 
   escreval("Digite o valor do combustível:")
   leia(valorCombustivel)
 
   escreval("Digite a quantidade de litros abastecida:")
   leia(litrosCombustivel)
 
   escreval("Digite quantos Km/L o carro faz:")
   leia(kmLitro)
 
   escreval("Informe quantos quilômetros foram percorridos:")
   leia(kmPercorrido)
 
   resultado <- valorCombustivel * litrosCombustivel
 
   consumo <- kmPercorrido / litrosCombustivel
 
   escreval("O valor a ser pago será de R$ ", resultado)
   escreval("O seu consumo será de: ", consumo, " Km/L")
 
fimalgoritmo
```
 
**Fórmula de consumo:**
 
```
Consumo = Km Percorrido ÷ Litros Gastos
 
300 ÷ 25 = 12 Km/L
```
 
> ⚠️ A variável `kmLitro` foi declarada e lida, mas **não é utilizada** no cálculo — o consumo já é calculado diretamente com `kmPercorrido / litrosCombustivel`. Essa variável acaba sendo desnecessária neste algoritmo. Em projetos reais, variáveis declaradas e não utilizadas são chamadas de "variáveis mortas" — uma boa prática é removê-las para manter o código limpo.
 
---
 
### Exercício 3 — Hospedagem em Hotel
 
**Objetivo:** calcular o valor total de uma hospedagem (diária: R$ 180).
 
```portugol
algoritmo "Hospedagem"
 
var
   valorDiaria, dias, resultado, quantidadePessoas: real
 
inicio
 
   escreval("Digite a quantidade de pessoas")
   leia(quantidadePessoas)
 
   escreval("Digite a quantidade de dias")
   leia(dias)
 
   valorDiaria <- 180
 
   resultado <- quantidadePessoas * valorDiaria * dias
 
   escreval("O valor a ser pago será de R$ ", resultado)
 
fimalgoritmo
```
 
**Fórmula:**
 
```
resultado = quantidadePessoas × valorDiaria × dias
```
 
**Exemplo de execução:**
 
```
4 pessoas × R$ 180 × 6 dias = R$ 4.320
```
 
> 💡 `valorDiaria <- 180` é um valor **fixo definido pelo programador** — o usuário não digita esse número. Esse é um bom uso para constantes: valores que fazem parte das regras do sistema e não devem depender da entrada do usuário.
 
---
 
### Exercício 4 — Média Final com Condicional
 
**Objetivo:** calcular a média de um aluno e informar se foi aprovado ou reprovado (critério: média ≥ 5).
 
```portugol
algoritmo "Media Final"
 
var
   media, nota1, nota2, nota3, nota4: real
 
inicio
 
   escreval("Algoritmo para calcular a Média Final")
   escreval("")
 
   escreval("Digite a nota do 1° bimestre")
   leia(nota1)
 
   escreval("Digite a nota do 2° bimestre")
   leia(nota2)
 
   escreval("Digite a nota do 3° bimestre")
   leia(nota3)
 
   escreval("Digite a nota do 4° bimestre")
   leia(nota4)
 
   media <- (nota1 + nota2 + nota3 + nota4) / 4
 
   se (media >= 5) entao
      escreval("Aluno aprovado com média final: ", media)
   senao
      escreval("Aluno reprovado com média final: ", media)
   fimse
 
fimalgoritmo
```
 
**Como o computador decide:**
 
```
notas: 7, 8, 5, 6
 
media = (7+8+5+6) / 4 = 26/4 = 6,5
 
Teste: 6,5 >= 5 → Verdadeiro
 
Resultado: Aluno aprovado com média final: 6.5
```
 
---
 
### Exercício 5 — Hospedagem com Desconto
 
**Objetivo:** conceder desconto de 15% para clientes que ficarem mais de 8 dias hospedados.
 
```portugol
algoritmo "Hotel com Desconto"
 
var
   valorDiaria, dias, resultado, quantidadePessoas: real
   desconto, valorDesconto: real
 
inicio
 
   escreval("Digite a quantidade de pessoas")
   leia(quantidadePessoas)
 
   escreval("Digite a quantidade de dias")
   leia(dias)
 
   valorDiaria <- 180
 
   resultado <- quantidadePessoas * valorDiaria * dias
 
   se (dias > 8) entao
      desconto <- 15/100
      valorDesconto <- resultado - (resultado * desconto)
      escreval("O valor com desconto é de R$ ", valorDesconto)
   senao
      escreval("O valor a ser pago será de R$ ", resultado)
   fimse
 
fimalgoritmo
```
 
**Fluxo do cálculo com desconto:**
 
```
resultado = R$ 5.000
desconto  = 15/100 = 0,15
 
valor descontado = 5000 × 0,15 = 750
valor final      = 5000 - 750  = R$ 4.250
```
 
> 💡 Observe que o cálculo de `resultado` acontece **antes** do `se` — independente da condição, o total bruto sempre é calculado. O `se` decide apenas se o desconto será aplicado ou não sobre esse valor. Essa é uma boa estratégia: calcular o valor base primeiro, depois verificar se há ajuste.
 
---
 
### Exercício 6 — Reajuste Salarial
 
**Objetivo:** conceder aumento de 25% apenas para funcionários com salário inferior a R$ 2.000.
 
```portugol
algoritmo "Reajuste Salarial"
 
var
   salario, aumento, valorFinal: real
   nome: caractere
 
inicio
 
   escreval("Digite o seu nome")
   leia(nome)
 
   escreval("Digite o seu salário")
   leia(salario)
 
   escreval("Funcionário: ", nome)
 
   se (salario < 2000) entao
      aumento <- 25/100
      valorFinal <- salario + (salario * aumento)
      escreval("Seu salário foi de R$ ", salario,
                " para R$ ", valorFinal)
   senao
      escreval("Seu salário não terá aumento")
   fimse
 
fimalgoritmo
```
 
**Exemplo de execução:**
 
```
salario = R$ 1.800
aumento = 25/100 = 0,25
 
valor do aumento = 1800 × 0,25 = 450
novo salário     = 1800 + 450  = R$ 2.250
 
Resultado: Seu salário foi de R$ 1800 para R$ 2250
```
 
> 💡 A expressão `salario + (salario * aumento)` pode ser lida como: *"valor original mais o percentual do valor original"*. Uma forma alternativa e equivalente seria `salario * 1,25` — multiplicar por 1,25 já inclui o valor original (1) mais os 25% (0,25).
 
---
 
## Estruturas Condicionais Encadeadas — SE / SENÃO SE / SENÃO
 
### Ideia principal
 
O `SE / SENÃO` simples lida com duas possibilidades. Quando existem **mais de duas possibilidades** para uma mesma situação, usam-se condições **encadeadas**:
 
```portugol
se (condição 1) entao
   faça algo
senao
   se (condição 2) entao
      faça outra coisa
   senao
      faça uma terceira coisa
   fimse
fimse
```
 
Esse padrão é extremamente comum em sistemas reais:
 
| Situação | Possibilidades |
|---|---|
| Desempenho escolar | Aprovado, recuperação ou reprovado |
| Valor do frete | Grátis, R$ 15,50, R$ 25,50 ou R$ 37,50 |
| Reajuste salarial | 5%, 10% ou 15% conforme a faixa |
| Classificação de clientes | Bronze, Prata, Ouro, Diamante |
 
> 💡 A lógica de condicionais encadeadas funciona como uma **escada de decisões** — o algoritmo desce os degraus um a um e para no primeiro que for verdadeiro.
 
---
 
### Exercício 1 — Média Escolar com Recuperação
 
**Objetivo:** classificar o aluno em Aprovado (média ≥ 6), Recuperação (média ≥ 5) ou Reprovado.
 
```portugol
algoritmo "Media Escolar"
 
var
   media, n1, n2, n3, n4: real
 
inicio
 
   escreval("Entre com a nota 1")
   leia(n1)
 
   escreval("Entre com a nota 2")
   leia(n2)
 
   escreval("Entre com a nota 3")
   leia(n3)
 
   escreval("Entre com a nota 4")
   leia(n4)
 
   media <- (n1 + n2 + n3 + n4) / 4
 
   se (media >= 6) entao
      escreval("Aluno Aprovado")
   senao
      se (media >= 5) entao
         escreval("Aluno em Recuperação")
      senao
         escreval("Aluno Reprovado")
      fimse
   fimse
 
fimalgoritmo
```
 
#### Como o algoritmo decide
 
```
1ª verificação: media >= 6 ?
   Sim → "Aluno Aprovado" (para aqui)
   Não ↓
 
2ª verificação: media >= 5 ?
   Sim → "Aluno em Recuperação" (para aqui)
   Não → "Aluno Reprovado"
```
 
> 💡 A ordem das verificações importa. Como verificamos `>= 6` primeiro, quando chegamos no `>= 5` já sabemos que a média é **menor que 6** — ou seja, o `senao se (media >= 5)` na prática cobre a faixa `5 ≤ media < 6`.
 
#### Exemplos de execução
 
| Notas | Média | Resultado |
|---|---|---|
| 8, 7, 6, 9 | 7,5 | Aluno Aprovado |
| 5, 5, 6, 4 | 5,0 | Aluno em Recuperação |
| 4, 3, 5, 4 | 4,0 | Aluno Reprovado |
 
---
 
### Exercício 2 — Sistema de Frete
 
**Objetivo:** calcular o frete de acordo com o valor da compra.
 
| Valor da Compra | Frete |
|---|---|
| Acima de R$ 300 | Grátis |
| R$ 200 a R$ 299,99 | R$ 15,50 |
| R$ 150 a R$ 199,99 | R$ 25,50 |
| Abaixo de R$ 150 | R$ 37,50 |
 
```portugol
algoritmo "Frete"
 
var
   valorDaCompra, valorFinal: real
 
inicio
 
   escreval("Digite o valor da compra:")
   leia(valorDaCompra)
 
   se (valorDaCompra >= 300) entao
      escreval("Frete Grátis")
 
   senao
      se (valorDaCompra >= 200) entao
         valorFinal <- valorDaCompra + 15.50
         escreval("Você pagará R$ 15,50 de frete")
         escreval("O valor total da compra é R$ ", valorFinal)
 
      senao
         se (valorDaCompra >= 150) entao
            valorFinal <- valorDaCompra + 25.50
            escreval("Você pagará R$ 25,50 de frete")
            escreval("O valor total da compra é R$ ", valorFinal)
 
         senao
            valorFinal <- valorDaCompra + 37.50
            escreval("Você pagará R$ 37,50 de frete")
            escreval("O valor total da compra é R$ ", valorFinal)
 
         fimse
      fimse
   fimse
 
fimalgoritmo
```
 
#### Escada de decisões
 
```
valorDaCompra >= 300 ?
   Sim → Frete Grátis
   Não ↓
 
valorDaCompra >= 200 ?
   Sim → Frete R$ 15,50
   Não ↓
 
valorDaCompra >= 150 ?
   Sim → Frete R$ 25,50
   Não → Frete R$ 37,50
```
 
> 💡 Note que `valorFinal` é calculado apenas nas faixas com frete — no caso de frete grátis, não há soma, então a variável nem é usada. Isso é correto: não adianta calcular o que não vai ser exibido.
 
> ⚠️ No VisualG, valores decimais nos cálculos usam **ponto** como separador (`15.50`), mas nas mensagens ao usuário usamos **vírgula** por ser o padrão do português (`R$ 15,50`). Fique atento a essa diferença ao escrever os códigos.
 
---
 
### Exercício 3 — Reajuste Salarial por Faixa
 
**Objetivo:** aplicar diferentes reajustes conforme a faixa salarial.
 
| Salário | Reajuste |
|---|---|
| Acima de R$ 3.000 | 5% |
| Entre R$ 2.000 e R$ 2.999,99 | 10% |
| Abaixo de R$ 2.000 | 15% |
 
```portugol
algoritmo "Reajuste Salarial"
 
var
   salario, valorFinal, aumento1, aumento2, aumento3: real
   nome: caractere
 
inicio
 
   escreval("Digite o seu nome")
   leia(nome)
 
   escreval("Digite o seu salário")
   leia(salario)
 
   escreval("Funcionário: ", nome)
 
   se (salario >= 3000) entao
      aumento1 <- 5/100
      valorFinal <- salario + (salario * aumento1)
      escreval("O seu salário teve um reajuste de 5%")
      escreval("Foi de R$ ", salario, " para R$ ", valorFinal)
 
   senao
      se (salario >= 2000) entao
         aumento2 <- 10/100
         valorFinal <- salario + (salario * aumento2)
         escreval("O seu salário teve um reajuste de 10%")
         escreval("Foi de R$ ", salario, " para R$ ", valorFinal)
 
      senao
         aumento3 <- 15/100
         valorFinal <- salario + (salario * aumento3)
         escreval("O seu salário teve um reajuste de 15%")
         escreval("Foi de R$ ", salario, " para R$ ", valorFinal)
 
      fimse
   fimse
 
fimalgoritmo
```
 
#### Exemplo de execução
 
```
salario = R$ 2.500
 
2500 >= 3000 ? Falso → próxima condição
2500 >= 2000 ? Verdadeiro → reajuste de 10%
 
aumento = 2500 × 0,10 = 250
valorFinal = 2500 + 250 = R$ 2.750
```
 
> 💡 As três variáveis de aumento (`aumento1`, `aumento2`, `aumento3`) poderiam ser substituídas por uma única variável `aumento` — já que apenas uma delas é usada em cada execução. Usar uma variável por faixa funciona, mas é redundante. Em projetos maiores, preferir reutilizar a mesma variável deixa o código mais enxuto.
 
---
 
### Conceito Fundamental
 
As estruturas condicionais encadeadas permitem criar programas capazes de analisar diversas situações antes de tomar uma decisão. Quanto mais condições existem, mais próximo de um sistema real o algoritmo se torna.
 
```
Condição 1 → Condição 2 → Condição 3 → Resultado Final
```
 
Praticamente qualquer sistema empresarial — cálculo de impostos, classificação de clientes, definição de descontos, faixas de entrega — utiliza esse conceito diariamente.
 
---
 
## Estrutura ESCOLHA...CASO (Switch Case)
 
### Ideia principal
 
Quando uma variável pode assumir **muitos valores diferentes** e cada valor executa uma ação específica, usar vários `SE / SENÃO SE` deixa o código longo e difícil de ler. Para esses casos existe o `ESCOLHA...CASO`.
 
### SE encadeado vs ESCOLHA...CASO
 
| Aspecto | SE / SENÃO SE | ESCOLHA...CASO |
|---|---|---|
| Quantidade de comparações | Uma por `SE` | Uma única vez |
| Legibilidade | Diminui conforme aumentam as opções | Mantém-se clara independente da quantidade |
| Indicado para | Condições com faixas ou expressões complexas | Valores fixos e discretos de uma mesma variável |
 
> **Analogia:** imagine um elevador. Você aperta um botão — dependendo do número escolhido, ele leva para um andar diferente. O `ESCOLHA` funciona exatamente assim: verifica o valor da variável uma única vez e executa o bloco correspondente.
 
### Sintaxe
 
```portugol
escolha variavel
   caso valor1
      comandos
   caso valor2
      comandos
   caso valor3
      comandos
   outrocaso
      comandos   // executado quando nenhum caso corresponde
fimescolha
```
 
> 💡 O bloco `outrocaso` é equivalente ao `senao` final das condicionais encadeadas — captura qualquer valor que não tenha um `caso` correspondente. É uma boa prática sempre incluí-lo para tratar entradas inválidas.
 
### Quando usar ESCOLHA...CASO
 
- Dias da semana
- Meses do ano
- Menus de opções
- Calculadoras com operações selecionáveis
- Sistemas bancários e caixas eletrônicos
- Categorias, regiões, status fixos
---
 
### Exercício 1 — Dia da Semana
 
**Objetivo:** exibir o nome do dia correspondente ao número digitado (1 a 7).
 
```portugol
algoritmo "Escolha-Caso"
 
var
   diaDaSemana: inteiro
 
inicio
 
   escreval("Digite um número entre 1 e 7 para saber o dia da semana")
   leia(diaDaSemana)
 
   escolha diaDaSemana
      caso 1
         escreval("Domingo")
      caso 2
         escreval("Segunda-feira")
      caso 3
         escreval("Terça-feira")
      caso 4
         escreval("Quarta-feira")
      caso 5
         escreval("Quinta-feira")
      caso 6
         escreval("Sexta-feira")
      caso 7
         escreval("Sábado")
      outrocaso
         escreval("Você digitou um valor inválido")
   fimescolha
 
fimalgoritmo
```
 
**Exemplo de execução:**
 
```
Entrada: 4
O computador encontra: caso 4
Resultado: Quarta-feira
 
Entrada: 15
Nenhum caso corresponde → outrocaso
Resultado: Você digitou um valor inválido
```
 
---
 
### Exercício 2 — Calculadora com Menu
 
**Objetivo:** o usuário informa dois valores e escolhe qual operação realizar.
 
```portugol
algoritmo "Calculadora"
 
var
   calculo: inteiro
   valor1, valor2, result: real
 
inicio
 
   escreval("Digite o primeiro valor:")
   leia(valor1)
 
   escreval("Digite o segundo valor:")
   leia(valor2)
 
   escreval("Escolha a operação matemática")
   escreval("1 - Adição")
   escreval("2 - Subtração")
   escreval("3 - Multiplicação")
   escreval("4 - Divisão")
 
   leia(calculo)
 
   escolha calculo
      caso 1
         result <- valor1 + valor2
         escreval("O resultado é ", result)
      caso 2
         result <- valor1 - valor2
         escreval("O resultado é ", result)
      caso 3
         result <- valor1 * valor2
         escreval("O resultado é ", result)
      caso 4
         result <- valor1 / valor2
         escreval("O resultado é ", result)
      outrocaso
         escreval("Você digitou um valor inválido.")
   fimescolha
 
fimalgoritmo
```
 
**Exemplo de execução:**
 
```
valor1 = 20, valor2 = 10, operação = 3
 
caso 3 → multiplicação
20 × 10 = 200
 
Resultado: O resultado é 200
```
 
> 💡 Apenas **um** dos casos é executado — os demais são completamente ignorados. Isso torna o algoritmo muito eficiente em comparação a uma sequência de `SE` onde todas as condições seriam avaliadas mesmo após encontrar a verdadeira.
 
---
 
### Exercício 3 — Sistema de Doação
 
**Objetivo:** simular um menu de doações com valores fixos ou valor personalizado.
 
```portugol
algoritmo "Doacao"
 
var
   valor: real
   doacao: inteiro
 
inicio
 
   escreval("Doação para uma pessoa bem humilde (Eu)")
   escreval("")
   escreval("Digite o número de acordo com a sua escolha")
   escreval("")
   escreval("1 - Doar R$ 10,00")
   escreval("2 - Doar R$ 25,00")
   escreval("3 - Doar R$ 50,00")
   escreval("4 - Doar outro valor")
   escreval("5 - Cancelar a doação")
 
   leia(doacao)
 
   escolha doacao
      caso 1
         escreval("Você doou R$ 10,00")
      caso 2
         escreval("Você doou R$ 25,00")
      caso 3
         escreval("Você doou R$ 50,00")
      caso 4
         escreval("Digite o valor desejado")
         leia(valor)
         escreval("Você doou R$ ", valor)
      caso 5
         escreval("Você doou o total de R$ 0,00")
      outrocaso
         escreval("Valor inválido")
   fimescolha
 
fimalgoritmo
```
 
> 💡 O **caso 4** lê uma variável adicional (`valor`) dentro do próprio bloco — é possível executar vários comandos dentro de um único caso, incluindo leituras. Esse padrão é muito comum em menus de sistemas reais onde uma opção leva a uma entrada adicional.
 
> 💡 Essa é exatamente a lógica usada em **caixas eletrônicos**, aplicativos e menus de sistemas — o usuário escolhe um número e o sistema executa a ação correspondente.
 
---
 
### Exercício 4 — Frete por Região
 
**Objetivo:** calcular o valor final de uma compra de acordo com a região de entrega.
 
| Região | Frete |
|---|---|
| Sudeste | Grátis |
| Sul | R$ 10,00 |
| Centro-Oeste | R$ 25,00 |
| Norte | R$ 50,00 |
| Nordeste | R$ 40,00 |
 
```portugol
algoritmo "Frete por Regiao"
 
var
   valorF, valorC: real
   frete: inteiro
 
inicio
 
   escreval("Digite o valor da compra")
   leia(valorC)
 
   escreval("Digite o número da região")
   escreval("1 - Sudeste")
   escreval("2 - Sul")
   escreval("3 - Centro-Oeste")
   escreval("4 - Norte")
   escreval("5 - Nordeste")
 
   leia(frete)
 
   escolha frete
      caso 1
         escreval("O valor da sua compra é de R$ ", valorC)
         escreval("O seu frete é grátis")
      caso 2
         valorF <- valorC + 10
         escreval("O valor da sua compra é de R$ ", valorC)
         escreval("O valor do frete é de R$ 10,00")
         escreval("O valor final a ser pago é de R$ ", valorF)
      caso 3
         valorF <- valorC + 25
         escreval("O valor da sua compra é de R$ ", valorC)
         escreval("O valor do frete é de R$ 25,00")
         escreval("O valor final a ser pago é de R$ ", valorF)
      caso 4
         valorF <- valorC + 50
         escreval("O valor da sua compra é de R$ ", valorC)
         escreval("O valor do frete é de R$ 50,00")
         escreval("O valor final a ser pago é de R$ ", valorF)
      caso 5
         valorF <- valorC + 40
         escreval("O valor da sua compra é de R$ ", valorC)
         escreval("O valor do frete é de R$ 40,00")
         escreval("O valor final a ser pago é de R$ ", valorF)
      outrocaso
         escreval("Número inválido")
   fimescolha
 
fimalgoritmo
```
 
**Exemplo de execução:**
 
```
Compra = R$ 200,00
Região = 4 (Norte)
 
caso 4 → frete R$ 50,00
valorF = 200 + 50 = 250
 
Resultado: O valor final a ser pago é de R$ 250
```
 
> 💡 Compare este exercício com o [Sistema de Frete com SE encadeado](#exercício-2--sistema-de-frete) feito anteriormente — a lógica é idêntica, mas o `ESCOLHA` elimina toda a aninhação de `fimse`, tornando o código mais limpo e fácil de manter. Quando as condições são valores fixos de uma mesma variável, `ESCOLHA` é sempre a escolha mais legível.
 
---
 
### Conceito Fundamental
 
A estrutura `ESCOLHA...CASO` é usada quando uma única variável pode assumir **vários valores possíveis**, e cada valor corresponde a uma ação diferente. Ela substitui longas sequências de `SE...SENÃO`, deixando o algoritmo mais limpo e organizado.
 
```
ESCOLHA variavel
   CASO valor1 → ação 1
   CASO valor2 → ação 2
   CASO valor3 → ação 3
   OUTROCASO   → ação padrão
FIMESCOLHA
```
 
É amplamente usada em menus de sistemas, calculadoras, caixas eletrônicos, aplicativos, jogos e qualquer programa que ofereça várias opções fixas ao usuário.
 
---
 
## Estruturas de Repetição — Laços (Loops)
 
### Ideia principal
 
Estruturas de repetição permitem que um bloco de código seja executado **várias vezes** sem precisar reescrevê-lo.
 
Sem laço:
```portugol
escreval("Olá")
escreval("Olá")
escreval("Olá")
// ... 100 vezes
```
 
Com laço:
```portugol
// Repita 100 vezes
escreval("Olá")
```
 
**Quando usar laços:**
 
| Situação | Exemplo |
|---|---|
| Cadastro em massa | Vários clientes, alunos, produtos |
| Leitura de listas | Notas de uma turma |
| Impressão repetida | Tabuada, relatórios |
| Jogos e simulações | Rodadas, turnos |
| Processamento de dados | Somatórias, médias, buscas |
 
---
 
### Variável Contador
 
Durante uma repetição, normalmente é necessário saber quantas vezes o laço já rodou. Para isso usa-se uma **variável contador**.
 
| Convenção | Uso |
|---|---|
| `i` | Contador principal (mais comum) |
| `j` | Contador secundário (laços aninhados) |
 
```portugol
i <- 1       // inicializa o contador
i <- i + 1   // incrementa a cada repetição
```
 
> 💡 Os nomes `i` e `j` são **convenção universal** entre programadores — qualquer nome funciona, mas esses dois são imediatamente reconhecidos por qualquer pessoa que leia o código.
 
---
 
### Comparativo das três estruturas
 
| Estrutura | Verifica condição | Garante ao menos 1 execução | Ideal para |
|---|---|---|---|
| **PARA** (`for`) | Antes | ❌ | Quantidade de repetições conhecida |
| **ENQUANTO** (`while`) | Antes | ❌ | Repetição depende de condição |
| **REPITA...ATÉ** (`do...while`) | Depois | ✅ | Precisa executar pelo menos uma vez |
 
---
 
### PARA...FAÇA (for)
 
Usado quando já se sabe **exatamente** quantas vezes o bloco será executado.
 
```portugol
algoritmo "Para"
 
var
   x, z, i: inteiro
 
inicio
 
   escreval("Algoritmo para repetir uma ação 5 vezes")
   escreval("Para cada ação, digite um número inteiro")
 
   para i de 1 ate 5 faca
      leia(x)
      z <- x * 3
      escreval("O valor digitado ", x, " multiplicado por 3 é: ", z)
   fimpara
 
fimalgoritmo
```
 
#### Como funciona o PARA
 
```
i = 1 → executa → i = 2 → executa → i = 3 → executa → i = 4 → executa → i = 5 → executa → i = 6 → para
```
 
> 💡 O `PARA` incrementa o contador **automaticamente** — não é necessário escrever `i <- i + 1`. Essa é a principal diferença em relação ao `ENQUANTO`.
 
**Exemplo de execução:**
 
```
Entradas: 2, 5, 8, 10, 12
Saídas:   6, 15, 24, 30, 36
```
 
---
 
### ENQUANTO...FAÇA (while)
 
O `ENQUANTO` verifica a condição **antes** de executar o bloco — se a condição for falsa desde o início, o laço não roda nenhuma vez.
 
#### Exemplo 1 — leitura fora do laço (mesmo valor repetido)
 
```portugol
algoritmo "Enquanto"
 
var
   x, z, i: inteiro
 
inicio
 
   leia(x)
   i <- 1
 
   enquanto (i <= 5) faca
      z <- x * 3
      escreval(z)
      i <- i + 1
   fimenquanto
 
fimalgoritmo
```
 
O número é digitado **uma única vez** — o laço usa sempre o mesmo valor.
 
```
x = 8 → resultado: 24, 24, 24, 24, 24
```
 
#### Exemplo 2 — leitura dentro do laço (valores diferentes)
 
```portugol
algoritmo "Enquanto"
 
var
   x, z, i: inteiro
 
inicio
 
   i <- 1
 
   enquanto (i <= 5) faca
      leia(x)
      z <- x * 3
      escreval(z)
      i <- i + 1
   fimenquanto
 
fimalgoritmo
```
 
O usuário digita um número **diferente a cada repetição**.
 
```
Entradas: 2, 4, 6, 8, 10
Saídas:   6, 12, 18, 24, 30
```
 
> ⚠️ **Laço infinito:** no `ENQUANTO`, o contador deve ser atualizado manualmente com `i <- i + 1`. Se essa linha for esquecida, a condição `i <= 5` nunca deixará de ser verdadeira e o programa travará em loop infinito.
 
---
 
### REPITA...ATÉ (do...while)
 
O `REPITA` executa o bloco **primeiro** e verifica a condição **depois** — por isso sempre roda pelo menos uma vez.
 
> ⚠️ A condição do `REPITA` representa o momento de **parar** (ao contrário do `ENQUANTO`, onde a condição representa quando **continuar**).
 
```portugol
algoritmo "Repita"
 
var
   x, z, i: inteiro
 
inicio
 
   i <- 1
 
   repita
      leia(x)
      z <- x * 3
      escreval(z)
      i <- i + 1
   ate (i > 5)
 
fimalgoritmo
```
 
```
Executa → verifica → Executa → verifica → ... → i > 5 → encerra
```
 
---
 
### Exercício — Tabuada com REPITA
 
```portugol
algoritmo "Tabuada"
 
var
   numero, contagem: inteiro
 
inicio
 
   contagem <- 1
 
   escreva("Mostra a tabuada do número: ")
   leia(numero)
 
   repita
      escreval(numero, " x ", contagem, " = ", numero * contagem)
      contagem <- contagem + 1
   ate (contagem > 10)
 
fimalgoritmo
```
 
#### escreva vs escreval
 
| Comando | Comportamento |
|---|---|
| `escreva(...)` | Imprime e **mantém o cursor na mesma linha** |
| `escreval(...)` | Imprime e **pula para a próxima linha** |
 
> 💡 `escreva` é usado quando queremos que o usuário digite na mesma linha da mensagem: `Mostra a tabuada do número: 7`. Com `escreval`, o cursor pularia de linha e o `7` apareceria na linha seguinte.
 
**Exemplo de execução (número = 7):**
 
```
7 x 1 = 7
7 x 2 = 14
7 x 3 = 21
...
7 x 10 = 70
```
 
---
 
## Vetores e Matrizes
 
### O problema de muitas variáveis
 
Para armazenar as médias de 8 alunos, seria necessário:
 
```portugol
media1, media2, media3, media4, media5, media6, media7, media8: real
```
 
Com vetores, basta:
 
```portugol
media: vetor[0..7] de real
```
 
---
 
### O que é um Vetor?
 
Um vetor é uma **variável que armazena vários valores do mesmo tipo**, acessados por um índice numérico.
 
> **Analogia:** um armário com várias gavetas. O armário tem um único nome, mas cada gaveta tem um número. Cada gaveta guarda uma informação diferente.
 
```
ARMÁRIO[0]   ARMÁRIO[1]   ARMÁRIO[2]   ARMÁRIO[3]
```
 
### Índices — começam em 0
 
No VisualG (e na maioria das linguagens), o índice começa em **0**, não em 1:
 
```
vetor[0]  vetor[1]  vetor[2]  vetor[3]
```
 
Um vetor com 4 posições vai de `[0]` a `[3]`.
 
> 💡 O índice representa o **deslocamento** a partir da primeira posição da memória. Essa convenção está presente em C, C++, Java, JavaScript, Python e C# — acostumar-se com isso desde o início é fundamental.
 
### Declarando um vetor
 
```portugol
vet: vetor[0..2] de inteiro
```
 
| Elemento | Significado |
|---|---|
| `vet` | Nome do vetor |
| `vetor` | Palavra-chave que indica estrutura de vetor |
| `[0..2]` | Índices de 0 a 2 — três posições |
| `de inteiro` | Tipo de todos os elementos |
 
---
 
### Exercício 1 — Vetor simples (acesso manual)
 
```portugol
algoritmo "Vetor"
 
var
   vet: vetor[0..2] de inteiro
 
inicio
 
   escreva("Digite um número: ")
   leia(vet[0])
 
   escreva("Digite um número: ")
   leia(vet[1])
 
   escreva("Digite um número: ")
   leia(vet[2])
 
   escreval("")
   escreval("Os números digitados foram: ", vet[0], " ", vet[1], " ", vet[2])
 
fimalgoritmo
```
 
> 💡 Este exemplo funciona, mas ainda acessa cada posição manualmente. Para vetores grandes, isso se torna inviável — o próximo passo é combinar vetores com laços de repetição.
 
---
 
### Exercício 2 — Cadastro de colaboradores (PARA + vetor)
 
```portugol
algoritmo "Colaboradores"
 
var
   nome: vetor[0..4] de caractere
   i: inteiro
 
inicio
 
   para i de 0 ate 4 faca
      escreva("Digite o nome do colaborador: ")
      leia(nome[i])
   fimpara
 
   escreval("")
 
   para i de 0 ate 4 faca
      escreval("O nome dos nossos novos colaboradores é: ", nome[i])
   fimpara
 
fimalgoritmo
```
 
O contador `i` funciona como **índice** do vetor — a cada iteração acessa uma posição diferente.
 
> 💡 É comum usar **dois laços separados** sobre o mesmo vetor: um para ler os dados e outro para exibi-los. Cada laço tem um objetivo distinto, o que mantém a lógica organizada.
 
---
 
### Exercício 3 — Média da turma (acumulador)
 
```portugol
algoritmo "Media da Turma"
 
var
   md: vetor[0..7] de real
   soma, media: real
   i: inteiro
 
inicio
 
   escreval("Digite a média da turma:")
   soma <- 0
 
   para i de 0 ate 7 faca
      leia(md[i])
      soma <- soma + md[i]
   fimpara
 
   media <- soma / 8
 
   escreval("")
   escreval("A média da turma é de: ", media)
 
fimalgoritmo
```
 
#### O padrão Acumulador
 
```portugol
soma <- 0           // inicializa zerado
soma <- soma + md[i] // acumula a cada iteração
```
 
| Iteração | Nota | soma |
|---|---|---|
| 1 | 8 | 0 + 8 = 8 |
| 2 | 7 | 8 + 7 = 15 |
| 3 | 9 | 15 + 9 = 24 |
| ... | ... | ... |
 
> 💡 **Acumulador** é o nome do padrão onde uma variável começa em zero e vai somando valores ao longo do laço. É um dos padrões mais usados em programação — somatórias, contagens, produtos cumulativos.
 
> ⚠️ A inicialização `soma <- 0` é obrigatória. Sem ela, a variável pode conter um valor residual da memória e o resultado final será incorreto.
 
---
 
### Exercício 4 — Somar cinco números
 
```portugol
algoritmo "Soma"
 
var
   numero: vetor[0..4] de real
   i: inteiro
   soma: real
 
inicio
 
   soma <- 0
 
   para i de 0 ate 4 faca
      escreva("Digite o número ", i, ": ")
      leia(numero[i])
      soma <- soma + numero[i]
   fimpara
 
   escreval("")
   escreval("Números digitados:")
 
   para i de 0 ate 4 faca
      escreval(numero[i])
   fimpara
 
   escreval("")
   escreval("Soma dos números = ", soma)
 
fimalgoritmo
```
 
---
 
### Exercício 5 — Cadastro de países
 
```portugol
algoritmo "Paises"
 
var
   nomePais: vetor[0..4] de caractere
   i: inteiro
 
inicio
 
   para i de 0 ate 4 faca
      escreval("Digite o nome de um país:")
      leia(nomePais[i])
   fimpara
 
   escreval("")
 
   para i de 0 ate 4 faca
      escreval("O nome dos países é: ", nomePais[i])
   fimpara
 
fimalgoritmo
```
 
> 💡 Os dados ficam armazenados no vetor durante toda a execução do algoritmo — os dois laços (leitura e exibição) acessam o mesmo vetor, e os dados lidos no primeiro laço ainda estão disponíveis no segundo.
 
---
 
### Matrizes — introdução
 
Enquanto um vetor tem **uma dimensão** (uma linha de posições), uma **matriz** tem **duas dimensões**: linhas e colunas.
 
```
       Colunas
       [0]   [1]   [2]
[0]  [   ] [   ] [   ]
[1]  [   ] [   ] [   ]
[2]  [   ] [   ] [   ]
↑
Linhas
```
 
> **Analogia:** uma planilha do Excel — cada célula é identificada por linha e coluna.
 
Para acessar um elemento:
 
```portugol
matriz[2][1]   // linha 2, coluna 1
```
 
**Usos comuns de matrizes:** tabelas, calendários, mapas, jogos (tabuleiro de xadrez, grade de um jogo), imagens (pixels em grade), planilhas.
 
> 💡 O foco desta aula foi compreender vetores — que são a base para entender matrizes. Uma matriz é essencialmente um vetor de vetores.
 
---
 
### Conceito Fundamental
 
| Estrutura | Dimensões | Declaração em VisualG |
|---|---|---|
| **Variável simples** | 0 — valor único | `nota: real` |
| **Vetor** | 1 — linha de valores | `notas: vetor[0..7] de real` |
| **Matriz** | 2 — grade de valores | `tabela: vetor[0..2, 0..2] de inteiro` |
 
Vetores tornam os algoritmos **menores, mais organizados e mais fáceis de manter**. Combinados com estruturas de repetição, permitem processar grandes quantidades de dados com poucas linhas de código — são fundamentais em praticamente todas as linguagens de programação.
 
---
 
## Matrizes — Aprofundamento
 
### O que é uma Matriz?
 
Uma **matriz** é uma estrutura de dados que armazena vários valores organizados em **linhas e colunas** — uma extensão do vetor para duas dimensões.
 
| Estrutura | Dimensões | Acesso | Exemplo |
|---|---|---|---|
| Variável | 0 | `idade` | Valor único |
| Vetor | 1 | `vetor[3]` | Uma sequência |
| Matriz | 2 | `matriz[linha, coluna]` | Uma tabela |
 
```
          Colunas
           1     2     3
        ┌─────┬─────┬─────┐
Linha 1 │     │     │     │
        ├─────┼─────┼─────┤
Linha 2 │     │     │     │
        ├─────┼─────┼─────┤
Linha 3 │     │     │     │
        └─────┴─────┴─────┘
```
 
Uma matriz 3×3 possui `3 linhas × 3 colunas = 9 posições`.
 
> **Analogia:** imagine uma sala de aula. Cada aluno tem uma posição identificada por linha e coluna — `[2, 3]` significa linha 2, coluna 3. A matriz funciona da mesma forma.
 
---
 
### Declarando uma Matriz no VisualG
 
```portugol
nome: vetor[1..3, 1..3] de caractere
```
 
| Parte | Significado |
|---|---|
| `nome` | Nome da matriz |
| `vetor` | Palavra-chave (mesma do vetor — a vírgula indica 2 dimensões) |
| `[1..3, 1..3]` | Linhas de 1 a 3, colunas de 1 a 3 → 9 posições |
| `de caractere` | Tipo dos elementos |
 
Para acessar um elemento:
 
```portugol
nome[2, 1]   // linha 2, coluna 1
```
 
---
 
### Percorrendo uma Matriz — Dois laços aninhados
 
Para visitar todas as posições de uma matriz, usa-se **dois laços PARA, um dentro do outro**:
 
```portugol
para i de 1 ate 3 faca        // i controla as LINHAS
    para j de 1 ate 3 faca    // j controla as COLUNAS
        // acessa nome[i, j]
    fimpara
fimpara
```
 
A sequência de acesso percorre linha por linha:
 
```
i=1: [1,1] [1,2] [1,3]
i=2: [2,1] [2,2] [2,3]
i=3: [3,1] [3,2] [3,3]
```
 
> 💡 O laço interno (`j`) completa **todas as colunas** antes do laço externo (`i`) avançar para a próxima linha — igual a ler um texto da esquerda para a direita, linha por linha.
 
---
 
### Exercício 1 — Preencher e Exibir uma Matriz
 
```portugol
algoritmo "Matriz"
 
var
   nome: vetor[1..3, 1..3] de caractere
   i, j: inteiro
 
inicio
 
   // Leitura
   para i de 1 ate 3 faca
      para j de 1 ate 3 faca
         escreval("Digite o dado para a posição [", i, ",", j, "]: ")
         leia(nome[i,j])
      fimpara
   fimpara
 
   escreval("")
   escreval("Matriz digitada:")
 
   // Exibição
   para i de 1 ate 3 faca
      para j de 1 ate 3 faca
         escreva(nome[i,j], " ")
      fimpara
      escreval()    // quebra de linha após cada linha da matriz
   fimpara
 
fimalgoritmo
```
 
#### Por que o `escreval()` vazio?
 
```portugol
escreva(nome[i,j], " ")   // imprime sem quebrar a linha
escreval()                 // quebra a linha ao terminar a linha da matriz
```
 
Sem o `escreval()` ao final de cada linha, todos os 9 elementos apareceriam em sequência na mesma linha. Com ele, a saída fica formatada como uma tabela:
 
```
A B C
D E F
G H I
```
 
---
 
### Exercício 2 — Soma de todos os elementos
 
```portugol
algoritmo "Soma da Matriz"
 
var
   valor: vetor[1..3, 1..3] de inteiro
   i, j, soma: inteiro
 
inicio
 
   soma <- 0
 
   para i de 1 ate 3 faca
      para j de 1 ate 3 faca
         escreval("Digite o valor [", i, ",", j, "]: ")
         leia(valor[i,j])
         soma <- soma + valor[i,j]   // acumula durante a leitura
      fimpara
   fimpara
 
   escreval("")
   escreval("A soma dos valores da matriz = ", soma)
 
fimalgoritmo
```
 
**Exemplo de execução:**
 
```
Matriz:          Acumulador:
1  2  3          0 → 1 → 3 → 6 → 10 → 15 → 21 → 28 → 36 → 45
4  5  6
7  8  9          Soma = 45
```
 
> 💡 Aqui o acumulador é atualizado **dentro do laço de leitura** — a soma acontece ao mesmo tempo que os valores são digitados, eliminando a necessidade de um terceiro laço só para somar.
 
---
 
### Exercício 3 — Multiplicar todos os elementos por 2
 
```portugol
algoritmo "Matriz Multiplicada"
 
var
   valor: vetor[1..3, 1..3] de inteiro
   i, j: inteiro
 
inicio
 
   // Entrada
   para i de 1 ate 3 faca
      para j de 1 ate 3 faca
         escreval("Digite um número inteiro:")
         leia(valor[i,j])
      fimpara
   fimpara
 
   // Processamento — multiplica cada elemento por 2
   para i de 1 ate 3 faca
      para j de 1 ate 3 faca
         valor[i,j] <- valor[i,j] * 2
      fimpara
   fimpara
 
   // Saída
   escreval("Matriz multiplicada:")
   para i de 1 ate 3 faca
      para j de 1 ate 3 faca
         escreva(valor[i,j], " ")
      fimpara
      escreval()
   fimpara
 
fimalgoritmo
```
 
**Exemplo:**
 
```
Antes:          Depois:
1  2  3         2   4   6
4  5  6   →     8  10  12
7  8  9        14  16  18
```
 
> 💡 O algoritmo **modifica os valores no próprio vetor** — não cria uma cópia. A linha `valor[i,j] <- valor[i,j] * 2` substitui cada elemento pelo seu dobro na mesma posição.
 
Este exercício reforça o modelo fundamental da informática:
 
```
ENTRADA → PROCESSAMENTO → SAÍDA
leia()  →  * 2          →  escreva()
```
 
---
 
### Quando usar Vetor ou Matriz?
 
| Situação | Estrutura adequada |
|---|---|
| Lista de nomes | Vetor |
| Lista de preços | Vetor |
| Notas em sequência | Vetor |
| Tabela de notas por aluno e prova | Matriz |
| Tabuleiro de jogo (xadrez, campo minado) | Matriz |
| Mapa representado por células | Matriz |
| Imagem (pixels em grade) | Matriz |
 
> 💡 **Vetor vs Matriz:** não existe uma estrutura "melhor" — a escolha depende de como os dados estão naturalmente organizados. Se os dados têm uma única sequência, use vetor. Se os dados têm uma relação de linha × coluna, use matriz.
 
---
 
*Documentação produzida durante o Curso Técnico de Informática — Senac Tatuapé*
 
Esta seção reúne algoritmos que combinam condicionais, laços e vetores para resolver problemas matemáticos e do cotidiano.
 
---
 
### Exercício 1 — Equação do 2º Grau (Fórmula de Bhaskara)
 
**Conceito matemático:**
 
```
ax² + bx + c = 0    (onde a ≠ 0)
 
Δ = b² - 4ac
 
x1 = (-b + √Δ) / 2a
x2 = (-b - √Δ) / 2a
```
 
| Valor de Δ | Resultado |
|---|---|
| Δ < 0 | Não existem raízes reais |
| Δ = 0 | Existe uma raiz real (raiz dupla) |
| Δ > 0 | Existem duas raízes reais diferentes |
 
```portugol
algoritmo "Equacao do 2 Grau"
 
var
   a, b, c, delta, x1, x2: real
 
inicio
 
   escreval("Algoritmo para Calcular a Equação do 2º Grau")
   escreval("ax² + bx + c = 0")
   escreval("")
 
   escreval("Digite o valor de a:")
   leia(a)
 
   escreval("Digite o valor de b:")
   leia(b)
 
   escreval("Digite o valor de c:")
   leia(c)
 
   se (a = 0) entao
      escreval("O valor de 'a' não pode ser zero.")
   senao
 
      delta <- (b * b) - (4 * a * c)
 
      se (delta < 0) entao
         escreval("Delta = ", delta:0:2)
         escreval("Não existem raízes reais.")
 
      senao
         se (delta = 0) entao
            x1 <- (-b) / (2 * a)
            escreval("Delta = 0")
            escreval("Raiz única: ", x1:0:2)
 
         senao
            x1 <- (-b + raizq(delta)) / (2 * a)
            x2 <- (-b - raizq(delta)) / (2 * a)
            escreval("Delta = ", delta:0:2)
            escreval("x1 = ", x1:0:2)
            escreval("x2 = ", x2:0:2)
         fimse
      fimse
 
   fimse
 
fimalgoritmo
```
 
#### Recursos utilizados
 
| Recurso | Finalidade |
|---|---|
| `se (a = 0)` | Valida se realmente é equação do 2º grau |
| `raizq(delta)` | Função do VisualG que calcula a raiz quadrada |
| `delta:0:2` | Formata a saída com 2 casas decimais |
 
> 💡 `raizq()` é uma função nativa do VisualG. Em outras linguagens o equivalente seria `Math.sqrt()` (Java/JavaScript), `sqrt()` (C/C++, Python com `math`).
 
#### Formatação de saída — notação `variavel:largura:casas_decimais`
 
A notação `delta:0:2` é uma **formatação de saída** usada dentro do `escreval`. A sintaxe completa é:
 
```
variavel : largura : casas_decimais
```
 
| Parte | O que define | Exemplo com `delta = 5.3333` |
|---|---|---|
| `largura` | Espaço mínimo que o número ocupa na tela. `0` = sem espaçamento fixo | `delta:5:2` → `_5.33` (ocupa 5 caracteres) |
| `casas_decimais` | Quantas casas decimais serão exibidas | `delta:0:2` → `5.33` |
 
**Exemplos práticos:**
 
```
delta = 5.3333...
 
delta:0:2  → 5.33       (sem espaçamento, 2 casas decimais)
delta:0:4  → 5.3333     (sem espaçamento, 4 casas decimais)
delta:5:2  →  5.33      (ocupa pelo menos 5 caracteres, 2 casas decimais)
```
 
> 💡 Na prática, o valor de `largura` quase nunca é relevante — o que realmente importa é o número de casas decimais. Por isso `variavel:0:2` é o padrão mais comum no VisualG: sem espaçamento fixo, exibindo 2 casas decimais.
 
**Exemplo de execução:**
 
```
Equação: x² - 5x + 6 = 0  (a=1, b=-5, c=6)
Δ = (-5)² - 4×1×6 = 25 - 24 = 1
 
x1 = (5 + √1) / 2 = 3
x2 = (5 - √1) / 2 = 2
```
 
---
 
### Exercício 2 — Par ou Ímpar
 
**Conceito:** um número é par quando seu resto na divisão por 2 é igual a zero.
 
```portugol
algoritmo "Par ou Impar"
 
var
   numero: inteiro
 
inicio
 
   escreval("Digite um número:")
   leia(numero)
 
   se (numero % 2 = 0) entao
      escreval("O número ", numero, " é PAR")
   senao
      escreval("O número ", numero, " é ÍMPAR")
   fimse
 
fimalgoritmo
```
 
| Operador | No VisualG | O que retorna |
|---|---|---|
| `%` | `mod` | Resto da divisão inteira |
 
```
10 % 2 = 0  → PAR
11 % 2 = 1  → ÍMPAR
18 % 2 = 0  → PAR
25 % 2 = 1  → ÍMPAR
```
 
> 💡 O operador `%` (mod) já foi visto na seção de [Operadores Aritméticos](#operadores-aritméticos). Este exercício é uma aplicação direta do conceito de paridade usando condicional simples.
 
---
 
### Exercício 3 — Maior e Menor Valor de um Vetor
 
**Objetivo:** ler 10 números, exibir todos, e mostrar o maior, o menor e suas posições.
 
```portugol
algoritmo "Maior e Menor"
 
var
   valores: vetor[1..10] de inteiro
   i, maior, menor, posMaior, posMenor: inteiro
 
inicio
 
   // Leitura
   para i de 1 ate 10 faca
      escreval("Digite o ", i, "º número")
      leia(valores[i])
   fimpara
 
   // Inicialização com o primeiro elemento
   maior    <- valores[1]
   menor    <- valores[1]
   posMaior <- 1
   posMenor <- 1
 
   // Busca pelo maior e menor
   para i de 1 ate 10 faca
      se (valores[i] > maior) entao
         maior    <- valores[i]
         posMaior <- i
      fimse
 
      se (valores[i] < menor) entao
         menor    <- valores[i]
         posMenor <- i
      fimse
   fimpara
 
   // Exibição
   escreval("Elementos do vetor:")
   para i de 1 ate 10 faca
      escreval(valores[i])
   fimpara
 
   escreval("")
   escreval("Maior valor: ", maior, " na posição ", posMaior)
   escreval("Menor valor: ", menor, " na posição ", posMenor)
 
fimalgoritmo
```
 
#### Como funciona a busca pelo maior e menor
 
```
Inicializa: maior = valores[1], menor = valores[1]
 
Para cada elemento:
  Se valores[i] > maior → atualiza maior e posMaior
  Se valores[i] < menor → atualiza menor e posMenor
```
 
> 💡 **Por que inicializar com `valores[1]`?** Porque precisamos de um ponto de partida válido para comparar. Inicializar com `0` ou um valor arbitrário poderia dar resultado errado — se todos os números forem negativos, `0` seria o "maior" incorretamente. Começar com o próprio primeiro elemento garante que a comparação sempre parte de um valor real do vetor.
 
> 💡 Este algoritmo usa **três laços separados** sobre o mesmo vetor: um para leitura, um para busca e um para exibição. Separar as responsabilidades em laços distintos deixa a lógica mais clara e fácil de manter.
 
---
 
### Exercício 4 — Fatorial
 
**Conceito:** o fatorial de um número é o produto dele por todos os seus antecessores positivos até 1.
 
```
5! = 5 × 4 × 3 × 2 × 1 = 120
4! = 4 × 3 × 2 × 1 = 24
0! = 1  (por definição matemática)
```
 
```portugol
algoritmo "Fatorial"
 
var
   num, i, fatorial: inteiro
 
inicio
 
   escreval("Digite um número inteiro positivo:")
   leia(num)
 
   se (num < 0) entao
      escreval("Erro: não existe fatorial de número negativo.")
   senao
 
      fatorial <- 1
 
      para i de 1 ate num faca
         fatorial <- fatorial * i
      fimpara
 
      escreval("O fatorial de ", num, " é: ", fatorial)
 
   fimse
 
fimalgoritmo
```
 
#### Acumulador multiplicativo — passo a passo para 5!
 
| Iteração (i) | Operação | fatorial |
|---|---|---|
| — | Inicialização | 1 |
| 1 | 1 × 1 | 1 |
| 2 | 1 × 2 | 2 |
| 3 | 2 × 3 | 6 |
| 4 | 6 × 4 | 24 |
| 5 | 24 × 5 | **120** |
 
> 💡 **Por que `fatorial <- 1` e não `fatorial <- 0`?** Porque `0` é o elemento neutro da **soma** — qualquer número somado a 0 mantém seu valor. Para multiplicação, o elemento neutro é `1`. Se inicializasse com `0`, qualquer multiplicação resultaria em `0`. Esse conceito se aplica ao [padrão acumulador](#exercício-3--média-da-turma-acumulador) — use `0` para somatórias, `1` para produtos.
 
> 💡 **Por que validar apenas `num < 0` e não `num = 0`?** Porque matematicamente `0! = 1` é definido. O algoritmo trata esse caso corretamente: o `PARA de 1 ate 0` não executa nenhuma iteração, e `fatorial` permanece `1` — o resultado correto.
 
---
 
*Documentação produzida durante o Curso Técnico de Informática — Senac Tatuapé*
 
