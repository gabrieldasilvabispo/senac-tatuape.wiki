> Estrutura básica, elementos semânticos, listas, imagens, navegação e boas práticas de HTML5.
 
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
 
*Documentação produzida durante o Curso Técnico de Informática — Senac Tatuapé*
 


























































































