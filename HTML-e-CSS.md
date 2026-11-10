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
- [JavaScript Dinâmico: DOM, Eventos e Modais (Projeto Biblioteca Senac)](#javascript-dinâmico-dom-eventos-e-modais-projeto-biblioteca-senac)
- [E-Commerce Multi-páginas: Estrutura HTML5, Componentes Globais, Vitrines Temáticas e Painéis de Gestão (StyleStore)](#e-commerce-multi-páginas-estrutura-html5-componentes-globais-vitrines-temáticas-e-painéis-de-gestão-stylestore)
- [CSS Global da StyleStore: Variáveis, Reset Universal, Cabeçalho e Carrossel (style.css)](#css-global-da-stylestore-variáveis-reset-universal-cabeçalho-e-carrossel-stylecss)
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
 
---
 
## JavaScript Dinâmico: DOM, Eventos e Modais (Projeto Biblioteca Senac)

### Ideia principal

Nesta etapa, a interface estática da Biblioteca Senac ganha vida. O JavaScript (JS) atua como o motor de controle da página: ele escuta ações do usuário (eventos) e altera a estrutura visual (DOM) em tempo real, permitindo adicionar livros à lista, calcular os dias do calendário e abrir modais interativos **sem recarregar o navegador**.

| Pilar | Função na página | Como o JS interage |
|---|---|---|
| **Formulário** | Cadastro de indicação de livros | Captura o envio e insere um novo item na lista |
| **Calendário** | Visualização da agenda de 2027 | Calcula e desenha a grade de dias e os meses dinamicamente |
| **Modal** | Exibição de detalhes de um evento | Alterna de invisível para visível sobre a tela ao clicar num dia |

> **Analogia:** Pense no HTML e CSS como uma maquete de papelão de uma casa. Sem JavaScript, a maquete é estática. Com o JavaScript, colocamos fios e um controle remoto: quando apertamos um botão no controle (evento), uma lâmpada da maquete acende ou uma porta abre (manipulação do DOM).

---

### Conceitos Fundamentais

#### Manipulação do DOM (Document Object Model)

O DOM é uma interface de programação que o navegador cria para representar o HTML como uma árvore de objetos.

| Comando | O que faz | Quando usar |
|---|---|---|
| `document.getElementById("id")` | Seleciona um elemento único da página pelo seu `id` | Para capturar um campo de texto, botão ou container existente no HTML |
| `document.createElement("tag")` | Cria um novo nó de elemento HTML na memória | Para gerar elementos que ainda não existem na tela (ex: novo `<li>` na lista) |
| `pai.appendChild(filho)` | Anexa um elemento como o último filho de um container | Para inserir visualmente na tela um elemento criado pelo `createElement` |
| `elemento.textContent` | Altera ou lê o texto interno | Para atualizar um título ou preencher um parágrafo. Não interpreta tags HTML (texto puro) |
| `elemento.innerHTML` | Altera ou lê a marcação interna | Para inserir blocos HTML complexos em texto (ex: os botões do cabeçalho do calendário) |

#### Objeto Date

Objeto nativo do JavaScript para gerenciar operações de data e hora.

> ⚠️ **Atenção:** No JavaScript, **os meses começam no índice 0**.
> Janeiro = `0`, Fevereiro = `1`, até Dezembro = `11`. Essa regra é fonte frequente de confusão e bugs ao montar ou ler datas no código.

| Método | O que retorna | Exemplo de retorno |
|---|---|---|
| `getDate()` | O dia do mês (1 a 31) | `15` |
| `getDay()` | O dia da semana (0 a 6). **0 = Domingo** | `1` (Segunda-feira) |
| `getMonth()` | O mês do ano (0 a 11) | `1` (Fevereiro) |
| `getFullYear()` | O ano com 4 dígitos | `2027` |

> 💡 **Truque do último dia do mês:** `new Date(ano, mes + 1, 0).getDate()`
> Passar `0` como dia significa "o dia anterior ao dia 1". Como estamos apontando para o mês seguinte (`mes + 1`), pedir o dia `0` faz o JavaScript calcular automaticamente e devolver o último dia do mês atual (28, 30 ou 31), sem precisar de listas fixas.

#### Eventos e Iteração

| Conceito | Função | Exemplo prático |
|---|---|---|
| `.addEventListener("tipo", funcao)` | Fica "escutando" e dispara a função quando algo acontece | O clique no botão ou envio de um formulário |
| `e.preventDefault()` | Interrompe o recarregamento padrão da página | Necessário em formulários, para que os dados sejam processados via script |
| `.find(condicao)` | Varre um array e devolve o **primeiro** objeto que satisfaça o critério | Buscar na base de dados se existe evento cadastrado para a data gerada |
| `.padStart(tamanho, "caractere")` | Preenche a string à esquerda até atingir um limite | Transformar o número `5` na string `"05"`, padronizando formato de data |

---

### Fluxo da Aplicação

```
Carregar script.js
      │
      ├─► gerarCalendario(0, 2027)  ──► desenha cabeçalho + grade de dias
      │                                     │
      │                                     └─► dia com evento? ──► addEventListener("click")
      │                                                                    │
      │                                                                    ▼
      │                                                            abrirModal(evento)
      │                                                       (preenche textos + display: block)
      │
      ├─► botões ⇦ ⇨  ──► mudarMes(±1) ──► gerarCalendario(novo mês)
      │
      └─► submit do formulário ──► preventDefault ──► cria <li> ──► appendChild ──► reset()
```

---

### Código: JavaScript (`script.js`)

Abaixo, a lógica dividida que dá vida à página da biblioteca.

```javascript
/* =================================================== */
/* 1. CADASTRO DE INDICAÇÕES DE LIVROS                 */
/* =================================================== */
// Escuta o envio do formulário de indicação
document.getElementById("form-indicacao").addEventListener("submit", function(e) {
    // Evita o recarregamento padrão da página ao enviar
    e.preventDefault();

    // Captura os valores digitados nos campos de texto
    const nome = document.getElementById("nome").value;
    const livro = document.getElementById("livro").value;

    // Seleciona a lista ul onde as indicações serão exibidas
    const lista = document.getElementById("lista-indicacoes");

    // Cria um novo item de lista <li> dinamicamente na memória
    const item = document.createElement("li");

    // Template Literals (crase) para interpolar variáveis no texto
    item.textContent = `${nome} indicou: ${livro}`;

    // Adiciona o novo <li> dentro da <ul> no HTML
    lista.appendChild(item);

    // Limpa os campos do formulário para a próxima indicação
    document.getElementById("form-indicacao").reset();
});

/* =================================================== */
/* 2. BASE DE DADOS DE EVENTOS DA BIBLIOTECA (2027)    */
/* =================================================== */
const eventos2027 = [
    {
        data: "2027-02-15",
        titulo: "Semana de Jogos de Tabuleiro",
        descricao: "Venha participar de partidas abertas de Catan, Carcassonne e xadrez na sala principal da biblioteca."
    },
    {
        data: "2027-03-10",
        titulo: "Oficina de Pesquisa Acadêmica",
        descricao: "Aprenda a utilizar bases de dados científicas e as normas ABNT para TCCs."
    }
    // (outros eventos omitidos para brevidade)
];

/* =================================================== */
/* 3. LÓGICA DE CONSTRUÇÃO DO CALENDÁRIO               */
/* =================================================== */
let mesAtual = 0;  // Janeiro = 0, Fevereiro = 1...
let anoAtual = 2027;

function gerarCalendario(mes, ano) {
    const calendario = document.getElementById("calendar");

    // Limpa o conteúdo anterior do calendário antes de desenhar o novo mês
    calendario.innerHTML = "";

    const data = new Date(ano, mes);
    const primeiroDia = new Date(ano, mes, 1).getDay();    // Dia da semana do dia 1 (0-6)
    const diasNoMes = new Date(ano, mes + 1, 0).getDate(); // Total de dias no mês

    // 3.1. Criação do Cabeçalho de Navegação (Mês/Ano e Botões de Troca)
    const header = document.createElement("div");
    header.className = "cal-header";
    header.innerHTML = `
        <button onclick="mudarMes(-1)">⇦</button>
        <span>${data.toLocaleString("pt-BR", { month: "long" }).toUpperCase()} ${ano}</span>
        <button onclick="mudarMes(1)">⇨</button>
    `;
    calendario.appendChild(header);

    // 3.2. Criação da Grade do Calendário (container pai CSS Grid)
    const grid = document.createElement("div");
    grid.className = "cal-grid";

    // 3.3. Inserção dos Dias da Semana no Cabeçalho da Grade
    const diasSemana = ["Dom", "Seg", "Ter", "Qua", "Qui", "Sex", "Sáb"];
    diasSemana.forEach(d => {
        const dia = document.createElement("div");
        dia.className = "cal-dia semana";
        dia.textContent = d;
        grid.appendChild(dia);
    });

    // 3.4. Preenchimento de Células Vazias antes do 1º dia do Mês
    for (let i = 0; i < primeiroDia; i++) {
        const vazio = document.createElement("div");
        vazio.className = "cal-dia vazio";
        grid.appendChild(vazio);
    }

    // 3.5. Renderização dos Dias do Mês e Mapeamento de Eventos
    for (let dia = 1; dia <= diasNoMes; dia++) {
        const cell = document.createElement("div");
        cell.className = "cal-dia";
        cell.textContent = dia;

        // Formata a data atual da célula no formato YYYY-MM-DD
        const dataStr = `${ano}-${String(mes + 1).padStart(2, "0")}-${String(dia).padStart(2, "0")}`;

        // Verifica se existe um evento cadastrado para esta data exata
        const evento = eventos2027.find(e => e.data === dataStr);

        if (evento) {
            cell.classList.add("evento");
            cell.title = evento.titulo;

            // Atribui o evento de clique na célula para abrir a janela Modal
            cell.addEventListener("click", () => abrirModal(evento));
        }

        grid.appendChild(cell);
    }

    // Adiciona a grade completa ao container principal
    calendario.appendChild(grid);
}

// Função para avançar ou voltar os meses no calendário
function mudarMes(delta) {
    mesAtual += delta;

    if (mesAtual < 0) {
        mesAtual = 11;
        anoAtual--;
    } else if (mesAtual > 11) {
        mesAtual = 0;
        anoAtual++;
    }

    gerarCalendario(mesAtual, anoAtual);
}

/* =================================================== */
/* 4. CONTROLE DA JANELA MODAL (FLUTUANTE)             */
/* =================================================== */
// Abre a janela modal e preenche com as informações do evento clicado
function abrirModal(evento) {
    const modal = document.getElementById("modal");

    // Converte a data do formato YYYY-MM-DD para o formato brasileiro DD/MM/YYYY
    const partesData = evento.data.split("-");
    const dataFormatada = `${partesData[2]}/${partesData[1]}/${partesData[0]}`;

    // Popula o HTML interno do Modal com as informações resgatadas
    document.getElementById("modal-titulo").textContent = evento.titulo;
    document.getElementById("modal-data").textContent = dataFormatada;
    document.getElementById("modal-descricao").textContent = evento.descricao;

    // Exibe na tela (sobrepondo tudo)
    modal.style.display = "block";
}

// Esconde a janela modal (Essa função é chamada no 'onclick' do [X] no HTML)
function fecharModal() {
    document.getElementById("modal").style.display = "none";
}

/* =================================================== */
/* 5. INICIALIZAÇÃO DA APLICAÇÃO                       */
/* =================================================== */
// Renderiza o calendário inicial ao carregar o arquivo JS pela primeira vez
gerarCalendario(mesAtual, anoAtual);
```

---

### Como o HTML se conecta ao JavaScript

O script só funciona se os `id` usados no JS existirem no HTML. Se um `id` estiver errado, `getElementById` devolve `null` e o console mostra `Cannot read properties of null`.

| `id` no JS | Elemento no HTML | Usado em |
|---|---|---|
| `form-indicacao` | `<form>` de indicação de livros | Evento `submit` e `reset()` |
| `nome` e `livro` | `<input>` do formulário | Leitura de `.value` |
| `lista-indicacoes` | `<ul>` que recebe os `<li>` | `appendChild` |
| `calendar` | `<div>` vazio da agenda | Container do calendário |
| `modal` | `<div>` da janela sobreposta (começa com `display: none`) | Abrir e fechar |
| `modal-titulo`, `modal-data`, `modal-descricao` | Elementos de texto dentro do modal | `textContent` |

Para o JS enxergar o HTML, carregue o script no **final do `<body>`** (ou use `defer`):

```html
    <script src="script.js"></script>
</body>
```

---

### Passo a passo do cálculo do calendário

Exemplo: **Fevereiro de 2027** (`mes = 1`, `ano = 2027`).

| Passo | Código | Resultado |
|---|---|---|
| 1. Dia da semana do dia 1 | `new Date(2027, 1, 1).getDay()` | `1` (segunda-feira) |
| 2. Células vazias antes do dia 1 | `for (i = 0; i < 1; i++)` | 1 célula vazia (domingo) |
| 3. Total de dias do mês | `new Date(2027, 2, 0).getDate()` | `28` |
| 4. Data da célula do dia 15 | `` `2027-${"02"}-${"15"}` `` | `"2027-02-15"` |
| 5. Busca de evento | `eventos2027.find(e => e.data === "2027-02-15")` | Objeto "Semana de Jogos de Tabuleiro" |
| 6. Clique na célula | `abrirModal(evento)` | Modal exibido com título, data `15/02/2027` e descrição |

---

### Erros Comuns

| Erro | Causa | Como corrigir |
|---|---|---|
| Página recarrega ao enviar o formulário | Faltou `e.preventDefault()` | Chamar `e.preventDefault()` no início da função do `submit` |
| `Cannot read properties of null` | `id` inexistente ou script carregado antes do HTML | Conferir os `id` e colocar o `<script>` no fim do `<body>` |
| Mês exibido errado (um a mais ou a menos) | Esqueceu que os meses começam em `0` | Usar `mes + 1` apenas ao formatar a data em texto |
| Data aparece como `2027-2-5` | Faltou o `padStart` | `String(mes + 1).padStart(2, "0")` |
| Calendário se repete a cada troca de mês | Faltou limpar o container | `calendario.innerHTML = ""` antes de redesenhar |
| `mudarMes is not defined` | Função declarada dentro de outro escopo ou `<script type="module">` | Declarar a função no escopo global do `script.js` |
| Modal nunca aparece | CSS do modal sem `position: fixed` ou `display` não alterado | Conferir `modal.style.display = "block"` e o CSS do `#modal` |
| Texto com tags aparece "quebrado" ou injeta HTML | Uso de `innerHTML` com dados digitados pelo usuário | Para dados do usuário, usar `textContent` (como no `<li>` da indicação) |

> 💡 **Segurança:** `innerHTML` interpreta tags. Por isso o código usa `textContent` para tudo que vem do usuário ou da base de eventos e reserva o `innerHTML` apenas para o cabeçalho do calendário, que é montado pelo próprio programador.

---

### Referência Rápida

| Conceito | Função |
|---|---|
| `getElementById` | Seleciona um elemento pelo `id` |
| `createElement` + `appendChild` | Cria e insere um elemento na página |
| `textContent` / `innerHTML` | Texto puro / marcação HTML interna |
| `addEventListener("submit", fn)` | Reage ao envio do formulário |
| `e.preventDefault()` | Cancela o comportamento padrão do navegador |
| `form.reset()` | Limpa todos os campos do formulário |
| `new Date(ano, mes, dia)` | Cria uma data (mês começa em `0`) |
| `new Date(ano, mes + 1, 0).getDate()` | Último dia do mês |
| `getDay()` | Dia da semana (0 = domingo) |
| `.find()` | Primeiro item do array que atende à condição |
| `.padStart(2, "0")` | Completa com zero à esquerda |
| `toLocaleString("pt-BR", { month: "long" })` | Nome do mês em português |
| `style.display = "block" / "none"` | Mostra ou esconde um elemento (modal) |

---

## E-Commerce Multi-páginas: Estrutura HTML5, Componentes Globais, Vitrines Temáticas e Painéis de Gestão (StyleStore)
 
### Visão Geral
 
Nesta aula foi desenvolvida a arquitetura front-end da **StyleStore**, uma loja virtual multi-páginas dividida em:
 
- **páginas públicas** de navegação: Home, Feminina, Masculina e Infantil;
- **áreas restritas** com controle de sessão: Área do Cliente e Painel do Vendedor.
 
Foram estruturados componentes reaproveitáveis (cabeçalho global, vitrine de produtos, carrinho flutuante e modal de finalização de pedidos) mantendo a consistência entre as telas. O HTML também foi preparado para interações avançadas em JavaScript: carrossel automático de banners, renderização dinâmica de produtos por categoria, estado do carrinho e exportação de relatórios em CSV, Excel e PDF.
 
---
 
### Entendendo o Conceito
 
#### Arquitetura de E-Commerce Multi-páginas (MPA)
 
**Ideia principal:** é a estrutura tradicional de uma loja online em que cada seção principal (capa, roupas femininas, roupas masculinas, área de login) possui seu próprio arquivo HTML. O visual e as funcionalidades essenciais (como o carrinho) continuam iguais em todas as telas.
 
**Definição técnica:** em uma aplicação multi-páginas (*Multi-Page Application*, MPA), o navegador faz uma requisição HTTP para carregar um novo documento HTML a cada mudança de rota no menu. Para manter a continuidade da experiência, os scripts globais (`main.js`) e as folhas de estilo universais (`style.css`) são compartilhados por todos os arquivos HTML, e os dados persistentes (itens do carrinho, estado da sessão) ficam no armazenamento local do navegador (`localStorage`).
 
> 💡 **Analogia do Shopping Center:** cada página HTML (`feminina.html`, `masculina.html`) é uma ala ou andar diferente do shopping. O cabeçalho é a fachada do prédio (igual em todas as entradas) e o carrinho flutuante é o carrinho de rodinhas que você leva por qualquer andar.
 
```
+------------------------------------------------------------------------+
|  HEADER GLOBAL (Style Store + Links de Navegação com Classe Active)    |
+------------------------------------------------------------------------+
|  PÁGINAS DO SISTEMA:                                                   |
|  +- index.html     -> Carrossel Banners + Destaques da Loja            |
|  +- feminina.html  -> Vitrine Específica da Coleção Feminina           |
|  +- masculina.html -> Vitrine Específica da Coleção Masculina          |
|  +- infantil.html  -> Vitrine Específica da Coleção Infantil           |
|  +- cliente.html   -> Login + Histórico de Pedidos Pessoais            |
|  +- vendedor.html  -> Login + Dashboard + Exportação de Relatórios     |
+------------------------------------------------------------------------+
|  COMPONENTES FIXOS EM TODAS AS PÁGINAS:                                |
|  +- Carrinho Flutuante com Contador (#carrinho-qtd)                    |
|  +- Modal de Checkout (#modal-carrinho)                                |
+------------------------------------------------------------------------+
```
 
---
 
### Conceitos Fundamentais
 
| Conceito | O que faz |
|---|---|
| **Organização de pastas** | Dentro da raiz `loja/`: `css/` guarda `style.css`; `js/` guarda a lógica (`main.js`); `img/` guarda banners e imagens de produtos |
| **Indicador de página ativa (`class="active"`)** | No menu do `<header>`, indica ao cliente em qual seção da loja ele está, melhorando a usabilidade (UX) |
| **`onmouseenter="pausarCarrossel()"`** | Pausa a rotação automática dos slides quando o mouse entra sobre o banner |
| **`onmouseleave="iniciarCarrosselAuto()"`** | Retoma a transição automática quando o mouse sai do banner |
| **Painéis por autenticação** | Em `cliente.html` e `vendedor.html`, o formulário de login (`#box-login`) e o painel (`#painel-cliente` / `#painel-vendedor`) coexistem no mesmo arquivo. O painel começa com a classe `painel-escondido` (`display: none`); após a validação em JS, o formulário é ocultado e o painel aparece |
| **`DOMContentLoaded`** | Garante que o JavaScript só busque elementos no DOM depois que todo o HTML foi lido e construído pelo navegador |
 
---
 
### Código — Arquivo 1: `index.html` (Página Principal)
 
```html
<!DOCTYPE html>
<html lang="pt-br">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>StyleStore - Home</title>
    <link rel="stylesheet" href="css/style.css">
</head>

<body>

    <!-- Cabeçalho Principal com Navegação -->
    <header>
        <div class="header-container">
            <h1>Style Store</h1>
            <nav>
                <a href="index.html" class="active">Home</a>
                <a href="feminina.html">Feminina</a>
                <a href="masculina.html">Masculina</a>
                <a href="infantil.html">Infantil</a>
                <a href="cliente.html">Área do cliente</a>
                <a href="vendedor.html">Área do vendedor</a>
            </nav>
        </div>
    </header>

    <!-- Conteúdo Principal -->
    <main class="container">
        <!-- Banner Carrossel com Imagens Promocionais -->
        <section class="carrossel-container" onmouseenter="pausarCarrossel()" onmouseleave="iniciarCarrosselAuto()">
            <div class="carrossel-wrapper" id="carrossel-slides">
                <!-- Slides gerados automaticamente pelo JS -->
            </div>
            <!-- Botões de Navegação Anterior/Próximo -->
            <button class="carrossel-btn btn-prev" onclick="mudarSlide(-1)" aria-label="Slide Anterior">&#10094;</button>
            <button class="carrossel-btn btn-next" onclick="mudarSlide(1)" aria-label="Próximo Slide">&#10095;</button>

            <!-- Indicadores (Bullets) -->
            <div class="carrossel-indicadores" id="carrossel-indicadores">
                <!-- Bullets gerados dinamicamente -->
            </div>
        </section>

        <!-- Vitrine de Produtos em Destaque -->
        <section>
            <h2 class="titulo-secao">Destaques da Loja</h2>
            <div id="grid-destaque" class="grid-produtos"></div>
        </section>
    </main>

    <!-- Botão Flutuante do Carrinho de Compras -->
    <div class="carrinho-flutuante" onclick="abrirModalCarrinho()">
        Carrinho <span id="carrinho-qtd">0</span>
    </div>

    <!-- Modal do Carrinho de Compras -->
    <div id="modal-carrinho" class="modal">
        <div class="modal-content">
            <div class="modal-header">
                <h2>Seu Carrinho de Compras</h2>
                <span class="fechar" onclick="fecharModalCarrinho()">&times;</span>
            </div>
            <div id="carrinho-itens" class="carrinho-corpo"></div>
            <div class="carrinho-rodape">
                <h3>Total: R$ <span id="carrinho-total">0.00</span></h3>
                <button class="btn-primary" onclick="finalizarCompra()">Finalizar Compra</button>
            </div>
        </div>
    </div>

    <!-- Rodapé -->
    <footer>
        <p>&copy; 2026 StyleStore - Projeto Aula Front-End (HTML, CSS, JS)</p>
    </footer>

    <!-- Script JavaScript Principal -->
    <script src="js/main.js"></script>
    <script>
        document.addEventListener('DOMContentLoaded', () => {
            iniciarCarrosselBanners();
            renderizarDestaques();
        });
    </script>

</body>
</html>
```
 
### Código — Arquivo 2: `feminina.html` (Coleção Feminina)
 
```html
<!DOCTYPE html>
<html lang="pt-br">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>StyleStore - Moda Feminina</title>
    <link rel="stylesheet" href="css/style.css">
</head>

<body>

    <!-- Cabeçalho Principal com Navegação -->
    <header>
        <div class="header-container">
            <h1>Style Store</h1>
            <nav>
                <a href="index.html">Home</a>
                <a href="feminina.html" class="active">Feminina</a>
                <a href="masculina.html">Masculina</a>
                <a href="infantil.html">Infantil</a>
                <a href="cliente.html">Área do cliente</a>
                <a href="vendedor.html">Área do vendedor</a>
            </nav>
        </div>
    </header>

    <main class="container">
        <h2 class="titulo-secao">Coleção Moda Feminina</h2>
        <div id="grid-feminina" class="grid-produtos"></div>
    </main>

    <!-- Botão Flutuante do Carrinho de Compras -->
    <div class="carrinho-flutuante" onclick="abrirModalCarrinho()">
        Carrinho <span id="carrinho-qtd">0</span>
    </div>

    <!-- Modal do Carrinho de Compras -->
    <div id="modal-carrinho" class="modal">
        <div class="modal-content">
            <div class="modal-header">
                <h2>Seu Carrinho de Compras</h2>
                <span class="fechar" onclick="fecharModalCarrinho()">&times;</span>
            </div>
            <div id="carrinho-itens" class="carrinho-corpo"></div>
            <div class="carrinho-rodape">
                <h3>Total: R$ <span id="carrinho-total">0.00</span></h3>
                <button class="btn-primary" onclick="finalizarCompra()">Finalizar Compra</button>
            </div>
        </div>
    </div>

    <!-- Rodapé -->
    <footer>
        <p>&copy; 2026 StyleStore - Moda Feminina</p>
    </footer>

    <!-- Script JavaScript Principal -->
    <script src="js/main.js"></script>
    <script>
        document.addEventListener('DOMContentLoaded', () => {
            renderizarCategoria('feminina');
        });
    </script>

</body>
</html>
```
 
### Código — Arquivo 3: `masculina.html` (Coleção Masculina)
 
```html
<!DOCTYPE html>
<html lang="pt-br">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>StyleStore - Moda Masculina</title>
    <link rel="stylesheet" href="css/style.css">
</head>

<body>

    <!-- Cabeçalho Principal com Navegação -->
    <header>
        <div class="header-container">
            <h1>Style Store</h1>
            <nav>
                <a href="index.html">Home</a>
                <a href="feminina.html">Feminina</a>
                <a href="masculina.html" class="active">Masculina</a>
                <a href="infantil.html">Infantil</a>
                <a href="cliente.html">Área do cliente</a>
                <a href="vendedor.html">Área do vendedor</a>
            </nav>
        </div>
    </header>

    <main class="container">
        <h2 class="titulo-secao">Coleção Moda Masculina</h2>
        <div id="grid-masculina" class="grid-produtos"></div>
    </main>

    <!-- Botão Flutuante do Carrinho de Compras -->
    <div class="carrinho-flutuante" onclick="abrirModalCarrinho()">
        Carrinho <span id="carrinho-qtd">0</span>
    </div>

    <!-- Modal do Carrinho de Compras -->
    <div id="modal-carrinho" class="modal">
        <div class="modal-content">
            <div class="modal-header">
                <h2>Seu Carrinho de Compras</h2>
                <span class="fechar" onclick="fecharModalCarrinho()">&times;</span>
            </div>
            <div id="carrinho-itens" class="carrinho-corpo"></div>
            <div class="carrinho-rodape">
                <h3>Total: R$ <span id="carrinho-total">0.00</span></h3>
                <button class="btn-primary" onclick="finalizarCompra()">Finalizar Compra</button>
            </div>
        </div>
    </div>

    <!-- Rodapé -->
    <footer>
        <p>&copy; 2026 StyleStore - Moda Masculina</p>
    </footer>

    <!-- Script JavaScript Principal -->
    <script src="js/main.js"></script>
    <script>
        document.addEventListener('DOMContentLoaded', () => {
            renderizarCategoria('masculina');
        });
    </script>

</body>
</html>
```
 
### Código — Arquivo 4: `infantil.html` (Coleção Infantil)
 
```html
<!DOCTYPE html>
<html lang="pt-br">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>StyleStore - Moda Infantil</title>
    <link rel="stylesheet" href="css/style.css">
</head>

<body>

    <!-- Cabeçalho Principal com Navegação -->
    <header>
        <div class="header-container">
            <h1>Style Store</h1>
            <nav>
                <a href="index.html">Home</a>
                <a href="feminina.html">Feminina</a>
                <a href="masculina.html">Masculina</a>
                <a href="infantil.html" class="active">Infantil</a>
                <a href="cliente.html">Área do cliente</a>
                <a href="vendedor.html">Área do vendedor</a>
            </nav>
        </div>
    </header>

    <main class="container">
        <h2 class="titulo-secao">Coleção Moda Infantil</h2>
        <div id="grid-infantil" class="grid-produtos"></div>
    </main>

    <!-- Botão Flutuante do Carrinho de Compras -->
    <div class="carrinho-flutuante" onclick="abrirModalCarrinho()">
        Carrinho <span id="carrinho-qtd">0</span>
    </div>

    <!-- Modal do Carrinho de Compras -->
    <div id="modal-carrinho" class="modal">
        <div class="modal-content">
            <div class="modal-header">
                <h2>Seu Carrinho de Compras</h2>
                <span class="fechar" onclick="fecharModalCarrinho()">&times;</span>
            </div>
            <div id="carrinho-itens" class="carrinho-corpo"></div>
            <div class="carrinho-rodape">
                <h3>Total: R$ <span id="carrinho-total">0.00</span></h3>
                <button class="btn-primary" onclick="finalizarCompra()">Finalizar Compra</button>
            </div>
        </div>
    </div>

    <!-- Rodapé -->
    <footer>
        <p>&copy; 2026 StyleStore - Moda Infantil</p>
    </footer>

    <!-- Script JavaScript Principal -->
    <script src="js/main.js"></script>
    <script>
        document.addEventListener('DOMContentLoaded', () => {
            renderizarCategoria('infantil');
        });
    </script>

</body>
</html>
```
 
### Código — Arquivo 5: `cliente.html` (Portal do Consumidor)
 
```html
<!DOCTYPE html>
<html lang="pt-br">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>StyleStore - Área do Cliente</title>
    <link rel="stylesheet" href="css/style.css">
</head>

<body>

    <!-- Cabeçalho Principal com Navegação -->
    <header>
        <div class="header-container">
            <h1>Style Store</h1>
            <nav>
                <a href="index.html">Home</a>
                <a href="feminina.html">Feminina</a>
                <a href="masculina.html">Masculina</a>
                <a href="infantil.html">Infantil</a>
                <a href="cliente.html" class="active">Área do cliente</a>
                <a href="vendedor.html">Área do vendedor</a>
            </nav>
        </div>
    </header>

    <main class="container">
        <!-- Formulário de Autenticação -->
        <div id="box-login" class="card-form">
            <h2>Login do Cliente</h2>
            <form onsubmit="realizarLoginCliente(event)">
                <div class="form-group">
                    <label for="cliente-email">E-mail:</label>
                    <input type="email" id="cliente-email" required placeholder="seuemail@exemplo.com">
                </div>
                <div class="form-group">
                    <label for="cliente-senha">Senha:</label>
                    <input type="password" id="cliente-senha" required placeholder="Digite sua senha">
                </div>
                <button type="submit" class="btn-primary btn-block">Entrar</button>
            </form>
        </div>

        <!-- Painel de Acompanhamento (Exibido após Login) -->
        <div id="painel-cliente" class="painel-escondido">
            <div class="topo-painel">
                <h2>Bem-vindo(a), <span id="nome-usuario-logado">Cliente</span>!</h2>
                <button class="btn-secundario" onclick="realizarLogoutCliente()">Sair</button>
            </div>

            <h3 class="subtitulo-painel">Meus Pedidos Realizados</h3>
            <div class="tabela-container">
                <table>
                    <thead>
                        <tr>
                            <th>Nº Pedido</th>
                            <th>Data</th>
                            <th>Item(s)</th>
                            <th>Total</th>
                            <th>Status de Acompanhamento</th>
                        </tr>
                    </thead>
                    <tbody id="tabela-pedidos-cliente"></tbody>
                </table>
            </div>
        </div>
    </main>

    <!-- Rodapé -->
    <footer>
        <p>&copy; 2026 StyleStore - Área do Cliente</p>
    </footer>

    <!-- Script JavaScript Principal -->
    <script src="js/main.js"></script>
    <script>
        document.addEventListener('DOMContentLoaded', () => {
            verificarSessaoCliente();
        });
    </script>

</body>
</html>
```
 
### Código — Arquivo 6: `vendedor.html` (Módulo Administrativo)
 
```html
<!DOCTYPE html>
<html lang="pt-br">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>StyleStore - Área do Vendedor</title>
    <link rel="stylesheet" href="css/style.css">
</head>

<body>

    <!-- Cabeçalho Principal com Navegação -->
    <header>
        <div class="header-container">
            <h1>Style Store - Painel Gerencial</h1>
            <nav>
                <a href="index.html">Sair do Painel</a>
            </nav>
        </div>
    </header>

    <main class="container">
        <!-- Tela de Login do Vendedor -->
        <div id="box-login-vendedor" class="card-form">
            <h2>Login do Vendedor</h2>
            <form onsubmit="realizarLoginVendedor(event)">
                <div class="form-group">
                    <label for="vendedor-user">Usuário / E-mail:</label>
                    <input type="text" id="vendedor-user" required placeholder="vendedor@loja.com">
                </div>
                <div class="form-group">
                    <label for="vendedor-pass">Senha:</label>
                    <input type="password" id="vendedor-pass" required placeholder="123456">
                </div>
                <button type="submit" class="btn-primary btn-block">Acessar Painel</button>
            </form>
        </div>

        <!-- Dashboard Administrativo (Exibido após o Login) -->
        <div id="painel-vendedor" class="painel-escondido">
            <div class="topo-painel">
                <h2>Painel de Controle de Vendas</h2>
                <button class="btn-secundario" onclick="realizarLogoutVendedor()">Sair</button>
            </div>

            <!-- Botões de Exportação de Relatórios -->
            <section class="card-relatorio">
                <h3>Gerar Relatórios de Vendas</h3>
                <p>Selecione o formato desejado para exportação instantânea:</p>
                <div class="acoes-relatorio">
                    <button class="btn-relatorio btn-csv" onclick="exportarCSV()">Exportar CSV</button>
                    <button class="btn-relatorio btn-excel" onclick="exportarExcel()">Exportar Excel</button>
                    <button class="btn-relatorio btn-pdf" onclick="exportarPDF()">Exportar PDF</button>
                </div>
            </section>

            <!-- Tabela Geral de Vendas para Impressão e Visualização -->
            <section id="area-relatorio-impressao">
                <div class="cabecalhos-relatorio-pdf">
                    <h2>Style Store - Relatório Oficial de Vendas</h2>
                    <p>Emissão: <span id="data-relatorio"></span></p>
                </div>

                <h3>Histórico de Pedidos Registrados</h3>
                <div class="tabela-container">
                    <table>
                        <thead>
                            <tr>
                                <th>ID Pedido</th>
                                <th>Cliente</th>
                                <th>E-mail</th>
                                <th>Data</th>
                                <th>Total (R$)</th>
                                <th>Status</th>
                            </tr>
                        </thead>
                        <tbody id="tabela-vendas-vendedor"></tbody>
                    </table>
                </div>
            </section>
        </div>
    </main>

    <!-- Rodapé -->
    <footer>
        <p>&copy; 2026 StyleStore - Módulo Administrativo</p>
    </footer>

    <!-- Script JavaScript Principal -->
    <script src="js/main.js"></script>
    <script>
        document.addEventListener('DOMContentLoaded', () => {
            verificarSessaoVendedor();
        });
    </script>

</body>
</html>
```
 
---
 
### Desmontando o código
 
#### Carrossel e eventos inline (`index.html`)
 
| Atributo | O que faz | Por que está ali |
|---|---|---|
| `onmouseenter="pausarCarrossel()"` | Detecta a entrada do mouse na `<section>` e dispara a função que pausa o temporizador (`clearInterval`) | O cliente consegue ler o banner sem o slide mudar sozinho |
| `onmouseleave="iniciarCarrosselAuto()"` | Detecta a saída do mouse e reativa o `setInterval` | Retoma a rotação automática |
 
#### Funções específicas por página
 
- Em `index.html`: `renderizarDestaques()` preenche a `div#grid-destaque`.
- Em `feminina.html`, `masculina.html` e `infantil.html`: `renderizarCategoria('nome_da_categoria')` filtra a base de produtos e injeta o HTML só dos itens daquela categoria no contêiner correspondente (`#grid-feminina`, `#grid-masculina`, `#grid-infantil`).
 
#### Área administrativa (`vendedor.html`)
 
`<section id="area-relatorio-impressao">` agrupa a tabela e o cabeçalho oficial do relatório. O ID dedicado é fundamental para que `exportarPDF()` selecione apenas esse bloco, ignorando botões e menus do site.
 
---
 
### Passo a passo — estrutura inicial do projeto no VS Code
 
1. Crie a pasta principal `loja`. Dentro dela, crie as subpastas `css`, `img` e `js`.
2. Baixe 6 banners promocionais retangulares (`banner1.jpg` a `banner6.jpg`) e coloque-os em `img/`.
3. Na raiz de `loja`, crie `index.html`, `feminina.html`, `masculina.html`, `infantil.html`, `cliente.html` e `vendedor.html`.
4. Em `css/`, crie `style.css`. Em `js/`, crie `main.js`.
5. No `<head>` de cada HTML, vincule o CSS: `<link rel="stylesheet" href="css/style.css">`.
6. Antes de `</body>`, vincule o script: `<script src="js/main.js"></script>`.
 
---
 
### Tabelas comparativas
 
#### Estrutura das páginas da StyleStore
 
| Arquivo HTML | Função principal | Elementos-chave | Chamadas no `DOMContentLoaded` |
|---|---|---|---|
| `index.html` | Portal de entrada e ofertas gerais | Carrossel de banners + grid de destaques | `iniciarCarrosselBanners()`, `renderizarDestaques()` |
| `feminina.html` | Vitrine da coleção feminina | Grid `#grid-feminina` | `renderizarCategoria('feminina')` |
| `masculina.html` | Vitrine da coleção masculina | Grid `#grid-masculina` | `renderizarCategoria('masculina')` |
| `infantil.html` | Vitrine da coleção infantil | Grid `#grid-infantil` | `renderizarCategoria('infantil')` |
| `cliente.html` | Autenticação e acompanhamento de compras | Login + tabela de pedidos | `verificarSessaoCliente()` |
| `vendedor.html` | Dashboard gerencial e emissão de dados | Login + tabela geral + botões CSV/Excel/PDF | `verificarSessaoVendedor()` |
 
#### Formatos de exportação do painel do vendedor
 
| Formato | Botão / Evento | Tipo de dado gerado | Vantagem de uso |
|---|---|---|---|
| CSV | `exportarCSV()` | Arquivo de texto separado por vírgulas (`.csv`) | Leve, compatível com qualquer banco de dados ou planilha |
| Excel | `exportarExcel()` | Planilha formatada em XML/XLSX (`.xls`) | Ideal para contabilidade e análise de vendas |
| PDF | `exportarPDF()` | Documento impresso / visual (`.pdf`) | Layout fixo para apresentação oficial de relatórios |
 
---
 
### Erros Comuns e Cuidados
 
| Erro | Causa / Correção |
|---|---|
| `document.addEventListener('DOMAContentLoader', ...)` | Nome de evento inválido. Correto: `document.addEventListener('DOMContentLoaded', ...)` |
| `class="active"` copiado em todas as páginas | Mover a classe para o link da página atual em cada arquivo (em `feminina.html`, o `active` fica no link `feminina.html`) |
| `renderizarDestaqes()` ou `VerificarSessaoCliente()` | Erros de digitação nos nomes das funções. Correto: `renderizarDestaques()` e `verificarSessaoCliente()` (camelCase) |
| Arquivo criado como `femenina.html` e link para `feminina.html` | Os nomes dos arquivos no sistema devem coincidir 100% com o `href` |
 
---
 
### Aprofundamento e boas práticas
 
#### Persistência de dados com `localStorage`
 
Em uma MPA, ao mudar de página (ex.: de `index.html` para `feminina.html`) o navegador zera as variáveis da memória. Para o carrinho não esvaziar, `main.js` deve usar `localStorage`:
 
```javascript
// Salvando o carrinho no navegador antes de mudar de página
localStorage.setItem('carrinhoStyleStore', JSON.stringify(carrinho));
 
// Lendo o carrinho salvo ao carregar qualquer página HTML
const carrinhoSalvo = JSON.parse(localStorage.getItem('carrinhoStyleStore')) || [];
```
 
#### Acessibilidade em botões de controle (`aria-label`)
 
No carrossel, os botões que têm apenas caracteres especiais (como `&#10094;`) usam `aria-label="Slide Anterior"` para que leitores de tela expliquem a função do botão a usuários com deficiência visual.
 
---
 
### Referência rápida
 
| Tarefa | Código |
|---|---|
| Carregamento seguro do DOM | `document.addEventListener('DOMContentLoaded', () => { ... });` |
| Vincular CSS na subpasta | `<link rel="stylesheet" href="css/style.css">` |
| Vincular JS na subpasta | `<script src="js/main.js"></script>` |
| Link ativo no menu | `<a href="pagina.html" class="active">Texto</a>` |
| Mudar slide do carrossel | `<button onclick="mudarSlide(-1)">` ou `<button onclick="mudarSlide(1)">` |
| Formulário sem recarregar a página | `<form onsubmit="funcao(event)">` com `event.preventDefault()` no JS |
| Ocultar painel privado via CSS | `.painel-escondido { display: none; }` |
 
**Resumo relâmpago**
 
- A StyleStore é uma aplicação de e-commerce multi-páginas (MPA) organizada na pasta `loja`.
- A separação em `css/`, `img/` e `js/` garante a organização modular dos recursos.
- Cabeçalho e links de navegação são compartilhados por todas as páginas, mantendo a consistência visual.
- A classe `active` indica a seção em que o cliente está.
- O carrossel da Home usa `onmouseenter` e `onmouseleave` para pausar e retomar a rotação.
- As páginas de categoria acionam a renderização dinâmica de produtos por filtro.
- O botão flutuante e o modal do carrinho ficam acessíveis em todas as páginas públicas.
- As telas de cliente e vendedor usam formulários de autenticação que alternam a exibição dos painéis privados.
- O painel do vendedor exporta o histórico de vendas em CSV, Excel e PDF.
- `DOMContentLoaded` garante a execução segura das funções JS após a montagem do DOM.
 
---

## CSS Global da StyleStore: Variáveis, Reset Universal, Cabeçalho e Carrossel (style.css)
 
### Visão Geral
 
Nesta aula começou a estilização da **StyleStore** em um único arquivo, `css/style.css`, vinculado a todas as páginas HTML da loja. O arquivo cobre quatro blocos:
 
| Bloco | O que resolve |
|---|---|
| **Variáveis (`:root`)** | Paleta de cores definida uma única vez e reutilizada em todo o CSS |
| **Reset universal (`*`)** | Remove margens e preenchimentos padrão do navegador e padroniza fonte e cálculo de tamanho |
| **Layout base (`body` e `.container`)** | Estrutura da página em coluna e área central com largura máxima |
| **Cabeçalho e carrossel** | Barra de navegação superior e banner rotativo da Home |
 
---
 
### Entendendo o Conceito
 
#### Variáveis CSS (Custom Properties)
 
**Ideia principal:** em vez de repetir `#e63946` em dez lugares, guardamos a cor em um nome (`--accent-color`) e usamos esse nome sempre que precisar. Para trocar a cor da loja inteira, basta mudar **uma linha**.
 
**Definição técnica:** propriedades personalizadas começam com dois hífens (`--nome`) e são lidas com a função `var(--nome)`. Declaradas em `:root` (o elemento `<html>`), ficam disponíveis para todo o documento.
 
> 💡 **Analogia da Paleta do Pintor:** o `:root` é a paleta de tintas do pintor. Ele não inventa a cor a cada pincelada; mistura uma vez, dá um nome a ela e volta à paleta sempre que precisar.
 
#### O Box Model e `box-sizing: border-box`
 
Por padrão, a `width` de um elemento mede só o conteúdo, e o `padding` e a `border` são somados por fora, deixando a caixa maior que o esperado. Com `border-box`, a largura declarada **já inclui** o padding e a borda.
 
```
content-box (padrão)                      border-box (usado no projeto)
+--------------------------+              +--------------------------+
| width: 300px             |              | width: 300px             |
|  + padding: 20px x2      |              |  (padding e borda        |
|  + border: 2px x2        |              |   cabem DENTRO dos 300)  |
|  = 344px na tela         |              |  = 300px na tela         |
+--------------------------+              +--------------------------+
```
 
---
 
### Código completo — `css/style.css`
 
```css
/* Configurações gerais e variaveis */
/* Definição de Cores para serem reutilizadas */
/* :root => O root, representa o elemento raiz da pagina HTML <html>*/
/* Ficando disponivel para a toda a pagina HTML */

:root {
    --prymary-color: #1a1a2e;
    --accent-color: #e63946;
    --bg-color: #f8f9fa;
    --card-bg:#ffffff;
    --text-color:#2b2d42;
    --border-color:#e0e0e0;
    --success-color:#2a9d8f; 
}

/* Estilos basicos para todos os elementos da pagina */
/* O asterico '*' é o seletor universal, ele seleciona todos os elementos da pagina */

* {
    box-sizing: border-box; /* Controla como o navegador calcula a largura e altura dos elementos*/
    margin: 0; /* Remove as margens externas padrão */
    padding: 0; /* Remove os espaçamentos internos padrão */
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

body{
    background-color: var(--bg-color);
    color: var(--text-color);
    display: flex; /* Transforma um elemento container flexivel, facilitando o alinhamento e distribuição dos elementos de um pagina*/
    flex-direction: column; /* Organiza os elementos de cima para baixo, muito utilizado para formularios, menus ferticais, barras laterais etc. */
    min-width: 100vh; /* Define a altura minima de um elemento HTML como 100% da altura da janela do navegador */
    /* vh = viewport Height = altura da área visivel da tela do navegador */
}

/* Trabalhando a Classe .container */
/* A Classe container é normalmente usada para centralizar e organizar o conteudo principal da pagina */
.container{
    max-width: 1200px;/* Define a largura maxima do elemento */
    margin: 2rem auto; /* Define margens externas */
    /* rem é uma unidade baseada no tamanho da fonte raiz, exemplo: 1rem = 16px entao 2rem = 32px */
    padding: 0 1rem; /* Define espaço interno - 0px em cima e embaixo - 1rem = 16px nas laterais */
    flex: 1; /* Ocupe todo o espaço disponivel */
}

/* Cabeçalho e Navegação */
header{
    background-color: var(--prymary-color);
    color: white;
    padding: 1rem 0;
    box-shadow: 0 4px 10px rgba(0,0,0,0.1);
}

.header-container{
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 1rem;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap; /* Quebra de linha  quando não houver espaço suficiente */
}

header h1{
    font-size: 1.8rem;
    letter-spacing: 1px; /* Controla  o espaçamento entre os caracteres (letras) de um texto */
}

nav a{
    color: #edf2f4;
    text-decoration: none;
    margin-left: 1.2rem;
    font-weight: 500;
    transition: color 0.3s;
}

nav a:hover, nav a.active{
    color: var(--accent-color);
}

/* Banner Carrosseal */

.carrossel-container{
    position: relative;/* Referencia do alinhamento*/
    width: 100%;/* Ocupar 100% da largura do elemento */
    max-width: 1200px;/* Carrossel com limite maximo de 1200px*/
    height: 380px;/* A altura do elemento*/
    margin-bottom: 2.5rem;/* Adicionar um espaço abaixo do carrossel */
    border-radius: 19px;/* Arredonda os cantos*/
    overflow: hidden;/* Esconde qualquer conteudo que ultrapasse os limites do carrossel*/
    box-shadow: 0 10px 25px rgba(0,0,0,0.15);
    background-color: #1a1a2e;
}

.carrossel-wrapper{
    /* Esta Classe guarda todos os slides do carrossel*/
    display: flex;
    width: 100%;
    height: 100%;
    transition: transform 0.6s cubic-bezier(0.25, 1, 0.5, 1);/* transform 0.6s = Animação dura 0.6s 
    (animação suave, por ex = 0.2s muito rápida e 1.5s = lenta*/
    /* cubic-bezier = controla a velocidade da animação  */
}

.carrossel-slide{/*Será criada javaScript*/
    min-width: 100%;
    height: 100%;
    position: relative;
    display: flex;
    align-items: center;
    justify-content: center;
}

.carrossel-slide img{
    width: 100%;
    height: 100%;
    object-fit: cover;/*Controla como uma imagem ou video se ajusta ao espaço disponivel */
                      /* Cover = faz com que a imagem ou video preencha todo o espaço sem deformar */
    position: absolute; /*Permite posicionar o elemento exatamente onde desejo*/
    top: 0; /* Posiciona o elemento ao topo*/
    left: 0; /*Posiociona o elemento an borda esquerda*/   
    z-index: 1; /* Controla qual elemento aparece na frente dos outros */               
}

.carrossel-overlay{
    
}
```
 
---
 
### Explicação linha por linha
 
#### 1. Comentários iniciais (linhas 1 a 4)
 
| Linha | Código | Explicação |
|---|---|---|
| 1 | `/* Configurações gerais e variaveis */` | Comentário de CSS: tudo entre `/*` e `*/` é ignorado pelo navegador. Serve para organizar o arquivo em seções |
| 2 | `/* Definição de Cores ... */` | Explica que as cores abaixo serão reaproveitadas |
| 3 | `/* :root => ... <html> */` | Lembra que `:root` representa o elemento raiz da página, o `<html>` |
| 4 | `/* Ficando disponivel ... */` | As variáveis definidas no `:root` valem para todo o documento |
 
#### 2. Variáveis de cor (linhas 6 a 14)
 
| Linha | Código | Explicação |
|---|---|---|
| 6 | `:root {` | Seletor da pseudo-classe que aponta para `<html>`. Abre o bloco de declarações |
| 7 | `--prymary-color: #1a1a2e;` | Cor principal: azul-marinho bem escuro, usada no fundo do cabeçalho. O nome começa com `--`, que marca uma variável CSS |
| 8 | `--accent-color: #e63946;` | Cor de destaque (vermelho), usada em links ativos e hover |
| 9 | `--bg-color: #f8f9fa;` | Fundo geral da página (cinza muito claro) |
| 10 | `--card-bg:#ffffff;` | Fundo de cartões, como os produtos (branco) |
| 11 | `--text-color:#2b2d42;` | Cor padrão do texto (cinza-azulado escuro) |
| 12 | `--border-color:#e0e0e0;` | Cor das bordas e divisórias (cinza claro) |
| 13 | `--success-color:#2a9d8f;` | Cor de sucesso (verde-água), para mensagens de confirmação |
| 14 | `}` | Fecha o bloco `:root` |
 
> ⚠️ **Atenção ao nome:** `--prymary-color` está com `y` no lugar de `i`. Isso não gera erro, desde que o nome seja escrito **igual** em todos os `var(--prymary-color)`. Se um arquivo usar `--primary-color`, a cor não será encontrada. O ideal é corrigir para `--primary-color` em todos os lugares.
 
#### 3. Reset universal — `*` (linhas 16 a 24)
 
| Linha | Código | Explicação |
|---|---|---|
| 16-17 | Comentários | O asterisco `*` é o **seletor universal**: aplica as regras a todos os elementos da página |
| 19 | `* {` | Abre o bloco do seletor universal |
| 20 | `box-sizing: border-box;` | Padding e borda passam a ser contados **dentro** da largura e altura declaradas |
| 21 | `margin: 0;` | Zera as margens externas padrão do navegador |
| 22 | `padding: 0;` | Zera os espaçamentos internos padrão |
| 23 | `font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;` | Lista de fontes por prioridade. Se `Segoe UI` não existir no computador, tenta `Tahoma`, e assim por diante. `sans-serif` é o plano B genérico |
| 24 | `}` | Fecha o bloco |
 
#### 4. Corpo da página — `body` (linhas 26 a 33)
 
| Linha | Código | Explicação |
|---|---|---|
| 26 | `body{` | Seletor de elemento: afeta o `<body>` |
| 27 | `background-color: var(--bg-color);` | Fundo da página usando a variável (`#f8f9fa`) |
| 28 | `color: var(--text-color);` | Cor do texto herdada por todos os filhos (`#2b2d42`) |
| 29 | `display: flex;` | Transforma o `body` em um container flexível |
| 30 | `flex-direction: column;` | Empilha os filhos (cabeçalho, conteúdo, rodapé) de cima para baixo |
| 31 | `min-width: 100vh;` | Ver alerta abaixo |
| 32 | Comentário | `vh` = *viewport height*, a altura da área visível do navegador |
| 33 | `}` | Fecha o bloco |
 
> ⚠️ **Provável erro de propriedade:** o comentário da aula diz "altura mínima", mas a propriedade escrita é `min-width` (**largura** mínima). Como `100vh` é uma medida de altura, o certo para o objetivo descrito é `min-height: 100vh;`. Com `min-width: 100vh`, em celulares na vertical a página ganha rolagem horizontal, pois a largura mínima passa a ser a altura da tela.
 
#### 5. Container central — `.container` (linhas 35 a 43)
 
| Linha | Código | Explicação |
|---|---|---|
| 35-36 | Comentários | Classes (`.`) são reutilizáveis: servem para centralizar e organizar o conteúdo principal |
| 37 | `.container{` | Seletor de **classe**: afeta qualquer elemento com `class="container"` |
| 38 | `max-width: 1200px;` | Largura máxima. Em telas menores, o elemento encolhe sozinho |
| 39 | `margin: 2rem auto;` | `2rem` (32px) em cima e embaixo; `auto` nas laterais centraliza horizontalmente |
| 40 | Comentário | `rem` é relativo à fonte raiz: 1rem = 16px, então 2rem = 32px |
| 41 | `padding: 0 1rem;` | `0` em cima e embaixo; `1rem` (16px) nas laterais, para o conteúdo não encostar na borda da tela |
| 42 | `flex: 1;` | Como o `body` é flex em coluna, o container cresce e ocupa todo o espaço livre, empurrando o rodapé para baixo |
| 43 | `}` | Fecha o bloco |
 
#### 6. Cabeçalho — `header` e `.header-container` (linhas 46 a 60)
 
| Linha | Código | Explicação |
|---|---|---|
| 46 | `header{` | Seletor da tag `<header>` |
| 47 | `background-color: var(--prymary-color);` | Fundo azul-marinho da paleta |
| 48 | `color: white;` | Texto branco para contraste com o fundo escuro |
| 49 | `padding: 1rem 0;` | 16px de espaço interno em cima e embaixo, nenhum nas laterais |
| 50 | `box-shadow: 0 4px 10px rgba(0,0,0,0.1);` | Sombra: `0` deslocamento horizontal, `4px` vertical, `10px` de desfoque e preto com 10% de opacidade (`rgba`) |
| 53 | `.header-container{` | Caixa interna do cabeçalho, que alinha o conteúdo com o restante da página |
| 54 | `max-width: 1200px;` | Mesma largura máxima do `.container`, para o alinhamento bater |
| 55 | `margin: 0 auto;` | Centraliza horizontalmente |
| 56 | `padding: 0 1rem;` | Folga lateral de 16px |
| 57 | `display: flex;` | Coloca logo e menu lado a lado |
| 58 | `justify-content: space-between;` | Joga o primeiro item (logo) para a esquerda e o último (menu) para a direita |
| 59 | `align-items: center;` | Centraliza os itens verticalmente |
| 60 | `flex-wrap: wrap;` | Se não couber, o menu quebra para a linha de baixo em vez de estourar a tela |
 
#### 7. Título e links do menu (linhas 63 a 77)
 
| Linha | Código | Explicação |
|---|---|---|
| 63 | `header h1{` | Seletor descendente: só o `<h1>` que está **dentro** de `<header>` |
| 64 | `font-size: 1.8rem;` | Tamanho do logo (28,8px) |
| 65 | `letter-spacing: 1px;` | Espaço extra de 1px entre as letras |
| 68 | `nav a{` | Todos os links `<a>` dentro de `<nav>` |
| 69 | `color: #edf2f4;` | Branco levemente acinzentado |
| 70 | `text-decoration: none;` | Remove o sublinhado padrão dos links |
| 71 | `margin-left: 1.2rem;` | Afasta cada link do vizinho da esquerda |
| 72 | `font-weight: 500;` | Peso médio da fonte, entre normal (400) e negrito (700) |
| 73 | `transition: color 0.3s;` | Em vez de trocar de cor na hora, faz a mudança suave em 0,3 segundo |
| 76 | `nav a:hover, nav a.active{` | A vírgula agrupa dois seletores: link com o mouse em cima (`:hover`) **e** link da página atual (classe `active`) |
| 77 | `color: var(--accent-color);` | Ambos ficam vermelhos, indicando interação e página ativa |
 
#### 8. Carrossel — container (linhas 80 a 91)
 
| Linha | Código | Explicação |
|---|---|---|
| 80 | Comentário | Abre a seção do banner rotativo |
| 82 | `.carrossel-container{` | Moldura fixa do carrossel |
| 83 | `position: relative;` | Cria o ponto de referência para elementos filhos com `position: absolute` (como as imagens e os botões) |
| 84 | `width: 100%;` | Ocupa toda a largura disponível do pai |
| 85 | `max-width: 1200px;` | Mas nunca passa de 1200px |
| 86 | `height: 380px;` | Altura fixa do banner |
| 87 | `margin-bottom: 2.5rem;` | Espaço de 40px abaixo, separando dos produtos |
| 88 | `border-radius: 19px;` | Cantos arredondados |
| 89 | `overflow: hidden;` | Esconde tudo que sair da moldura, essencial: os slides ficam lado a lado e só um aparece |
| 90 | `box-shadow: 0 10px 25px rgba(0,0,0,0.15);` | Sombra mais profunda que a do cabeçalho, dando efeito de elevação |
| 91 | `background-color: #1a1a2e;` | Cor de fundo enquanto a imagem não carrega (mesmo valor da cor principal, escrito direto) |
 
#### 9. Carrossel — faixa de slides (linhas 94 a 102)
 
| Linha | Código | Explicação |
|---|---|---|
| 95 | Comentário | `.carrossel-wrapper` é a "esteira" que guarda todos os slides |
| 96 | `display: flex;` | Os slides ficam **lado a lado** em uma única fila |
| 97 | `width: 100%;` | Mesma largura da moldura |
| 98 | `height: 100%;` | Mesma altura da moldura |
| 99 | `transition: transform 0.6s cubic-bezier(0.25, 1, 0.5, 1);` | O JS move a esteira com `transform: translateX(...)`; esta linha anima o movimento em **0,6 s**. `cubic-bezier` define a curva de velocidade: aqui começa rápido e termina suave |
 
#### 10. Carrossel — slide e imagem (linhas 104 a 121)
 
| Linha | Código | Explicação |
|---|---|---|
| 104 | `.carrossel-slide{` | Cada slide individual (os elementos são criados pelo JavaScript) |
| 105 | `min-width: 100%;` | Cada slide ocupa 100% da moldura e **não encolhe**, mesmo com vários na fila |
| 106 | `height: 100%;` | Altura total |
| 107 | `position: relative;` | Referência para elementos posicionados dentro do slide, como textos sobre a imagem |
| 108 | `display: flex;` | Container flexível para centralizar o conteúdo |
| 109 | `align-items: center;` | Centraliza na vertical |
| 110 | `justify-content: center;` | Centraliza na horizontal |
| 113 | `.carrossel-slide img{` | Imagens dentro do slide |
| 114 | `width: 100%;` | Largura total do slide |
| 115 | `height: 100%;` | Altura total do slide |
| 116 | `object-fit: cover;` | A imagem preenche o espaço **sem deformar**; o excedente é cortado nas bordas |
| 118 | `position: absolute;` | Tira a imagem do fluxo normal para posicioná-la com precisão |
| 119 | `top: 0;` | Cola no topo do slide |
| 120 | `left: 0;` | Cola na borda esquerda |
| 121 | `z-index: 1;` | Camada de empilhamento. Quanto maior o número, mais à frente. A imagem fica na camada 1 |
 
#### 11. Camada sobre o banner — `.carrossel-overlay` (linhas 124 a 126)
 
| Linha | Código | Explicação |
|---|---|---|
| 124 | `.carrossel-overlay{` | Seletor da camada que ficará **sobre** a imagem (para texto e botão do banner) |
| 125-126 | `}` | O bloco está **vazio**: a regra foi iniciada e será completada na próxima aula |
 
> 💡 **Dica:** para o overlay aparecer sobre a imagem (que está em `z-index: 1`), ele precisará de `position: absolute` e `z-index: 2` ou maior.
 
---
 
### Tabelas comparativas
 
#### Unidades usadas no arquivo
 
| Unidade | Referência | Exemplo no código | Valor real |
|---|---|---|---|
| `px` | Pixel fixo | `max-width: 1200px` | 1200 pixels sempre |
| `rem` | Tamanho da fonte da raiz (16px) | `margin: 2rem auto` | 32px |
| `%` | Tamanho do elemento pai | `width: 100%` | Toda a largura do pai |
| `vh` | 1% da altura da janela | `100vh` | Toda a altura visível da tela |
 
#### Tipos de seletores usados
 
| Seletor | Exemplo | O que seleciona |
|---|---|---|
| Universal | `*` | Todos os elementos |
| Pseudo-classe raiz | `:root` | O elemento `<html>` |
| Elemento | `body`, `header` | Todas as tags com esse nome |
| Classe | `.container` | Elementos com `class="container"` |
| Descendente | `nav a`, `header h1` | Um elemento dentro de outro |
| Grupo | `nav a:hover, nav a.active` | Vários seletores com a mesma regra (separados por vírgula) |
| Composto | `nav a.active` | Um `<a>` que também tenha a classe `active` |
| Estado | `:hover` | Elemento quando o mouse está sobre ele |
 
#### `position` no carrossel
 
| Valor | Efeito | Onde foi usado |
|---|---|---|
| `relative` | Mantém o elemento no fluxo e vira referência para filhos absolutos | `.carrossel-container` e `.carrossel-slide` |
| `absolute` | Sai do fluxo e se posiciona em relação ao ancestral `relative` mais próximo | `.carrossel-slide img` |
 
---
 
### Erros Comuns e Cuidados
 
| Erro | Causa / Correção |
|---|---|
| `min-width: 100vh` no `body` | Propriedade errada para o objetivo. Para ocupar toda a altura da tela use `min-height: 100vh` |
| `--prymary-color` em um arquivo e `--primary-color` em outro | O nome da variável deve ser idêntico em todos os usos; caso contrário a cor não é aplicada |
| Esquecer `overflow: hidden` no carrossel | Todos os slides ficam visíveis ao lado uns dos outros e a página ganha rolagem horizontal |
| Imagem do slide sem `position: relative` no pai | A imagem com `position: absolute` se posiciona em relação à página inteira e não ao slide |
| Esquecer de fechar `}` | Todas as regras seguintes deixam de funcionar |
| `.carrossel-overlay` vazio | Não causa erro, mas não faz nada. Preencha as propriedades antes de usar a classe |
 
---
 
### Referência rápida
 
| Tarefa | Código |
|---|---|
| Declarar variável global | `:root { --cor: #e63946; }` |
| Usar variável | `color: var(--cor);` |
| Resetar margens e preenchimentos | `* { margin: 0; padding: 0; box-sizing: border-box; }` |
| Centralizar bloco horizontalmente | `margin: 0 auto;` (com `max-width`) |
| Distribuir itens nas pontas | `display: flex; justify-content: space-between;` |
| Centralizar itens na vertical | `align-items: center;` |
| Quebrar linha quando faltar espaço | `flex-wrap: wrap;` |
| Transição suave | `transition: color 0.3s;` |
| Imagem preenchendo sem deformar | `object-fit: cover;` |
| Esconder o que ultrapassa | `overflow: hidden;` |
 
**Resumo relâmpago**
 
- `:root` guarda as variáveis de cor e `var(--nome)` as utiliza.
- O seletor `*` zera margens e preenchimentos e aplica `box-sizing: border-box` a todos os elementos.
- O `body` é flex em coluna e o `.container` usa `flex: 1` para ocupar o espaço livre.
- `.container` usa `max-width` e `margin: auto` para centralizar o conteúdo.
- O cabeçalho usa `flex` com `space-between` para separar logo e menu.
- Links do menu ficam vermelhos no `:hover` e na classe `active`, com `transition` suave.
- O carrossel usa `overflow: hidden` na moldura e uma esteira `flex` com slides de `min-width: 100%`.
- A imagem usa `object-fit: cover` e `position: absolute` para preencher o slide.
- Revisar `min-width: 100vh` (trocar por `min-height`) e o nome `--prymary-color`.
 
---

*Documentação produzida durante o Curso Técnico de Informática — Senac Tatuapé*
