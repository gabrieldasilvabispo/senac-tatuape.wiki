> Estrutura básica, elementos semânticos, listas, imagens, mídias, tabelas, navegação, boas práticas de HTML5 e introdução ao CSS.
 
---
 
## Sumário
 
- [O que é HTML](#o-que-é-html)
- [Tags e Atributos](#tags-e-atributos)
- [Declaração e Estrutura Principal](#declaração-e-estrutura-principal)
- [Hierarquia de Títulos](#hierarquia-de-títulos)
- [Elementos Semânticos de Bloco](#elementos-semânticos-de-bloco)
- [Formatação de Texto, Listas e Mídia](#formatação-de-texto-listas-e-mídia)
- [Exemplos Práticos Completos](#exemplos-práticos-completos)
- [Caminhos Relativos vs Absolutos](#caminhos-relativos-vs-absolutos)
- [Acessibilidade (WCAG)](#acessibilidade-wcag)
- [Erros Comuns](#erros-comuns)
- [Configurando o Ambiente](#configurando-o-ambiente)
- [Referência Rápida](#referência-rápida)
- [Mídias na Web — Áudio, Vídeo e Imagens Responsivas](#mídias-na-web--áudio-vídeo-e-imagens-responsivas)
- [Tabelas em HTML](#tabelas-em-html)
- [Introdução ao CSS](#introdução-ao-css)
- [Layouts com Flexbox — Container, Box e Galeria](#layouts-com-flexbox--container-box-e-galeria)
- [Formulários em HTML5](#formulários-em-html5)
- [Menus Off-Canvas com CSS Puro](#menus-off-canvas-com-css-puro)
- [Tabelas Avançadas, SEO e Favicon](#tabelas-avançadas-seo-e-favicon)
- [Projeto Biblioteca Senac — CSS Grid e Modal](#projeto-biblioteca-senac--css-grid-e-modal)
- [CSS da StyleStore — Continuação: Carrossel, Vitrine, Formulários, Relatórios e Impressão](#css-da-stylestore--continuação-carrossel-vitrine-formulários-relatórios-e-impressão)
- [JavaScript da StyleStore: Geradores de Banners e Fotos em SVG (main.js)](#javascript-da-stylestore-geradores-de-banners-e-fotos-em-svg-mainjs)
- [JavaScript da StyleStore — Continuação: Carrossel, Catálogo, Carrinho e LocalStorage (main.js)](#javascript-da-stylestore--continuação-carrossel-catálogo-carrinho-e-localstorage-mainjs)
- [JavaScript da StyleStore — Carrinho, Checkout e Área do Cliente (main.js)](#javascript-da-stylestore--carrinho-checkout-e-área-do-cliente-mainjs)
 
---
 
## O que é HTML
 
**HTML** (*HyperText Markup Language*) é uma linguagem de marcação responsável pela **estrutura e organização** dos conteúdos na Web — o esqueleto de qualquer site.
 
### Analogia do corpo humano
 
| Tag | Parte do corpo | Função |
|---|---|---|
| `<html>` | O corpo inteiro | O organismo da página |
| `<head>` | A cabeça | Configurações, metadados, título — o navegador lê, mas não aparece visualmente |
| `<body>` | O corpo visível | Textos, imagens, títulos, listas, botões — tudo com que o usuário interage |
| `<footer>` | O pé (rodapé) | Direitos autorais, contatos, créditos |
 
### Analogia da casa
 
| Camada | Função |
|---|---|
| **HTML** | Estrutura bruta — paredes, portas, janelas, teto |
| **CSS** | Decoração — cores, pisos, móveis, acabamento |
| **JavaScript** | Funcionalidade — fiação elétrica, lâmpadas, portão automático |
 
---
 
## Tags e Atributos
 
**Tags** funcionam como etiquetas demarcadoras — avisam ao navegador onde um elemento começa e termina.
 
Um elemento HTML é composto por: tag de abertura (`<tag>`), conteúdo interno, e tag de fechamento (`</tag>`). **Atributos** são parâmetros extras na tag de abertura, no formato `nome="valor"`.
 
> **Analogia:** etiquetar caixas em uma mudança. Uma etiqueta "Livros de TI" avisa quem está carregando exatamente o que tem dentro e como manusear.
 
```
<p class="introducao">Este é o conteúdo do parágrafo.</p>
│       │                        │                     │
│       │                        └─ Conteúdo visível   └─ Tag de fechamento
│       └─ Atributo e valor
└─ Tag de abertura
```
 
---
 
## Declaração e Estrutura Principal
 
| Tag | Função |
|---|---|
| `<!DOCTYPE html>` | Avisa ao navegador que o documento usa o padrão HTML5 moderno |
| `<html>` | Tag raiz que envolve todo o documento |
| `<head>` | Agrupa informações técnicas (metadados, título, links de estilo) |
| `<title>` | Define o título exibido na aba/guia do navegador |
| `<body>` | Contém todo o conteúdo visível ao usuário |
 
> 💡 `<title>` fica dentro do `<head>` — não aparece no corpo da página, apenas nomeia a aba do navegador.
 
---
 
## Hierarquia de Títulos
 
Os cabeçalhos (*headings*) organizam a importância da informação na página:
 
| Tag | Nível | Uso |
|---|---|---|
| `<h1>` | Título principal (o mais importante) | Idealmente **apenas um** por página (boa prática de SEO) |
| `<h2>` a `<h6>` | Subtítulos | Ordem decrescente de importância |
 
> 💡 `<h1>` é o título geral da página, `<h2>` são os tópicos principais, `<h3>` são subtópicos de `<h2>` — e assim sucessivamente, formando uma hierarquia lógica.
 
---
 
## Elementos Semânticos de Bloco
 
A **semântica** ajuda navegadores e motores de busca (como o Google) a entenderem o significado das partes da página.
 
| Tag | Significado | Quando usar |
|---|---|---|
| `<main>` | Conteúdo principal e único | Apenas uma vez por página, envolvendo o assunto central |
| `<section>` | Seção temática | Agrupar capítulos, blocos de assuntos ou módulos relacionados |
| `<aside>` | Conteúdo lateral / suporte | Menus laterais, avisos, links adicionais |
| `<nav>` | Navegação | Blocos de links principais de navegação do site |
| `<footer>` | Rodapé | Parte inferior da página ou de uma seção — contatos, créditos |
 
> 💡 Usar tags semânticas em vez de `<div>` genéricas para tudo ajuda tanto no SEO (Google entende melhor a estrutura) quanto na acessibilidade (leitores de tela navegam com mais facilidade).
 
---
 
## Formatação de Texto, Listas e Mídia
 
### Texto
 
| Tag | Função |
|---|---|
| `<p>` | Parágrafo de texto |
| `<b>` | Negrito (visual, sem significado semântico) |
| `<i>` | Itálico (visual, sem significado semântico) |
| `<strong>` | Negrito **com** significado — indica importância/urgência para leitores de tela |
| `<em>` | Itálico **com** significado — indica ênfase no significado da palavra |
 
### Tags estéticas vs semânticas
 
| Estética (antiga) | Semântica (moderna) | Resultado visual | Diferença técnica |
|---|---|---|---|
| `<b>` | `<strong>` | Negrito | `<strong>` comunica importância a leitores de tela |
| `<i>` | `<em>` | Itálico | `<em>` comunica ênfase de significado |
 
> 💡 Visualmente, `<b>`/`<strong>` e `<i>`/`<em>` parecem idênticos no navegador — a diferença só aparece para tecnologias assistivas (leitores de tela), que tratam `<strong>` e `<em>` como semanticamente relevantes, e `<b>`/`<i>` como apenas estilo.
 
### Imagem
 
```html
<img src="caminho.jpg" alt="Descrição da imagem" width="100" height="100">
```
 
| Atributo | Função |
|---|---|
| `src` | Caminho do arquivo de imagem |
| `alt` | Texto alternativo — lido por leitores de tela, exibido se a imagem falhar |
| `width` / `height` | Dimensões em pixels |
 
> ⚠️ `<img>` é uma tag **auto-fechável** — não tem `</img>`.
 
> ⚠️ Sem o atributo `alt`, leitores de tela para pessoas com deficiência visual não conseguem descrever o que a imagem representa — sempre preencha.
 
### Listas
 
| Tipo | Tag | Item | Marcador | Uso típico |
|---|---|---|---|---|
| Não ordenada | `<ul>` | `<li>` | Bolinhas (bullets) | Ingredientes, categorias, características |
| Ordenada | `<ol>` | `<li>` | Números (1, 2, 3...) | Passo a passo, receitas, tutoriais, rankings |
 
```html
<ul>
    <li>Item sem ordem específica</li>
</ul>
 
<ol>
    <li>Primeiro passo (a ordem importa)</li>
    <li>Segundo passo</li>
</ol>
```
 
> 💡 A escolha entre `<ul>` e `<ol>` depende se a **ordem importa**: uma lista de ingredientes pode ser lida em qualquer sequência (`<ul>`); um modo de preparo precisa seguir a ordem exata dos passos (`<ol>`).
 
### Links — âncora
 
```html
<a href="destino">Texto do link</a>
```
 
| Tipo de link | Exemplo |
|---|---|
| Para outra página | `<a href="pagina.html">` |
| Para uma seção da mesma página | `<a href="#secao">` (aponta para `id="secao"`) |
| Para uma seção de outra página | `<a href="pagina.html#secao">` |
 
---
 
## Exemplos Práticos Completos
 
### Página simples com hierarquia de títulos
 
```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Minha Primeira Página</title>
</head>
<body>
    <h1>Meu Site de Exemplo</h1>
    <p>Este é um parágrafo de introdução, explicando o propósito da página.</p>
 
    <h2>Seção 1: Sobre mim</h2>
    <p>Aqui você pode escrever informações pessoais, como hobbies e interesses.</p>
 
    <h3>Detalhes adicionais</h3>
    <p>Este parágrafo traz informações mais específicas, como experiências ou projetos.</p>
 
    <h2>Seção 2: Contato</h2>
    <p>Você pode incluir um e-mail ou telefone para contato.</p>
 
    <footer>
        <p>Conteúdo criado por mim!</p>
    </footer>
</body>
</html>
```
 
> ⚠️ `<footer>` deve ficar **dentro** do `<body>` — colocá-lo depois do `</body>` é um erro comum.
 
---
 
### Página com elementos semânticos
 
```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Atividade 2 - História da Tecnologia</title>
</head>
<body>
    <main>
        <section>
            <h1>Introdução</h1>
            <p>A tecnologia é o uso do conhecimento para inventar novos <i>dispositivos</i> ou <i>ferramentas</i>.</p>
        </section>
 
        <section>
            <h1>Tecnologia na Antiguidade</h1>
            <p>Ao aprender a dominar o fogo, os seres <b>humanos primitivos</b> se diferenciaram dos outros animais.</p>
        </section>
    </main>
</body>
</html>
```
 
> 💡 `<main>` envolve o conteúdo central da página; cada `<section>` agrupa um bloco temático relacionado — aqui, cada período histórico vira uma `<section>` separada.
 
---
 
### Receita com lista, imagem e âncoras internas
 
```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Receita de Bolo de Fubá</title>
</head>
<body>
    <h1>Receita</h1>
    <h2>Bolo de Fubá</h2>
 
    <p>
        <img src="bolinFUBA.jpg" alt="Fatia de bolo de fubá fofinho" width="100" height="100">
    </p>
 
    <h3 id="ingredientes">Ingredientes</h3>
    <ul>
        <li>3 ovos inteiros</li>
        <li>2 xícaras (chá) de açúcar</li>
        <li>2 xícaras (chá) de fubá</li>
        <li>1 colher (sopa) de fermento em pó</li>
    </ul>
 
    <h3 id="mododepreparo">Modo de preparo</h3>
    <ol>
        <li>Bata todos os ingredientes no liquidificador até a massa ficar homogênea.</li>
        <li>Despeje em uma forma untada e polvilhada.</li>
        <li>Leve ao forno médio (180°C) por 40 minutos.</li>
    </ol>
 
    <footer>
        <p>Contato: (11) 99999-8888</p>
    </footer>
</body>
</html>
```
 
> 💡 Os atributos `id="ingredientes"` e `id="mododepreparo"` nos `<h3>` criam **âncoras internas** — permitem que links de outras páginas pulem diretamente para essas seções.
 
---
 
### Menu de navegação lateral com links internos e externos
 
```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Navegação e História da Tecnologia</title>
</head>
<body>
    <aside>
        <nav>
            <ul>
                <li><a href="#introducao">Introdução</a></li>
                <li><a href="#antiguidade">Tecnologia na Antiguidade</a></li>
                <li>
                    <a href="terceiroarquivo.html">Receita de Bolo de Fubá</a>
                    <ul>
                        <li><a href="terceiroarquivo.html#ingredientes">Ingredientes</a></li>
                        <li><a href="terceiroarquivo.html#mododepreparo">Modo de Preparo</a></li>
                    </ul>
                </li>
            </ul>
        </nav>
    </aside>
 
    <main>
        <section>
            <h1 id="introducao">Introdução</h1>
            <p>A tecnologia é o uso do conhecimento para inventar novos <i>dispositivos</i> ou <i>ferramentas</i>.</p>
        </section>
 
        <section>
            <h1 id="antiguidade">Tecnologia na Antiguidade</h1>
            <p>Ao aprender a dominar o fogo, os seres <b>humanos primitivos</b> se diferenciaram dos outros animais.</p>
        </section>
    </main>
</body>
</html>
```
 
| Elemento | Função |
|---|---|
| `<aside>` + `<nav>` | Estrutura o menu lateral de navegação semântica |
| `<a href="#introducao">` | Link interno — rola até o elemento com `id="introducao"` na mesma página |
| `<a href="terceiroarquivo.html#ingredientes">` | Link misto — abre outro arquivo **e** pula direto para uma seção dentro dele |
 
---
 
## Caminhos Relativos vs Absolutos
 
| Tipo | O que é | Exemplo |
|---|---|---|
| **Relativo** | Aponta para um arquivo dentro da própria estrutura do projeto | `src="bolinFUBA.jpg"` (mesma pasta) ou `src="imagens/bolinFUBA.jpg"` (subpasta) |
| **Absoluto** | Aponta para um endereço completo na web | `src="https://site.com/imagens/bolo.png"` |
 
> 💡 Use caminhos **relativos** para arquivos do próprio projeto (mais portátil — funciona mesmo se o domínio mudar) e caminhos **absolutos** apenas para recursos hospedados em outro servidor.
 
---
 
## Acessibilidade (WCAG)
 
Escrever HTML semântico com tags adequadas (`<main>`, `<nav>`, `<footer>`) e preencher o atributo `alt` em imagens não serve apenas para organização — permite que **softwares leitores de tela** naveguem pela página com facilidade, atendendo aos critérios **WCAG** (*Web Content Accessibility Guidelines*).
 
---
 
## Erros Comuns
 
### Tags e atributos grudados
 
```html
<!-- ❌ Incorreto -->
<imgsrc="bolo.jpg">
<ahref="#menu">
 
<!-- ✅ Correto — sempre espaço entre tag e atributo -->
<img src="bolo.jpg">
<a href="#menu">
```
 
### Footer fora do body
 
```html
<!-- ❌ Incorreto -->
</body>
<footer>...</footer>
 
<!-- ✅ Correto — todo elemento visível fica dentro de <body> -->
<body>
    <footer>...</footer>
</body>
```
 
### Erros de digitação nas tags de fechamento
 
```html
<!-- ❌ Incorreto -->
<./p>
<p\>
 
<!-- ✅ Correto — a barra é sempre para frente / -->
</p>
```
 
### Esquecer o atributo alt
 
Sem `alt`, leitores de tela não conseguem descrever a imagem para usuários com deficiência visual.
 
---
 
## Configurando o Ambiente
 
### Organização do projeto no VS Code
 
```
1. Criar a pasta do projeto (ex: projetos-html)
2. Abrir no VS Code: File → Open Folder → selecionar a pasta
3. Criar os arquivos .html no painel Explorer (ícone New File)
4. Adicionar imagens na mesma pasta do projeto
5. Executar: duplo clique no .html, ou usar a extensão Live Server
```
 
> 💡 A extensão **Live Server** do VS Code abre a página no navegador e **atualiza automaticamente** a cada salvamento — muito mais prático que abrir o arquivo manualmente a cada alteração.
 
---
 
## Referência Rápida
 
```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Título da Página</title>
</head>
<body>
    <!-- conteúdo visível -->
</body>
</html>
```
 
| Elemento | Função |
|---|---|
| `<!DOCTYPE html>` | Define o padrão HTML5 |
| `<html lang="pt-BR">` | Tag raiz — define o idioma do documento |
| `<head>` | Metadados e configurações |
| `<title>` | Título da aba do navegador |
| `<body>` | Conteúdo visível |
| `<h1>` a `<h6>` | Hierarquia de títulos |
| `<p>` | Parágrafo |
| `<strong>` / `<em>` | Negrito/itálico semânticos (preferir a `<b>`/`<i>`) |
| `<img src="..." alt="...">` | Imagem com texto alternativo |
| `<ul>` / `<ol>` / `<li>` | Lista não ordenada / ordenada / item |
| `<a href="...">` | Link — interno (`#id`), externo (arquivo/URL) ou misto |
| `<main>` | Conteúdo principal único da página |
| `<section>` | Bloco temático |
| `<aside>` | Conteúdo lateral/suporte |
| `<nav>` | Bloco de navegação |
| `<footer>` | Rodapé |
| `id="nome"` | Cria uma âncora para links internos (`#nome`) |
 
---
 
## Mídias na Web — Áudio, Vídeo e Imagens Responsivas
 
### Ideia principal
 
Antes do HTML5, exibir áudio ou vídeo na Web exigia **plugins externos e pesados** (como o antigo Adobe Flash Player). Hoje, os navegadores têm players **nativos** acionados por tags simples: `<audio>` e `<video>`.
 
O HTML5 também permite entregar **imagens otimizadas para cada tela** (`srcset`) e agrupar mídia com legenda usando tags semânticas (`<figure>` e `<figcaption>`).
 
---
 
### Tag de áudio — `<audio>`
 
```html
<audio controls>
    <source src="recursos/horse.mp3" type="audio/mpeg">
    Seu navegador não suporta o elemento de áudio.
</audio>
```
 
| Elemento | Função |
|---|---|
| `controls` | Atributo booleano — exibe play, pause, volume e barra de progresso |
| `<source>` | Define o caminho (`src`) e o tipo MIME (`type`) do arquivo |
| Texto interno | **Fallback** — só aparece em navegadores antigos que não suportam HTML5 |
 
> ⚠️ Sem o atributo `controls`, o áudio existe na página mas fica **completamente invisível** — nenhum botão é desenhado e o usuário não tem como iniciá-lo.
 
> 💡 Usar `<source>` é melhor do que colocar `src` direto no `<audio>`, porque permite declarar **vários formatos** (ex: MP3 e OGG). O navegador usa o primeiro que conseguir reproduzir, garantindo compatibilidade.
 
---
 
### Tag de vídeo — `<video>`
 
```html
<video width="320" height="240" controls>
    <source src="recursos/movie.mp4" type="video/mp4">
    Seu navegador não suporta o elemento de vídeo.
</video>
```
 
| Atributo | Função |
|---|---|
| `width` / `height` | Largura e altura do player em pixels |
| `controls` | Exibe a barra de controles |
| `type` (em `<source>`) | Formato do arquivo (ex: `video/mp4`) |
 
> 💡 Definir `width` e `height` evita o **salto de layout** (*Layout Shift*) — o navegador reserva o espaço do vídeo antes mesmo de ele carregar, e o conteúdo abaixo não "pula" quando o player aparece.
 
---
 
### Imagens semânticas — `<figure>` e `<figcaption>`
 
| Tag | Função |
|---|---|
| `<figure>` | Encapsula um conteúdo autônomo: imagem, gráfico, ilustração |
| `<figcaption>` | Legenda explicativa associada à mídia dentro da `<figure>` |
 
```html
<figure>
    <img src="foto.jpg" alt="Descrição da imagem">
    <figcaption>Legenda da imagem.</figcaption>
</figure>
```
 
> 💡 O agrupamento ajuda robôs de busca e leitores de tela a entenderem que aquele texto de legenda pertence especificamente àquela imagem.
 
---
 
### Imagens responsivas — srcset
 
O atributo `srcset` lista **várias versões da mesma imagem**, cada uma com um descritor de largura (`w`). O navegador avalia a tela do usuário e **escolhe sozinho** qual arquivo baixar.
 
> **Analogia do cardápio de roupas:** em vez de entregar uma camisa GG para todo mundo (e deixar alguém pequeno com pano sobrando), o navegador olha o tamanho da pessoa (a tela) e escolhe a camisa P, M ou G que veste certo — economizando pano (dados de internet).
 
```html
<figure>
    <img src="recursos/pizza_sm.jpg"
         alt="Pizza de tomates frescos com manjericão"
         srcset="recursos/pizza_sm.jpg 680w,
                 recursos/pizza_md.jpg 1280w,
                 recursos/pizza_lg.jpg 1920w"
         width="700"
         height="500">
    <figcaption>Deliciosa pizza de tomates com manjericão.</figcaption>
</figure>
```
 
| Parte | Significado |
|---|---|
| `src` | Imagem padrão, usada por navegadores que não entendem `srcset` |
| `srcset` | Lista de versões da imagem com seus descritores de largura |
| `680w` | Esta imagem tem **680 pixels de largura real** (do arquivo) |
| `width="700"` | Largura de **exibição** na tela — não confundir com o `w` do `srcset` |
 
> ⚠️ O `w` do `srcset` descreve a largura **interna do arquivo**, não a largura em que ele será exibido. `680w` diz "este arquivo tem 680 px de largura", enquanto `width="700"` define o tamanho que a imagem ocupa na página.
 
> 💡 Em projetos reais, o `srcset` com descritores `w` costuma vir acompanhado do atributo `sizes`, que informa ao navegador **quanto espaço a imagem ocupará no layout**. Sem ele, o navegador assume que a imagem ocupa a largura inteira da janela. Nesta aula o `sizes` não foi usado, mas é o próximo passo natural para refinar a escolha da imagem.
 
---
 
### Atributos de player (`<audio>` e `<video>`)
 
| Atributo | Tipo | O que faz |
|---|---|---|
| `controls` | Booleano | Exibe a barra de controles |
| `autoplay` | Booleano | Inicia automaticamente (bloqueado por padrão em navegadores modernos se houver som) |
| `loop` | Booleano | Reinicia a mídia em ciclo contínuo |
| `muted` | Booleano | Inicia sem som |
| `poster` | Texto | **(Só vídeo)** Imagem de capa exibida antes do play |
 
### Formatos e tipos MIME
 
| Mídia | Extensão | Valor do `type` |
|---|---|---|
| Áudio | `.mp3` | `audio/mpeg` |
| Áudio | `.ogg` | `audio/ogg` |
| Áudio | `.wav` | `audio/wav` |
| Vídeo | `.mp4` | `video/mp4` |
| Vídeo | `.webm` | `video/webm` |
 
---
 
### Política de reprodução automática
 
Navegadores modernos (Chrome, Edge, Safari) **bloqueiam** autoplay de áudio e vídeo com som, para não surpreender o usuário. Para um vídeo iniciar sozinho em segundo plano (como um banner), é obrigatório combinar `autoplay` com `muted`:
 
```html
<video autoplay muted loop>
    <source src="recursos/banner.mp4" type="video/mp4">
</video>
```
 
### Atributo poster
 
```html
<video controls poster="recursos/capa-video.jpg">
    <source src="recursos/movie.mp4" type="video/mp4">
</video>
```
 
A imagem do `poster` aparece enquanto o vídeo carrega ou antes do clique no play — uma boa prática para não exibir um quadro preto ou vazio.
 
---
 
### Organizando as mídias no projeto
 
```
projeto/
├── audio.html
├── imagens.html
├── video.html
└── recursos/
    ├── horse.mp3
    ├── pizza_sm.jpg
    ├── pizza_md.jpg
    ├── pizza_lg.jpg
    └── movie.mp4
```
 
| Passo | Ação |
|---|---|
| 1 | Criar a pasta `recursos/` na raiz do projeto |
| 2 | Salvar áudio, vídeo e as três versões da imagem dentro dela |
| 3 | Criar os `.html` na raiz (fora de `recursos/`) |
| 4 | Referenciar sempre como `recursos/nome-do-arquivo.extensao` em `src` e `srcset` |
 
---
 
### Tags de mídia — comparativo
 
| Tag | Função | Requer fechamento? | Conteúdo |
|---|---|---|---|
| `<audio>` | Player de áudio | Sim (`</audio>`) | `<source>` e texto de reserva |
| `<video>` | Player de vídeo | Sim (`</video>`) | `<source>` e texto de reserva |
| `<source>` | Especifica a fonte da mídia | Não (auto-fechável) | Atributos `src` e `type` |
| `<figure>` | Container semântico de mídia | Sim (`</figure>`) | `<img>`, gráficos e `<figcaption>` |
| `<figcaption>` | Legenda da mídia | Sim (`</figcaption>`) | Texto descritivo |
 
---
 
### Referência rápida — Mídias
 
```html
<!-- Áudio -->
<audio controls><source src="som.mp3" type="audio/mpeg"></audio>
 
<!-- Vídeo -->
<video width="320" height="240" controls><source src="video.mp4" type="video/mp4"></video>
 
<!-- Imagem com legenda -->
<figure><img src="foto.jpg" alt="..."><figcaption>Legenda</figcaption></figure>
 
<!-- Imagem responsiva -->
<img src="p.jpg" srcset="p.jpg 680w, g.jpg 1920w" alt="...">
```
 
---
 
## Tabelas em HTML
 
Uma tabela HTML é uma **grade bidimensional** para exibir dados estruturados em linhas e colunas.
 
> **Analogia:** funciona como uma planilha do Excel incorporada na página.
 
### Estrutura de uma tabela
 
| Tag | Nome | Função | Estilo padrão |
|---|---|---|---|
| `<table>` | Tabela | Container da grade | Bloco com margens padrão |
| `<thead>` | Cabeçalho | Agrupa as linhas de título das colunas | Nenhum visual (semântica) |
| `<tbody>` | Corpo | Agrupa os dados principais | Nenhum visual (semântica) |
| `<tr>` | Linha (*Table Row*) | Define uma linha de células | Organiza elementos em fila horizontal |
| `<th>` | Célula de cabeçalho (*Table Header*) | Identifica a coluna | Texto em negrito e centralizado |
| `<td>` | Célula de dado (*Table Data*) | Insere a informação | Texto normal alinhado à esquerda |
 
### Mesclando células
 
| Atributo | Direção | Função |
|---|---|---|
| `rowspan` | Vertical | A célula ocupa **várias linhas** |
| `colspan` | Horizontal | A célula ocupa **várias colunas** |
 
### Exemplo — tabela de músicas com rowspan
 
```html
<table border="1">
    <thead>
        <tr>
            <th>Artista</th>
            <th>Imagem</th>
            <th>Título</th>
            <th>Vídeo</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Red Hot Chili Peppers</td>
            <td><img src="recursos/rock_a.jpeg" alt="Red Hot Chili Peppers"></td>
            <td>Dark Necessities</td>
            <td><a href="https://www.youtube.com/watch?v=Q0oIoR9mLwc" target="_blank">Ouça agora</a></td>
        </tr>
        <tr>
            <td rowspan="3">Alanis Morissette</td>
            <td rowspan="3"><img src="recursos/rock_b.jpeg" alt="Alanis Morissette"></td>
            <td>You Oughta Know</td>
            <td><a href="https://www.youtube.com/watch?v=NPcyTyilmYY" target="_blank">Ouça agora</a></td>
        </tr>
        <tr>
            <td>Ironic (Clipe Oficial)</td>
            <td><a href="https://www.youtube.com/watch?v=Jne9t8sHpUc" target="_blank">Ouça agora</a></td>
        </tr>
        <tr>
            <td>Ironic (Ao Vivo)</td>
            <td><a href="https://www.youtube.com/watch?v=5w6lAUzZoh0" target="_blank">Ouça agora</a></td>
        </tr>
        <tr>
            <td>Supercombo</td>
            <td><img src="recursos/rock_c.jpeg" alt="Banda Supercombo"></td>
            <td>Piloto Automático</td>
            <td><a href="https://www.youtube.com/watch?v=YW4-V0xQkTg" target="_blank">Ouça agora</a></td>
        </tr>
    </tbody>
</table>
```
 
#### Como o rowspan funciona neste exemplo
 
`<td rowspan="3">Alanis Morissette</td>` manda a célula se estender verticalmente por **3 linhas**. Por isso, nas duas linhas seguintes (`<tr>`), **não se cria** a célula da artista nem da imagem — o espaço delas já está ocupado pelo `rowspan`.
 
```
Linha 1: [Alanis ↓] [Imagem ↓] [You Oughta Know]  [Vídeo]
Linha 2:     ↓           ↓      [Ironic (Clipe)]  [Vídeo]
Linha 3:     ↓           ↓      [Ironic (Ao Vivo)][Vídeo]
```
 
### Passo a passo — tabela com células mescladas
 
```
1. Definir a estrutura: <table> + <thead> (títulos) + <tbody> (dados)
2. Identificar dados repetidos em linhas consecutivas
   (ex: o mesmo artista em 3 músicas)
3. Na primeira ocorrência, adicionar rowspan="X" na célula <td>
4. Nas linhas seguintes cobertas pelo rowspan, OMITIR os <td> dessa posição
```
 
> ⚠️ Se colocar `rowspan="3"` e **não** remover os `<td>` correspondentes das duas linhas de baixo, a tabela "quebra" — as células sobram para a direita e as colunas ficam desalinhadas.
 
### Bordas via CSS (forma moderna)
 
O atributo `border="1"` usado no exemplo é considerado **obsoleto** no HTML5. A forma recomendada é via CSS:
 
```css
table, th, td {
    border: 1px solid #ccc;
    border-collapse: collapse;  /* remove o espaço duplo entre as bordas */
}
```
 
---
 
## Introdução ao CSS
 
**CSS** (*Cascading Style Sheets*) é a linguagem de estilos que define **cores, fontes, espaçamentos e layouts** de uma página HTML.
 
> **Analogia:** se o HTML é a maquete de gesso de uma casa, o CSS é a pintura, a iluminação e a decoração dos cômodos.
 
### Regra, seletor e declaração
 
```css
seletor {
    propriedade: valor;
}
```
 
| Parte | Função |
|---|---|
| **Seletor** | Aponta para qual elemento do HTML a regra será aplicada |
| **Bloco de declaração** | Propriedades e valores entre chaves `{}` |
| **Propriedade: valor;** | Cada declaração termina com ponto e vírgula |
 
---
 
### Três formas de incluir CSS
 
| Método | Como é feito | Vantagens | Desvantagens |
|---|---|---|---|
| **Inline** | Atributo `style="..."` na tag | Prático para testes pontuais | Polui o HTML e é difícil de manter |
| **Interno** | Tag `<style>` dentro do `<head>` | Não precisa de arquivo extra | Vale só para aquela página |
| **Externo** | Arquivo `.css` ligado via `<link>` | **Padrão de mercado**; reutilizável em todo o site | Carrega um arquivo a mais |
 
### CSS interno — classe
 
```html
<head>
    <meta charset="UTF-8">
    <title>Atividade HTML e CSS - Estilo Interno</title>
    <style>
        /* Definindo a classe CSS 'destaque' */
        .destaque {
            color: #b73011;
            font-family: Arial, Helvetica, sans-serif;
        }
    </style>
</head>
<body>
    <p>Parágrafo sem estilo.</p>
    <p class="destaque">Parágrafo com estilo personalizado via classe CSS.</p>
</body>
```
 
O **ponto** antes do nome (`.destaque`) indica uma **classe CSS** — qualquer elemento com `class="destaque"` recebe a cor `#b73011` e a fonte Arial.
 
> 💡 Prefira nomes de arquivo **sem acento** (`basico.html`, não `básico.html`) — evita falhas de link e incompatibilidade em servidores Linux.
 
### CSS externo — ligando o arquivo
 
```html
<head>
    <link rel="stylesheet" href="index.css">
</head>
```
 
| Atributo | Função |
|---|---|
| `rel="stylesheet"` | Informa que o arquivo ligado é uma folha de estilos |
| `href="index.css"` | Caminho do arquivo CSS |
 
---
 
### Seletores e combinadores utilizados
 
| Seletor / combinador | Exemplo | O que seleciona |
|---|---|---|
| **Universal** `*` | `* { ... }` | Todos os elementos do documento |
| **Classe** `.nome` | `.destaque` | Elementos com `class="destaque"` |
| **Atributo** `[...]` | `input[type="checkbox"]` | Inputs especificamente do tipo checkbox |
| **Filho direto** `>` | `li > p` | Apenas o `<p>` que é filho **imediato** de `<li>` |
| **Irmão adjacente** `+` | `input:checked + p` | O `<p>` posicionado logo **depois** de um checkbox marcado |
| **Pseudo-elemento** `::marker` | `li::marker` | Os marcadores (números ou bolinhas) de listas |
| **Pseudo-classe** `:checked` | `input:checked` | Checkbox/radio quando marcado pelo usuário |
 
---
 
### Projeto — lista de tarefas interativa (sem JavaScript)
 
**HTML (`receitadebolo.html`):**
 
```html
<head>
    <meta charset="UTF-8">
    <title>Receita de Bolo de Fubá Interativa</title>
    <link rel="stylesheet" href="index.css">
</head>
<body>
    <h3>Ingredientes</h3>
    <ul style="list-style: none;">
        <li>
            <input type="checkbox">
            <p>3 ovos inteiros</p>
        </li>
        <li>
            <input type="checkbox">
            <p>2 xícaras (chá) de açúcar</p>
        </li>
    </ul>
 
    <h3>Modo de Preparo</h3>
    <ol>
        <li>
            <input type="checkbox">
            <p>Despeje a massa em uma forma untada e polvilhada.</p>
        </li>
        <li style="color: red;">
            <input type="checkbox">
            <p>Leve para assar em forno médio (180ºC) por 40 minutos.</p>
        </li>
    </ol>
</body>
```
 
**CSS (`index.css`):**
 
```css
/* Mesma família de fontes para todos os elementos */
* {
    font-family: sans-serif;
}
 
h1 { color: #12787c; }
h3 { color: #1a6868; }
 
/* Customiza os marcadores da lista numerada */
li::marker {
    color: #1a6868;
    font-weight: bold;
    font-style: italic;
}
 
/* Espaçamento entre linhas da lista */
li {
    line-height: 30px;
}
 
/* Checkbox e parágrafo lado a lado na mesma linha */
li > input[type="checkbox"],
li > p {
    display: inline;
}
 
/* Cor do texto dos parágrafos dentro de li */
li > p {
    color: black !important;
}
 
/* EFEITO INTERATIVO: checkbox marcado → o <p> seguinte fica riscado */
input[type="checkbox"]:checked + p {
    text-decoration: line-through;
}
```
 
---
 
### Desmontando o CSS do projeto
 
#### display: inline
 
```css
li > input[type="checkbox"],
li > p {
    display: inline;
}
```
 
Por padrão, `<p>` é um elemento de **bloco** — ocupa 100% da largura e empurra o próximo elemento para a linha de baixo. Com `display: inline`, o texto do parágrafo fica **na mesma linha** do checkbox.
 
#### O efeito de tarefa concluída
 
```css
input[type="checkbox"]:checked + p {
    text-decoration: line-through;
}
```
 
| Parte | Função |
|---|---|
| `input[type="checkbox"]` | Seleciona só os inputs do tipo caixa de seleção |
| `:checked` | Aplica a regra somente quando o usuário marca a caixa |
| `+ p` | Pega o `<p>` que vem **exatamente depois** da caixa marcada |
| `text-decoration: line-through` | Risca o texto (efeito de "concluído") |
 
> 💡 Esse efeito funciona **sem nenhuma linha de JavaScript** — o próprio navegador reconhece o estado `:checked` e o CSS reage a ele. Só é possível porque o `<p>` está **imediatamente após** o `<input>` no HTML; se houvesse outro elemento entre eles, o combinador `+` deixaria de funcionar.
 
---
 
### O !important
 
No `index.css`, o `li > p` usa `color: black !important;`, que força a regra a ter prioridade máxima, ignorando regras anteriores de especificidade.
 
> ⚠️ Em projetos profissionais, **evite abusar do `!important`** — ele quebra a cascata natural do CSS e torna a manutenção e sobrescrita de estilos muito difícil conforme o projeto cresce.
 
> 💡 **Neste exemplo específico, o `!important` não é necessário.** A cor vermelha vem do atributo `style="color: red;"` no `<li>`, e o `<p>` apenas **herda** essa cor. Em CSS, um valor herdado perde para **qualquer regra aplicada diretamente ao elemento** — então `li > p { color: black; }` já deixaria o texto preto, mesmo sem o `!important`. A palavra aparece no código da aula como recurso de estudo, mas vale reconhecer quando ela é dispensável.
 
---
 
### Erros Comuns
 
#### Tag e atributo colados
 
```html
<!-- ❌ Incorreto -->
<tdrowspan="3">
<inputtype="checkbox"/>
<ulstyle="...">
 
<!-- ✅ Correto — sempre espaço entre a tag e o atributo -->
<td rowspan="3">
<input type="checkbox">
<ul style="...">
```
 
#### Tabela fora do body
 
Toda tabela visível deve estar dentro de `<body>...</body>` — não pode vir logo depois do fechamento do `</head>`.
 
#### Não compensar o rowspan
 
Ao usar `rowspan="3"`, esquecer de remover os `<td>` das linhas seguintes deixa a tabela desalinhada, com colunas sobrando.
 
#### Acentos em nomes de arquivo
 
```
❌ básico.html
✅ basico.html
```
 
---
 
### Referência rápida — Tabelas e CSS
 
| Conceito | Função |
|---|---|
| `<table>` → `<thead>` → `<tbody>` | Estrutura básica de uma tabela |
| `<tr>` | Linha |
| `<th>` / `<td>` | Célula de cabeçalho / célula de dado |
| `rowspan="n"` | Mescla células na vertical |
| `colspan="n"` | Mescla células na horizontal |
| `<link rel="stylesheet" href="...">` | Liga um CSS externo (no `<head>`) |
| `<style>` | CSS interno (no `<head>`) |
| `.classe { }` | Seletor de classe |
| `* { }` | Seletor universal |
| `a > b` | Filho direto |
| `a + b` | Irmão adjacente |
| `:checked` | Estado "marcado" de checkbox/radio |
| `::marker` | Marcador de itens de lista |
| `display: inline` | Elemento fica na mesma linha dos vizinhos |
| `text-decoration: line-through` | Texto riscado |
| `!important` | Prioridade máxima (usar com cautela) |
 
---
 
## Layouts com Flexbox — Container, Box e Galeria
 
### Ideia principal
 
Até aqui, o HTML organizava os elementos **um abaixo do outro** (comportamento padrão dos elementos de bloco). Com a estrutura **Container (pai) + Box (filhos)** combinada ao `display: flex`, é possível posicionar imagens e cartões **lado a lado**, de forma alinhada e proporcional, sem as técnicas antigas e improvisadas de layout.
 
### O que é o Flexbox
 
O **Flexbox** (*Flexible Box Layout Module*) é um modelo de layout **unidimensional** do CSS3, feito para distribuir espaço entre itens e alinhá-los em linha ou em coluna.
 
> **Analogia da prateleira modular:** ao colocar 3 quadros em uma prateleira e ativar o modo "flexível", a própria prateleira empurra os quadros para que fiquem com o mesmo espaço entre si, em vez de amontoados no canto.
 
```
┌──────────────────── CONTAINER (.container) ────────────────────┐
│                                                                 │
│  ┌────────────┐     ┌────────────┐     ┌────────────┐          │
│  │ BOX (.box) │ gap │ BOX (.box) │ gap │ BOX (.box) │          │
│  │ [Imagem 1] │10px │ [Imagem 2] │10px │ [Imagem 3] │          │
│  └────────────┘     └────────────┘     └────────────┘          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```
 
---
 
### Relação pai e filho
 
| Elemento | Papel |
|---|---|
| **Pai** (`.container`) | A `div` que envolve os itens. É nela que se aplica `display: flex` — ela dita **como os filhos se comportam** (em linha, espaçamento etc.) |
| **Filhos** (`.box`) | Os elementos **diretamente dentro** do pai. Obedecem às regras do pai e podem ter propriedades próprias |
 
> ⚠️ O `display: flex` vai no **pai**. Aplicá-lo na `.box` (filha) em vez da `.container` não produz o layout esperado, porque o que passa a ser flexível são os filhos **daquele** elemento.
 
---
 
### Propriedades aprendidas
 
| Propriedade | Onde se aplica | Para que serve |
|---|---|---|
| `display: flex` | Pai | Liga o modo flexível — por padrão, organiza os filhos diretos em **uma única linha horizontal** |
| `gap` | Pai | Espaçamento **entre** os filhos, sem precisar de `margin` individual |
| `justify-content` | Pai | Alinhamento ao longo do eixo principal (horizontal, por padrão) |
| `flex: 1` | Filho | Faz as caixas crescerem **igualmente** para preencher o espaço do container |
| `background-color` | Qualquer | Cor de fundo (ex: `bisque` no título, `lightblue` nas caixas) |
| `padding` | Qualquer | Espaçamento **interno**, entre a borda e o conteúdo |
| `text-align: center` | Qualquer | Centraliza texto e elementos *inline* dentro da caixa |
 
### Valores de `justify-content`
 
| Valor | Comportamento |
|---|---|
| `flex-start` | Empurra as caixas para o **início** (esquerda) |
| `center` | **Centraliza** o grupo de caixas |
| `flex-end` | Empurra as caixas para o **final** (direita) |
| `space-between` | Primeira caixa na esquerda, última na direita, e divide o resto igualmente |
| `space-around` | Espaços iguais ao redor de cada caixa |
 
---
 
### Projeto — galeria de imagens na receita
 
**HTML:**
 
```html
<h1>Receita</h1>
<h2>Bolo de Fubá</h2>
 
<!-- Galeria de imagens com Flexbox -->
<div class="container">
    <div class="box">
        <img src="bolo1.jpg" alt="Bolo de Cenoura" width="200">
    </div>
    <div class="box">
        <img src="bolo2.jpg" alt="Bolo com Morango" width="150">
    </div>
    <div class="box">
        <img src="bolo3.jpg" alt="Bolo de Brigadeiro" width="150">
    </div>
</div>
```
 
**CSS (acrescentado ao `index.css`):**
 
```css
h1 {
    color: #12787c;
    background-color: bisque;   /* fundo suave para o título principal */
}
 
/* Elemento pai */
.container {
    display: flex;               /* ativa o Flexbox */
    gap: 10px;                   /* espaço fixo entre as caixas */
    justify-content: flex-start; /* alinha os itens no início */
}
 
/* Elementos filhos */
.box {
    flex: 1;                     /* divide o espaço igualmente */
    background-color: lightblue;
    padding: 10px;
    text-align: center;
    border: 1px solid #333;
    width: 100px;
    height: 150px;
}
 
/* Evita que a imagem vaze da caixa */
.box img {
    max-width: 100%;
    height: auto;
}
```
 
---
 
### Desmontando as regras
 
| Regra | O que faz | Se for removida |
|---|---|---|
| `display: flex` | Muda a `.container` de **bloco** para **flex** | As três `.box` voltam a se **empilhar verticalmente** |
| `gap: 10px` | Distância de 10px **somente entre** as caixas | As bordas das caixas colam umas nas outras |
| `flex: 1` | As caixas têm a mesma importância e se expandem proporcionalmente | As caixas ficam com o tamanho do próprio conteúdo |
| `background-color: bisque` (no `h1`) | Preenche o retângulo de fundo do título | O título fica sem cor de fundo |
| `.box img { max-width: 100% }` | Impede que imagens grandes ultrapassem a caixa | Imagens de alta resolução estouram os limites da `.box` |
 
> 💡 **O `.container` é o "envelope" da galeria** — sem ele não haveria onde aplicar o `display: flex`. Cada `.box` guarda uma imagem diferente.
 
---
 
### Detalhes importantes do Flexbox
 
#### `flex: 1` é um atalho
 
`flex: 1` equivale a `flex: 1 1 0` — ou seja, `flex-grow: 1` (pode crescer), `flex-shrink: 1` (pode encolher) e `flex-basis: 0` (tamanho inicial zero antes de dividir o espaço). É por isso que as caixas acabam com **larguras iguais**, independentemente do conteúdo.
 
> 💡 Como o `flex-basis` definido pelo `flex: 1` tem prioridade sobre o `width`, o `width: 100px` escrito na `.box` **não determina a largura** das caixas neste exemplo. Quem manda na largura é o `flex: 1`. Já o `height: 150px` continua valendo, porque o eixo principal é o horizontal.
 
#### `justify-content` aqui quase não aparece
 
Com `flex: 1`, as três caixas crescem até **ocupar todo o espaço** do container. Sem espaço sobrando, `justify-content: flex-start` (ou qualquer outro valor) **não produz diferença visível** neste exercício. Ele passa a fazer efeito quando as caixas têm tamanho fixo e **sobra** espaço no container.
 
---
 
### Responsividade com flex-wrap
 
Por padrão, o Flexbox tenta manter **todos os itens em uma única linha** (`flex-wrap: nowrap`). Em telas muito pequenas, as caixas podem ficar espremidas.
 
```css
.container {
    display: flex;
    flex-wrap: wrap;   /* itens que não couberem pulam para a linha de baixo */
    gap: 10px;
}
```
 
> 💡 Com `flex: 1` (base zero), as caixas podem **não** quebrar de linha como se espera, porque o tamanho inicial delas é quase nulo. Um padrão comum para forçar a quebra em telas estreitas é dar um tamanho-base ao item, por exemplo `flex: 1 1 150px` — assim, quando três caixas de 150px não couberem, a última passa para a linha de baixo.
 
---
 
### Passo a passo — montando a galeria
 
```
1. Criar a pasta do projeto e abrir no VS Code (File → Open Folder)
2. Adicionar 3 imagens e renomear: bolo1.jpg, bolo2.jpg, bolo3.jpg
3. Criar receitabolo.html e index.css
4. Ligar o CSS no <head>: <link rel="stylesheet" href="index.css">
5. No HTML, envolver as caixas em <div class="container">
6. No CSS: display: flex no .container; flex: 1, padding e border no .box
```
 
---
 
### Erros Comuns
 
#### Código CSS no arquivo errado
 
```
❌ Escrever o CSS dentro de um arquivo chamado index.html
✅ O CSS fica em index.css e é chamado no HTML por <link>
```
 
#### Propriedades coladas
 
```html
<!-- ❌ Incorreto -->
<divclass="container">
display:flex;
gap:10px;
 
<!-- ✅ Correto — sempre com espaços -->
<div class="container">
display: flex;
gap: 10px;
```
 
#### Flex no elemento errado
 
`display: flex` na `.box` (filha) em vez da `.container` (pai) não organiza a galeria em linha.
 
#### Imagens maiores que a caixa
 
Imagens de alta resolução podem ultrapassar os limites da `.box`. Solução:
 
```css
.box img {
    max-width: 100%;
    height: auto;
}
```
 
---
 
### Referência rápida — Flexbox
 
| Conceito | Função |
|---|---|
| `.container { display: flex; }` | Ativa o Flexbox no pai |
| `gap: 10px` | Espaço entre as caixas filhas |
| `justify-content` | Alinha os itens no eixo horizontal |
| `.box { flex: 1; }` | Todas as caixas dividem o espaço igualmente |
| `flex-wrap: wrap` | Permite quebra de linha quando faltar espaço |
| `background-color` | Cor de fundo |
| `padding` | Espaçamento interno |
| `text-align: center` | Centraliza o conteúdo da caixa |
| `max-width: 100%` | Impede a imagem de estourar a caixa |
 
---
 
## Formulários em HTML5
 
### Ideia principal
 
Formulários são a principal porta de entrada da interação do usuário com um sistema: cadastros, logins, pesquisas e envio de informações. Nesta prática foi montado um formulário de **Doação/Adoção de Pets**, com campos de entrada, seleção e validação nativa, e estilizado com **Flexbox** para alinhar rótulos e campos.
 
| Elemento | O que é |
|---|---|
| `<form>` | Contêiner que agrupa os controles (caixas de texto, opções, listas) para capturar dados e prepará-los para envio |
| `<label>` | O rótulo de um campo |
| `<input>` | O campo de entrada (vários tipos) |
| **Meta viewport** | Ajusta a página ao tamanho real da tela do dispositivo |
 
> **Analogia da ficha de cadastro:** o formulário é uma ficha impressa. Cada `<label>` é a pergunta impressa, o `<input>` é a linha em branco para preencher, e a meta viewport garante que a folha caiba na prancheta (a tela do celular) sem precisar dobrá-la para ler.
 
```
┌─────────────────────────────────────────────────────────┐
│              DOAÇÃO / ADOÇÃO DE PETS                    │
├─────────────────────────────────────────────────────────┤
│  Nome do doador:   [ Preencha com o nome completo     ] │ ← type="text"
│  Senha de acesso:  [ ••••••                           ] │ ← type="password"
│  E-mail:           [ Digite um e-mail válido          ] │ ← type="email"
│  Idade do Pet:     [ 12 ] meses                         │ ← type="number"
│  Vacinas:          [x] V8  [x] V10  [ ] Antirrábica     │ ← type="checkbox"
│  Castrado:         (•) Sim  ( ) Não                     │ ← type="radio"
│  Espécie:          [ Gato                           ▼ ] │ ← <select>
│                                                         │
│        [ ENVIAR FORMULÁRIO ]   [ LIMPAR FORMULÁRIO ]    │ ← submit / reset
└─────────────────────────────────────────────────────────┘
```
 
---
 
### Meta tag viewport
 
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```
 
| Parte | Função |
|---|---|
| `name="viewport"` | Avisa ao navegador que a regra vale para a janela de visualização |
| `width=device-width` | A largura do site se adapta exatamente à largura física da tela |
| `initial-scale=1.0` | Zoom inicial de 100%, evitando renderização encolhida |
 
> 💡 Vai dentro do `<head>`. Sem ela, navegadores de celular tendem a renderizar a página como se a tela fosse larga e depois reduzi-la, deixando tudo minúsculo.
 
---
 
### Rótulos acessíveis — `<label for>`
 
```html
<label for="nome">Nome do doador/tutor</label>
<input type="text" id="nome" name="nome">
```
 
O `for` do `<label>` precisa ser **exatamente igual** ao `id` do campo. Isso melhora a acessibilidade (leitores de tela) e permite **clicar no texto do rótulo** para ativar o campo.
 
> 💡 Há duas formas de associar rótulo e campo. A explícita usa `for` + `id`. A implícita coloca o `<input>` **dentro** do `<label>`, como nas vacinas do exemplo (`<label><input type="checkbox"> V8</label>`) — nesse caso o `for` não é necessário.
 
> 💡 `id` e `name` têm funções diferentes: o `id` liga o rótulo ao campo (e serve ao CSS/JavaScript); o `name` é o que identifica o dado **quando o formulário é enviado**. Um campo sem `name` não é enviado.
 
---
 
### Tipos de `<input>`
 
| Tipo | Comportamento | Validação nativa |
|---|---|---|
| `text` | Texto simples de linha única | Nenhuma |
| `password` | Mascara os caracteres digitados | Só oculta visualmente |
| `email` | Endereço de e-mail | Verifica o formato do e-mail |
| `number` | Valores numéricos; aceita `min`, `max`, `step`, `value` | Impede letras (exceto o `e` científico) |
| `checkbox` | Caixa de seleção, múltipla escolha | `checked` faz vir marcada |
| `radio` | Escolha única dentro de um grupo | Só um do mesmo `name` fica marcado |
| `submit` | Envia os dados do formulário | Dispara o envio do `<form>` |
| `reset` | Limpa os campos, voltando aos valores iniciais | Restaura os valores padrão |
 
> ⚠️ A validação do tipo `email` é **básica**: o navegador confere o formato (algo antes e depois do `@`), mas aceita `usuario@dominio` mesmo sem ponto e sem extensão. Ela não prova que o e-mail existe nem que o domínio é real — essa verificação é feita no servidor.
 
### Checkbox vs Radio
 
| | Checkbox | Radio |
|---|---|---|
| Escolha | **Múltipla** (zero, um ou vários) | **Única** (exclusiva) |
| Agrupamento | Opcional (os de mesmo `name` formam uma lista no back-end) | **Obrigatório** o mesmo `name` em todo o grupo |
| Desmarcar | O usuário clica de novo e desmarca | Só desmarca ao escolher outro do grupo |
 
---
 
### Atributos de validação e de apoio
 
| Atributo | Função |
|---|---|
| `required` | O campo precisa ser preenchido para o formulário ser enviado |
| `placeholder` | Texto de ajuda dentro do campo, que some ao digitar |
| `checked` | Checkbox/radio já vem marcado |
| `min` / `max` | Valores mínimo e máximo (`number`) |
| `step` | Intervalo entre valores válidos (`number`) |
| `value` | Valor inicial/padrão |
| `disabled` | Desabilita o campo ou a opção |
 
> ⚠️ **`placeholder` não é validação.** No exemplo, `placeholder="Senha com 6 dígitos"` apenas **sugere** o formato; nada impede de enviar uma senha de 2 caracteres. Para exigir de verdade, usa-se `minlength="6"` ou `pattern`.
 
> 💡 **`step` também vale no envio**, não só nas setinhas. Com `min="0"`, `max="54"` e `step="6"`, os valores válidos são `0, 6, 12, ..., 54`. Digitar `7` faz o navegador recusar o envio, apontando que o valor não corresponde ao intervalo permitido.
 
---
 
### Listas de seleção — `<select>`
 
```html
<select id="tipo" name="tipo">
    <option value="doacao">Doação</option>
    <option value="adocao">Adoção</option>
</select>
```
 
| Elemento / atributo | Função |
|---|---|
| `<select>` + `<option>` | Lista suspensa (*dropdown*) |
| `multiple` | Permite escolher mais de uma opção (com `Ctrl` ou `Shift`) |
| `size` | Quantas opções ficam visíveis sem abrir o menu |
| `<optgroup label="...">` | Agrupa opções relacionadas sob um título |
| `disabled` (na `<option>`) | A opção aparece, mas não pode ser escolhida |
 
```html
<select id="especie" name="especie" multiple size="4">
    <option value="" disabled selected>-- Selecione um ou mais --</option>
    <optgroup label="Mamíferos">
        <option value="cao">Cão</option>
        <option value="gato">Gato</option>
        <option value="hamster" disabled>Hamster (Indisponível)</option>
    </optgroup>
</select>
```
 
### Caixa de texto de várias linhas — `<textarea>`
 
```html
<textarea id="observacoes" name="observacoes" rows="4"
          placeholder="Escreva aqui detalhes sobre o pet..."></textarea>
```
 
---
 
### Formulário completo — formulario.html
 
```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Formulário de Doação e Adoção de Pets</title>
    <link rel="stylesheet" href="form.css">
</head>
<body>
 
    <form>
        <h1>Doação/Adoção de Pets</h1>
 
        <div>
            <label for="nome">Nome do doador/tutor</label>
            <input type="text" id="nome" name="nome"
                   placeholder="Preencha com o nome completo" required>
        </div>
 
        <div>
            <label for="pwd">Senha de acesso</label>
            <input type="password" id="pwd" name="pwd"
                   placeholder="Senha com 6 dígitos" required>
        </div>
 
        <div>
            <label for="email">E-mail</label>
            <input type="email" id="email" name="email"
                   placeholder="Digite um e-mail válido" required>
        </div>
 
        <div>
            <label for="idade">Idade do Pet (Em meses)</label>
            <input type="number" id="idade" name="idade"
                   min="0" max="54" step="6" value="0">
        </div>
 
        <div>
            <label>Vacinas:</label>
            <label><input type="checkbox" name="vacina" value="v8" checked> V8</label>
            <label><input type="checkbox" name="vacina" value="v10" checked> V10</label>
            <label><input type="checkbox" name="vacina" value="giardia" checked> Giárdia</label>
            <label><input type="checkbox" name="vacina" value="gripe" checked> Gripe</label>
            <label><input type="checkbox" name="vacina" value="anti-rabica" checked> Antirrábica</label>
        </div>
 
        <div>
            <label>Castrado:</label>
            <label><input type="radio" name="castracao" value="sim" checked> Sim</label>
            <label><input type="radio" name="castracao" value="nao"> Não</label>
        </div>
 
        <div>
            <label for="tipo">Tipo de solicitação</label>
            <select id="tipo" name="tipo">
                <option value="doacao">Doação</option>
                <option value="adocao">Adoção</option>
            </select>
        </div>
 
        <div>
            <label for="especie">Espécie</label>
            <select id="especie" name="especie" multiple size="4">
                <option value="" disabled selected>-- Selecione um ou mais --</option>
                <optgroup label="Mamíferos">
                    <option value="cao">Cão</option>
                    <option value="gato">Gato</option>
                    <option value="hamster" disabled>Hamster (Indisponível)</option>
                </optgroup>
            </select>
        </div>
 
        <div>
            <label for="observacoes">Observações</label>
            <textarea id="observacoes" name="observacoes" rows="4"
                      placeholder="Escreva aqui detalhes sobre o pet..."></textarea>
        </div>
 
        <div class="botoes">
            <input type="submit" value="Enviar Formulário">
            <input type="reset" value="Limpar Formulário">
        </div>
    </form>
 
</body>
</html>
```
 
---
 
### Estilização — form.css
 
```css
/* Fonte para todos os elementos; box-sizing para o padding não aumentar a largura */
* {
    font-family: Arial, Helvetica, sans-serif;
    box-sizing: border-box;
}
 
/* Largura e centralização do formulário */
form {
    width: 90%;          /* em telas pequenas ocupa 90% da largura */
    max-width: 500px;    /* em telas grandes para de crescer em 500px */
    margin: 20px auto;   /* centraliza horizontalmente */
    padding: 20px;
    border: 1px solid #ccc;
    border-radius: 8px;
}
 
/* Cada linha do formulário vira um container Flexbox */
div {
    margin-bottom: 20px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 10px;
}
 
/* Tamanho de fonte padrão dos controles */
label, input, select, textarea, button {
    font-size: 14px;
    line-height: 1.5;
}
 
/* Rótulos */
label {
    text-align: right;
    width: 30%;
    margin-right: 2%;
}
 
/* Os campos crescem para ocupar o restante da linha */
input[type="text"],
input[type="password"],
input[type="email"],
input[type="number"],
select,
textarea {
    flex: 1;
    padding: 6px;
}
 
/* Linha dos botões */
div.botoes {
    justify-content: center;
    gap: 15px;
}
 
input[type="submit"],
input[type="reset"] {
    cursor: pointer;
    padding: 8px 16px;
}
```
 
---
 
### Desmontando o HTML
 
| Trecho | O que faz |
|---|---|
| `<meta name="viewport" ...>` | Corrige a renderização em telas de celular |
| `type="number" min="0" max="54" step="6"` | Idade entre 0 e 54 meses (4 anos e meio), de 6 em 6 |
| `<input type="radio" name="castracao">` | O mesmo `name` garante que só uma opção seja marcada por vez |
| `<optgroup label="Mamíferos">` | Organiza as opções em categorias dentro do `<select>` |
| `disabled` na `<option>` do hamster | A opção fica visível, mas não pode ser escolhida |
 
### Desmontando o CSS
 
| Regra | O que faz |
|---|---|
| `form { width: 90%; max-width: 500px; margin: 20px auto; }` | Layout responsivo clássico: ocupa 90% em telas pequenas, pára em 500px em telas grandes e fica centralizado |
| `div { display: flex; justify-content: space-between; align-items: center; }` | Cada grupo vira um container horizontal: rótulo de um lado, campo do outro |
| `input, select, textarea { flex: 1; }` | Os campos expandem até preencher o espaço que o rótulo não ocupa |
| `box-sizing: border-box` | A largura passa a **incluir** o `padding` e a borda, então os elementos não estouram o tamanho definido |
 
> 💡 **O `box-sizing: border-box`** não foi explicado nas anotações, mas é importante: sem ele, um elemento com `width: 100%` e `padding: 20px` ficaria **maior** que o espaço disponível, porque o padding seria somado à largura.
 
> 💡 **Dois pontos de melhoria no CSS:**
> - O seletor `div` atinge **todas** as divs da página. Em um projeto real, o mais seguro é dar uma classe às linhas do formulário (por exemplo `.campo`), como foi feito com `div.botoes`.
> - A regra `label { width: 30% }` vale para **todos** os `<label>`, inclusive os que envolvem checkbox e radio nas linhas de vacinas e castração. Por isso esses rótulos também recebem 30% de largura e alinhamento à direita. Um seletor mais específico, como `div > label:first-child`, deixaria o estilo só no rótulo principal de cada linha.
 
---
 
### Enviando os dados — `action` e `method`
 
Embora não tenham sido detalhados na aula, esses dois atributos do `<form>` definem para onde e como os dados seguem:
 
```html
<form action="processa_dados.php" method="POST">
```
 
| Atributo | Função |
|---|---|
| `action` | URL ou arquivo que receberá os dados ao clicar em **Submit** |
| `method` | Método HTTP de envio |
 
| Método | Como envia | Quando usar |
|---|---|---|
| `GET` | Anexa os dados na **URL** | Buscas e filtros — nunca para senhas ou dados sensíveis |
| `POST` | Envia os dados no **corpo** da requisição HTTP | Cadastros e logins |
 
> ⚠️ **O formulário da aula não tem `method`, e o padrão é `GET`.** Ao clicar em "Enviar", os dados aparecem na barra de endereço (`?nome=...&pwd=...`), **inclusive a senha**. Como é só um laboratório, não há problema, mas é a razão de uma senha nunca poder ir por `GET`.
 
> ⚠️ `POST` mantém os dados fora da URL, do histórico e dos logs de acesso, mas **não os criptografa**. Quem protege os dados no trajeto é o **HTTPS** (porta 443, visto na wiki de Fundamentos da Web). E o `type="password"` apenas oculta os caracteres na tela.
 
---
 
### Passo a passo — criando o formulário
 
```
1. Criar a pasta (ex: formulario) e abrir no VS Code (File → Open Folder)
2. Criar formulario.html e form.css
3. No <head>: <!DOCTYPE html>, <html lang="pt-BR">, meta viewport
   e <link rel="stylesheet" href="form.css">
4. Para cada campo, criar uma <div> com o <label> e o controle
   (<input>, <select> ou <textarea>)
5. Estilizar e testar no navegador:
   → enviar e-mail sem o @
   → enviar sem preencher os campos required
```
 
---
 
### Erros Comuns
 
#### Meta viewport mal escrita
 
```html
<!-- ❌ Incorreto — sinais de igual duplicados e errados -->
content="=width=device=width, initial-scale=1.0"
 
<!-- ✅ Correto -->
content="width=device-width, initial-scale=1.0"
```
 
#### Vários radios do mesmo grupo com `checked`
 
Só **um** radio de cada grupo deve ter `checked`. Se mais de um tiver, o navegador não mostra erro: ele mantém marcado apenas o **último** do grupo, o que esconde o engano.
 
#### `for` diferente do `id`
 
```html
<!-- ❌ Incorreto — o rótulo não está ligado ao campo -->
<label for="text">Nome</label>
<input id="nome">
 
<!-- ✅ Correto -->
<label for="nome">Nome</label>
<input id="nome">
```
 
#### Declaração repetida no CSS
 
```css
/* ❌ A segunda linha sobrescreve a primeira por completo */
button { margin: 50%; margin: 0 auto; }
```
 
---
 
### Referência rápida — Formulários
 
| Conceito | Função |
|---|---|
| `<form>` | Agrupa os campos e envia os dados |
| `<meta name="viewport" ...>` | Adapta a página à tela do dispositivo |
| `<label for="id">` | Liga o rótulo ao campo de mesmo `id` |
| `type="text/password/email/number"` | Tipos de entrada |
| `type="checkbox"` | Múltipla escolha |
| `type="radio"` | Escolha única (mesmo `name` no grupo) |
| `type="submit"` / `type="reset"` | Enviar / limpar |
| `<select>`, `<option>`, `<optgroup>` | Lista suspensa e seus grupos |
| `multiple` / `size` | Seleção múltipla / opções visíveis |
| `<textarea>` | Texto de várias linhas |
| `required` | Campo obrigatório |
| `placeholder` | Texto de ajuda (não valida) |
| `min` / `max` / `step` | Limites e intervalo de `number` |
| `action` / `method` | Destino e método de envio |
| `flex: 1` | Campo ocupa o espaço restante da linha |
| `max-width` + `margin: 0 auto` | Centraliza e limita a largura do formulário |
 
---
 
## Menus Off-Canvas com CSS Puro
 
### Ideia principal
 
Criação de menus suspensos e **gavetas laterais (Off-Canvas)** usando somente **HTML5 e CSS3**, sem JavaScript para controlar a animação ou a visibilidade.
 
> **Analogia da porta de correr:** a porta de um guarda-roupa planejado fica guardada no canto; quando você puxa o puxador (passa o mouse), ela desliza suavemente no trilho até cobrir o espaço.
 
Um menu **Off-Canvas** é um padrão de navegação em que o contêiner do menu fica posicionado **fora da janela visível** (`left: -60vw`) e **desliza para dentro** quando o usuário passa o mouse (`:hover`) sobre o item correspondente, com o movimento animado por `transition`.
 
```
┌───────────────────────────────┬─────────────────────────────────┐
│ FORA DA TELA (left: -60vw)    │   TELA VISÍVEL DO NAVEGADOR     │
│ ┌───────────────────────────┐ │ ┌─────────────────────────────┐ │
│ │ sidebar (menu)            │ │ │ .main (100vw x 100vh)       │ │
│ │  - Item a.1               │ │ │ [Item A][Item B][Item C]    │ │
│ │  - Item a.2               │ │ │                             │ │
│ └───────────────────────────┘ │ └─────────────────────────────┘ │
└───────────────────────────────┴─────────────────────────────────┘
                 └──── Passar o mouse (left: 0) ────┘
                       → o menu desliza para a direita
```
 
---
 
### Conceitos usados
 
#### Unidades relativas à janela — `vw` e `vh`
 
| Unidade | Significado |
|---|---|
| `1vw` | **1% da largura** da janela visível do navegador (`100vw` = largura toda) |
| `1vh` | **1% da altura** da janela visível (`100vh` = altura toda) |
 
#### Comparativo de unidades
 
| Unidade | Tipo | Referência de cálculo | Uso ideal |
|---|---|---|---|
| `px` | Absoluta | Pixels da tela | Bordas, sombras, ícones pequenos |
| `%` | Relativa | Tamanho do **elemento pai direto** | Colunas e layouts fluidos internos |
| `vw` / `vh` | Relativa | Tamanho total da **janela do navegador** | Menus Off-Canvas, modais, seções de tela cheia |
 
#### Posicionamento — `position`
 
| Valor | Em relação a quê | Aceita `top/left/right/bottom`? | Sai do fluxo? |
|---|---|---|---|
| `static` (padrão) | Fluxo normal do documento | Não | Não |
| `relative` | À sua própria posição original | Sim | Não (deixa o espaço vago) |
| `absolute` | Ao ancestral mais próximo com `position` diferente de `static` | Sim | Sim |
| `fixed` | À **janela do navegador** | Sim | Sim (fica parado ao rolar a página) |
 
#### Transição — `transition`
 
```css
transition: left 1s;
/*          propriedade  duração */
```
 
Faz a mudança de uma propriedade acontecer **gradualmente** em vez de instantânea. A sintaxe completa é `transition: [propriedade] [duração] [função-de-tempo] [atraso]`.
 
| Função de tempo | Comportamento |
|---|---|
| `ease` (padrão) | Começa devagar, acelera e termina devagar |
| `linear` | Velocidade constante |
| `ease-in` | Começa devagar |
| `ease-out` | Termina devagar |
 
#### Combinador `>` e pseudoclasse `:hover`
 
| Elemento | Função |
|---|---|
| `>` | Aplica a regra **somente aos filhos diretos** do pai, sem atingir subníveis aninhados |
| `:hover` | Ativada no instante em que o cursor do mouse fica sobre o elemento |
 
---
 
### Projeto — menu.html
 
```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Menus Interativos e Off-Canvas</title>
    <link rel="stylesheet" href="menus.css">
</head>
<body>
    <div class="main">
        <ul>
            <li>Item A
                <ul class="sidebar">
                    <li>Item a.1</li>
                    <li>Item a.2</li>
                    <li>Item a.3</li>
                    <li>Item a.4</li>
                </ul>
            </li>
            <li>Item B
                <ul>
                    <li>Item b.1</li>
                    <li>Item b.2</li>
                    <li>Item b.3</li>
                    <li>Item b.4</li>
                </ul>
            </li>
            <li>Item C</li>
            <li>Item D</li>
        </ul>
    </div>
</body>
</html>
```
 
### Projeto — menus.css
 
```css
/* Reset básico e família de fontes */
* {
    font-family: Arial, Helvetica, sans-serif;
    box-sizing: border-box;
}
 
/* Remove os marcadores das listas */
ul {
    list-style: none;
    margin: 0;
    padding: 0;
}
 
/* Área principal: ocupa toda a janela visível */
.main {
    width: 100vw;
    height: 100vh;
}
 
/* Itens do menu principal em linha horizontal (Flexbox) */
.main > ul {
    display: flex;
    background-color: #f0f0f0;
}
 
/* Cada item ocupa 20% do container pai */
.main > ul > li {
    width: 20%;
    padding: 10px;
    text-align: center;
    cursor: pointer;
}
 
/* Esconde por padrão as sublistas */
ul > li > ul {
    display: none;
}
 
/* Destaque ao passar o mouse no item */
ul > li:hover {
    background-color: #d9caf7;
}
 
/* Mostra a sublista comum como bloco ao passar o mouse */
ul > li:hover > ul {
    display: block;
    padding-left: 0;
}
 
/* Itens dentro da sublista */
ul > li:hover > ul > li {
    min-height: 1.5rem;
    background-color: #b897f9;
    padding: 5px;
    margin-top: 2px;
}
 
/* ================================================ */
/* MENU LATERAL OFF-CANVAS (SIDEBAR)                */
/* ================================================ */
 
/* Estado inicial: escondido fora da tela, à esquerda */
.main > ul > li > ul.sidebar {
    display: block;
    position: fixed;
    top: 40px;
    left: -60vw;             /* empurra o menu 60% da largura para fora da tela */
    width: 60vw;             /* largura do menu quando aberto */
    height: 100vh;
    background-color: #bfa5ed;
    padding: 12px;
    transition: left 1s;     /* desliza suavemente durante 1 segundo */
}
 
/* Estado ativo: desliza para dentro ao passar o mouse no item pai */
.main > ul > li:hover > ul.sidebar {
    left: 0;
}
```
 
---
 
### Desmontando o menu Off-Canvas
 
#### Estado inicial — `ul.sidebar`
 
| Regra | Efeito |
|---|---|
| `position: fixed` | Retira o menu do fluxo e o prende à janela do navegador |
| `left: -60vw` | Desloca o menu 60% da largura da tela para a esquerda |
| `width: 60vw` | Como a largura também é 60vw, o menu fica **totalmente oculto** fora da tela |
| `transition: left 1s` | "Quando o valor de `left` mudar, não mude na hora — anime durante 1 segundo" |
 
#### Estado ativo — `li:hover > ul.sidebar`
 
Quando o cursor fica sobre o item pai, `left` passa para `0`. O CSS ativa a transição e o menu **desliza para dentro** da tela.
 
---
 
### Por que a sidebar usa `display: block` e não `display: none`
 
As demais sublistas usam `display: none` para ficarem escondidas. A **sidebar é uma exceção** e é escondida **fora da tela**.
 
```css
ul > li > ul              { display: none; }    /* sublistas comuns */
.main > ul > li > ul.sidebar { display: block; } /* sidebar */
```
 
> 💡 A propriedade `display` **não pode ser animada**: ela alterna instantaneamente entre `none` e `block`, e a transição não teria o que interpolar. Por isso a sidebar fica sempre renderizada (`display: block`) e é só **movida** com `left`, que é uma propriedade animável. A regra da sidebar também tem especificidade maior que `ul > li > ul`, então vence e mantém o `block`.
 
> 💡 A `transition` está no estado **base** da `.sidebar`, e não só no `:hover`. Por isso ela vale nos **dois sentidos**: o menu desliza para dentro ao passar o mouse **e** desliza de volta ao tirá-lo. Colocada só no `:hover`, a animação aconteceria apenas na entrada.
 
> 💡 O menu continua aberto enquanto o mouse está sobre ele, mesmo estando fora do retângulo do item A, porque a sidebar é **descendente** desse `<li>` — passar o mouse sobre um descendente conta como `:hover` do ancestral.
 
---
 
### Passo a passo — animação Off-Canvas
 
```
1. Estruturar o HTML com aninhamento
   <ul> principal + <ul class="sidebar"> dentro de um dos <li>
 
2. Definir a largura relativa: width: 60vw
 
3. Esconder fora da tela
   position: fixed + left: -60vw
 
4. Criar o gatilho :hover
   .pai:hover > .sidebar { left: 0; }
 
5. Adicionar a transição
   transition: left 1s;   (no estado base da .sidebar)
```
 
---
 
### Cuidados no código da aula
 
> ⚠️ **Rolagem indesejada com `100vw × 100vh`:** o `<body>` tem **margem padrão de 8px** do navegador, e o CSS da aula não a remove. Somada ao `.main` de `100vw × 100vh`, ela faz a página ultrapassar a janela e aparecer **barra de rolagem**. A correção é `body { margin: 0; }`. Além disso, `100vw` inclui a largura da barra de rolagem vertical, quando existe.
 
> 💡 A sidebar tem `top: 40px` e `height: 100vh`, então seu final passa **40px da base da janela**. Para encaixar exatamente, dá para usar `height: calc(100vh - 40px)`.
 
> ⚠️ **Menus com `:hover` não funcionam bem em telas de toque** (celulares e tablets), porque não há cursor para passar por cima. Em projetos reais, usa-se JavaScript para alternar uma classe (por exemplo `.ativo`) ao clicar ou tocar, com atributos de acessibilidade como `aria-expanded="true/false"`. Os itens deste exemplo também não são navegáveis por teclado, já que são `<li>` de texto sem `<a>` nem `tabindex`.
 
---
 
### Erros Comuns
 
#### Cálculo errado de porcentagem
 
```
❌ "Pai com 1000px, filho com 20% tem 200%"
✅ 20% de 1000px = 200px (pixels), não 200%
```
 
#### Meta viewport mal escrita
 
```html
<!-- ❌ Incorreto -->
content="width=device=width, initial-scale=1.0"
 
<!-- ✅ Correto -->
content="width=device-width, initial-scale=1.0"
```
 
---
 
### Referência rápida — Off-Canvas
 
| Conceito | Função |
|---|---|
| `100vw` / `100vh` | Largura / altura total da janela do navegador |
| `position: fixed` | Prende o elemento à janela, fora do fluxo |
| `left: -60vw` | Esconde a sidebar fora da tela (com `width: 60vw`) |
| `transition: left 1s` | Anima a mudança de `left` durante 1 segundo |
| `.pai:hover > .sidebar { left: 0; }` | Gatilho que traz a sidebar para a tela |
| `>` | Seleciona apenas filhos diretos |
| `display: none` | Esconde sem possibilidade de animar |
 
---
 
## Tabelas Avançadas, SEO e Favicon
 
### Ideia principal
 
Aprofundamento em tabelas complexas: combinação de **mesclagem horizontal (`colspan`)** e **vertical (`rowspan`)** com imagens, links externos, favicon e **metadados de SEO** no `<head>`, tudo estilizado por CSS externo.
 
---
 
### Meta tags de SEO e favicon
 
```html
<head>
    <meta charset="UTF-8">
    <meta name="description" content="Aqui você encontra conteúdos e comparações referentes ao sistema operacional Linux e suas distribuições.">
    <meta name="keywords" content="linux, ubuntu, opensuse, red hat, debian, sistema operacional">
 
    <link rel="icon" href="favicon.ico">
    <link rel="stylesheet" type="text/css" href="estilo.css">
 
    <title>Tabela Comparativa Linux</title>
</head>
```
 
| Tag | Função |
|---|---|
| `<meta name="description">` | Resumo da página, lido pelos buscadores (como o Google) para exibir nos resultados |
| `<meta name="keywords">` | Palavras-chave relacionadas ao tema do site |
| `<link rel="icon" href="...">` | Ícone em miniatura exibido na aba do navegador (favicon) |
| `<link rel="stylesheet" href="...">` | Liga o CSS externo |
 
> ⚠️ **`keywords` hoje quase não tem efeito.** O Google deixou de usar a meta tag `keywords` para classificar páginas. Já a `description` **não define a posição** nos resultados, mas costuma ser usada como **trecho exibido** abaixo do título, e por isso influencia se a pessoa clica ou não. Vale caprichar na `description` e não depender de `keywords`.
 
---
 
### Projeto — tabelalinux.html
 
```html
<body>
    <table id="tabela">
        <!-- Cabeçalho com título e logo -->
        <tr>
            <td colspan="3">
                <h1>A história do Linux</h1>
            </td>
            <td>
                <a target="_blank" href="https://www.ubuntu.com/">
                    <img src="tux4.png" alt="Mascote Tux do Linux" width="50">
                </a>
            </td>
        </tr>
 
        <!-- Barra amarela de navegação -->
        <tr class="yellow">
            <td><a target="_blank" href="https://ubuntu.com/">UBUNTU</a></td>
            <td><a target="_blank" href="https://www.opensuse.org/">OpenSUSE</a></td>
            <td><a target="_blank" href="https://www.redhat.com/">RED HAT</a></td>
            <td><a target="_blank" href="https://www.debian.org/">DEBIAN</a></td>
        </tr>
 
        <!-- Linha de espaçamento -->
        <tr>
            <td colspan="4"><br></td>
        </tr>
 
        <!-- Imagem principal (3 colunas × 4 linhas) + lista de distribuições -->
        <tr>
            <td colspan="3" rowspan="4">
                <img src="ubuntu.png" alt="Banner Ubuntu Linux" width="300">
            </td>
            <td><h3>UBUNTU</h3></td>
        </tr>
        <tr><td><h3>RED HAT</h3></td></tr>
        <tr><td><h3>OpenSUSE</h3></td></tr>
        <tr><td><h3>DEBIAN</h3></td></tr>
 
        <!-- Separação e rodapé -->
        <tr>
            <td class="ouro" colspan="4"><br></td>
        </tr>
        <tr class="yellow">
            <td colspan="4">RODAPÉ INFORMATIVO</td>
        </tr>
        <tr>
            <td class="ouro" colspan="4">
                Desenvolvido por: Gabriel Bispo
            </td>
        </tr>
    </table>
</body>
```
 
#### Como a grade fecha — a célula de 3 × 4
 
```html
<td colspan="3" rowspan="4">
```
 
Essa única célula **mescla 3 colunas na horizontal e 4 linhas na vertical**: a imagem do Ubuntu ocupa um grande bloco à esquerda, enquanto os quatro nomes de distribuições ficam alinhados ao lado, na 4ª coluna.
 
```
Linha 4:  [ imagem (3 col × 4 linhas) ]  [ UBUNTU   ]
Linha 5:  [        ↓ (coberta)         ]  [ RED HAT  ]
Linha 6:  [        ↓ (coberta)         ]  [ OpenSUSE ]
Linha 7:  [        ↓ (coberta)         ]  [ DEBIAN   ]
```
 
Por isso, nas linhas 5, 6 e 7 existe **uma única** `<td>` cada: as três primeiras colunas já estão ocupadas pelo `rowspan`.
 
> 💡 Os links usam `target="_blank"` (abrem em nova aba). Navegadores modernos já tratam esses links como `noopener` por padrão, mas é comum escrever `rel="noopener"` por compatibilidade com versões antigas.
 
---
 
### Projeto — estilo.css
 
```css
@charset "UTF-8";
 
/* Fundo do documento */
body {
    background: url("fundo2.png");
    margin: 0;
    padding: 20px;
}
 
/* Tabela principal */
table#tabela {
    width: 100%;
    height: 100%;
    border: 2px solid gold;
    border-spacing: 0px;        /* remove a lacuna entre as bordas das células */
    font-family: 'Comic Sans MS', sans-serif;
    text-align: center;
}
 
/* Células */
td {
    border: 2px solid gold;
    padding: 5px;               /* espaço interno */
    vertical-align: middle;
}
 
/* Linhas amarelas */
tr.yellow {
    background-color: yellow;
    font-family: 'Comic Sans MS', sans-serif;
    font-weight: bold;
}
 
/* Células douradas/laranjas */
td.ouro {
    background-color: #ffa500;
    font-family: 'Comic Sans MS', sans-serif;
    font-weight: bold;
    font-size: 12pt;
}
 
/* Título principal */
h1 {
    text-align: center;
    font-family: 'Comic Sans MS', sans-serif;
    color: #ffffff;
}
 
/* Links da barra amarela */
tr.yellow a {
    color: black;
    text-decoration: none;
}
 
tr.yellow a:hover {
    color: red;
    text-decoration: underline;
}
```
 
| Regra | O que faz |
|---|---|
| `@charset "UTF-8"` | Informa a codificação do arquivo CSS (precisa ser a **primeira linha**) |
| `background: url("fundo2.png")` | Imagem de fundo da página |
| `border-spacing: 0px` | Elimina o espaço padrão entre as células |
| `vertical-align: middle` | Alinha o conteúdo ao meio da célula |
| `tr.yellow a:hover` | Muda cor e sublinhado do link ao passar o mouse |
 
---
 
### `border-spacing` vs `border-collapse`
 
As anotações tratam os dois como equivalentes, mas **não são**:
 
| | `border-spacing: 0` | `border-collapse: collapse` |
|---|---|---|
| Efeito nas bordas | Cada célula desenha a **própria borda** | As bordas de células vizinhas se **fundem em uma só** |
| Borda de `2px` entre duas células | Fica com **4px** (2px + 2px) | Fica com **2px** |
| `border-spacing` | É o que define a lacuna | É **ignorado** |
 
> 💡 No exemplo, com `border-spacing: 0` e `border: 2px` em cada `<td>`, as linhas internas da tabela aparecem **mais grossas** que a borda externa. Com `border-collapse: collapse`, a espessura fica uniforme.
 
> 💡 `height: 100%` na tabela só tem efeito se o elemento pai tiver altura definida. Como o `<body>` não tem, esse `100%` não muda nada aqui.
 
---
 
### Tabelas para layout vs tabelas para dados
 
Nos anos 1990 e início dos 2000, tabelas HTML eram usadas para montar o **layout inteiro** de sites. Hoje essa prática é obsoleta e prejudica a acessibilidade e o SEO.
 
| Uso | O que usar |
|---|---|
| Layout da página | **Flexbox** e **CSS Grid** |
| Dados tabulares e relatórios | `<table>` |
 
> 💡 O exemplo do Linux é um **exercício de `colspan` e `rowspan`**. Note que ele usa a tabela para cabeçalho, barra de navegação, banner e rodapé — ou seja, justamente como **layout**. Em um site real, essas partes seriam `<header>`, `<nav>`, `<main>` e `<footer>` com Flexbox, e a `<table>` ficaria só para dados comparativos.
 
---
 
### Erros Comuns em tabelas e CSS
 
#### `width` em `<tr>`
 
```css
/* ❌ Incorreto — width não se aplica a linhas de tabela */
tr.yellow { width: 292px; }
```
 
**Correto:** aplicar a largura nas células `<td>` ou na `<table>`.
 
#### Valor inexistente em `vertical-align`
 
```css
/* ❌ Incorreto — "center" não existe para esta propriedade */
vertical-align: center;
 
/* ✅ Correto */
vertical-align: middle;
```
 
---
 
### Referência rápida — Tabelas, SEO e Favicon
 
| Conceito | Função |
|---|---|
| `colspan="n"` | Mescla células na horizontal |
| `rowspan="n"` | Mescla células na vertical |
| `colspan` + `rowspan` | Uma célula pode mesclar nos dois sentidos |
| `border-spacing: 0` | Remove a lacuna entre células (bordas continuam duplas) |
| `border-collapse: collapse` | Funde as bordas de células vizinhas |
| `vertical-align: middle` | Alinha o conteúdo ao meio da célula |
| `<meta name="description">` | Trecho que o buscador pode exibir nos resultados |
| `<meta name="keywords">` | Palavras-chave (efeito mínimo hoje) |
| `<link rel="icon" href="favicon.ico">` | Ícone da aba do navegador |
| `@charset "UTF-8"` | Codificação do arquivo CSS (primeira linha) |
| Flexbox / Grid | Para layout; `<table>` só para dados |
 
---
 
## Projeto Biblioteca Senac — CSS Grid e Modal
 
### Ideia principal
 
Estrutura completa de front-end para a landing page da **Biblioteca Senac Tatuapé**: recursos disponíveis, agenda de atividades, indicação de livros e agendamento de espaço. A aula introduz o **CSS Grid** (layout em duas dimensões, usado na grade do calendário) e a estrutura de um **Modal** (janela sobreposta), deixando a página pronta para receber a lógica em JavaScript na etapa seguinte.
 
> **Analogia do Modal:** é como colocar um cartão impresso de aviso sobre a página de um livro. O livro continua lá embaixo, mas a atenção fica presa ao cartão até você fechá-lo.
 
```
┌─────────────────────────────────────────────────────────────────┐
│ HEADER: Logo + Título + Menu de Navegação (Flexbox)              │
├─────────────────────────────────────────────────────────────────┤
│ SECTION: Recursos (Livros, Jogos, Computadores)                  │
├─────────────────────────────────────────────────────────────────┤
│ SECTION: Agenda (Grade CSS Grid de 7 colunas)                    │
│ ┌────┬────┬────┬────┬────┬────┬────┐                            │
│ │Dom │Seg │Ter │Qua │Qui │Sex │Sáb │                            │
│ ├────┼────┼────┼────┼────┼────┼────┤                            │
│ │ 01 │ 02 │ 03 │ 04 │ 05 │ 06 │ 07 │                            │
│ └────┴────┴────┴────┴────┴────┴────┘                            │
├─────────────────────────────────────────────────────────────────┤
│ MODAL SOBREPOSTO (position: fixed + z-index: 1000)               │
│ ┌─────────────────────────────────────────────────────────────┐ │
│ │ [X] Título do Evento                                        │ │
│ │ Data: 15/03/2027                                            │ │
│ │ Descrição do evento detalhado aqui...                       │ │
│ └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```
 
---
 
### CSS Grid vs Flexbox
 
| Critério | CSS Grid (`display: grid`) | Flexbox (`display: flex`) |
|---|---|---|
| Dimensão | **2D** — controla linhas e colunas ao mesmo tempo | **1D** — controla alinhamento em uma linha OU em uma coluna |
| Abordagem | *Grid-first* — define a estrutura antes do conteúdo | *Content-first* — alinha elementos existentes |
| Uso neste projeto | Grade de 7 colunas do calendário (`.cal-grid`) | Links do menu (`nav ul`) e cabeçalho (`header`) |
 
> 💡 Vale lembrar a seção [Layouts com Flexbox](#layouts-com-flexbox--container-box-e-galeria), já vista: o Flexbox é ótimo para **uma fileira** de itens. Quando é preciso controlar **linhas e colunas juntas** — como um calendário, onde cada dia precisa ficar numa posição exata da grade — o Grid é a ferramenta certa.
 
---
 
### Configurando a grade do calendário
 
```css
.cal-grid {
    display: grid;
    grid-template-columns: repeat(7, 1fr);
    gap: 5px;
}
```
 
| Propriedade | Função |
|---|---|
| `display: grid` | Ativa o modelo de grade bidimensional |
| `grid-template-columns: repeat(7, 1fr)` | Cria **7 colunas de largura igual** — `1fr` = 1 fração do espaço disponível |
| `gap: 5px` | Espaçamento uniforme entre as células |
 
> 💡 `repeat(7, 1fr)` é um atalho para `1fr 1fr 1fr 1fr 1fr 1fr 1fr`. Como cada coluna recebe exatamente **1 fração**, todas ficam com a **mesma largura**, dividindo o espaço disponível igualmente — perfeito para mapear os 7 dias da semana.
 
```css
.cal-dia {
    padding: 10px;
    background-color: #ffffff;
    border: 1px solid #ccc;
    text-align: center;
    border-radius: 4px;
}
 
.cal-dia.semana { font-weight: bold; background-color: #004080; color: #ffffff; }
.cal-dia.evento { background-color: #ffeb3b; font-weight: bold; cursor: pointer; }
.cal-dia.vazio  { background-color: transparent; border: none; }
```
 
| Classe | Representa |
|---|---|
| `.cal-dia` | Célula padrão de um dia |
| `.cal-dia.semana` | Cabeçalho da grade (Dom, Seg, Ter...) |
| `.cal-dia.evento` | Dia com evento marcado — destacado e clicável |
| `.cal-dia.vazio` | Célula sem número, usada para alinhar o primeiro dia do mês na coluna certa |
 
> 💡 O `.cal-dia.vazio` resolve um problema clássico de calendários: o dia 1º de um mês quase nunca cai num domingo. As células vazias **preenchem o início da grade** até a coluna do dia da semana correta, sem desenhar nada visível.
 
---
 
### Estrutura HTML — bibliotecasenac.html
 
```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Biblioteca Senac Tatuapé</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
 
    <header>
        <div class="logo-container">
            <img src="logo_senac.png" alt="Logo do Senac">
            <h1>Biblioteca Senac Tatuapé</h1>
        </div>
        <nav>
            <ul>
                <li><a href="#recursos">Recursos</a></li>
                <li><a href="#agenda">Agenda</a></li>
                <li><a href="#indicacoes">Indicações</a></li>
                <li><a href="#agendamento">Agendamento</a></li>
            </ul>
        </nav>
    </header>
 
    <main>
        <section id="recursos">
            <h2>Recursos Disponíveis</h2>
            <ul>
                <li>Livros</li>
                <li>Jogos e videogame</li>
                <li>Jogos de tabuleiro</li>
                <li>Computadores para uso dos alunos</li>
            </ul>
        </section>
 
        <section id="agenda">
            <h2>Agenda de Atividades - 2027</h2>
            <div id="calendar"></div>
        </section>
 
        <!-- Estrutura do Modal -->
        <div id="modal" class="modal">
            <div class="modal-content">
                <span class="close" onclick="fecharModal()">&times;</span>
                <h2 id="modal-titulo"></h2>
                <p><strong>Data: </strong><span id="modal-data"></span></p>
                <p id="modal-descricao"></p>
            </div>
        </div>
 
        <section id="indicacoes">
            <h2>Indique um livro</h2>
            <form id="form-indicacao">
                <label for="nome">Seu Nome:</label>
                <input type="text" id="nome" required>
 
                <label for="livro">Título do livro:</label>
                <input type="text" id="livro" required>
 
                <button type="submit">Enviar</button>
            </form>
 
            <h3>Indicações recebidas</h3>
            <ul id="lista-indicacoes"></ul>
        </section>
 
        <section id="agendamento">
            <h2>Agendamento de Espaço</h2>
            <p>O espaço pode ser reservado para atividades das turmas da unidade Tatuapé.</p>
            <button onclick="alert('Entre em contato com a biblioteca!')">Agendar</button>
        </section>
    </main>
 
    <footer>
        <p>&copy; 2027 Biblioteca Senac Tatuapé</p>
    </footer>
 
    <script src="script.js"></script>
</body>
</html>
```
 
> 💡 **`&copy;`** é uma *entidade HTML* — a forma segura de escrever o símbolo `©` sem risco de o navegador interpretar o caractere errado dependendo da codificação. `&times;` (usado no botão de fechar) funciona do mesmo jeito para o `×`.
 
---
 
### Estilização — style.css
 
```css
body {
    font-family: Arial, Helvetica, sans-serif;
    margin: 0;
    background-color: #f5f5f5;
    color: #333;
}
 
header {
    background-color: #ffffff;
    color: #004080;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 10px 20px;
    box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
}
 
.logo-container {
    display: flex;
    align-items: center;
    gap: 15px;
}
 
nav ul {
    list-style: none;
    display: flex;
    gap: 15px;
    margin: 0;
    padding: 0;
}
 
section {
    padding: 20px;
    background-color: #ffffff;
    margin: 15px;
    border-radius: 8px;
    box-shadow: 0 1px 3px rgba(0,0,0,0.1);
}
 
/* ===== MODAL ===== */
.modal {
    display: none;                          /* escondido até o JS ativar */
    position: fixed;                        /* fixo em relação à janela */
    z-index: 1000;                          /* por cima de tudo */
    left: 0;
    top: 0;
    width: 100%;
    height: 100%;
    background-color: rgba(0, 0, 0, 0.5);   /* cortina escura semitransparente */
}
 
.modal-content {
    background-color: #ffffff;
    margin: 10% auto;
    padding: 20px;
    border-radius: 8px;
    width: 90%;
    max-width: 500px;
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
}
 
.close {
    float: right;
    font-size: 24px;
    font-weight: bold;
    cursor: pointer;
}
 
footer {
    text-align: center;
    padding: 15px;
    background-color: #004080;
    color: #ffffff;
    margin-top: 20px;
}
```
 
---
 
### Desmontando o Modal
 
| Regra | O que faz |
|---|---|
| `display: none` | Oculta a janela no carregamento inicial da página |
| `position: fixed; top: 0; left: 0; width: 100%; height: 100%` | Prende o fundo do modal à **tela inteira**, independentemente da rolagem |
| `z-index: 1000` | Garante que o modal fique **acima** de cabeçalhos, botões e imagens |
| `background-color: rgba(0, 0, 0, 0.5)` | Preto (`0,0,0`) com **50% de opacidade** — cria a cortina escura ao redor da caixa |
 
> 💡 `rgba()` tem 4 valores: Vermelho, Verde, Azul e **Alpha** (opacidade, de `0` transparente a `1` opaco). `rgba(0, 0, 0, 0.5)` é preto com metade da opacidade — por isso o fundo da página ainda aparece, só escurecido.
 
#### Caixa branca centralizada — `.modal-content`
 
```css
margin: 10% auto;
width: 90%;
max-width: 500px;
```
 
| Parte | Função |
|---|---|
| `margin: 10% auto` | `10%` empurra a caixa para baixo do topo; `auto` centraliza horizontalmente |
| `width: 90%` + `max-width: 500px` | Mesmo padrão responsivo já visto nos [Formulários](#formulários-em-html5): ocupa 90% em telas pequenas, para de crescer em 500px |
 
#### O botão de fechar — `.close`
 
```html
<span class="close" onclick="fecharModal()">&times;</span>
```
 
| Elemento | Função |
|---|---|
| `&times;` | Entidade HTML do símbolo `×` |
| `onclick="fecharModal()"` | Chama uma função JavaScript (a ser criada na próxima etapa) |
| `float: right` | Empurra o `×` para o canto superior direito da caixa |
 
> ⚠️ **Erro de sintaxe no CSS da aula:** a regra `.close:hover { color: #red; }` é **inválida** — `#` só vale para cores em hexadecimal (`#ff0000`), e `red` é um nome de cor, não um valor hex. O `#` antes do nome quebra a regra, e o navegador **ignora a linha inteira**, sem avisar erro algum. A forma correta é uma das duas:
> ```css
> .close:hover { color: red; }     /* nome da cor, sem # */
> .close:hover { color: #ff0000; } /* hexadecimal, com # */
> ```
 
---
 
### Camadas de exibição no front-end
 
| Estrutura | Propriedade-chave | Posição no documento | Função |
|---|---|---|---|
| Fluxo normal | `position: static` | Segue a ordem natural das tags | Texto, seções, rodapé |
| Camada sobreposta (Modal) | `position: fixed` + `z-index: 1000` | Flutua fixo acima de tudo | Avisos e detalhes sem trocar de página |
 
> 💡 Revendo a tabela de `position` já vista nos [Menus Off-Canvas](#menus-off-canvas-com-css-puro): o Modal usa o mesmo `position: fixed` da sidebar — a diferença é que aqui ele cobre a **tela inteira**, e o `z-index` garante que fique por cima mesmo de outros elementos com posicionamento especial.
 
---
 
### Preparando o DOM para o JavaScript
 
A página foi deixada com **IDs únicos** como pontos de encaixe para a lógica que virá na próxima aula:
 
| ID | Onde o JavaScript vai atuar |
|---|---|
| `#calendar` | Receberá a grade de dias do mês, montada por um laço de repetição |
| `#modal` | Terá o `display` alternado entre `none` e `block` ao clicar em um dia com evento |
| `#modal-titulo`, `#modal-data`, `#modal-descricao` | Preenchidos com os dados do evento clicado |
| `#form-indicacao`, `#lista-indicacoes` | Capturam e listam os livros indicados pelos usuários |
 
```javascript
// Prévia de como o JS vai interagir com esses IDs:
document.getElementById('calendar')   // onde as divs dos dias são criadas
document.getElementById('modal')      // alterna display: none ↔ block
 
function fecharModal() {
    document.getElementById('modal').style.display = 'none';
}
```
 
> 💡 Como `fecharModal()` já é chamado no `onclick` do HTML, a página está pronta para funcionar assim que essa função existir em `script.js` — é por isso que o arquivo foi criado vazio nesta etapa, só para a ligação (`<script src="script.js">`) não falhar.
 
---
 
### Passo a passo — configurando o projeto
 
```
1. Criar a pasta bibliotecasenac e abrir no VS Code
2. Baixar a logo do Senac → logo_senac.png → salvar na pasta do projeto
3. Criar bibliotecasenac.html
4. Criar style.css
5. Criar script.js (vazio por enquanto)
6. Conferir as ligações no HTML:
   <link rel="stylesheet" href="style.css">  (no <head>)
   <script src="script.js"></script>         (antes de </body>)
```
 
---
 
### Erros Comuns
 
#### Confundir `display` com valor de alinhamento
 
```css
/* ❌ Incorreto — space-between não é um tipo de display */
header { display: space-between; }
 
/* ✅ Correto */
header { display: flex; justify-content: space-between; align-items: center; }
```
 
#### Atributo errado no `<label>`
 
```html
<!-- ❌ Incorreto -->
<label form="nome">Seu Nome:</label>
 
<!-- ✅ Correto — o atributo certo é "for" -->
<label for="nome">Seu Nome:</label>
```
 
#### Esquecer o `z-index` no Modal
 
Sem um `z-index` maior que o de outros elementos posicionados (`relative` ou `fixed`), o conteúdo da página pode **vazar por cima** do modal em vez de ficar escondido atrás dele.
 
#### Cor inválida com `#`
 
```css
/* ❌ Incorreto — # é só para hexadecimal */
color: #red;
 
/* ✅ Correto */
color: red;
```
 
---
 
### Referência rápida — CSS Grid e Modal
 
```css
/* Calendário de 7 colunas */
.grade {
    display: grid;
    grid-template-columns: repeat(7, 1fr);
    gap: 5px;
}
 
/* Fundo do modal */
.modal {
    display: none;
    position: fixed;
    z-index: 1000;
    width: 100%;
    height: 100%;
    background: rgba(0,0,0,0.5);
}
```
 
| Conceito | Função |
|---|---|
| `display: grid` | Ativa o layout de grade bidimensional |
| `grid-template-columns: repeat(n, 1fr)` | Cria `n` colunas de largura igual |
| `gap` | Espaço entre as células da grade |
| `position: fixed` + `z-index` | Sobrepõe um elemento a toda a tela |
| `rgba(0,0,0,0.5)` | Preto com 50% de opacidade — cortina do modal |
| `&times;` / `&copy;` | Entidades HTML para `×` e `©` |
| `<label for="id">` | Associa o rótulo ao campo de mesmo `id` |
 
## CSS da StyleStore — Continuação: Carrossel, Vitrine, Formulários, Relatórios e Impressão
 
### Ideia principal
 
Continuação do `css/style.css`. A aula completou o carrossel, criou a vitrine de produtos, o carrinho flutuante, o modal, os formulários de login, o painel do vendedor e a regra de impressão do relatório.
 
| Bloco | O que resolve |
|---|---|
| **Overlay do banner** | Caixa de texto translúcida sobre a imagem, com efeito de desfoque (`backdrop-filter`) |
| **Botões e bolinhas** | Setas laterais e indicadores de slide, posicionados sobre o carrossel |
| **Vitrine** | Grade responsiva de produtos e cartões com efeito de elevação ao passar o mouse |
| **Carrinho e modal** | Botão flutuante fixo e janela de carrinho com corpo rolável |
| **Formulários e painéis** | Cartão de login e painel privado escondido com `display: none` |
| **Tabelas e impressão** | Tabela com rolagem horizontal e regra `@media print` que imprime só o relatório |
 
> ⚠️ **Os nomes das classes não batem entre CSS e HTML.** Vários estilos não são aplicados porque o nome escrito no CSS é diferente do usado no HTML. A lista completa está na seção **Nomes de classes divergentes**, no fim deste bloco.
 
---
 
### Overlay do banner
 
```css
.carrossel-overlay{
    position: relative;
    z-index: 2;                                    /* fica acima da imagem (z-index: 1) */
    background: rgba(0, 0, 0, 0.45);               /* preto com 45% de opacidade */
    backdrop-filter: blur(4px);                    /* desfoca o que está atrás da caixa */
    padding: 2.2rem 3rem;
    border-radius: 16px;
    text-align: center;
    color: white;
    max-width: 720px;
    margin: 0 1.5rem;
    border: 1px solid rgba(255, 255, 255, 0.25);
    box-shadow: 0 8px 32px rgba(0, 0, 0, 0.35);
}
 
.carrossel-overlay h2{
    font-size: 2.3rem;
    margin-bottom: 0.8rem;
    color: #ffffff;
    text-shadow: 0 2px 4px rgba(0, 0, 0, 0.4);
}
 
.carrossel-overlay p{
    font-size: 1.15rem;
    margin-bottom: 1.4rem;
    opacity: 0.95;
    line-height: 1.4;
}
 
.carrossel-overlay .btn-banner{
    display: inline-block;
    background-color: var(--accent-color);
    color: white;
    padding: 0.7rem 1.8rem;
    border-radius: 30px;
    text-decoration: none;
    font-weight: 700;
    font-size: 1rem;
    transition: transform 0.3s, background-color 0.3s, box-shadow 0.3s;
    box-shadow: 0 4px 12px rgba(230, 57, 70, 0.4);
}
 
.carrossel-overlay .btn-banner:hover{
    background-color: #ff4d5a;
    transform: translateY(-2px);                   /* negativo = sobe */
    box-shadow: 0 6px 16px rgba(230, 57, 70, 0.6);
}
```
 
#### Desmontando o overlay
 
| Regra | Efeito |
|---|---|
| `backdrop-filter: blur(4px)` | Desfoca a imagem atrás da caixa, deixando o texto legível |
| `rgba(0, 0, 0, 0.45)` | Escurece a área do texto sem esconder a imagem |
| `text-shadow` | Sombra no título para destacar sobre fundos claros |
| `transition: transform 0.3s, ...` | Anima o botão ao passar o mouse |
 
> ⚠️ **Transição inválida no botão.** No código da aula, `transition: transform 0.3, backgroud-color 0.3s, box-shadow 0.3;` tem três problemas: falta a unidade `s` em `0.3`, `backgroud-color` está escrito errado e a propriedade está com `backgroud` no lugar de `background-color`. Com um valor inválido, o navegador **ignora a declaração inteira** e a animação não acontece. A forma correta é a do bloco acima.
 
> ⚠️ **Efeito de subir o botão.** O comentário diz "valor positivo = sobe", mas o valor `-2px` com `translate()` sem eixo move só na horizontal. Para subir o botão, use `translateY(-2px)`.
 
---
 
### Botões laterais e indicadores (bolinhas)
 
```css
.carrossel-btn{
    position: absolute;
    top: 50%;
    transform: translate(-50px);                   /* ⚠️ ver aviso abaixo */
    background: rgba(0, 0, 0, 0.45);
    color: white;
    border: 1px solid rgba(255, 255, 255, 0.3);
    font-size: 1.4rem;
    width: 46px;
    height: 46px;
    border-radius: 50%;
    cursor: pointer;
    z-index: 10;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: background 0.3s, transform 0.2s;
}
 
.carrossel-btn:hover{
    background: var(--accent-color);
    transform: translate(-50%) scale(1.1);         /* ⚠️ ver aviso abaixo */
}
 
.btn-prev{left: 15px;}
.btn-next{right: 15px;}
 
.carrossel-indicadores{
    position: absolute;
    bottom: 15px;
    left: 50%;
    transform: translate(-50%);
    display: flex;
    gap: 10px;
    z-index: 10;
}
 
.dot{
    width: 12px;
    height: 12px;
    border-radius: 50%;
    background-color: rgba(255, 255, 255, 0.5);
    cursor: pointer;
    transition: all 0.3s ease;                     /* ⚠️ estava escrito "transform: all" */
}
 
.dot.active, .dot:hover{
    background-color: var(--accent-color);
    transform: scale(1.2);
    width: 26px;
    border-radius: 12px;
}
```
 
> ⚠️ **Setas fora do centro vertical.** `top: 50%` joga a seta para a metade da altura, mas ela só fica centralizada se o deslocamento vertical for `-50%`. Com `translate(-50px)` (um único valor, eixo X), a seta sobe ou desce no lugar errado. O hover `translate(-50%) scale(1.1)` também deveria ser `translateY(-50%) scale(1.1)`. Forma correta:
> ```css
> .carrossel-btn { transform: translateY(-50%); }
> .carrossel-btn:hover { transform: translateY(-50%) scale(1.1); }
> ```
 
> ⚠️ **Propriedade errada nos dots.** `transform: all 0.3s ease` tem `all` e `0.3s` no lugar de um valor de transformação. O correto é `transition: all 0.3s ease;`. Como está, o navegador ignora a linha e a animação não existe.
 
---
 
### Título de seção e vitrine de produtos
 
```css
.titulo-secao{
    font-size: 1.8rem;
    margin-bottom: 1.5rem;
    border-left: 5px solid var(--accent-color);
    padding-left: 0.8rem;
}
 
.grid-produto{
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
    gap: 1.8rem;
}
 
.card-produto{
    background-color: var(--card-bg);
    border-radius: 12px;
    overflow: hidden;
    border: 1px solid var(--border-color);
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.5);
    transition: transform 0.3s, box-shadow 0.3s;
    display: flex;
    flex-direction: column;
}
 
.card-produto:hover{
    transform: translateY(-6px);                   /* ⚠️ estava translate(-6px) */
    box-shadow: 0 12px 20px rgba(0, 0, 0, 0.12);
}
 
.card-produto img{
    width: 100%;                                   /* ⚠️ estava width: 100 (sem unidade) */
    height: 260px;
    object-fit: cover;
    background-color: #f0f0f0;
}
 
.card-info{
    padding: 1.2rem;
    flex: 1;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
}
 
.card-info h3{
    font-size: 1.1rem;
    margin-bottom: 0.5rem;
}
 
.card-info .preco{
    font-size: 1.3rem;
    font-weight: bold;
    color: var(--accent-color);
    margin: 0.8rem 0;
}
```
 
#### Por que a grade se ajusta sozinha
 
`repeat(auto-fill, minmax(250px, 1fr))` cria o maior número de colunas que caiba na tela, com largura mínima de 250px e máxima de uma fração do espaço. Quando a tela diminui, as colunas quebram para a linha de baixo sem nenhum media query.
 
> ⚠️ **Classe errada na grade.** O CSS define `.grid-produto` (singular), mas o HTML usa `class="grid-produtos"` (plural). Como os nomes não batem, a grade **não recebe nenhum estilo**: os cards ficam empilhados em vez de formar colunas. Corrija o nome no CSS ou no HTML, mas use o mesmo nos dois.
 
> ⚠️ **`translate` sem eixo no hover do card.** `translate(-6px)` move o card para a esquerda, e não para cima. Para o efeito de elevação, use `translateY(-6px)`.
 
---
 
### Botões, carrinho e modal
 
```css
.btn-primary{
    background-color: var(--prymary-color);
    color: white;
    border: none;
    padding: 0.75rem 1.2rem;
    border-radius: 6px;
    cursor: pointer;
    font-weight: 600;
    transition: background 0.3s;                   /* ⚠️ estava 0.3 sem unidade */
}
 
.btn-primary:hover{
    background-color: var(--accent-color);
}
 
.btn-secundario{
    background-color: #6c757d;
    color: white;
    border: none;
    padding: 0.6rem 1rem;
    border-radius: 6px;
    cursor: pointer;
}
 
.btn-block{
    width: 100%;
}
 
.carrinho-flutuante{
    position: fixed;
    bottom: 25px;
    right: 25px;
    background-color: var(--accent-color);
    color: white;
    padding: 1rem 1.6rem;
    border-radius: 50%;
    cursor: pointer;
    font-weight: bold;
    box-shadow: 0 6px 15px rgba(0, 0, 0, 0.25);
    z-index: 1000;
}
 
.modal-content{
    background: white;
    padding: 2rem;
    border-radius: 12px;
    max-width: 550px;
    width: 90%;
    max-height: 85vh;                              /* nunca passa de 85% da altura da tela */
    display: flex;
    flex-direction: column;
}
 
.modal-header{
    display: flex;
    justify-content: space-between;
    align-items: center;
    border-bottom: 1px solid var(--border-color);
    padding-bottom: 1rem;
}
 
.fechar{
    font-size: 1.8rem;
    cursor: pointer;
}
 
.carrinho-corpo{
    flex: 1;
    overflow-y: auto;                              /* rolagem vertical só quando passar da altura */
    margin: 1rem 0;
}
 
.carrinho-item{
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 0.8rem 0;
    border-bottom: 1px solid #f0f0f0;              /* ⚠️ estava border-radius: 1px solid */
}
 
.carrinho-rodape{
    border-top: 1px solid var(--border-color);
    padding-top: 1rem;
    display: flex;
    justify-content: space-between;
    align-items: center;
}
```
 
> ⚠️ **O modal do carrinho não se esconde.** O HTML usa `class="modal"` no `#modal-carrinho`, mas essa classe **não tem regra no CSS**. Sem `display: none`, o modal aparece o tempo todo, cobrindo a página. Falta acrescentar:
> ```css
> .modal{
>     display: none;
>     position: fixed;
>     z-index: 1000;
>     left: 0; top: 0;
>     width: 100%; height: 100%;
>     background-color: rgba(0, 0, 0, 0.5);
>     align-items: center;
>     justify-content: center;
> }
> ```
> Com `display: flex` ligado pelo JavaScript, o modal volta a aparecer centralizado (o `.modal-content` já tem `display: flex` e largura de 90%).
 
> ⚠️ **Border-radius no lugar de border.** `border-radius: 1px solid #f0f0f0;` não é uma propriedade de borda. Como o valor não faz sentido para `border-radius`, a regra é descartada e o separador entre itens não aparece. Use `border-bottom`.
 
---
 
### Formulários e painéis privados
 
```css
.card-form{
    max-width: 420px;
    margin: 3rem auto;
    background: white;
    padding: 2.5rem;
    box-shadow: 0 6px 15px rgba(0, 0, 0, 0.8);
}
 
.card-form h2{
    margin-bottom: 1.5rem;
    text-align: center;
}
 
.form-group{
    margin-bottom: 1.2rem;
}
 
.form-group label{
    display: block;
    margin-bottom: 0.4rem;
    font-weight: 500;
}
 
.form-group input{
    width: 100%;
    padding: 0.75rem;
    border: 1px solid var(--border-color);
    border-radius: 6px;
}
 
.painel-escondido{
    display: none;
}
 
.topo-painel{
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 2rem;
}
```
 
> 💡 **Como o login mostra o painel.** Os dois blocos existem no HTML desde o início. O painel começa com a classe `painel-escondido` (`display: none`). Quando o JavaScript valida o login, ele remove essa classe do painel e adiciona `display: none` ao cartão de login. A página não troca de endereço: só mostra e esconde blocos.
 
---
 
### Tabelas, relatórios e impressão
 
```css
.tabela-container{
    overflow-x: auto;                              /* rolagem horizontal quando a tabela é larga */
}
 
.table{
    width: 100%;
    border-collapse: collapse;
    background: white;
    border-radius: 8px;
    overflow: hidden;
}
 
th, td{
    padding: 1rem;
    text-align: left;
    border-bottom: 1px solid var(--border-color);  /* ⚠️ falta o ponto e vírgula */
}
 
th{
    background-color: var(--prymary-color);
    color: white;
}
 
.card-relatorios{
    background: white;
    padding: 1.5rem;
    border-radius: 8px;
    margin-bottom: 2rem;
    border: 1px solid var(--border-color);
}
 
.acoes-relatorios{
    display: flex;
    gap: 1rem;
    margin-top: 1rem;
    flex-wrap: wrap;
}
 
.btn-relatorio{
    padding: 0.8rem 1.4rem;
    border-radius: 6px;
    border: none;
    color: white;
    font-weight: bold;
    cursor: pointer;
}
 
.btn-csv{background-color: #2196f3;}
.btn-excel{background-color: #4caf50;}
.btn-pdf{background-color: #e91e63;}
 
.cabecalho-relatorio-pdf{
    display: none;                                 /* some da tela; só aparece na impressão */
}
 
footer{
    background-color: var(--prymary-color);
    color: white;
    text-align: center;
    padding: 1.5rem;
    margin-top: 3rem;
}
```
 
#### Regra de impressão
 
```css
@media print{                                      /* regra que vale só na impressão */
    body *{                                        /* seleciona todos os elementos do body */
        visibility: hidden;                        /* esconde tudo */
    }
 
    #area-relatorio-impressao, #area-relatorio-impressao *{   /* seleciona o relatório e o que está dentro dele */
        visibility: visible;                       /* mostra só o relatório e o que está dentro dele */
    }
 
    #area-relatorio-impressao{                     /* bloco do relatório */
        position: absolute;                        /* tira do fluxo normal da página */
        left: 0;                                   /* encosta na borda esquerda */
        top: 0;                                    /* encosta no topo */
        width: 100%;                               /* ocupa a largura toda */
    }
 
    .cabecalho-relatorio-pdf{                      /* cabeçalho do relatório */
        display: block;                            /* o cabeçalho aparece na impressão */
        margin-bottom: 20px;                       /* espaço abaixo do cabeçalho */
        text-align: center;                        /* centraliza o texto */
    }
}
```
 
> 💡 **Por que `visibility` e não `display`.** `visibility: hidden` esconde o elemento mas mantém o espaço dele. Como o relatório é posicionado com `position: absolute` e `top: 0`, o resto da página não atrapalha a impressão. Usar `display: none` no `body *` quebraria a estrutura, porque os filhos do relatório também sumiriam.
 
> ⚠️ **A regra `@media print` só funciona se o cabeçalho tiver o mesmo nome.** O CSS usa `.cabecalho-relatorio-pdf`, mas o HTML da aula usa `cabecalhos-relatorio-pdf` (com `s`). Com o nome errado, o cabeçalho continua escondido e não aparece no PDF.
 
---
 
### Nomes de classes divergentes
 
Esta é a lista de classes que aparecem no HTML ou no CSS com nomes diferentes. Cada linha é um estilo que **não é aplicado**:
 
| No HTML | No CSS | Efeito | Correção |
|---|---|---|---|
| `grid-produtos` | `.grid-produto` | A vitrine não vira grade | Usar o mesmo nome nos dois |
| `cabecalhos-relatorio-pdf` | `.cabecalho-relatorio-pdf` | Cabeçalho do PDF não aparece | Usar o mesmo nome nos dois |
| `acoes-relatorio` | `.acoes-relatorios` | Botões de relatório sem espaçamento | Usar o mesmo nome nos dois |
| `card-relatorio` | `.card-relatorios` | Cartão de relatório sem borda e sombra | Usar o mesmo nome nos dois |
| `modal` (sem regra) | — | Carrinho aparece o tempo todo | Acrescentar `.modal { display: none; ... }` |
| (tabelas sem classe) | `.table` | Estilo da tabela não é aplicado | Adicionar `class="table"` no `<table>` ou usar `table` no CSS |
 
> 💡 **Dica para evitar isso:** antes de terminar uma página, pesquise no CSS cada classe usada no HTML (`Ctrl + F`). Um nome que não aparece no CSS é um estilo que não vai funcionar.
 
---
 
### Erros comuns
 
| Erro | Causa / correção |
|---|---|
| Valor sem unidade (`width: 100`, `transition: ... 0.3`) | CSS exige unidade em medidas de tempo (`s`, `ms`) e de tamanho (`px`, `%`, `rem`). Sem ela, a declaração é ignorada |
| `transform` com um valor só | `translate(-6px)` move no eixo X. Para vertical, `translateY(...)` |
| Propriedade trocada | `border-radius: 1px solid` deveria ser `border-bottom` |
| Ponto e vírgula faltando | `border-bottom: 1px solid ...` sem `;` antes de outra regra quebra a seguinte |
| Classe com nome diferente | O estilo não é aplicado. Conferir com `Ctrl + F` |
 
---
 
### Referência rápida
 
```css
/* Overlay sobre a imagem */
.carrossel-overlay{ position: relative; z-index: 2; backdrop-filter: blur(4px); }
 
/* Seta centralizada na vertical */
.carrossel-btn{ position: absolute; top: 50%; transform: translateY(-50%); }
 
/* Grade responsiva de produtos */
.grid-produtos{ display: grid; grid-template-columns: repeat(auto-fill, minmax(250px, 1fr)); gap: 1.8rem; }
 
/* Modal escondido até o JS abrir */
.modal{ display: none; position: fixed; z-index: 1000; }
 
/* Imprimir só o relatório */
@media print{ body *{ visibility: hidden; } #area-relatorio-impressao, #area-relatorio-impressao *{ visibility: visible; } }
```
 
| Conceito | Função |
|---|---|
| `backdrop-filter` | Desfoca o fundo atrás de um elemento |
| `translateY(-50%)` | Centraliza na vertical um elemento posicionado com `top: 50%` |
| `repeat(auto-fill, minmax(...))` | Colunas que se ajustam à largura da tela |
| `overflow-y: auto` | Rolagem vertical só quando o conteúdo passa da altura |
| `visibility` na impressão | Esconde tudo sem alterar o layout |
 
## JavaScript da StyleStore: Geradores de Banners e Fotos em SVG (main.js)
 
### Ideia principal
 
O `js/main.js` da StyleStore começou com dois **geradores de imagem em código**. Em vez de depender de arquivos prontos, o JavaScript desenha um banner e as fotos dos produtos como **SVG**, gerado como texto e transformado em uma URL (`data:`) que pode ir direto para uma tag `<img>`.
 
| Função | O que gera |
|---|---|
| `gerarBannerSVG(titulo, subtitulo, index)` | Fundo do banner: gradiente, textura de bolinhas e dois círculos translúcidos |
| `gerarImagensSVG(nomeProduto, categoria, id)` | Foto de produto: gradiente da categoria, silhueta e o nome do produto |
| `BANNERS_DATA` | Lista com os 6 banners do carrossel (título, texto, link e imagem) |
| `iniciarCarrosselBanners()` | Monta os slides do carrossel no HTML (em andamento) |
 
> **Analogia:** um SVG é uma receita em texto ("trace uma linha até x=65, y=40; preencha com azul"). O navegador lê a receita e desenha a imagem na hora. Por isso ele não perde qualidade ao ser ampliado, diferente de JPEG ou PNG.
 
---
 
### Conceitos fundamentais
 
| Conceito | O que faz |
|---|---|
| **SVG** | Gráfico vetorial descrito em XML. Escalável sem perder nitidez |
| `<linearGradient>` | Degradê entre cores, definido em `<defs>` e reutilizado com `url(#id)` |
| `<pattern>` | Padrão que se repete (aqui, bolinhas) |
| `<path d="...">` | Forma desenhada por comandos: `M` (move sem desenhar), `L` (linha até um ponto), `Z` (fecha a forma) |
| `data:image/svg+xml;charset=utf-8,...` | Coloca o SVG direto na URL, sem arquivo |
| `encodeURIComponent(svg)` | Converte caracteres como `<`, `>` e `"` para que a URL seja válida |
| `index % tamanho` | Operador de resto. Faz as paletas se repetirem em ciclo |
 
---
 
### Código — gerarBannerSVG
 
```javascript
function gerarBannerSVG(titulo, subtitulo, index){   // cria o fundo de um banner como SVG (texto de imagem)
    const paletasBanner = [                          // lista de paletas de cores
        ['#0f2027', '#203a43', '#2c5364'],           // paleta 1
        ['#833ab4', '#fd1d1d', '#fcb045'],           // paleta 2
        ['#11998e', '#38ef7d', '#0575e6'],           // paleta 3
        ['#d31027', '#ea384d', '#7b4397'],           // paleta 4
        ['#000428', '#004e92', '#00c6ff'],           // paleta 5
        ['#4568dc', '#b06ab3', '#e84393'],           // paleta 6
    ];
 
    const cores = paletasBanner[index % paletasBanner.length];   // escolhe a paleta (cicla com %)
 
    const svg = `
<svg xmlns="http://www.w3.org/2000/svg" width="1200" height="400" viewBox="0 0 1200 400">
<defs>                                               <!-- área de definições reutilizáveis -->
  <linearGradient id="bannerGrad-${index}" x1="0%" y1="0%" x2="100%" y2="100%">   <!-- degradê da diagonal -->
    <stop offset="0%"   stop-color="${cores[0]}"/>   <!-- cor inicial -->
    <stop offset="50%"  stop-color="${cores[1]}"/>   <!-- cor do meio -->
    <stop offset="100%" stop-color="${cores[2]}"/>   <!-- cor final -->
  </linearGradient>
  <pattern id="pat-${index}" width="40" height="40" patternUnits="userSpaceOnUse">   <!-- padrão que se repete -->
    <circle cx="20" cy="20" r="2" fill="white" opacity="0.15"/>   <!-- bolinha branca quase transparente -->
  </pattern>
</defs>
<rect width="100%" height="100%" fill="url(#bannerGrad-${index})"/>   <!-- camada 1: degradê -->
<rect width="100%" height="100%" fill="url(#pat-${index})"/>         <!-- camada 2: bolinhas -->
<circle cx="1100" cy="80"  r="180" fill="white" opacity="0.05"/>     <!-- camada 3: círculo à direita -->
<circle cx="1100" cy="320" r="140" fill="white" opacity="0.05"/>     <!-- camada 4: círculo embaixo à direita -->
</svg>`;
 
    return `data:image/svg+xml;charset=utf-8,${encodeURIComponent(svg)}`;   // transforma o SVG em URL usável em <img>
}
```
 
#### Desmontando o banner
 
| Camada | Elemento | Função |
|---|---|---|
| 1 | `<rect ... fill="url(#bannerGrad)">` | Fundo com o degradê da paleta |
| 2 | `<rect ... fill="url(#pat)">` | Textura de bolinhas brancas quase invisíveis (`opacity="0.15"`) |
| 3 | `<circle cx="1100" cy="80" r="180">` | Círculo grande translúcido no canto superior direito |
| 4 | `<circle cx="1100" cy="320" r="140">` | Círculo menor no canto inferior direito |
 
> 💡 `index % paletasBanner.length` faz o banner 7 usar a paleta 1 de novo. Assim, o número de paletas não limita quantos banners podem ser gerados.
 
> ⚠️ **Atributos quebrados no SVG.** No código da aula, as duas `<rect>` estão com `width="100% height="100%"`, sem a aspas que fecha `100%`. O XML fica inválido e o navegador não desenha o fundo. A forma correta é `width="100%" height="100%"`. Também faltava a letra `n` em `patternUnits` (estava `patterUnits`).
 
> ⚠️ **Os parâmetros `titulo` e `subtitulo` não são usados.** A função recebe os textos, mas o SVG não desenha nenhum texto. Os textos aparecem no HTML (`.carrossel-overlay`), não na imagem. Ou os parâmetros são removidos, ou o SVG passa a desenhar o texto.
 
> ⚠️ **Comentário com caractere estranho.** A paleta 4 está com `Red &' Purple`. Num comentário não dá erro, mas o correto seria `Red & Purple`.
 
---
 
### Código — gerarImagensSVG
 
```javascript
function gerarImagemSVG(nomeProduto, categoria, id){  // cria a foto de um produto como SVG
    const paletas = {                                // paleta de cada categoria
        feminina:  ['#e84383', '#fd79a8', '#6c5ce7', '#d63031'],
        masculina: ['#0984e3', '#74b9ff', '#2d3436', '#00cec9'],
        infantil:  ['#00b894', '#55efc4', '#fdcb6e', '#e17055']
    };
 
    const cores = paletas[categoria] || ['#6c5ce7', '#a29bfe'];   // pega a paleta; se não existir, usa a padrão
    const cor1 = cores[id % cores.length];           // cor inicial do degradê (cicla pelo id)
    const cor2 = cores[(id + 1) % cores.length];     // cor final: a vizinha da inicial
 
    let icone = '';                                  // guarda o desenho da roupa
    if (categoria === 'feminina') {                  // desenho feminino
        icone = `<path d="M65,40 L95,40 L105,70 L90,70 L115,150 L45,150 L70,70 L55,70 Z" fill="none" stroke="white" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"/>`;
    } else if (categoria === 'masculina') {          // desenho masculino
        icone = `<path d="M50,40 L70,55 L80,40 L100,40 L110,55 L130,40 L140,80 L125,85 L125,150 L55,150 L55,85 L40,80 Z" fill="none" stroke="white" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"/>`;
    } else {                                         // desenho infantil (padrão)
        icone = `<path d="M55,45 L75,55 L105,55 L125,45 L135,75 L120,80 L120,150 L60,150 L60,80 L45,75 Z" fill="none" stroke="white" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"/>
                <circle cx="90" cy="100" r="10" fill="white" opacity="0.8"/>`;
    }
 
    const svg = `<svg xmlns="http://www.w3.org/2000/svg" width="300" height="320" viewBox="0 0 180 190">
        <defs>
            <linearGradient id="grad-${id}" x1="0%" y1="0%" x2="100%" y2="100%">   <!-- degradê do fundo -->
                <stop offset="0%" stop-color="${cor1}"/>
                <stop offset="100%" stop-color="${cor2}"/>
            </linearGradient>
        </defs>
        <rect width="100%" height="100%" fill="url(#grad-${id})"/>   <!-- fundo com o degradê -->
        <g>${icone}</g>                              <!-- desenho da roupa -->
        <text x="90" y="175" font-family="'Segoe UI', sans-serif" font-size="10" font-weight="bold" fill="white" text-anchor="middle" opacity="0.95">${nomeProduto}</text>   <!-- nome do produto -->
    </svg>`;
 
    return `data:image/svg+xml;charset=utf-8,${encodeURIComponent(svg)}`;   // devolve a imagem como URL
}
```
 
#### Desmontando a foto do produto
 
| Trecho | Função |
|---|---|
| `paletas[categoria] \|\| [...]` | Escolhe a paleta da categoria. Se a categoria não existir, usa uma paleta padrão |
| `cores[id % cores.length]` | Seleciona uma cor da paleta de forma previsível a partir do `id` do produto |
| `cores[(id + 1) % cores.length]` | A segunda cor é a vizinha da primeira, para o degradê ficar harmônico |
| `icone` | Silhueta de roupa diferente por categoria, desenhada com `path` |
| `<text>` | Escreve o nome do produto na parte de baixo da imagem |
 
> ⚠️ **Operador errado.** A linha `cores[id & cores.length]` usa `&` (E bit a bit), e não `%` (resto da divisão). Isso gera índices fora do esperado: com 4 cores, `id & 4` vale `0` ou `4`, e o `4` estoura o array (vira `undefined`). A correção é `%`, como está no bloco acima. O comentário da aula também dizia que `%` "calcula o tamanho do Array", o que está errado: `%` devolve o **resto** da divisão.
 
> ⚠️ **Caminho de desenho quebrado no vestido.** O primeiro `path` estava escrito como `icone = \`path d="M65,40 ... 70,70 2" fill="nome" ...\`:
> - falta o `<` no início da tag;
> - `fill="nome"` deveria ser `fill="none"`;
> - o final `70,70 2"` não é um comando válido de `d`. Use `Z` para fechar a forma.
 
> ⚠️ **Ícone sem a tag `<g>` correta.** A aula usa `<g transform="translate(0, 0)">`. Funciona, mas o `translate(0, 0)` não move nada. Pode ser retirado sem efeito visual.
 
> 💡 **O `id` precisa ser único por página.** Os IDs `grad-${id}` dos gradientes são usados dentro do SVG. Se duas imagens da mesma página usarem o mesmo `id`, o navegador pode aplicar o gradiente errado. Como cada produto tem seu próprio `id`, o problema não ocorre.
 
---
 
### Código — BANNERS_DATA (carrossel)
 
```javascript
const BANNERS_DATA = [                               // lista com os dados dos 6 banners do carrossel
    {
        titulo: "Coleção Exclusiva 2026",            // título que aparece no banner
        subtitulo: "Descubra as principais tendências da moda com frete grátis para todo Brasil.",   // texto do banner
        link: "feminina.html",                       // para onde o botão leva
        textoBtn: "Ver moda Feminina",               // texto do botão
        imagem: "img/banner1.png"                    // imagem do banner
    },
    // ... banners 2 a 5 seguem o mesmo formato ...
    {
        titulo: "Elegância & Alfaiataria",           // título do sexto banner
        subtitulo: "Blazers, saias e ternos sob medida para ocasiões especiais e trabalho.",
        link: "feminina.html",
        textoBtn: "Ver Coleção Festas",
        imagem: "img/banner6.png"
    }
];
```
 
> ⚠️ **Textos com erros de digitação.** Esses textos aparecem na tela do cliente, então vale corrigir:
> - "Aproveita descontos imperdiveis de  até 40% OFF" → "Aproveite descontos imperdíveis de até 40% OFF"
> - "Blazers, salas e ternos" → "Blazers, saias e ternos" (saias, não salas)
> - "ocasiôes especias" → "ocasiões especiais"
> - "Elegância & Alfaitaria" → "Elegância & Alfaiataria"
 
---
 
### Código — iniciarCarrosselBanners (em andamento)
 
```javascript
let slideAtual = 0;                                  // índice do slide que está aparecendo
let intervaloCarrossel = null;                       // guarda o timer da troca automática
 
function iniciarCarrosselBanners(){                  // monta os slides e os indicadores
    const wrapper = document.getElementById("carrossel-slides");          // área dos slides
    const indicadores = document.getElementById("carrossel-indicadores"); // área das bolinhas
 
    if (!wrapper || !indicadores) return;            // ⚠️ esta condição está correta; sai se faltar algum elemento
 
    wrapper.innerHTML = BANNERS_DATA.map((b, i) => `<div class="carrossel-slide">   // cria um slide por banner
        <img src="${b.imagem}" alt="${b.titulo}" onerror="this.onerror=null; this.src=gerarBannerSVG(encodeURIComponent('${b.titulo}'), encodeURIComponent('${b.subtitulo}'), ${i});">   <!-- se a imagem falhar, usa o SVG -->
        <div class="carrossel-overlay">              <!-- caixa de texto sobre a imagem -->
            <h2>${b.titulo}</h2>                     <!-- título -->
            <p>${b.subtitulo}</p>                    <!-- subtítulo -->
            <a href="${b.link}" class="btn-banner">${b.textoBtn}</a>   <!-- botão do banner -->
        </div>
    </div>`).join('');                               // junta os slides em um texto só
 
    indicadores.innerHTML = BANNERS_DATA.map((_, i) => `   // cria uma bolinha por banner
        <span class="dot ${i===0 ? 'active' : ''}" onclick="irParaSlide(${i})"></span>   <!-- a primeira começa ativa -->
    `).join('');
 
    iniciarCarrosselAuto();                          // liga a troca automática
}
```
 
#### Desmontando o carrossel
 
| Trecho | Função |
|---|---|
| `getElementById(...)` | Busca os dois contêineres no HTML pelo `id` |
| `BANNERS_DATA.map((b, i) => ...)` | Percorre o array e gera um `<div class="carrossel-slide">` por banner. `i` é a posição |
| `.join('')` | Junta os 6 blocos em uma única string, para inserir de uma vez no `innerHTML` |
| `onerror="..."` | Se a imagem `img/bannerN.png` não existir, troca pelo banner gerado em SVG |
| `<a href="${b.link}">` | Botão do banner que leva à categoria certa |
 
> ⚠️ **A condição do `if` está invertida.** A linha `if (!wrapper || indicadores) return;` faz a função **parar** quando o indicador **existe** (o que é o caso normal). O correto é verificar se o indicador **não existe**: `if (!wrapper || !indicadores) return;`. Com o erro, o carrossel nunca é montado.
 
> ⚠️ **Nome de função errado no `onerror`.** O atributo chama `gerarBannersSVG` (com `s`), mas a função criada se chama `gerarBannerSVG` (sem `s`). Quando a imagem não carrega, o navegador tenta chamar uma função inexistente e o erro aparece no console. Além disso, o `onerror` passa o título **já codificado** com `encodeURIComponent`, e a função não usa esses parâmetros (ver aviso acima).
 
> ⚠️ **Aspas dentro do atributo.** O `onerror` usa aspas simples dentro de aspas duplas (`'${b.titulo}'`). Se um título tiver apóstrofo (por exemplo "Criança's"), a sintaxe quebra. Para evitar, escape o texto ou gere a imagem sem passar o título pelo HTML.
 
> 💡 **Ainda faltam** os indicadores (bolinhas), as funções `mudarSlide()`, `pausarCarrossel()` e `iniciarCarrosselAuto()`, e `renderizarDestaques()`, `renderizarCategoria()` e as funções de sessão. Todas são chamadas pelo HTML das páginas e serão escritas nas próximas aulas.
 
---
 
### Erros comuns
 
| Erro | Causa / correção |
|---|---|
| Imagem não aparece | Atributo `width` ou `height` com aspas quebradas. Conferir `"100%"` com aspas nos dois lados |
| SVG com `&` cru | Em XML, `&` precisa ser `&amp;`. O `encodeURIComponent` já resolve isso no caminho da URL |
| Índice `undefined` na paleta | Usar `&` em vez de `%`. Conferir o operador |
| Carrossel vazio | Condição `if` invertida. Usar `!indicadores` |
| `Uncaught ReferenceError: gerarBannersSVG is not defined` | Nome da função com `s` sobrando |
 
---
 
### Referência rápida
 
```javascript
// Resto da divisão: cicla pelas paletas
const cor = paletas[index % paletas.length];
 
// Transformar um SVG em URL usável em <img src>
const url = `data:image/svg+xml;charset=utf-8,${encodeURIComponent(svg)}`;
 
// Gerar HTML de vários itens de uma vez
const html = lista.map(item => `<div>${item.nome}</div>`).join('');
```
 
| Conceito | Função |
|---|---|
| SVG | Imagem vetorial desenhada por código |
| `data:` URL | Imagem embutida na própria string |
| `encodeURIComponent` | Torna o SVG seguro para ir dentro de uma URL |
| `%` | Resto da divisão (cicla índices) |
| `&` | E bit a bit. Não use para índices de array |
| `.map().join('')` | Gera o HTML de uma lista |
 
## JavaScript da StyleStore — Continuação: Carrossel, Catálogo, Carrinho e LocalStorage (main.js)
 
### Continuação
 
Esta seção continua o `main.js` a partir do `iniciarCarrosselBanners()`. Os geradores de SVG já documentados acima foram revisados nesta versão e os erros de aspas, `patterUnits`, `&` no índice e o caminho do vestido estão corrigidos.
 
| Bloco | Funções |
|---|---|
| Controle do carrossel | `atualizarPosicaoCarrossel`, `mudarSlide`, `irParaSlide`, `iniciarCarrosselAuto`, `pausarCarrossel` |
| Catálogo | `gerarProdutos` (60 produtos: 20 por categoria) |
| Vitrine | `renderizarDestaques`, `renderizarCategoria`, `montarHTMLProdutos` |
| Carrinho | `adicionarAoCarrinho`, `atualizarContadorCarrinho`, `abrirModalCarrinho`, `fecharModalCarrinho` |
| Persistência | `carrinho` e `pedidosRegistrados` com `localStorage` |
 
---
 
### Controle do carrossel
 
```javascript
function atualizarPosicaoCarrossel(){               // move a faixa e marca a bolinha atual
    const wrapper = document.getElementById("carrossel-slides");   // faixa dos slides
    const dots = document.querySelectorAll(".carrossel-indicadores .dot");   // todas as bolinhas
    if (!wrapper) return;                            // sai se a faixa não existe
 
    wrapper.style.transform = `translateX(-${slideAtual * 100}%)`;   // desloca a faixa para o slide atual
 
    dots.forEach((dot, index) => {                   // percorre as bolinhas
        if (index === slideAtual) {                  // é a bolinha do slide atual?
            dot.classList.add("active");             // marca como ativa
        } else {
            dot.classList.remove("active");          // remove a marcação
        }
    });
}
 
function mudarSlide(direcao) {                       // avança (1) ou volta (-1)
    slideAtual += direcao;                           // soma a direção ao índice
    if (slideAtual >= BANNERS_DATA.length) {         // passou do último?
        slideAtual = 0;                              // volta para o primeiro
    } else if (slideAtual < 0) {                     // passou do primeiro?
        slideAtual = BANNERS_DATA.length - 1;        // vai para o último
    }
    atualizarPosicaoCarrossel();                     // atualiza a tela
}
 
function irParaSlide(index) {                        // vai direto para um slide (clique na bolinha)
    slideAtual = index;                              // define o índice
    atualizarPosicaoCarrossel();                     // atualiza a tela
}
 
function iniciarCarrosselAuto() {                    // liga a troca automática
    pausarCarrossel();                               // garante que não há dois timers
    intervaloCarrossel = setInterval(() => {         // cria o timer
        mudarSlide(1);                               // avança um slide
    }, 4500);                                        // a cada 4,5 segundos
}
 
function pausarCarrossel() {                         // para a troca automática
    if (intervaloCarrossel) {                        // se há timer ativo
        clearInterval(intervaloCarrossel);           // ⚠️ o nome certo é intervaloCarrossel (na versão original estava com erro)
        intervaloCarrossel = null;                   // limpa a variável
    }
}
```
 
#### Desmontando o carrossel
 
| Trecho | Função |
|---|---|
| `translateX(-${slideAtual * 100}%)` | Desloca a faixa de slides. Cada slide ocupa 100% da largura, então o índice vira porcentagem |
| `% BANNERS_DATA.length` (com `if`) | Volta ao primeiro slide depois do último, e vice-versa |
| `setInterval(..., 4500)` | Troca automática. O `pausarCarrossel()` é chamado pelo `onmouseenter` do HTML |
| `dot.classList.add("active")` | Marca a bolinha do slide atual |
 
> ⚠️ **Nome de variável diferente.** A variável declarada no topo é `intervaloCarrossel`, mas `pausarCarrossel` usa `intervaloCarrosel` (sem o `s` do meio). Como a variável não existe com esse nome, `if (intervaloCarrosel)` é sempre falso e o `clearInterval` nunca roda. O carrossel continua trocando mesmo com o mouse em cima, e cada chamada cria mais um timer. Correção:
> ```javascript
> function pausarCarrossel() {
>     if (intervaloCarrossel) {
>         clearInterval(intervaloCarrossel);
>         intervaloCarrossel = null;
>     }
> }
> ```
 
---
 
### Catálogo — gerarProdutos
 
A função cria 60 produtos em um único Array, com 20 de cada categoria. Cada produto recebe uma imagem SVG gerada por `gerarImagemSVG`:
 
```javascript
function gerarProdutos(){                            // cria os 60 produtos (20 por categoria)
    const lista = [];                                // Array que receberá os produtos
 
    const nomesFem = [                               // nomes dos produtos femininos
        "Vestido Midi Floral", "Blazer Alfaiataria", /* ... 20 nomes ... */
    ];
    nomesFem.forEach((nome, i) => {                  // percorre cada nome
        const id = 100 + i;                          // id da faixa feminina (100 a 119)
        lista.push({                                 // adiciona o produto na lista
            id: id,                                  // código do produto
            nome: nome,                              // nome
            categoria: "feminina",                   // categoria
            preco: parseFloat((89.90 + i * 12.50).toFixed(2)),   // preço cresce a cada item
            imagem: gerarImagemSVG(nome, "feminina", id)         // foto gerada em SVG
        });
    });
 
    // masculina: ids 200 + i, preço 79.90 + i * 14.00
    // infantil:  ids 300 + i, preço 49.90 + i * 10.00
 
    return lista;                                    // devolve os 60 produtos
}
 
const PRODUTOS = gerarProdutos();                    // cria a lista uma vez, ao carregar o arquivo
```
 
> 💡 **Faixas de id.** Feminina usa 100 a 119, masculina 200 a 219 e infantil 300 a 319. Essa separação evita que um id de categoria seja confundido com outro. A função `renderizarDestaques` usa posições fixas do array (`PRODUTOS[20]`, `PRODUTOS[40]`), então ela depende da ordem em que as categorias são geradas.
 
---
 
### Vitrine — renderizarDestaques, renderizarCategoria e montarHTMLProdutos
 
```javascript
function renderizarDestaques(){                      // mostra os produtos em destaque na Home
    const container = document.getElementById("grid-destaques");   // área da vitrine
    if (!container) return;                          // ⚠️ o id no HTML é grid-destaque (sem s)
 
    const destaques = [                              // escolhe 8 produtos pelas posições
        PRODUTOS[0], PRODUTOS[1],
        PRODUTOS[20], PRODUTOS[21],
        PRODUTOS[40], PRODUTOS[41],
        PRODUTOS[5], PRODUTOS[25],
    ];
 
    container.innerHTML = montarHTMLProdutos(destaques);   // monta o HTML e coloca na tela
    atualizarContadorCarrinho();                     // atualiza o número do carrinho
}
 
function renderizarCategoria(categoria, idContainer){   // mostra os produtos de uma categoria
    const container = document.getElementById(idContainer);   // área onde os produtos aparecem
    if (!container) return;                          // sai se a área não existe
 
    const filtrados = PRODUTOS.filter(p => p.categoria === categoria);   // só os produtos da categoria
    container.innerHTML = montarHTMLProdutos(filtrados);   // monta e mostra
    atualizarContadorCarrinho();                     // atualiza o carrinho
}
 
function montarHTMLProdutos(lista){                  // transforma uma lista de produtos em HTML
    return lista.map(p => `                          // um bloco para cada produto
        <div class="card-produto">                   <!-- cartão do produto -->
            <img src="${p.imagem}" alt="${p.nome}">  <!-- foto -->
            <div class="card-info">                  <!-- área de texto -->
                <h3>${p.nome}</h3>                   <!-- nome -->
                <div class="preco">R$ ${p.preco.toFixed(2)}</div>   <!-- preço com 2 casas -->
                <button class="btn-primary btn-block" onclick="adicionarAoCarrinho(${p.id})">   <!-- botão que chama o carrinho -->
                    Adicionar ao Carrinho
                </button>
            </div>
        </div>
    `).join('');                                     // junta todos os blocos
}
```
 
#### Desmontando a vitrine
 
| Trecho | Função |
|---|---|
| `PRODUTOS.filter(p => p.categoria === categoria)` | Cria um novo Array só com os itens da categoria |
| `montarHTMLProdutos(lista)` | Recebe qualquer Array de produtos e devolve o HTML pronto |
| `.map(...).join('')` | Gera um bloco por produto e junta tudo em uma string |
| `onclick="adicionarAoCarrinho(${p.id})"` | Passa o id do produto para a função do carrinho |
| `p.preco.toFixed(2)` | Mostra o preço com duas casas decimais |
 
> ⚠️ **Função declarada duas vezes.** Existe uma versão de `renderizarDestaques` mais acima, que sorteia 20 produtos com `Math.random`. Como as duas têm o mesmo nome, a segunda declaração substitui a primeira. Remova uma delas para o código ficar claro.
 
> ⚠️ **id do container diferente do HTML.** A função procura `grid-destaques` (com `s`), mas o `index.html` usa `id="grid-destaque"` (sem `s`). `getElementById` devolve `null`, o `if (!container) return;` encerra a função e a vitrine da Home fica vazia. Use o mesmo id nos dois lugares.
 
> ⚠️ **`renderizarCategoria` recebe só um argumento nas páginas de categoria.** O `feminina.html`, por exemplo, chama `renderizarCategoria('feminina')`, sem o segundo argumento (`idContainer`). Com isso, `getElementById(undefined)` devolve `null` e a página não mostra nenhum produto. A chamada correta é:
> ```javascript
> renderizarCategoria('feminina', 'grid-feminina');
> ```
> O mesmo vale para `masculina` (`grid-masculina`) e `infantil` (`grid-infantil`).
 
---
 
### Carrinho — adicionar, contador e modal
 
```javascript
function adicionarAoCarrinho(idProduto){             // adiciona um produto ao carrinho pelo id
    const produto = PRODUTOS.find(p => p.id === idProduto);          // acha o produto na lista
    const itemNoCarrinho = carrinho.find(i => i.id === idProduto);   // verifica se já está no carrinho
 
    if (itemNoCarrinho) {                            // já está no carrinho?
        itemNoCarrinho.qtd += 1;                     // soma 1 na quantidade
    } else {
        carrinho.push({ id: produto.id, nome: produto.nome, preco: produto.preco, qtd: 1 });   // novo item com quantidade 1
    }
 
    salvarDadosLocal();                              // grava o carrinho
    alert(`"${produto.nome}" foi adicionado ao carrinho`);   // avisa o usuário
}
 
function atualizarContadorCarrinho(){               // mostra o total de itens no botão do carrinho
    const countEl = document.getElementById("carrinho-qtd");   // número do carrinho
    if (countEl) {                                   // se o elemento existe
        const totalItens = carrinho.reduce((acc, item) => acc + item.qtd, 0);   // soma as quantidades
        countEl.innerText = totalItens;              // escreve o total
    }
}
 
function abrirModalCarrinho(){                       // abre o modal do carrinho
    renderizarItensModal();                          // atualiza a lista antes de abrir
    document.getElementById("modal-carrinho").style.display = "flex";   // mostra o modal
}
 
function fecharModalCarrinho(){                      // fecha o modal do carrinho
    document.getElementById("modal-carrinho").style.display = "none";   // esconde o modal
}
 
function renderizarItensModal(){
    // ⚠️ função ainda vazia nesta versão (ver a seção de Carrinho, Checkout e Área do Cliente)
}
```
 
#### Desmontando o carrinho
 
| Trecho | Função |
|---|---|
| `PRODUTOS.find(p => p.id === idProduto)` | Localiza o produto pelo id. Retorna `undefined` se não existir |
| `carrinho.find(i => i.id === idProduto)` | Verifica se o produto já está no carrinho |
| `carrinho.push({...})` | Adiciona um item novo com quantidade 1 |
| `reduce((acc, item) => acc + item.qtd, 0)` | Soma as quantidades de todos os itens. O `0` é o valor inicial |
| `style.display = "flex"` | Mostra o modal. O CSS usa `display: none` como estado padrão |
 
> ⚠️ **`renderizarItensModal` está vazia.** Ao abrir o carrinho, o modal aparece sem nenhum item e sem total. O `#carrinho-total` do HTML nunca é atualizado. Essa função precisa montar a lista de itens e somar o total.
 
> ⚠️ **`finalizarCompra()` ainda não existe.** O botão "Finalizar Compra" do HTML chama essa função, que não foi declarada. O clique gera erro no console e nada acontece.
 
> ⚠️ **Nome de pedido com ponto e vírgula faltando e texto com erro.** No primeiro item de `pedidosRegistrados` o status está escrito `"Em trasnporte"` (deveria ser "Em transporte"), e em `itens` aparece `"Camisa Polo Cottom"` (deveria ser "Cotton").
 
---
 
### Persistência com localStorage
 
```javascript
let carrinho = JSON.parse(localStorage.getItem("carrinho_store")) || [];   // lê o carrinho salvo; se não houver, começa vazio
let pedidosRegistrados = JSON.parse(localStorage.getItem("pedidos_store")) || [   // lê os pedidos; se não houver, usa a lista padrão
    { id: 1001, cliente: "Maria Silva", email: "maria@email.com", data: "2026-11-01",
      total: 189.90, status: "Em transporte", itens: "Vestido Midi Floral (1x)" },
    { id: 1002, cliente: "João Souza", email: "joao@email.com", data: "2026-11-02",
      total: 249.90, status: "Aprovado", itens: "Camisa Polo Cotton (2x)" }
];
 
function salvarDadosLocal(){                         // grava carrinho e pedidos no navegador
    localStorage.setItem("carrinho_store", JSON.stringify(carrinho));          // carrinho em texto
    localStorage.setItem("pedidos_store", JSON.stringify(pedidosRegistrados)); // pedidos em texto
    atualizarContadorCarrinho();                     // atualiza o número na tela
}
```
 
#### Desmontando a persistência
 
| Trecho | Função |
|---|---|
| `localStorage.getItem(...)` | Lê o texto salvo no navegador. Devolve `null` se a chave não existir |
| `JSON.parse(...)` | Transforma o texto de volta em Array ou objeto |
| `|| [...]` | Se não houver nada salvo, usa a lista padrão |
| `JSON.stringify(...)` | Transforma o Array em texto antes de salvar, porque `localStorage` só guarda texto |
 
> ⚠️ **Chave de pedidos diferente.** A leitura usa `"pedidos_store"` e a gravação usa `"pedido_store"` (sem o `s`). Os pedidos gravados nunca são lidos de volta: a cada recarga, a página volta à lista padrão. Use a mesma chave nos dois lugares: `"pedidos_store"`.
 
> 💡 **Por que o carrinho precisa de localStorage.** Em um site com várias páginas, cada página HTML é carregada de novo e as variáveis em memória se perdem. O `localStorage` mantém o carrinho entre as páginas, porque ele fica salvo no navegador.
 
---
 
### Pendências desta parte
 
| Item | Situação |
|---|---|
| `renderizarItensModal()` | Função vazia. Precisa listar os itens e atualizar `#carrinho-total` |
| `finalizarCompra()` | Não declarada. O botão do modal chama essa função |
| `mudarSlide` / `irParaSlide` nos dots | Já funcionam; faltou ligar o `onclick` dos dots no HTML gerado (já está no `iniciarCarrosselBanners`) |
| Links `Masculina.html` e `Infantil.html` | Com letra maiúscula, mas os arquivos são `masculina.html` e `infantil.html`. Em servidores Linux, o link quebra |
| Título "Lança,emtos de verão" | Vírgula no lugar do "ç" e erro de digitação. Use "Lançamentos de verão" |
| Botão "Comprar" da vitrine antiga | Texto com "carrrinho" e alerta com o id do produto. A versão atual usa "Adicionar ao Carrinho" |
 
## JavaScript da StyleStore — Carrinho, Checkout e Área do Cliente (main.js)
 
### Novidades desta versão
 
Esta versão completa o que estava pendente na seção anterior:
 
| Item | Situação |
|---|---|
| `renderizarItensModal()` | Implementada: lista os itens e calcula o total |
| `removerDoCarrinho(id)` | Nova: remove um item e salva |
| `finalizarCompra()` | Nova: cria o pedido e grava em `pedidosRegistrados` |
| Login e sessão do cliente | Novas: `realizarLoginCliente`, `verificarSessaoCliente`, `carregarTabelaPedidosClientes`, `realizarLogout` |
| Chave do `localStorage` dos pedidos | Corrigida: agora `pedidos_store` nos dois lugares |
 
---
 
### Renderizar o carrinho no modal
 
```javascript
function renderizarItensModal(){                     // monta a lista de itens do carrinho dentro do modal
    const container = document.getElementById("carrinho-itens");   // área onde os itens aparecem
    const totalEl = document.getElementById("carrinho-total");     // elemento onde o total aparece
 
    if (carrinho.length === 0){                      // se o carrinho está vazio
        container.innerHTML = "<p>Seu carrinho está vazio.</p>";   // mostra a mensagem de vazio
        totalEl.innerHTML = "0.00";                  // deixa o total zerado
        return;                                      // sai da função
    }
 
    container.innerHTML = carrinho.map(item => `     // cria um bloco HTML para cada item
        <div class="carrinho-item">                  // linha do item
            <div>
                <strong>${item.nome}</strong><br>    // nome do produto
                <small>Qtd: ${item.qtd} x R$ ${item.preco.toFixed(2)}</small>   // quantidade e preço unitário
            </div>
            <div>
                <strong>R$ ${(item.preco * item.qtd).toFixed(2)}</strong>       // subtotal do item
                <button onclick="removerDoCarrinho(${item.id})"                 // botão que remove o item
                        style="background:none; border:none; color:red; cursor:pointer; margin-left:10px;">x</button>
            </div>
        </div>
    `).join('');                                     // junta todos os blocos em um texto só
 
    const total = carrinho.reduce((acc, i) => acc + (i.preco * i.qtd), 0);   // soma todos os subtotais
    total.innerHTML = total.toFixed(2);              // ⚠️ escreve em um número; o certo seria totalEl.innerHTML
}
```
 
#### Desmontando
 
| Trecho | Função |
|---|---|
| `carrinho.length === 0` | Mostra a mensagem de carrinho vazio e zera o total |
| `.map(...).join('')` | Gera uma linha por item e insere tudo de uma vez |
| `item.preco * item.qtd` | Subtotal do item |
| `reduce(..., 0)` | Soma os subtotais. O `0` é o valor inicial |
 
> ⚠️ **Erro de HTML na linha do item.** A abertura da `div` está escrita como `<div> class="carrinho-item">`, sem o `<` antes de `div` e com o `class` solto no texto. O navegador mostra o texto "class=..." na tela, e o estilo do item não é aplicado. Correção: `<div class="carrinho-item">`.
 
> ⚠️ **Estilo do botão sem aspas.** `style=backgroud:none; ...` não tem aspas e tem `backgroud` no lugar de `background`. O estilo é ignorado. Correção: `style="background:none; border:none; color:red; cursor:pointer; margin-left:10px;"`.
 
> ⚠️ **Total nunca aparece.** A última linha escreve `total.innerHTML = total.toFixed(2)`, mas `total` é um número, não um elemento. O valor é calculado e descartado. O texto correto é `totalEl.innerHTML = total.toFixed(2);`.
 
> ⚠️ **Parágrafo mal fechado.** `"<p>Seu carrinho está vazio.<p>"` abre `<p>` de novo no lugar de fechar. Use `</p>`.
 
---
 
### Remover item e finalizar a compra
 
```javascript
function removerDoCarrinho(idProduto){               // remove um produto do carrinho pelo id
    carrinho = carrinho.filter(item => item.id !== idProduto);   // mantém todos, menos o que tem esse id
    salvarDadosLocal();                              // grava a alteração no localStorage
    renderizarItensModal();                          // atualiza a lista na tela
}
 
function finalizarCompra() {                         // ação do botão "Finalizar Compra"
    if (carrinho.length === 0) return alert("Seu carrinho está vazio");   // não deixa finalizar vazio
 
    const usuarioLogado = JSON.parse(localStorage.getItem("usuario_logado"));   // lê o cliente logado
 
    if (!usuarioLogado) {                            // se ninguém está logado
        alert("Por favor, faça login na Área do Cliente para concluir a compra.");
        fecharModalCarrinho();                       // fecha o modal
        window.location.href = "cliente.html";       // leva para a área do cliente
        return;                                      // encerra a função
    }
 
    const totalCalculado = carrinho.reduce((acc, i) => acc + (i.preco * i.qtd), 0);   // total da compra
    const novoPedido = {                             // cria o objeto do pedido
        id: 1000 + pedidosRegistrados.length + 1,    // número do pedido
        cliente: usuarioLogado.nome,                 // nome do cliente
        email: usuarioLogado.email,                  // e-mail do cliente
        data: new Date().toISOString().split('T')(0),   // ⚠️ deveria ser split('T')[0]
        total: totalCalculado,                       // valor total
        status: "Aprovado",                          // status inicial
        itens: carrinho.map(i => `${i.nome} (${i.qtd}x)`).join(',')   // lista de itens em texto
    };
 
    pedidosRegistrados.push(novoPedido);             // adiciona o pedido na lista
    carrinho = [];                                   // esvazia o carrinho
    salvarDadosLocal();                              // grava pedidos e carrinho
    fecharModalCarrinho();                           // fecha o modal
 
    alert(`Compra realizada com sucesso. Nº do pedido: #${novoPedido.id}`);   // avisa o cliente
    window.location.href = "cliente.html";           // vai para a área do cliente
}
```
 
#### Desmontando
 
| Trecho | Função |
|---|---|
| `filter(item => item.id !== idProduto)` | Mantém todos os itens, exceto o que foi removido |
| `usuario_logado` | Lê o cliente que fez login. Se não existir, manda para a área do cliente |
| `toISOString().split('T')` | Separa a data e a hora pelo `T` |
| `carrinho = []` | Esvazia o carrinho depois do pedido |
| `window.location.href` | Muda de página para a área do cliente |
 
> ⚠️ **Chamada de função com parênteses errados.** `split('T')(0)` tenta chamar o resultado de `split` como função. O resultado é um Array, então isso gera `TypeError: ... is not a function` e a compra não é finalizada. Correção: `split('T')[0]`, que pega a primeira parte (a data).
 
> ⚠️ **`id` do pedido pode repetir.** O cálculo `1000 + pedidosRegistrados.length + 1` depende da quantidade de pedidos. Se um pedido for apagado no futuro, o próximo id pode ser igual a um já existente. Para um id único, use `Date.now()` ou um contador salvo no `localStorage`.
 
---
 
### Login, sessão e pedidos do cliente
 
```javascript
function realizarLoginCliente(event){                // função do formulário de login
    event.preventDefault();                          // impede a página de recarregar
    const email = document.getElementById("cliente-email").value;   // pega o e-mail digitado
 
    const usuario = {                                // cria o objeto do usuário
        nome: email.split('@')[0],                   // nome = parte antes do @
        email: email                                 // e-mail completo
    };
 
    localStorage.setItem("usuario_logado", JSON.stringify(usuario));   // salva o login
    verificarSessaoCliente();                        // atualiza a tela
}
 
function verificarSessaoCliente(){                   // decide se mostra o login ou o painel
    const usuario = JSON.parse(localStorage.getItem("ususario_logado"));   // ⚠️ chave com erro de digitação
    const boxLogin = document.getElementById("box-login");          // bloco do formulário
    const painel = document.getElementById("painel-cliente");       // bloco do painel
 
    if (!boxLogin || !painel) return;                // se algum bloco não existe, sai
 
    if (usuario){                                    // se há usuário logado
        boxLogin.style.display = "none";             // esconde o login
        painel.style.display = "block";              // mostra o painel
        document.getElementById("nome-usuario-logado").innerText = usuario.nome;   // mostra o nome
        carregarTabelaPedidosClientes(usuario.email);   // carrega os pedidos do cliente
    } else {                                         // se não há usuário
        boxLogin.style.display = "block";            // mostra o login
        painel.style.display = "none";               // esconde o painel
    }
}
 
function carregarTabelaPedidosClientes(emailCliente){   // preenche a tabela de pedidos
    const tbody = document.getElementById("tabela-pedidos-cliente");   // corpo da tabela
    if (!tbody) return;                              // se a tabela não existe, sai
 
    const meusPedidos = pedidosRegistrados.filter(p => p.email === emailCliente);   // só os pedidos deste cliente
 
    if (meusPedidos.length === 0){                   // se não há pedidos
        tbody.innerHTML = "<tr><td colspan='S'>Nenhum pedido encontrado.</td></tr>";   // ⚠️ colspan deveria ser número
        return;
    }
 
    tbody.innerHTML = meusPedidos.map(p => `         // cria uma linha para cada pedido
        <tr>
            <td>#${p.id}</td>                        // número do pedido
            <td>#${p.data}</td>                      // ⚠️ o # aqui não deveria existir
            <td>#${p.itens}</td>                     // ⚠️ o # aqui não deveria existir
            <td>#${p.total.toFixed(2)}</td>          // ⚠️ o # aqui não deveria existir
            <td><strong style="color:var(--sucess-color);">${p.status}</strong></td>   // ⚠️ nome da variável de cor com erro
        </tr>
    `).join('');                                     // junta todas as linhas
}
 
function realizarLogout(){                           // função do botão Sair da área do cliente
    localStorage.removeItem("usuario_logado");       // apaga o login salvo
    verificarSessaoClienteQ();                       // ⚠️ função não existe; o certo é verificarSessaoCliente()
}
```
 
#### Desmontando
 
| Trecho | Função |
|---|---|
| `event.preventDefault()` | Impede o formulário de recarregar a página |
| `email.split('@')[0]` | Usa a parte antes do `@` como nome do cliente |
| `filter(p => p.email === emailCliente)` | Mostra só os pedidos do cliente logado |
| `localStorage.removeItem(...)` | Remove a sessão ao sair |
 
> ⚠️ **A sessão nunca é encontrada.** `realizarLoginCliente` grava em `"usuario_logado"`, mas `verificarSessaoCliente` lê de `"ususario_logado"` (com `us` duplicado). A leitura devolve `null`, então o painel do cliente nunca aparece depois do login. Correção: `localStorage.getItem("usuario_logado")`.
 
> ⚠️ **Logout chama função inexistente.** `realizarLogout` termina com `verificarSessaoClienteQ()`, que não existe. O clique em Sair gera erro e a tela não volta para o login. Correção: `verificarSessaoCliente();`.
 
> ⚠️ **Coluna `colspan` com letra.** `colspan='S'` precisa ser um número. Com `S`, o navegador ignora o atributo e a mensagem de "nenhum pedido" fica em uma célula só. Use `colspan='5'`, que é o número de colunas da tabela.
 
> ⚠️ **`#` antes de data, itens e total.** Os campos da tabela recebem `#` como se fossem códigos, mostrando "#2026-11-01" e "#189.90". Só o número do pedido deve ter `#`.
 
> ⚠️ **Variável de CSS com nome errado.** `var(--sucess-color)` não existe. A variável definida no `:root` é `--success-color`. Sem ela, a cor do status não é aplicada.
 
> 💡 **Área do vendedor:** o comentário `/* Area do Vendedor e Relatorio */` está no fim do arquivo, sem código ainda. Essa parte entra nas próximas aulas.
 
---
 
*Documentação produzida durante o Curso Técnico de Informática — Senac Tatuapé*
 