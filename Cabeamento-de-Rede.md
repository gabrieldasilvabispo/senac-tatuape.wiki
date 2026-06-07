> Referência sobre tipos de rede, cabos, conectores, normas de crimpagem e tipos de cabo especiais.
 
---
 
## Sumário
 
- [Tipos de Rede por Abrangência](#tipos-de-rede-por-abrangência)
- [Cabos de Rede (CAT)](#cabos-de-rede-cat)
- [Conector RJ45](#conector-rj45)
- [Normas de Cabeamento — T568A e T568B](#normas-de-cabeamento--t568a-e-t568b)
- [Cabo Crossover](#cabo-crossover)
- [Cabo Rollover (Console)](#cabo-rollover-console)
- [Tabela Resumo — Tipos de Cabo](#tabela-resumo--tipos-de-cabo)
---
 
## Tipos de Rede por Abrangência
 
| Sigla | Nome | Abrangência | Exemplo real |
|---|---|---|---|
| **LAN** | Local Area Network | Área limitada — casa, escritório, escola | Rede do laboratório de informática |
| **MAN** | Metropolitan Area Network | Cidade ou bairro | Empresa com vários prédios conectados na mesma cidade |
| **WAN** | Wide Area Network | Países ou o mundo inteiro | A internet — conecta computadores do mundo todo |
 
### LAN — Rede Local
 
Características principais:
 
- Curta distância (geralmente dentro de um mesmo prédio ou campus)
- Alta velocidade de conexão
- Controlada por uma única organização ou pessoa
- Usa cabos Ethernet (CAT5e, CAT6) ou Wi-Fi
> 💡 Quando você conecta seu notebook ao roteador de casa, você está em uma LAN. Quando acessa um site, seus dados saem da LAN, passam pelo roteador e entram na WAN (internet).
 
---
 
## Cabos de Rede (CAT)
 
**CAT** significa *Categoria*. Cada categoria define a velocidade máxima suportada e a qualidade de transmissão do cabo.
 
| Especificação | CAT5e | CAT6 |
|---|---|---|
| **Velocidade máxima** | 1 Gb/s (1000 Mb/s) | 10 Gb/s (10.000 Mb/s) |
| **Distância máxima** | 100 metros | 100 metros |
| **Espessura** | Fino e maleável | Mais grosso (separador plástico interno) |
| **Facilidade de instalação** | Fácil de passar em conduítes | Mais difícil em tubulações apertadas |
| **Pares de fios** | 4 pares (8 fios) | 4 pares (8 fios) |
| **Preço médio** | ~R$ 1,00/metro | ~R$ 3,00/metro |
| **Indicação** | Instalações residenciais e upgrades simples | Instalações novas, comerciais e profissionais |
 
> ⚠️ Para distâncias acima de 100 metros, é necessário usar um **repetidor de sinal** (switch ou access point intermediário) — o sinal se degrada além desse limite.
 
> 💡 O sufixo **"e"** no CAT5e significa *enhanced* (aprimorado) — é uma versão melhorada do CAT5 com menos interferência entre pares (*crosstalk*), permitindo alcançar 1 Gb/s de forma mais confiável.
 
> 💡 O separador plástico interno do CAT6 (chamado *spline*) isola fisicamente os 4 pares de fios entre si, reduzindo drasticamente a interferência e permitindo os 10 Gb/s.
 
### Referência rápida
 
- **1 MB/s = 8 Mb/s** — megabytes por segundo vs megabits por segundo (velocidade de internet é medida em Mb/s)
- **Upload alto** é essencial para jogos online e lives — não só o download
- **Fibra óptica** é superior a qualquer cabo de cobre para longas distâncias e alta velocidade
---
 
## Conector RJ45
 
O RJ45 é o conector padrão para cabos de rede Ethernet. Possui **8 pinos**, cada um com uma função específica.
 
> ⚠️ Use sempre o conector compatível com o cabo: **CAT5e → RJ45 CAT5e** / **CAT6 → RJ45 CAT6**. Misturar pode causar perda de sinal ou dificuldade de crimpagem.
 
### Funções dos pinos (da esquerda para a direita com o clipe para baixo)
 
| Pino(s) | Sinal | Função |
|---|---|---|
| **1 e 2** | TX+ / TX− | Transmissão de dados (par diferencial) |
| **3 e 6** | RX+ / RX− | Recepção de dados (par diferencial) |
| **4 e 5** | Bi-Di / GND | Usado em PoE ou telefonia |
| **7 e 8** | Bi-Di / GND | Usado em PoE ou aterramento |
 
> 💡 Os sinais TX e RX funcionam em **pares diferenciais** — os dois fios de cada par carregam o mesmo sinal em polaridades opostas. Isso cancela interferências externas e é por isso que os pares 1-2 e 3-6 precisam ser do mesmo par trançado.
 
> 💡 **PoE (Power over Ethernet)** usa os pinos 4, 5, 7 e 8 para transmitir energia elétrica pelo cabo de rede — permite alimentar access points, câmeras IP e telefones VoIP sem fonte separada.
 
---
 
## Normas de Cabeamento — T568A e T568B
 
As normas T568A e T568B definem a **ordem dos fios** dentro do conector RJ45. Seguir uma norma garante compatibilidade e desempenho.
 
### Quando usar cada norma
 
| Norma | Uso recomendado | Obrigatoriedade |
|---|---|---|
| **T568A** | Instalações residenciais, cabos CAT5e | Opcional — padrão TIA/EIA para residências |
| **T568B** | Instalações comerciais e profissionais, CAT6+ | ✅ Obrigatória para CAT6 e superiores |
 
> ⚠️ **Nunca misture as duas normas** no mesmo projeto. Se começou com T568B, use T568B em todos os pontos — patch panels, tomadas, conectores. Misturar causa falhas intermitentes difíceis de diagnosticar.
 
### Pinagem T568A e T568B
 
| Pino | T568A | T568B |
|---|---|---|
| 1 | Branco/Verde | Branco/Laranja |
| 2 | Verde | Laranja |
| 3 | Branco/Laranja | Branco/Verde |
| 4 | Azul | Azul |
| 5 | Branco/Azul | Branco/Azul |
| 6 | Laranja | Verde |
| 7 | Branco/Marrom | Branco/Marrom |
| 8 | Marrom | Marrom |
 
> 💡 A diferença entre T568A e T568B está apenas na **troca dos pares laranja e verde** (pinos 1-2 trocam com 3-6). Os pares azul e marrom ficam iguais nas duas normas.
 
---
 
## Cabo Crossover
 
O cabo crossover conecta **dois dispositivos do mesmo tipo diretamente**, sem switch ou roteador intermediário.
 
```
PC ←——— cabo crossover ———→ PC
Switch ←——— cabo crossover ———→ Switch
```
 
### Como funciona
 
O crossover cruza os pares de TX e RX entre as pontas — o que um dispositivo transmite, o outro recebe diretamente:
 
| Função | Pinos | Ponta A (T568A) | Ponta B (T568B) |
|---|---|---|---|
| **TX** (transmissão) | 1 e 2 | Branco/Verde – Verde | Branco/Laranja – Laranja |
| **RX** (recepção) | 3 e 6 | Branco/Laranja – Laranja | Branco/Verde – Verde |
 
> 💡 Hoje, a maioria dos equipamentos modernos tem a função **Auto-MDIX** — detectam automaticamente se o cabo é direto ou crossover e se ajustam. Na prática, um cabo direto já funciona entre dois PCs em equipamentos modernos. O crossover ainda é relevante em equipamentos mais antigos e em provas.
 
---
 
## Cabo Rollover (Console)
 
O cabo Rollover é usado para **acesso via porta console** em roteadores e switches Cisco — permite configurar o equipamento diretamente pelo terminal, mesmo sem rede configurada.
 
```
PC (porta serial/USB) ←——— cabo rollover ———→ Porta Console do switch/roteador
```
 
### Como funciona
 
Usa a norma T568B em **ambas as pontas**, mas com os fios completamente invertidos em espelho:
 
| Pino na Ponta A | Pino na Ponta B |
|---|---|
| 1 | 8 |
| 2 | 7 |
| 3 | 6 |
| 4 | 5 |
| 5 | 4 |
| 6 | 3 |
| 7 | 2 |
| 8 | 1 |
 
> 💡 A inversão completa é o que diferencia o rollover do crossover — no crossover, apenas os pares TX/RX trocam. No rollover, **todos os 8 pinos são espelhados**.
 
### Tipos de conector no lado do PC
 
| Conector | Uso |
|---|---|
| **RJ45 Passante** | Facilita a montagem — permite ver a posição dos fios antes de crimpagem |
| **DB9 (serial)** | PCs mais antigos com porta serial |
| **USB** (via adaptador) | PCs modernos sem porta serial |
 
> 💡 O programa mais usado para acessar o equipamento via cabo console é o **PuTTY** — configure como *Serial*, selecione a porta COM correta e use velocidade **9600 baud** (padrão Cisco).
 
---
 
## Tabela Resumo — Tipos de Cabo
 
| Tipo de Cabo | Norma | Fios | Uso |
|---|---|---|---|
| **Direto (Patch)** | T568B ↔ T568B (ou A ↔ A) | Iguais nas duas pontas | PC → Switch, PC → Roteador |
| **Crossover** | T568A ↔ T568B | TX e RX cruzados | PC ↔ PC, Switch ↔ Switch (sem Auto-MDIX) |
| **Rollover** | T568B espelhado | Todos os pinos invertidos | Acesso à porta console de switches e roteadores |
 
---
 
*Documentação produzida durante o Curso Técnico de Informática — Senac Tatuapé*