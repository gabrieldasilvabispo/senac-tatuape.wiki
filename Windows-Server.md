O Windows Server é um sistema operacional da Microsoft criado especialmente para gerenciar redes, usuários e serviços dentro de empresas.

---

# Versões do Windows Server:

O Windows Server possui diferentes versões, cada uma com objetivos específicos.

### Windows Server Standard: 

- Possui menos recursos avançados

- Indicado para pequenas e médias empresas

- Suporta virtualização, mas com limitações

### Windows Server Datacenter:

- Versão mais completa

- Possui todos os recursos disponíveis

- Indicado para:

Grandes empresas

Data centers

Ambientes com muita virtualização

---

# Instalação do Windows Server

````
Iniciar a instalação pelo ISO.

Escolher idioma.

Avançar normalmente.
````

### Escolha da Versão:
````
Datacenter (Experiência com área de trabalho)
````
Essa opção inclui interface gráfica.

----
# Configuração de Rede (NIC Teaming)

O NIC Teaming permite unir várias placas de rede em uma só.
---

### Criar equipe de rede:

````
Vá em Servidor Local

Em Agrupamento NIC, clique em: Desabilidado.

Clique em Tarefas → Nova Equipe

Defina um nome NICgabrielbispo (exemplo)

Selecione as placas de rede disponíveis
````

---

### Configurações recomendadas:

````Modo de agrupamento````: Alternar independente

````Balanceamento de carga````: Dinâmico

````Adaptador em espera````: Nenhum (todos ativos)

````Interface primária````: padrão

---


# RAID — RAID 1 e RAID 5

RAID é uma tecnologia que usa vários discos (HDs/SSDs) para melhorar:

- Segurança dos dados

- Desempenho

- Disponibilidade

# RAID 1 — Espelhamento

- Usa no mínimo 2 discos

- Um disco é uma cópia exata do outro

Tudo que acontece em um disco → acontece no outro automaticamente.

# Configurar RAID 1
````
Clique com botão direito no menu iniciar

Abra o Gerenciamento de Disco
````
Inicializar discos:

Escolha entre MBR ou GPT.

MBR → suporta até 2TB

GPT → suporta discos maiores e é mais moderno

Recomandado: GPT

### Criar espelhamento:
````
Clique com botão direito no disco

Selecione: Novo volume espelhado

Se não aparecer: Converta para Disco Dinâmico

Adicione o segundo disco

Avance → Formate → Concluir
````
### Se um HD falha
````
Vá em Gerenciamento de Disco

Clique no volume espelhado

Selecione: Remover espelho

Escolha o disco com problema
````

### Refazer o espelho
````
Clique no disco ativo

Selecione: Adicionar espelho

Escolha o novo disco

Confirme
````
--- 

# RAID 5 — Paridade

- Usa mínimo 3 discos

- Os dados são distribuídos entre os discos

- Existe uma informação de paridade que permite recuperar dados


# Configurar RAID 5
```´
Abra Gerenciamento de Disco

Clique com botão direito em um disco

Selecione: Novo volume RAID-5

Adicione pelo menos 3 discos

Avance → Formate → Concluir
````
---

### Se um HD falhar

O sistema continua funcionando.

Os dados ainda estão acessíveis.

Mas a segurança diminui.

---

### Reparar RAID 5:
````
Vá em Gerenciamento de Disco

Clique no volume RAID

Selecione: Reparar volume

Escolha um novo disco

Confirme
````


# Rede Cliente-Servidor (Active Directory)

É uma rede centralizada, onde existe um servidor que controla tudo, esse servidor roda o Active Directory (AD) no Windows Server.

### Active Directory (AD): 

Quando você instala o AD, o servidor vira um ````Controlador de Domínio (Domain Controller - DC)````, Ele é o cérebro da rede


### Estrutura de Domínio

````gabrielbispo.tec → domínio principal (matriz)````

````sp.gabrielbispo.tec → filial```` 

````sc.gabrielbispo.tec → filial````








