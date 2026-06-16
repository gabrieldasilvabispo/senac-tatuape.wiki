# Lógica de Programação — Fundamentos
 
> 💡 **Ideia central:** antes de escrever código, é preciso entender como o computador representa informações e processa instruções. Programar é ensinar o computador a resolver problemas por meio de passos lógicos, claros e bem definidos.
 
---
 
## O que é Lógica de Programação?
 
Lógica de Programação é a forma de organizar o pensamento para resolver problemas usando uma sequência de instruções.
 
Antes de pensar em uma linguagem específica (JavaScript, Python, Java, C#...), é preciso pensar na lógica do problema:
 
| Pergunta | O que define |
|---|---|
| Qual é o problema? | O objetivo a ser resolvido |
| Quais informações entram? | Os dados de entrada |
| O que precisa ser feito com essas informações? | O processamento |
| Qual resultado deve sair? | A saída esperada |
| Quais passos levam até esse resultado? | A sequência lógica (algoritmo) |
 
> ⚠️ Programar não é decorar comandos. É aprender a pensar de forma estruturada.
 
### Analogia: explicando uma tarefa para alguém que não sabe nada
 
Para uma pessoa, dizer **"faça um café"** é suficiente, porque ela já entende o contexto. Um computador não entende contexto — é necessário detalhar cada passo:
 
1. Pegue a água
2. Coloque a água para ferver
3. Pegue o pó de café
4. Coloque o filtro
5. Passe a água quente pelo pó
6. Coloque o café na xícara
O computador precisa de instruções claras, ordenadas e sem ambiguidade.
 
---
 
## Algoritmos
 
Um **algoritmo** é uma sequência de passos usada para resolver um problema — como uma receita de bolo, que tem ingredientes e modo de preparo.
 
Todo algoritmo segue a estrutura:
 
| Etapa | Descrição |
|---|---|
| **Entrada** | Os dados fornecidos |
| **Processamento** | O que é feito com esses dados |
| **Saída** | O resultado final |
 
### Exemplo: somar dois números
 
```
1. Ler o primeiro número
2. Ler o segundo número
3. Somar os dois números
4. Mostrar o resultado
```
 
O algoritmo recebe os valores, realiza a operação matemática e apresenta o resultado ao usuário.
 
### Algoritmo como receita de bolo
 
| | Receita de bolo | Algoritmo de soma |
|---|---|---|
| **Entrada** | Farinha, ovos, leite, açúcar, fermento | Dois números |
| **Processamento** | Misturar, colocar na forma, levar ao forno | Somar os dois números |
| **Saída** | Bolo pronto | Resultado da soma |
 
A lógica é a mesma: ingredientes/dados de entrada → passos ordenados → resultado final.
 
---
 
## Entrada, Processamento e Saída
 
Um dos conceitos mais importantes da computação. Todo sistema computacional funciona, de forma geral, em três etapas:
 
```
Entrada → Processamento → Saída
```
 
### Entrada
Tudo aquilo que o sistema recebe: teclado, mouse, microfone, câmera, arquivo, dados digitados pelo usuário. Em programação, pode ser um número, um texto, uma opção escolhida ou qualquer informação fornecida ao programa.
 
### Processamento
O momento em que o computador trabalha com os dados recebidos — faz cálculos, compara informações, toma decisões, organiza dados, executa comandos.
 
### Saída
O resultado final após o processamento: uma mensagem na tela, um arquivo gerado, um resultado matemático, um relatório, uma imagem, um som.
 
### Exemplo completo
 
```
Entrada:        10 e 20
Processamento:  10 + 20
Saída:          30
```
 
> 💡 Esse modelo aparece em praticamente tudo na informática.
 
---
 
## História do Computador
 
A evolução da computação não começou com computadores eletrônicos — passou por instrumentos manuais, máquinas mecânicas e máquinas elétricas antes disso.
 
| Marco | Período | Contribuição |
|---|---|---|
| **Ábaco** | Antiguidade | Primeira ferramenta para representar números e facilitar cálculos |
| **Bastões de Napier** (John Napier) | — | Simplificavam multiplicações e divisões dividindo problemas grandes em partes menores |
| **Lógica booleana** (George Boole) | 1847 | Estabeleceu a lógica de Verdadeiro/Falso, base do sistema binário |
| **Máquina de Hollerith** (Hermann Hollerith) | 1890 | Processava dados do censo dos EUA usando cartões perfurados |
| **Máquinas de Konrad Zuse** | 1938 | Primeiras máquinas eletromecânicas capazes de executar operações automaticamente |
| **ENIAC** | 1946 | Um dos primeiros computadores eletrônicos digitais de uso geral, usava válvulas e ocupava uma sala inteira |
 
### Destaques
 
**George Boole e a lógica binária** — a lógica booleana trabalha com dois valores: Verdadeiro e Falso. Na computação, isso se conecta diretamente ao sistema binário: `1` pode representar verdadeiro/ligado/presença de sinal, e `0` pode representar falso/desligado/ausência de sinal. Essa lógica é essencial porque os programas tomam decisões constantemente:
 
```
Se a senha estiver correta → entrar no sistema
Senão → mostrar mensagem de erro
```
 
**ENIAC** — mesmo limitado comparado aos computadores atuais, foi um marco por demonstrar que máquinas eletrônicas poderiam realizar cálculos em alta velocidade.
 
---
 
## Arquitetura de Von Neumann
 
Modelo clássico de funcionamento dos computadores, organizado em partes principais:
 
| Componente | Função |
|---|---|
| Memória | Armazena dados e instruções |
| Unidade de processamento | Executa as operações |
| Entrada | Recebe os dados |
| Saída | Apresenta o resultado |
| Controle | Coordena a execução |
 
> 💡 A grande ideia desse modelo: o computador armazena na memória tanto os **dados** quanto as **instruções** que dizem o que fazer com eles. Esse é o princípio fundamental da informática: `Entrada → Processamento → Saída`.
 
---
 
## Sistemas Numéricos
 
### Base decimal
 
Sistema numérico usado pelos humanos no dia a dia, com 10 símbolos: `0, 1, 2, 3, 4, 5, 6, 7, 8, 9` — por isso chamada de **base 10**.
 
Cada posição do número tem valor baseado em potências de 10:
 
```
235 = 2 centenas + 3 dezenas + 5 unidades
    = (2 × 100) + (3 × 10) + (5 × 1)
    = 200 + 30 + 5
    = 235
```
 
### Sistema binário
 
O computador não trabalha em base decimal — ele usa o **sistema binário**, com apenas dois símbolos: `0` e `1`. Esses valores são chamados de **bits**.
 
#### Bit
Menor unidade de informação do computador. Pode representar estados físicos:
 
- Desligado ou ligado
- Falso ou verdadeiro
- Sem sinal ou com sinal
- Baixa tensão ou alta tensão
#### Byte
Conjunto de **8 bits**.
 
```
1 byte = 8 bits
Exemplo: 01010101 (8 posições = 1 byte)
```
 
Bytes representam dados maiores: letras, números, imagens, arquivos e comandos.
 
---
 
## Conversão entre bases
 
### Decimal → Binário
 
**Regra:** dividir o número por 2 repetidamente, guardando o resto, até o quociente chegar a 0. Os restos são lidos de baixo para cima.
 
> ⚠️ O resto sempre será 0 ou 1, pois o sistema binário só trabalha com esses dois valores.
 
**Exemplo: converter 20 para binário**
 
```
20 ÷ 2 = 10, resto 0
10 ÷ 2 = 5,  resto 0
5  ÷ 2 = 2,  resto 1
2  ÷ 2 = 1,  resto 0
1  ÷ 2 = 0,  resto 1
```
 
Lendo os restos de baixo para cima: `1 0 1 0 0`
 
```
20 (decimal) = 10100 (binário)
```
 
**Por que ler de baixo para cima?** Porque os primeiros restos representam as posições de menor valor. As posições binárias seguem potências de 2:
 
| 2⁴ | 2³ | 2² | 2¹ | 2⁰ |
|---|---|---|---|---|
| 16 | 8 | 4 | 2 | 1 |
| 1 | 0 | 1 | 0 | 0 |
 
```
(1×16) + (0×8) + (1×4) + (0×2) + (0×1) = 16 + 0 + 4 + 0 + 0 = 20
```
 
Logo: `10100₂ = 20₁₀`
 
### Binário → Decimal
 
**Exemplo: converter 10110 para decimal**
 
Alinhando cada dígito com sua potência de 2:
 
| 2⁴ | 2³ | 2² | 2¹ | 2⁰ |
|---|---|---|---|---|
| 16 | 8 | 4 | 2 | 1 |
| 1 | 0 | 1 | 1 | 0 |
 
Multiplicando cada bit pelo valor da posição e somando:
 
```
(1×16) + (0×8) + (1×4) + (1×2) + (0×1) = 16 + 0 + 4 + 2 + 0 = 22
```
 
Logo: `10110₂ = 22₁₀`
 
> 💡 O número pequeno embaixo indica a base: `₂` = base 2 (binário), `₁₀` = base 10 (decimal).
 
---
 
## Ordem das Operações — PEMDAS
 
Existe uma ordem correta para resolver expressões matemáticas, válida também em programação:
 
| Sigla | Operação |
|---|---|
| **P** | Parênteses |
| **E** | Expoentes |
| **M** | Multiplicação |
| **D** | Divisão |
| **A** | Adição |
| **S** | Subtração |
 
> ⚠️ Não se resolve uma expressão simplesmente da esquerda para a direita — existe prioridade entre as operações.
 
### Exemplo sem parênteses
 
```
2 + 3 × 4
```
 
❌ **Errado** (resolvendo da esquerda para a direita): `2 + 3 = 5`, depois `5 × 4 = 20`
 
✅ **Correto** (multiplicação tem prioridade): `3 × 4 = 12`, depois `2 + 12 = 14`
 
```
2 + 3 × 4 = 14
```
 
### Exemplo com parênteses
 
```
(2 + 3) × 4
```
 
Aqui os parênteses têm prioridade máxima:
 
```
(2 + 3) × 4 = 5 × 4 = 20
```
 
> 💡 Os parênteses mudam a ordem da conta.
 
---
 
## Matemática e Programação
 
Programação usa lógica matemática constantemente. Mesmo sem cálculos complexos, o computador está sempre comparando, calculando e verificando condições:
 
```
Se idade >= 18         → a pessoa é maior de idade
Se senha == cadastrada → o usuário pode entrar
Se nota >= 6            → o aluno foi aprovado
```
 
Essas decisões dependem de lógica, comparação e operações — a mesma base conceitual da lógica booleana de George Boole.
 
---
 
## Conceito Fundamental
 
O conceito mais importante deste tema: o computador trabalha com **instruções claras** e **dados representados em binário**.
 
Humanos usam a base decimal no dia a dia, mas o computador entende apenas sinais elétricos representados como `0` e `1`. A programação serve para criar **algoritmos** — sequências de passos que transformam uma entrada em uma saída por meio de processamento.
 
```
Entrada → Processamento → Saída
```
 