# Photoshop 2026 — Fundamentos
 
> 💡 **Ideia central:** o Photoshop trabalha principalmente com imagens formadas por pixels. Para editar melhor essas imagens, utilizamos camadas, que funcionam como folhas transparentes empilhadas — cada uma podendo conter uma parte diferente do projeto, permitindo editar um elemento sem afetar os demais.
 
---
 
## Camadas
 
As camadas são uma das partes mais importantes do Photoshop. Uma camada funciona como uma folha transparente colocada sobre outra. Cada elemento do projeto pode ficar em uma camada separada:
 
- Uma imagem
- Uma cor
- Um texto
- Um desenho
- Um efeito
- Uma textura
- Um fundo
Isso facilita a edição, pois é possível alterar uma parte do projeto sem mexer nas outras.
 
> 💡 **Analogia:** imagine várias folhas de acetato empilhadas — uma com o fundo, outra com o personagem, outra com uma cor, outra com texto, outra com um efeito. Vendo todas juntas, a imagem aparece completa. Mas, para mudar só o texto, basta editar a camada do texto.
 
### Painéis de trabalho
 
O Photoshop tem vários painéis de edição, acessíveis pela aba **Janela**: Camadas, Cores, Propriedades, Histórico, Ajustes, Bibliotecas, Caracteres, Parágrafo.
 
> ⚠️ Para focar no aprendizado de camadas, o ideal é deixar apenas o painel **Camadas** ativo — muitos painéis abertos ao mesmo tempo podem confundir no início.
 
### Atalhos básicos de zoom
 
| Atalho | Função |
|---|---|
| `Ctrl + 0` | Ajusta a imagem na tela (zoom para visualizar o projeto inteiro) |
| `Ctrl + +` | Aumenta o zoom |
| `Ctrl + -` | Diminui o zoom |
 
---
 
## Pixels: como o Photoshop "vê" a imagem
 
Um **pixel** é o menor ponto de uma imagem digital. Cada imagem é formada por milhares ou milhões de pequenos quadradinhos coloridos.
 
Ao aplicar muito zoom em uma imagem, esses quadradinhos ficam visíveis — é a própria estrutura de pixels da imagem aparecendo.
 
> 💡 Uma foto tirada por celular é uma imagem de pixels. Se for muito ampliada, em algum momento perde qualidade e fica "quadriculada" — os pixels se tornam visíveis individualmente.
 
---
 
## Imagem rasterizada x vetor
 
| | Imagem rasterizada | Vetor |
|---|---|---|
| **Composição** | Formada por pixels | Formado por cálculos, linhas, curvas e formas matemáticas |
| **Qualidade ao redimensionar** | Perde qualidade ao aumentar (borrada/pixelada) | Mantém qualidade em qualquer tamanho |
| **Exemplos** | Fotos, prints, imagens da internet, JPG, PNG, imagens escaneadas | Logos e ilustrações vetoriais |
| **Uso típico** | Fotografias, imagens reais | Cartões pequenos até outdoors gigantes |
 
> 💡 **Analogia:** uma imagem rasterizada é como uma parede de bloquinhos — ao ampliar muito, os blocos ficam visíveis. Já o vetor é como uma receita de desenho: o programa não guarda os "bloquinhos", guarda as instruções para redesenhar a forma em qualquer tamanho.
 
> ⚠️ Tentar transformar uma foto pequena em um banner muito grande tende a perder qualidade, pois o Photoshop precisa "esticar" pixels que já existem.
 
---
 
## Modos de cor: RGB e CMYK
 
| | RGB | CMYK |
|---|---|---|
| **Significado** | Red (vermelho), Green (verde), Blue (azul) | Cyan (ciano), Magenta, Yellow (amarelo), Black (preto) |
| **Como forma a cor** | Luz | Tinta/pigmento |
| **Uso** | Telas | Impressão |
| **Exemplos** | Sites, redes sociais, vídeos, telas, banners digitais, posts, thumbnails | Panfletos, cartões de visita, banners impressos, cartazes, revistas, embalagens |
 
> 💡 **Por que essa diferença?** Telas emitem luz — a combinação de vermelho, verde e azul cria as demais cores na tela. Impressoras usam tinta — a cor é formada pela mistura de pigmentos.
 
---
 
## Polegadas e centímetros
 
Medida amplamente usada em design, especialmente em tamanho de papel, resolução, impressão, dimensões de imagem, DPI e configuração de documentos.
 
```
1 polegada = 2,54 cm
```
 
**Exemplo:** um documento com 10 polegadas de largura equivale a:
 
```
10 × 2,54 = 25,4 cm
```
 
---
 
## Bancos de imagens gratuitos
 
Para obter imagens para projetos, é possível usar bancos de imagens gratuitos, como o **Pexels**. O uso depende da licença de cada imagem.
 
> ⚠️ Mesmo quando a licença permite uso gratuito, é um bom hábito dar crédito ao fotógrafo ou ao dono da imagem.
 
**Formato de crédito:**
```
Imagem: Nome do fotógrafo / Pexels
```
 
Em projetos de aula, também é comum adicionar:
```
Fins educativos
```
 
> ⚠️ "Fins educativos" não autoriza o uso de qualquer imagem de qualquer forma. O ideal é sempre usar imagens de bancos gratuitos ou com licença permitida.
 
---
 
## Ferramentas de seleção e edição
 
### Varinha mágica
 
Ferramenta de seleção que escolhe áreas com cores parecidas. Funciona melhor em regiões com cores sólidas ou pouca variação de cor.
 
**Exemplo:** em um desenho com fundo branco, a Varinha Mágica seleciona esse fundo rapidamente, permitindo apagar, pintar ou modificar a área depois.
 
#### Apagando uma área selecionada
 
```
1. Selecionar a Varinha Mágica
2. Clicar na área desejada
3. Pressionar Delete
```
 
Se a camada permitir transparência, aparece um fundo quadriculado cinza e branco.
 
> 💡 **O que é o fundo quadriculado?** Representa transparência — significa que não existe cor naquela parte da imagem. Ao exportar como PNG, essa área permanece transparente.
 
#### Removendo a seleção
 
```
Ctrl + D
```
 
> ⚠️ Enquanto uma seleção estiver ativa, o Photoshop só permite editar a área selecionada. Tentar pintar ou apagar fora dela pode parecer um erro da ferramenta, mas na verdade é a seleção limitando a edição. Por isso, ao terminar de editar, use `Ctrl + D`.
 
### Borracha
 
Remove pixels da camada selecionada manualmente. Está localizada na barra de ferramentas à esquerda.
 
> ⚠️ A Borracha só apaga a camada que estiver ativa no painel de camadas. Se nada acontecer ao apagar, provavelmente a camada selecionada está errada.
 
**Ajustando o tamanho da borracha** (também funciona com outras ferramentas de pincel):
 
| Tecla | Função |
|---|---|
| `[` | Diminui o tamanho |
| `]` | Aumenta o tamanho |
 
---
 
## Trabalhando com pintura e camadas
 
### Criando uma nova camada
 
Clique no ícone **+** no canto inferior direito do painel de Camadas. A nova camada aparece acima da camada selecionada.
 
> 💡 Pintar em uma camada separada mantém o projeto organizado e seguro. Pintar diretamente na imagem original pode estragá-la; pintando em uma nova camada, é possível apagar, mover ou modificar a pintura sem afetar o desenho original.
 
### Fluxo para colorir uma imagem
 
```
Selecionar área → Criar camada → Escolher cor → Pintar com Balde de Tinta
```
 
Passo a passo:
1. Selecionar uma área com a Varinha Mágica
2. Criar uma nova camada
3. Escolher uma cor
4. Selecionar o Balde de Tinta
5. Clicar na área selecionada
> 💡 Esse método mantém cada cor em uma camada separada. Exemplo ao colorir um personagem: uma camada para a pele, outra para o cabelo, outra para a roupa, outra para o fundo, outra para sombras e outra para detalhes — assim, mudar a cor da roupa não afeta o restante.
 
---
 
## Degradê
 
Transição suave entre duas ou mais cores, em vez de uma cor sólida — cria uma passagem gradual de uma cor para outra (ex: um fundo que começa azul e termina roxo).
 
### Como aplicar
 
```
1. Ir até a ferramenta Balde de Tinta
2. Clicar e segurar sobre ela
3. Selecionar a ferramenta Degradê
4. Escolher as cores (inicial e final)
5. Aplicar arrastando na imagem
```
 
> 💡 No Photoshop, a ferramenta Degradê fica agrupada com o Balde de Tinta — clicar e segurar revela as demais ferramentas do grupo.
 
A **direção do arrasto** define a orientação do degradê: de cima para baixo aplica verticalmente; da esquerda para a direita aplica horizontalmente.
 
---
 
## Texturas e filtros
 
### Aplicando textura via Galeria de Filtros
 
```
1. Selecionar a camada
2. Ir em Filtro
3. Clicar em Galeria de Filtros
4. Escolher o filtro desejado
5. Aplicar
```
 
Os filtros modificam visualmente a camada selecionada, criando efeitos como textura de papel, granulado, pintura, distorção, traços artísticos, relevo e estilização.
 
> ⚠️ O filtro é aplicado apenas na camada selecionada. Antes de aplicar qualquer filtro, confira no painel de camadas qual está ativa — selecionar a camada errada aplica o efeito no lugar errado.
 
---
 
## Inserindo outra imagem no projeto
 
### Como adicionar
 
```
1. Pegar a imagem no computador
2. Arrastar para dentro do Photoshop
3. Ajustar tamanho e posição
4. Confirmar a inserção
```
 
A imagem aparece como uma nova camada.
 
### Objeto Inteligente
 
Ao arrastar uma imagem para o Photoshop, ela pode entrar como **Objeto Inteligente** — um formato que protege a imagem original, permitindo redimensionar e transformar sem perder qualidade.
 
> ⚠️ Algumas edições diretas nos pixels não funcionam enquanto a camada estiver nesse formato. Para editar diretamente, é necessário **rasterizar** a camada.
 
### Rasterizar uma camada
 
Transforma a camada em uma imagem comum de pixels, liberando o uso de ferramentas como Borracha, Pincel, Balde de Tinta, Varinha Mágica, Filtros e ajustes diretos nos pixels.
 
```
1. Selecionar a camada da imagem
2. Clicar com o botão direito
3. Escolher Rasterizar Camada
```
 
> ⚠️ Após rasterizar, perde-se parte da flexibilidade do Objeto Inteligente. Rasterize apenas quando realmente precisar editar os pixels diretamente.
 
---
 
## Salvando o projeto
 
```
Arquivo → Salvar como → Formato Photoshop (.psd) → Salvar
```
 
O formato **.psd** mantém a estrutura completa do projeto: camadas, textos editáveis, efeitos, transparências, ajustes e organização do arquivo.
 
> ⚠️ Salvar apenas como JPG, por exemplo, achata todas as camadas em uma única imagem — perdendo a possibilidade de editar cada parte separadamente depois.
 
---
 
## Passo a passo geral: criando e editando uma imagem
 
| Etapa | Ação |
|---|---|
| 1 | Abrir o Photoshop e adicionar uma imagem base |
| 2 | Em **Janela**, deixar visível apenas o painel **Camadas** |
| 3 | Ajustar o zoom com `Ctrl + 0` (ajustar à tela), `Ctrl + +` (aproximar), `Ctrl + -` (afastar) |
| 4 | Selecionar áreas com a **Varinha Mágica** (fundos brancos, áreas sólidas, contornos definidos) |
| 5 | Apagar a área selecionada com `Delete` (fundo quadriculado = transparência) |
| 6 | Remover a seleção com `Ctrl + D` |
| 7 | Criar uma nova camada clicando em **+** no painel de Camadas |
| 8 | Escolher uma cor e pintar com o **Balde de Tinta** |
| 9 | Usar a **Borracha** quando necessário (`[` diminui, `]` aumenta o tamanho) |
| 10 | Aplicar **Degradê** ou **Filtro → Galeria de Filtros** para efeitos visuais |
| 11 | Adicionar outra imagem arrastando para o projeto (rasterizar se precisar editar os pixels) |
| 12 | Salvar como **Arquivo Photoshop (.psd)** para preservar as camadas |