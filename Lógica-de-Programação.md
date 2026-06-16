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
 
*Documentação produzida durante o Curso Técnico de Informática — Senac Tatuapé*
 
 