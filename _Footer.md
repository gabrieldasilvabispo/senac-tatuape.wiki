# UC1

## Teoria de hardware


### CPU 

Cache L2 - Fica entre o núcleo do processador (CPU) e a memória L3 (se houver). Cada núcleo de um processador pode ter seu próprio cache L2 dedicado. Em alguns processadores, o cache L2 pode ser compartilhado entre múltiplos núcleos, mas é mais comum que seja dedicado a um único núcleo

Cache L3 - Normalmente é compartilhado entre todos os núcleos do processador. Ou seja, todos os núcleos podem acessar o cache L3, o que ajuda a reduzir a latência de acesso à memória entre os núcleos

GHz - Os GHz (gigaherzes) nas especificações de um processador indicam a frequência de clock, ou seja, a quantidade de ciclos que o processador pode realizar por segundo. Um gigahertz (1 GHz) equivale a 1 bilhão de ciclos por segundo, Quanto maior a frequência de clock, teoricamente, mais rápido o processador pode realizar tarefas, já que ele pode executar mais instruções por segundo

Significado das letras no final dos processadores:

INTEL 

K - Desbloqueado para overclock 

KF - Desbloqueado para overclock, e sem GPU integrada

F - Sem GPU integrada 

T - Baixo consumo, focado em eficiência energética, geralmente  com menor desempunho 

H - Usados em notenooks

HK - Alta performance + overclock  

U - Para notebooks finos, boa duração de bateria 

Todos os processadores intel possuem vídeo integrado, menos os que tem a letra 'F' no final

AMD

X - Modelos com clocks mais altos e melhor performance

G - Com gráficos integrados  

X3D - Cache extra

### Placa mãe:

Intel 

H - básico 

B - intermediário

Z - entusiasta, suporte a overclock 

Q - corporativo 

AMD 

A - básico

B - intermediário, suporte a overclock

X - top de linha, mais recursos, overclock   

PWM - alimentar fans (ventoinhas)

DEBUG LED - sinalizar os erros

VRM - para filtrar energia


### Monitor

RGB 12V 4 pinos

ARGB 5V 3 pinos

TN - alta velocidade

VA - cores mais lavadas

IPS - cores mais vivas

OLED - top de linha usado para movimento

Resolução - quantidade de pixels


### Placa de Vídeo
 
Gargalo - quando algo esta limitando o desempenho

Ray Trancing - traçado de raios( luz, sombras)

DLSS - processa em uma resolução mais baixa, e mostra em uma resolução mais alta

Frame Generation - cria frames com Ia

### Armazenamento 

TBW - vida útil do armazenamento

MTBF - é uma métrica de confiabilidade que mede o tempo médio que um sistema ou equipamento reparável opera antes de apresentar uma falha


### Fonte

80 Plus - selo de aprovação mais básico

Cybenetics - selo de aprovação mais rigoroso

### Cooler 

Cooler box(que vem junto com o processador) não é recomendável, preferível comprar separado

Cooler que tem tubos são os melhores

### Ferramentas de testes pc :

Tm5 - testa para ver se não tem erro nas memória

Crystaldiskinfo - armazenamento

Crystaldiskmark - testa se as memória estão com a frequência certa

Hwmonitor - verificar a temperatura do hardware

Cpu-z

CinebenchR23 - testa a cpu

Unigineheaven - teste de gpu

Uniginesuperposition - teste gpu

Uniginevalley - teste gpu

Funmark - teste mais rigoroso da gpu

DriverBooster - baixar drivers

Aida64 - para ter uma visão geral do pc

Cpubenchmark - teste de desempenho

### Sites úteis:

https://pc-builds.com/ - teste de fonte,compatibilidade,etc

https://www.buildcores.com/ - montagem de pc 3D





## Elétrica Básica

<img width="1422" height="698" alt="image" src="https://github.com/user-attachments/assets/601a28b7-3a6d-4f9d-b04b-5445f01f6539" />

<img width="858" height="524" alt="image" src="https://github.com/user-attachments/assets/2f6beece-add8-47b5-a3ef-e51119082367" />

tensão continua é a que tem lado positivo e negativo

negativo é sempre em baixo


<img width="849" height="599" alt="493565273-6ebaaaf4-2fcb-467a-afca-9fdf569105e6" src="https://github.com/user-attachments/assets/9fafc8a7-a01c-4151-b89c-e6bd1e8fb682" />


https://www.tinkercad.com/things/lH7OSV6fnbL-terrific-robo-gogo

## Eletrônica Básica Arduino

GND - Negativo

Arduino é linguagem C

começa com /** e fecha com */ - documentação de cabeçalho

// comentário em linha

linguagem C termina a linha sempre com ;

pinMode - configurar o pino como saida

digitalWrite - acender o LED(HIGH= SV ou 1 binário )

LOW - desliga

HIGH - liga

delay - esperar 1000(1 segundo)

## git/github

Git - é um sistema de controle de versão. Ele é uma ferramenta instalada no seu computador que permite salvar, rastrear e gerenciar versões do seu código.

GitHub - é uma plataforma online. Ele hospeda repositórios Git na nuvem, permitindo compartilhar código, colaborar com outras pessoas e armazenar backups dos seus projetos.


# UC3 


## Cabeamento de Rede

### LAN: 

A palavra "LAN" é uma sigla que significa "Local Area Network", ou em português, Rede de Área Local

Uma LAN é um tipo de rede de computadores que conecta dispositivos em uma área geográfica limitada, como:

Uma casa

Um escritório

Uma escola

Um laboratório

Características principais:

Curta distância (geralmente dentro de um mesmo prédio)

Alta velocidade de conexão

Geralmente controlada por uma única organização ou pessoa

Usa cabos Ethernet ou conexões sem fio (Wi-Fi)

### MAN: 

(Metropolitan Area Network) – Rede metropolitana

Onde? Em uma cidade ou bairro.

Exemplo: Uma empresa com vários prédios em uma cidade, todos conectados entre si.

### WAN: 

(Wide Area Network) – Rede de longa distância

Onde? Em lugares MUITO distantes (cidades, países, até o mundo todo).

Exemplo: A internet é uma WAN — ela conecta computadores do mundo inteiro.

### Cabos de Rede (CAT)

“CAT” significa *Categoria*. Cada tipo define velocidade máxima e qualidade de transmissão

CAT5e
- Tipo: cabo mais antigo, porém eficiente.  
- Significado de “e” : versão aprimorada do CAT5.  
- Distância máxima: 100 metros.  
- Velocidade máxima: 1000 Mb/s (1 Gb/s).  
- Preço médio: R$ 1,00 por metro.  
- Características:
  - Fino e maleável.  
  - 4 pares de fios (8 fios no total).  
  - Fácil de passar em conduítes.

CAT6
- Tipo: mais moderno e rápido.  
- *Distância máxima: 100 metros.  
- *Velocidade máxima: até 10.000 Mb/s (10 Gb/s).  
- *Preço médio: R$ 3,00 por metro.  
- *Características:
  - Cabo mais grosso, com separador plástico interno.  
  - Mais difícil de passar em tubulação.

- Para cabos acima de 100 metros, é necessário usar um repetidor de sinal

### Conectores RJ45

Use o conector compatível com o tipo de cabo:
- CAT5e → RJ45 CAT5e  
- CAT6 → RJ45 CAT6

Pinos e Funções (da esquerda para a direita)
| Pino | Função | Descrição |
|------|---------|-----------|

| 1 e 2 | TX | Transmissor |

| 3 e 6 | RX | Receptor |

| 4 e 5 | Fone / GND | Telefonia ou aterramento |

| 7 e 8 | GND | Aterramento |

Resumo
- 1 MB/s = 8 Mb/s  
- Upload alto é essencial para jogos e lives.  
- Fibra óptica é a melhor opção de conexão.  
- Cabos CAT5e e CAT6 têm funções parecidas, mas o CAT6 é mais rápido e resistente.  
- Use conectores RJ45 corretos para evitar perda de sinal.

## Normas de Cabeamento de Rede – T568A, T568B e Crossover

As normas *T568A* e *T568B* definem a *ordem dos fios* dentro de um conector *RJ45, garantindo **padrão e compatibilidade* na montagem de cabos de rede Ethernet.

## O que são as normas T568A e T568B?

Essas normas padronizam a *disposição dos pares de fios* (de cores diferentes) em cabos de rede *CAT5e, **CAT6* e superiores.

## Norma T568A
- É a mais comum em *instalações residenciais*.
- Utilizada por padrão em *cabos CAT5e*.

## Norma T568B
- É a mais usada em *instalações comerciais e profissionais*.
- É *obrigatória* para cabos *CAT6* e superiores.

## Importante

- *Mantenha o mesmo padrão em todo o projeto.*  
  Se o projeto começou com a *norma T568A, continue **tudo em T568A*.  
  Se começou com *T568B, mantenha **tudo em T568B*.  
- *Nunca misture as duas normas* no mesmo sistema, pois isso pode causar falhas na comunicação de rede.

# Norma Crossover

A *Norma Crossover* é usada para *conectar dois dispositivos do mesmo tipo diretamente*, sem a necessidade de um switch ou roteador (por exemplo, PC ↔ PC ou switch ↔ switch).

Ela serve como *ferramenta de teste ou ligação direta* entre equipamentos.

## Configuração do Cabo Crossover

- *Em uma ponta:* Norma *T568A*  
- *Na outra ponta:* Norma *T568B*

Isso faz com que os pares de *transmissão (TX)* e *recepção (RX)* se cruzem, permitindo a comunicação direta.

## Pinagem

| Função | Pinos | Norma 568A | Norma 568B |
|:--------|:------|:------------|:------------|
| *Transmissão (TX)* | 1, 2 | Branco/Verde – Verde | Branco/Laranja – Laranja |
| *Recepção (RX)* | 3, 6 | Branco/Laranja – Laranja | Branco/Verde – Verde |

No *cabo crossover, os fios de **TX e RX* são invertidos entre as pontas, possibilitando a troca direta de dados entre dois dispositivos sem intermediários.

## Dica Final

- Use *T568B* em cabos *CAT6* e projetos novos.  
- Mantenha *um único padrão* em todo o cabeamento.  
- Utilize o *crossover* apenas para *testes ou conexões diretas* entre equipamentos.





![padrões](https://github.com/user-attachments/assets/a8c4967a-0a2c-4edd-a08b-0937ffae3e1d)



# Cabo Rollover (Console)

O *cabo Rollover* é um tipo especial de cabo de rede usado, principalmente, para *conexões de console* em roteadores, switches e outros equipamentos de rede.  
Ele é diferente do cabo padrão, pois suas conexões são *invertidas (em espelho)*.

---

## Estrutura do Cabo

- *Norma:* Utiliza a *mesma norma 568B* em ambos os lados.  
- *Diferença:* Em um dos conectores, os fios seguem a *ordem espelhada* da norma 568B.

Ou seja, os pinos são invertidos de ponta a ponta — o *pino 1* de um lado se conecta ao *pino 8* do outro, e assim por diante.

---

## Conectores

O cabo pode utilizar:

- *RJ45 Passante:*  
  Facilita a montagem do conector, permitindo verificar a posição dos fios antes de crimpá-los.

- *M8V, Jack ou Keystone:*  
  Usados em painéis de rede ou tomadas modulares, garantindo melhor acabamento e organização.

---

## Dica Técnica

- O *Rollover* é *diferente do Crossover*:  
  - Rollover → fios completamente invertidos (espelhados).  
  - Crossover → apenas alguns fios trocam de posição (1↔3 e 2↔6).  
- É muito utilizado para *configurações diretas* de equipamentos de rede via *porta console*.

# Resumo

| Tipo de Cabo | Norma | Conexão | Uso Comum |
|:--------------|:--------|:------------|:-------------|
| Rollover | 568B (espelhado) | Invertido (1↔8, 2↔7...) | Console de switches e roteadores |
| Crossover | 568A ↔ 568B | Parcialmente cruzado | Conexão direta entre PCs ou roteadores |
| Direto (Padrão) | 568B ↔ 568B | Igual nas duas pontas | Conexão PC → Switch/Router |


## Linux 

Sim, as principais big techs (como Google, Amazon, Meta, Microsoft e Apple) utilizam sistemas operacionais open source, principalmente baseados em Linux.
 Motivos principais:


- Estabilidade e desempenho — o Linux é rápido, confiável e suporta grandes servidores e datacenters.


- Segurança — o código aberto permite que especialistas do mundo todo encontrem e corrijam falhas rapidamente.


- Custo — por ser gratuito e livre de licenças caras.


- Personalização — cada empresa pode adaptar o sistema conforme suas necessidades (como o Android, baseado em Linux).


- Comunidade e inovação — o software livre evolui rápido graças à colaboração global.


### Exemplo:


Google usa Linux em seus servidores e o Android é baseado nele.


Amazon (AWS) roda principalmente em Linux.


Meta e Microsoft também utilizam Linux em seus datacenters e serviços em nuvem.

Case Sensitive - o sistema diferencia letras maiúsculas e minúsculas.





### Comandos(terminal)

sites:https://guiafoca.org/guiaonline/inicianteintermediario/
      https://ss64.com/bash/


sudo - usado para executar comandos com privilégios de administrador (root).

apt - é o que o Linux usa para baixar e instalar programas de forma segura, diretamente dos repositórios oficiais.

install - diz ao apt para instalar algo.

reboot - reiniciar sistema 

poweroff - desliga sistema

sudo apt update - Atualizar as listas do Sources.list

sudo apt upgrade - Atualizar todos os softwares

sudo apt full-upgrade - Atualizar todos os softwares Forçado

sudo apt dist-upgrade - Atualizar todo o Sistema Operacional (Kernel - Núcleo)

sudo apt autoremove - Limpar aplicativos desnecessários

sudo apt autoclean - Limpar o sistema operacional

TAB (tabulador): Auto-Complemento
Ctrl + Alt + F? (F1 até F7): Bash/Shell (puro)
F1 até F6: Terminal
F7: Ambiente Gráfico 

history - mostrar historico

### Atalhos(Linux)

Ctrl + Alt + t - terminal

Ctrl + D - comando exit

Ctrl + Alt + Backspace - finalizar ambiente grafico 

Ctrl + L: clear

Ctrl + Alt + L: Bloquear a Tela

### Configuração do Git Local(no terminal)

git clone - clonar um repositório 

git pull - O comando git pull serve para atualizar o seu repositório local com as alterações mais recentes do repositório remoto(por exemplo, do github)

git add . - atualizar tudo

git commit -m "atualização" - O comando git commit -m é usado para salvar suas alterações no repositório local, criando um novo ponto na linha do tempo do projeto (um commit).

A opção -m serve para adicionar uma mensagem ao commit — uma descrição curta e clara do que foi alterado.

git push - enviar suas alterações locais para o repositório remoto(por exemplo, github)

Os comandos git config --global user.name e git config --global user.email servem para configurar sua identidade no Git, ou seja, quem é o autor dos commits que você faz:

git config --global user.name - define o nome do autor dos commits

git config --global user.email - define o e-mail que aparecerá junto do nome no histórico de commits

git --list - O comando git config --list - é usado para mostrar todas as configurações atuais do Git no seu ambiente

O -- (dois hifens) no Git (e em muitos outros comandos de terminal) serve para indicar o início de uma opção ou parâmetro nomeado.

Em resumo:

Tudo que vem depois de -- é uma opção do comando, e não um argumento comum.

Em alguns comandos, -- sozinho (sem nada depois) tem outro papel: ele separa opções de nomes de arquivos.

-- → marca o início de uma opção longa (ex: --global, --list)

- → marca uma opção curta (ex: -m)

-- (sozinho) → separa opções de nomes de arquivos ou branches


[Projeto Distrosea.com ](https://distrosea.com/pt/)- site para testa distribuições linux
