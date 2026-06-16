> Conceitos básicos do Photoshop: camadas, pixels, vetores, modos de cor, seleção, pintura e salvamento de projetos.
 
---
 
## Sumário
 
- [Ideia Principal](#ideia-principal)
- [Camadas no Photoshop](#camadas-no-photoshop)
- [Painéis e Organização da Tela](#painéis-e-organização-da-tela)
- [Atalhos Básicos de Zoom](#atalhos-básicos-de-zoom)
- [Pixels — Como o Photoshop Vê a Imagem](#pixels--como-o-photoshop-vê-a-imagem)
- [Imagem Rasterizada x Vetor](#imagem-rasterizada-x-vetor)
- [Modos de Cor — RGB e CMYK](#modos-de-cor--rgb-e-cmyk)
- [Polegadas e Centímetros](#polegadas-e-centímetros)
- [Banco de Imagens Gratuitos](#banco-de-imagens-gratuitos)
- [Ferramentas Básicas de Seleção e Edição](#ferramentas-básicas-de-seleção-e-edição)
- [Trabalhando com Pintura e Camadas](#trabalhando-com-pintura-e-camadas)
- [Degradê](#degradê)
- [Texturas e Filtros](#texturas-e-filtros)
- [Inserindo Outra Imagem no Projeto](#inserindo-outra-imagem-no-projeto)
- [Salvando o Projeto](#salvando-o-projeto)
- [Passo a Passo Geral — Fluxo Completo](#passo-a-passo-geral--fluxo-completo)
---
 
## Ideia Principal
 
> O Photoshop trabalha principalmente com imagens formadas por **pixels**. Para editar melhor essas imagens, usam-se **camadas**, que funcionam como folhas transparentes empilhadas — cada uma com uma parte diferente do projeto, permitindo editar uma coisa sem estragar o restante.
 
---
 
## Camadas no Photoshop
 
As camadas são uma das partes mais importantes do Photoshop. Uma camada funciona como uma **folha transparente** colocada sobre outra. Cada elemento do projeto pode ficar em uma camada separada:
 
| Tipo de elemento | Exemplo |
|---|---|
| Imagem | Foto de fundo |
| Cor | Preenchimento sólido |
| Texto | Título ou legenda |
| Desenho | Ilustração ou personagem |
| Efeito | Sombra, brilho, contorno |
| Textura | Papel, granulado |
| Fundo | Cenário base do projeto |
 
Isso facilita muito a edição — é possível alterar uma parte do projeto sem mexer nas outras.
 
> **Analogia:** imagine várias folhas de acetato empilhadas — uma com o fundo, outra com o personagem, outra com uma cor, outra com texto, outra com um efeito. Vendo todas juntas, você vê a imagem completa. Mas se quiser mudar só o texto, edita apenas a camada do texto.
 
> 💡 Organizar o projeto em camadas separadas é o hábito mais importante para quem está começando — projetos com tudo em uma única camada ("achatados") são muito mais difíceis e arriscados de editar depois.
 
---
 
## Painéis e Organização da Tela
 
O Photoshop tem vários painéis que ajudam na edição:
 
```
Camadas | Cores | Propriedades | Histórico | Ajustes | Bibliotecas | Caracteres | Parágrafo
```
 
Todos ficam acessíveis pela aba:
 
```
Janela
```
 
Para ativar um painel, basta clicar no nome dele dentro dessa aba.
 
> 💡 **Para o início dos estudos**, o ideal é deixar apenas o painel de **Camadas** visível — muitos painéis ao mesmo tempo podem confundir. Focar em um painel por vez ajuda a entender melhor como cada parte da edição funciona antes de adicionar complexidade.
 
---
 
## Atalhos Básicos de Zoom
 
| Atalho | Ação |
|---|---|
| `Ctrl + 0` | Ajusta a imagem na tela — exibe o projeto inteiro de forma proporcional |
| `Ctrl + +` | Aumenta o zoom da imagem |
| `Ctrl + -` | Diminui o zoom da imagem |
 
> 💡 Use `Ctrl + 0` sempre que se perder na navegação — é o atalho mais usado para "resetar" a visualização e ver o projeto como um todo novamente.
 
---
 
## Pixels — Como o Photoshop Vê a Imagem
 
O Photoshop trabalha principalmente com imagens formadas por **pixels**.
 
> Um **pixel** é o menor ponto de uma imagem digital. Cada imagem é formada por milhares ou milhões de pequenos quadradinhos coloridos.
 
Quando se dá muito zoom em uma imagem, esses quadradinhos ficam visíveis — é a imagem "se revelando" como realmente é por dentro.
 
### Exemplo
 
Uma foto tirada pelo celular é uma imagem de pixels. Se você aumentar muito essa foto, em algum momento ela perde qualidade e fica "quadriculada" — porque os pixels ficam mais visíveis conforme cada um deles ocupa mais espaço na tela.
 
> 💡 A quantidade de pixels em uma imagem é chamada de **resolução** (ex: 1920×1080). Mais pixels = mais detalhe disponível, mas também = arquivo maior.
 
---
 
## Imagem Rasterizada x Vetor
 
### O que é uma imagem rasterizada?
 
Uma imagem **rasterizada** é formada por pixels.
 
| Exemplos de imagens rasterizadas |
|---|
| Fotos |
| Prints de tela |
| Imagens baixadas da internet |
| Arquivos JPG |
| Arquivos PNG |
| Imagens escaneadas |
 
Esse tipo de imagem tem **limite de qualidade**. Se aumentada demais, pode ficar borrada ou pixelada.
 
> **Exemplo:** pegar uma foto pequena e transformar em um banner muito grande provavelmente faz ela perder qualidade — porque o Photoshop precisa "esticar" os pixels que já existem, sem criar detalhe novo.
 
### O que é vetor?
 
O **vetor** é diferente. Não é feito de pixels — é feito com **cálculos, linhas, curvas e formas matemáticas**.
 
Por isso, um vetor pode ser aumentado ou diminuído **sem perder qualidade**.
 
> **Exemplo:** um desenho vetorial pode ser usado pequeno em um cartão ou gigante em um outdoor, mantendo a qualidade — porque o computador recalcula o desenho de acordo com o tamanho solicitado.
 
### Comparação
 
| Aspecto | Rasterizada | Vetor |
|---|---|---|
| Composição | Pixels | Fórmulas matemáticas (curvas e linhas) |
| Redimensionar | Perde qualidade ao aumentar | Mantém qualidade em qualquer tamanho |
| Extensões comuns | `.jpg`, `.png`, `.psd` | `.ai`, `.svg`, `.eps` |
| Melhor para | Fotos, texturas, imagens complexas | Logos, ícones, ilustrações com formas definidas |
 
> **Analogia:** uma imagem rasterizada é como uma parede feita de bloquinhos — se aumentar muito, você começa a ver os blocos. Já o vetor é como uma receita de desenho: o programa não guarda os bloquinhos, guarda as **instruções** para redesenhar aquilo em qualquer tamanho.
 
> 💡 No Photoshop, quando você inserir um arquivo vetorial (ex: um logo em `.ai`), ele pode entrar como **Objeto Inteligente** — mantendo a qualidade vetorial até o momento em que for rasterizado (veja a seção sobre objetos inteligentes mais abaixo).
 
---
 
## Modos de Cor — RGB e CMYK
 
### RGB — usado para telas
 
O modo RGB é usado para imagens exibidas em **telas**.
 
```
R = Red    (Vermelho)
G = Green  (Verde)
B = Blue   (Azul)
```
 
Esse modo usa **luz** para formar as cores.
 
| Usos típicos do RGB |
|---|
| Sites |
| Redes sociais |
| Vídeos |
| Telas de computador e celular |
| Televisão |
| Banners digitais |
| Posts para Instagram |
| Thumbnails |
 
> 💡 **Por que RGB em telas?** Porque telas emitem luz. A combinação de vermelho, verde e azul em diferentes intensidades cria todas as outras cores que aparecem na tela — cada pixel da tela é literalmente formado por 3 pequenas luzes (R, G e B).
 
### CMYK — usado para impressão
 
O modo CMYK é usado para materiais **impressos**.
 
```
C = Cyan    (Ciano)
M = Magenta
Y = Yellow  (Amarelo)
K = Black   (Preto)
```
 
Esse modo trabalha com **tinta**.
 
| Usos típicos do CMYK |
|---|
| Panfletos |
| Cartões de visita |
| Banners impressos |
| Cartazes |
| Revistas |
| Embalagens |
| Documentos gráficos para impressão |
 
> 💡 **Por que CMYK na impressão?** Porque impressoras usam tinta. Enquanto a tela forma cores **somando luz**, a impressão forma cores **misturando pigmentos** — um processo fisicamente diferente, que produz uma faixa de cores um pouco menor (gamut) do que a tela consegue exibir.
 
> ⚠️ **Atenção:** uma cor que parece vibrante no RGB (tela) pode parecer mais "fechada" ou diferente quando impressa em CMYK. Para projetos destinados à impressão, é recomendado já trabalhar no modo CMYK desde o início (`Imagem → Modo → CMYK`) para evitar surpresas no resultado final.
 
---
 
## Polegadas e Centímetros
 
A **polegada** é uma medida importante em design, especialmente para impressão.
 
```
1 polegada = 2,54 cm
```
 
Aparece com frequência em:
 
- Tamanho de papel
- Resolução
- Impressão
- Dimensões de imagem
- DPI (pontos por polegada)
- Configuração de documentos
### Exemplo de conversão
 
```
10 polegadas × 2,54 = 25,4 cm
```
 
> 💡 **DPI (Dots Per Inch)** mede quantos pontos de tinta cabem em uma polegada na impressão. Para impressão de qualidade, o padrão usado é **300 DPI**. Para telas, usa-se **72 PPI** (Pixels Per Inch) — já que a tela não imprime pontos físicos, apenas exibe pixels.
 
---
 
## Banco de Imagens Gratuitos
 
Para obter imagens para projetos, é possível usar bancos de imagens gratuitos, como o **Pexels**.
 
Esses sites oferecem imagens utilizáveis em projetos, dependendo da **licença de uso**.
 
> 💡 Mesmo quando a licença permite uso gratuito, é um bom hábito **dar crédito** ao fotógrafo ou ao dono da imagem.
 
### Exemplo de crédito
 
```
Imagem: Nome do fotógrafo / Pexels
```
 
Em projetos feitos em aula, também é comum incluir no final:
 
```
Fins educativos
```
 
Isso indica que o projeto foi feito para estudo, prática e aprendizado.
 
> ⚠️ **Atenção:** "fins educativos" não significa que qualquer imagem pode ser usada de qualquer jeito. O ideal é sempre usar imagens de bancos gratuitos ou com licença permitida — mesmo em trabalhos escolares.
 
---
 
## Ferramentas Básicas de Seleção e Edição
 
### Varinha Mágica
 
A **Varinha Mágica** é uma ferramenta de seleção — serve para selecionar áreas com cores parecidas.
 
Funciona melhor em regiões com **cores sólidas** ou pouca variação de cor.
 
> **Exemplo:** em um desenho com fundo branco, a Varinha Mágica seleciona esse fundo de forma rápida. Depois de selecionar, é possível apagar, pintar ou modificar aquela área.
 
### Como apagar uma área com a Varinha Mágica
 
```
1. Selecionar a Varinha Mágica
2. Clicar na área desejada
3. Pressionar Delete
```
 
A área selecionada é apagada. Se a camada permitir transparência, aparece um **fundo quadriculado** cinza e branco.
 
### O que significa o fundo quadriculado?
 
O quadriculado **não faz parte da imagem** — representa **transparência**, ou seja, ausência de cor naquela parte.
 
> **Exemplo:** se você apaga o fundo branco de uma imagem e aparece o quadriculado, significa que o fundo foi removido. Ao exportar como **PNG**, essa área continua transparente (o JPG não suporta transparência — viraria branco ou outra cor sólida).
 
### Atalho para tirar a seleção
 
```
Ctrl + D
```
 
Desfaz a seleção ativa.
 
> 💡 **Por que isso é importante?** Enquanto uma seleção está ativa, o Photoshop só permite editar aquela área selecionada. Se você tentar pintar ou apagar outra parte da imagem, pode parecer que a ferramenta não está funcionando — mas na verdade ela está limitada pela seleção. Por isso, é um hábito essencial usar `Ctrl + D` ao terminar de editar uma seleção.
 
---
 
## Trabalhando com Pintura e Camadas
 
### Como criar uma nova camada
 
Clique no ícone de `+` no canto inferior direito do painel de Camadas. A nova camada aparece acima da camada selecionada.
 
> 💡 **Por que criar uma nova camada?** Pintar diretamente na imagem original pode estragá-la permanentemente. Pintando em uma nova camada, é possível apagar, mover ou modificar essa pintura sem afetar o desenho original — um princípio de **edição não-destrutiva**.
 
### Pintando uma parte selecionada
 
```
1. Selecionar uma área com a Varinha Mágica
2. Criar uma nova camada
3. Escolher uma cor
4. Selecionar o Balde de Tinta
5. Clicar na área selecionada
```
 
### O que está acontecendo em cada passo
 
| Passo | Função |
|---|---|
| Varinha Mágica | Diz ao Photoshop qual área editar |
| Nova camada | Evita pintar diretamente na imagem original |
| Escolher cor | Define a cor de preenchimento |
| Balde de Tinta | Preenche a área selecionada com a cor escolhida |
 
### Fluxo correto para colorir um desenho
 
```
Selecionar → Criar camada → Escolher cor → Pintar
```
 
Repita o processo para cada parte diferente do desenho.
 
> **Exemplo prático:** ao colorir um personagem, é comum separar em várias camadas:
 
| Camada | Conteúdo |
|---|---|
| Camada 1 | Pele |
| Camada 2 | Cabelo |
| Camada 3 | Roupa |
| Camada 4 | Fundo |
| Camada 5 | Sombras |
| Camada 6 | Detalhes |
 
Assim, mudar só a cor da roupa não exige tocar no resto do desenho.
 
---
 
### Apagando com a Borracha
 
A ferramenta **Borracha** (na barra de ferramentas à esquerda) remove pixels manualmente da camada selecionada.
 
> ⚠️ A Borracha **só apaga a camada que estiver selecionada**. Se nada acontecer ao tentar apagar, provavelmente você está na camada errada — verifique o painel de Camadas.
 
### Ajustando o tamanho da Borracha
 
| Tecla | Ação |
|---|---|
| `[` | Diminui o tamanho da borracha |
| `]` | Aumenta o tamanho da borracha |
 
> 💡 Esse atalho funciona com **qualquer ferramenta de pincel** — não só a Borracha. Permite apagar/pintar áreas grandes com uma ponta maior e detalhes pequenos com uma ponta menor, sem precisar abrir menus.
 
---
 
## Degradê
 
**Degradê** é uma transição suave entre duas ou mais cores — em vez de preencher uma área com cor sólida, cria uma passagem gradual de uma cor para outra.
 
> **Exemplo:** um fundo que começa azul e termina roxo é um degradê.
 
### Como usar o Degradê
 
```
1. Ir até a ferramenta Balde de Tinta
2. Clicar e segurar sobre ela
3. Selecionar a ferramenta Degradê
4. Escolher as cores
5. Aplicar o degradê na imagem
```
 
> 💡 No Photoshop, a ferramenta **Degradê** geralmente fica agrupada junto com o **Balde de Tinta**. Clicar e segurar revela as outras ferramentas do mesmo grupo.
 
### Escolhendo as cores do degradê
 
É possível escolher uma cor para o início e outra para o final:
 
```
Cor inicial: azul
Cor final: roxo
```
 
A **direção do arrasto** influencia o resultado:
 
| Direção do arrasto | Resultado |
|---|---|
| De cima para baixo | Degradê vertical |
| Da esquerda para a direita | Degradê horizontal |
| Diagonal | Degradê diagonal |
 
---
 
## Texturas e Filtros
 
### Como aplicar textura usando filtros
 
```
1. Selecionar a camada
2. Ir em Filtro
3. Clicar em Galeria de Filtros
4. Escolher o filtro desejado
5. Aplicar
```
 
Os filtros modificam visualmente a camada selecionada e podem criar efeitos como:
 
| Tipo de efeito | Exemplo de resultado |
|---|---|
| Textura de papel | Aparência de papel rugoso |
| Granulado | Efeito de grão de filme |
| Pintura | Aspecto de tinta a óleo ou aquarela |
| Distorção | Ondulações e deformações |
| Traços artísticos | Aparência de desenho à mão |
| Relevo | Efeito 3D na superfície |
| Estilização | Efeitos abstratos e gráficos |
 
> ⚠️ **Por que selecionar a camada antes do filtro?** O Photoshop aplica o filtro apenas na camada selecionada. Selecionar a camada errada faz o efeito ser aplicado no lugar errado. Sempre confirme no painel de Camadas qual está ativa antes de aplicar qualquer filtro.
 
---
 
## Inserindo Outra Imagem no Projeto
 
### Como colocar outra imagem no Photoshop
 
```
1. Pegar a imagem no computador
2. Arrastar para dentro do Photoshop
3. Ajustar o tamanho e a posição
4. Confirmar a inserção
```
 
Depois disso, a imagem aparece como uma **nova camada**.
 
### Por que às vezes não é possível editar a imagem inserida?
 
Ao arrastar uma imagem para dentro do Photoshop, ela pode entrar como **Objeto Inteligente**.
 
> Um **Objeto Inteligente** protege a imagem original, permitindo redimensionar e transformar sem perder qualidade. Porém, algumas edições diretas nos pixels não funcionam enquanto a camada estiver nesse formato.
 
### O que é rasterizar uma camada?
 
**Rasterizar** significa transformar a camada em uma imagem comum de pixels — habilitando edição direta com:
 
- Borracha
- Pincel
- Balde de Tinta
- Varinha Mágica
- Filtros
- Ajustes diretos nos pixels
### Como rasterizar
 
```
1. Selecionar a camada da imagem
2. Clicar com o botão direito
3. Escolher: Rasterizar Camada
```
 
> ⚠️ Após rasterizar, **perde-se parte da flexibilidade do Objeto Inteligente** — não é mais possível redimensionar sem perda de qualidade. Por isso, só rasterize quando realmente precisar editar os pixels diretamente, e considere manter uma cópia do arquivo original antes de fazer essa conversão.
 
---
 
## Salvando o Projeto
 
### Como salvar no formato Photoshop
 
```
1. Arquivo
2. Salvar como
3. Escolher o formato Photoshop
4. Salvar
```
 
O formato nativo do Photoshop é:
 
```
.psd
```
 
Esse formato **mantém as camadas** do projeto.
 
### Por que salvar em PSD?
 
O arquivo PSD preserva toda a estrutura do projeto:
 
| Mantido no PSD |
|---|
| Camadas |
| Textos editáveis |
| Efeitos |
| Transparências |
| Ajustes |
| Organização do arquivo |
 
> ⚠️ Se você salvar apenas como **JPG**, pode perder as camadas — o projeto vira uma única imagem "achatada" (flatten), sem possibilidade de editar partes individuais depois.
 
### Exemplo
 
Um projeto com fundo, texto e imagem em camadas separadas, salvo em PSD, pode ser reaberto depois e cada parte continua editável individualmente. Salvo apenas em JPG, tudo se torna uma imagem única e fixa.
 
> 💡 **Boa prática:** mantenha sempre o `.psd` como arquivo de trabalho (editável) e exporte versões finais em `.jpg` ou `.png` apenas para uso final (web, impressão, compartilhamento) — nunca apague o PSD original.
 
---
 
## Passo a Passo Geral — Fluxo Completo
 
Resumo de um fluxo típico de criação e edição no Photoshop:
 
| Etapa | Ação |
|---|---|
| **1. Abrir e adicionar imagem** | Adicionar a imagem base do projeto |
| **2. Organizar painéis** | `Janela` → deixar visível o painel de **Camadas** |
| **3. Ajustar zoom** | `Ctrl+0` (ajustar à tela) / `Ctrl++` (aproximar) / `Ctrl+-` (afastar) |
| **4. Selecionar áreas** | Usar a **Varinha Mágica** em fundos e áreas sólidas |
| **5. Apagar áreas selecionadas** | `Delete` — fundo quadriculado indica transparência |
| **6. Remover seleção** | `Ctrl+D` ao terminar de editar a área |
| **7. Criar nova camada** | Clicar em `+` no painel de Camadas |
| **8. Pintar com Balde de Tinta** | Selecionar área + camada nova + cor + preencher |
| **9. Usar a Borracha quando necessário** | `[` para diminuir / `]` para aumentar o tamanho |
| **10. Aplicar degradê ou textura** | Ferramenta **Degradê** ou `Filtro → Galeria de Filtros` |
| **11. Adicionar outra imagem** | Arrastar para o projeto — rasterizar se precisar editar pixels |
| **12. Salvar o projeto** | `Arquivo → Salvar como → .psd` |
 
> 💡 Esse fluxo segue um princípio central: **trabalhar sempre em camadas separadas e de forma não-destrutiva** — preservando a imagem original e mantendo a flexibilidade de editar qualquer parte do projeto a qualquer momento.
 
---
 
*Documentação produzida durante o Curso Técnico de Informática — Senac Tatuapé*
 