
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
