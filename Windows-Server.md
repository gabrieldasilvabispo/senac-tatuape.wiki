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

Exemplo:

````gabrielbispo.tec → domínio principal (matriz)````

````sp.gabrielbispo.tec → filial```` 

````sc.gabrielbispo.tec → filial````

Isso forma uma estrutura chamada ````árvore de domínio````.

# RODC (Read-Only Domain Controller)

Controlador de domínio somente leitura

Cópia do servidor principal

# Instalação do Active Directory

Para fazer a instalção é necessario ter antes:

- Nome do servidor definido

- IP fixo configurado

- Espaço em disco disponível

- DNS (instalado automaticamente com o AD)


!!!ATENÇÃO: O **NOME DO SERVIDOR** NAO PODE TER, Ç,., TRAÇO,ACENTO,ETC. TEM QUE SER LIMPO.




Passo a passo:

````
Abrir Gerenciador do Servidor

Clicar em: Gerenciar → Adicionar funções e recursos

Avançar até selecionar o servidor

Marcar: Serviços de Domínio Active Directory

Clicar em Adicionar recursos

Avançar até Instalar 
````

Após instalar , Clique em:````Promover este servidor a um controlador de domínio````.

### Configuração do Active Directory(AD):
````
Escolher: Adicionar uma nova floresta

Definir domínio (ex: gabrielbispo.tec)

Escolher nível funcional (versão do servidor)

Criar senha de recuperação

Avançar até instalar
````
O servidor vai reiniciar automaticamente.

### Instalação do DHCP

````
Gerenciador do Servidor

Clique em: Gerenciar → Adicionar funções e recursos

Selecionar: Servidor DHCP

Avançar até instalar

Concluir configuração
````

### Configurar Escopo DHCP

Informações necessárias (exemplo):

````IP inicial: 192.168.17.100 ````

````IP final: 192.168.17.200````

````Duração: 2 horas```` 

````DNS: 192.168.17.10````

````Gateway: 192.168.17.1````

### Criar escopo:
````
Abrir: Ferramentas → DHCP

Clique com botão direito em IPv4

Selecione: Novo Escopo

Avançar e configurar:

- Nome e descrição

- Intervalo de IP

- Tempo de concessão

- Gateway

- DNS
````
Ignorar WINS (não é necessário).




# Criar um usuário e Unidade Organizacional


### Criar Unidade Organizacional:
````
Ferramentas

Usuários e Computadores do Active Directory

Botão direito no nome: exemplo (gabrielbispo.tec)

Novo

Unidade Organizacional:Exemplo(Aula1-senac)
````

### Criar Usuarios:
````
Clicar em Aula1-senac(Exemplo)

Novo

Usuário 
````
Depois colocar:

````NOME````

````SOBRENOME````

````NOME DO LOGON DO USUÁRIO```` 

# Criar uma copia do administrador
````
Feramentas: Usuários e Computadores do Active Directory

Users

Clique com botão direito em: Administrador

Clique em: Copiar

Crie o novo usuário
````

MARQUE: A SENHA NUNCA EXPIRA

# Adicionar um computador ao domínio
````
Vá em: Configurações → Sistema → Sobre

Clique em: Configurações avançadas do sistema

Aba: Nome do computador → Alterar

Selecione: Domínio

Digite: gabrielbispo.tec
````

Verificar no servidor

No Active Directory: ````Domínio → Computers````

O computador aparecerá na lista



# Usuários, Grupos e Permissões de Pasta

### Criar Unidade Organizacional:
````
Abra: Usuários e Computadores do Active Directory

Clique com o botão direito no domínio

Vá em: Novo → Unidade Organizacional

Defina um nome (ex: TI, Financeiro, Projetos)

Criar usuários
````

### Criar grupo

Dentro da Unidade Organizacional
````
Novo → Grupo

Defina um nome
````
### Tipos de grupo:

````Segurança```` → usado para permissões (acesso a pastas, arquivos, etc)

````Distribuição```` → usado para e-mails (listas)

### Escopo do grupo:

````Domínio Local````: Usado dentro do domínio específico

````Global````: Usado dentro do domínio e recomendado para usuários

````Universal````: Usado em toda a floresta

# Adicionar usuários ao grupo
````
Dê duplo clique no grupo

Vá em: Membros → Adicionar

Digite os nomes dos usuários

Clique em:Verificar nomes → OK → Aplicar → OK
````
Também é possível adicionar grupos dentro de grupos.

# Compartilhamento simples de pasta
````
Crie uma pasta em qualquer HD

Clique com botão direito: Conceder acesso a → Pessoas específicas

Selecione: Todos

Defina permissão: Leitura/Gravação

Clique em: Compartilhar
````

# Compartilhamento avançado (controle real)

- ABA COMPARTILHAMENTO

````
Clique com botão direito na pasta: Propriedades → Compartilhamento → Compartilhamento Avançado

Marque: Compartilhar esta pasta

Clique em: Permissões

Remova: Todos

Adicione: Usuários do domínio

Marque: Alteração

Clique em OK
````

- ABA SEGURANÇA:
```` 
Vá em: Segurança → Avançadas

Clique em: Desabilitar herança

Selecione: Converter permissões herdadas

Clique em: Editar

Remova: Usuários

Clique em: Adicionar

Adicione usuários ou grupos desejados

Marque: Modificar

Clique em OK
````

# Script de Logon e Mapeamento de Rede

### Aonde gravar o script:

````C:\Windows\SYSVOL\sysvol\NOMEDODOMINIO\scripts````

# Mapear uma pasta de rede

- Abra o Bloco de Notas e escreva:````net use P: \\SERVIDOR\PASTA````

- Abrir programas automaticamente: Exemplo -> ````start "C:\Program Files\Google\Chrome\Application\chrome.exe"````

- Abrir sites automaticamente: Exemplo -> ````start https://www.google.com````


# Criar um arquivo de script completo
````
Abra o Bloco de Notas

Escreva os comandos:
net use P: \\SRV-ARQUIVOS\Projetos
start "C:\Program Files\Google\Chrome\Application\chrome.exe"
start https://www.google.com

Clique em Salvar como

Escolha o local: C:\Windows\SYSVOL\sysvol\NOMEDODOMINIO\scripts

Nome do arquivo: logon.cmd ou logon.bat

Em Tipo, selecione: Todos os arquivos
````
### Vincular script ao usuário
````
Abra: Usuários e Computadores do Active Directory

Clique com botão direito no usuário

Vá em: Propriedades → Perfil

No campo: Script de logon

Digite: logon.cmd ou logon.bat ( tem que ser igual o script)
````
# Enumeração baseada em acesso (Segurança)
Esse recurso faz com que o usuário veja apenas o que ele tem permissão para acessar.

---
````
Abra o: Gerenciador do Servidor

Vá em: Serviços de Arquivo e Armazenamento → Compartilhamentos

Selecione a pasta desejada

Clique em: Propriedades → Configurações

Ative: Habilitar enumeração baseada em acesso
````

# Pasta Base

A Pasta Base funciona como uma “gaveta pessoal” de cada usuário dentro da rede.

### Criando a Pasta Base (HOME)
````
Criar pasta: Nome: HOME

Compartilhar

Botão direito → Propriedades

Aba: Compartilhamento
Compartilhamento Avançado

Marcar: Compartilhar esta pasta
Nome: home$


Permissões de compartilhamento

Clique em: Permissões

Remover:Todos

Adicionar:Usuários do domínio

Marcar:Alteração

Isso permite criar e alterar arquivos via rede
````
COLOCAR ````$```` NO FINAL DO NOME DO COMPARTILHAMENTO OCULTA ELA DA REDE.

### Configuração da Pasta Base de forma mais segura:
````
Botão direito na pasta home$

Aba: Segurança

Clique:Avançadas

Clique: Desabilitar herança

Selecionar: Remover todas as permissões herdadas

Clique em: Adicionar

Selecionar entidade de segurança

Digitar: Usuários 

Em: Aplicável a 
Selecionar: Esta pasta somente

Em permissões: Marcar Modificar
````

# Vincular Pasta Base ao Usuário
````
Abrir: Usuários e Computadores do AD
Selecionar usuários

Botão direito → Propriedades

Aba: Perfil

Em: Pasta Base

Marcar: Conectar

Escolher letra: Ex: Z:

Caminho:\NOMEDODOMINIO\home$%USERNAME%
````
# GPO (Group Policy Objects)

GPO (Group Policy Object) são políticas usadas no Active Directory para:

- Controlar usuários
- Controlar computadores
- Padronizar ambientes
- Restringir ações

GPO se aplica a: Usuários e Computadores

A GPO normalmente é vinculada a:

- Unidade Organizacional (OU)
- Domínio
- Site

### Políticas x Preferências

````Políticas````: São regras obrigatórias.

Usuário não consegue alterar

````Preferências````: São sugestões/configurações iniciais.

Usuário pode alterar depois

### Criar uma GPO
````
Abrir: Gerenciador do Servidor

Ir em: Ferramentas → Gerenciamento de Política de Grupo

Localizar: Domínio
Unidade Organizacional (OU)

Botão direito na OU: Criar um GPO neste domínio e vinculá-lo aqui

Nomear a GPO

Editar a GPO: Botão direito na GPO
````

### Ocultar unidade C:
````
Configuração do Usuário → Políticas → Modelos Administrativos → Componentes do Windows → Explorador de Arquivos → Ocultar estas unidades específicas em Meu Computador
````

### Impedir acesso ao Disco C:
No mesmo local:
````
Impedir o acesso a unidades do Meu Computador

Habilitar

Aplicar

OK
````
### Bloquear CMD e PowerShell

Criar nova GPO -> Editar GPO
````
Configuração do Usuário → Modelos Administrativos → Sistema → Impedir o acesso ao Prompt de Comando
````

### Bloquear PowerShell:

````Não executar aplicativos especificados do Windows````

Colocar os comandos:

````powershell.exe````

````powershell_ise.exe````

````pwsh.exe````


### Forçar Atualização da GPO

No CMd: ````gpupdate /force````


































# Resumo Geral — Windows Server
 
---
 
## Versões do Windows Server
 
| Versão | Indicado para | Virtualização |
|---|---|---|
| **Standard** | Pequenas e médias empresas | Limitada |
| **Datacenter** | Grandes empresas, data centers | Ilimitada |
 
---
 
## Instalação
 
1. Iniciar pelo ISO e escolher idioma
2. Selecionar versão: `Datacenter (Experiência com área de trabalho)` — inclui interface gráfica
3. Avançar normalmente até concluir
---
 
## Configuração de Rede — NIC Teaming
 
**O que é:** Une várias placas de rede em uma só, aumentando desempenho e redundância.
 
**Como configurar:**
```
Servidor Local → Agrupamento NIC → Desabilitado
Tarefas → Nova Equipe
Definir nome (ex: NICgabrielbispo)
Selecionar as placas disponíveis
```
 
**Configurações recomendadas:**
 
| Opção | Valor |
|---|---|
| Modo de agrupamento | Alternar independente |
| Balanceamento de carga | Dinâmico |
| Adaptador em espera | Nenhum (todos ativos) |
 
---
 
## RAID
 
RAID usa vários discos para melhorar segurança, desempenho e disponibilidade dos dados.
 
### RAID 1 — Espelhamento
 
- Mínimo de **2 discos**
- Um disco é cópia exata do outro
- Se um falha, o outro continua funcionando
**Configurar:**
```
Botão direito no menu Iniciar → Gerenciamento de Disco
Inicializar discos (recomendado: GPT)
Botão direito no disco → Novo volume espelhado
Adicionar segundo disco → Formatar → Concluir
```
 
> **MBR** → até 2TB | **GPT** → discos maiores, mais moderno
 
**Se um disco falhar:**
```
Gerenciamento de Disco → Volume espelhado
Remover espelho → escolher disco com problema
```
 
**Refazer o espelho:**
```
Disco ativo → Adicionar espelho → escolher novo disco → Confirmar
```
 
---
 
### RAID 5 — Paridade
 
- Mínimo de **3 discos**
- Dados distribuídos entre os discos com paridade
- Se um disco falhar: sistema continua funcionando, mas a segurança diminui
**Configurar:**
```
Gerenciamento de Disco
Botão direito no disco → Novo volume RAID-5
Adicionar pelo menos 3 discos → Formatar → Concluir
```
 
**Reparar após falha:**
```
Gerenciamento de Disco → Volume RAID
Reparar volume → escolher novo disco → Confirmar
```
 
---
 
## Active Directory (AD)
 
**O que é:** Serviço que centraliza o controle de usuários, computadores e políticas da rede. Quando instalado, o servidor vira um **Controlador de Domínio (Domain Controller — DC)**.
 
### Estrutura de domínio (exemplo)
 
```
gabrielbispo.tec          → domínio principal (matriz)
sp.gabrielbispo.tec       → filial
sc.gabrielbispo.tec       → filial
```
 
Essa estrutura é chamada de **árvore de domínio**.
 
### RODC (Read-Only Domain Controller)
Controlador de domínio somente leitura — cópia do servidor principal, usado em filiais.
 
---
 
### Pré-requisitos para instalar o AD
 
- Nome do servidor definido
- IP fixo configurado
- Espaço em disco disponível
- DNS (instalado automaticamente junto com o AD)
### Instalar o AD:
```
Gerenciador do Servidor
Gerenciar → Adicionar funções e recursos
Marcar: Serviços de Domínio Active Directory
Adicionar recursos → Avançar → Instalar
```
 
Após instalar, clicar em: **Promover este servidor a um controlador de domínio**
 
### Configurar o AD:
```
Adicionar uma nova floresta
Definir domínio (ex: gabrielbispo.tec)
Escolher nível funcional (versão do servidor)
Criar senha de recuperação
Avançar → Instalar (servidor reinicia automaticamente)
```
 
---
 
## DHCP
 
**O que é:** Serviço que distribui IPs automaticamente para os computadores da rede.
 
### Instalar:
```
Gerenciador do Servidor
Gerenciar → Adicionar funções e recursos
Selecionar: Servidor DHCP
Avançar → Instalar → Concluir configuração
```
 
### Configurar Escopo (exemplo):
 
| Campo | Valor |
|---|---|
| IP inicial | 192.168.17.100 |
| IP final | 192.168.17.200 |
| Duração | 2 horas |
| DNS | 192.168.17.10 |
| Gateway | 192.168.17.1 |
 
### Criar escopo:
```
Ferramentas → DHCP
Botão direito em IPv4 → Novo Escopo
Configurar: nome, intervalo de IP, tempo de concessão, gateway, DNS
(Ignorar WINS — não é necessário)
```
 
---
 
## Usuários e Unidades Organizacionais
 
### Criar Unidade Organizacional (OU):
```
Ferramentas → Usuários e Computadores do Active Directory
Botão direito no domínio (ex: gabrielbispo.tec)
Novo → Unidade Organizacional
Definir nome (ex: Aula1-senac)
```
 
### Criar usuário:
```
Clicar na OU criada → Novo → Usuário
Preencher: Nome, Sobrenome, Nome de logon
```
 
### Criar cópia do Administrador:
```
Users → botão direito em Administrador → Copiar
Criar novo usuário
Marcar: A senha nunca expira
```
 
---
 
## Grupos e Permissões de Pasta
 
### Criar Unidade Organizacional (OU):
```
Usuários e Computadores do Active Directory
Botão direito no domínio → Novo → Unidade Organizacional
Definir nome (ex: TI, Financeiro, Projetos)
```
 
### Criar grupo dentro da OU:
```
Dentro da OU → Novo → Grupo
Definir nome do grupo
```
 
**Tipos de grupo:**
 
| Tipo | Uso |
|---|---|
| Segurança | Permissões de acesso a pastas e arquivos |
| Distribuição | Listas de e-mail |
 
**Escopo do grupo:**
 
| Escopo | Abrangência |
|---|---|
| Domínio Local | Somente dentro do domínio específico |
| Global | Dentro do domínio — recomendado para usuários |
| Universal | Em toda a floresta de domínios |
 
### Adicionar usuários ao grupo:
```
Duplo clique no grupo → Membros → Adicionar
Digitar nomes dos usuários
Verificar nomes → OK → Aplicar → OK
```
 
> Também é possível adicionar grupos dentro de grupos.
 
---
 
## Compartilhamento de Pasta
 
### Compartilhamento simples:
```
Botão direito na pasta → Conceder acesso a → Pessoas específicas
Selecionar: Todos
Permissão: Leitura/Gravação
Clique em: Compartilhar
```
 
### Compartilhamento avançado (controle real):
 
**Aba Compartilhamento:**
```
Botão direito na pasta → Propriedades → Compartilhamento → Compartilhamento Avançado
Marcar: Compartilhar esta pasta
Permissões → Remover: Todos
Adicionar: Usuários do domínio → Marcar: Alteração → OK
```
 
**Aba Segurança:**
```
Segurança → Avançadas
Desabilitar herança → Converter permissões herdadas
Editar → Remover: Usuários
Adicionar → escolher usuários ou grupos desejados
Marcar: Modificar → OK
```
 
> Use sempre o compartilhamento avançado quando precisar de controle real por grupo ou usuário.
 
---
 
## Script de Logon e Mapeamento de Rede
 
**Local para salvar o script:**
```
C:\Windows\SYSVOL\sysvol\NOMEDODOMINIO\scripts
```
 
**Comandos usados no script:**
```batch
net use P: \\SERVIDOR\PASTA                                      :: mapeia unidade de rede
start "C:\Program Files\Google\Chrome\Application\chrome.exe"   :: abre programa
start https://www.google.com                                     :: abre site
```
 
**Criar o arquivo de script:**
```
Bloco de Notas → escrever os comandos
Salvar como → local: ...SYSVOL\scripts
Nome: logon.cmd ou logon.bat
Tipo: Todos os arquivos
```
 
**Vincular script ao usuário:**
```
Usuários e Computadores do AD
Botão direito no usuário → Propriedades → Perfil
Campo: Script de logon → digitar: logon.cmd (mesmo nome do arquivo)
```
 
---
 
## Enumeração Baseada em Acesso
 
Faz com que o usuário veja **apenas** as pastas e arquivos aos quais tem permissão.
 
```
Gerenciador do Servidor
Serviços de Arquivo e Armazenamento → Compartilhamentos
Selecionar a pasta → Propriedades → Configurações
Ativar: Habilitar enumeração baseada em acesso
```
 
---
 
## Pasta Base (HOME)
 
Funciona como uma "gaveta pessoal" de cada usuário na rede.
 
**Criar e compartilhar a pasta:**
```
Criar pasta: HOME
Botão direito → Propriedades → Compartilhamento → Compartilhamento Avançado
Marcar: Compartilhar esta pasta
Nome: home$          ← o $ no final oculta a pasta na rede
Permissões → Remover: Todos → Adicionar: Usuários do domínio → Marcar: Alteração
```
 
> Colocar `$` no final do nome de compartilhamento **oculta a pasta na rede**.
 
**Configurar segurança da pasta:**
```
Botão direito em home$ → Propriedades → Segurança → Avançadas
Desabilitar herança → Remover todas as permissões herdadas
Adicionar → Selecionar entidade → digitar: Usuários
Aplicável a: Esta pasta somente
Permissões: Marcar Modificar → OK
```
 
**Vincular Pasta Base ao usuário:**
```
Usuários e Computadores do AD → selecionar usuário
Botão direito → Propriedades → Perfil → Pasta Base
Marcar: Conectar → Letra: Z:
Caminho: \\NOMEDODOMINIO\home$\%USERNAME%
```
 
---
 
## GPO (Group Policy Objects)
 
**O que é:** Políticas usadas no Active Directory para controlar usuários e computadores, padronizar ambientes e restringir ações.
 
**Aplica-se a:** Unidade Organizacional (OU), Domínio ou Site.
 
| Tipo | Descrição |
|---|---|
| Políticas | Regras obrigatórias — o usuário não pode alterar |
| Preferências | Configurações iniciais — o usuário pode alterar depois |
 
**Criar uma GPO:**
```
Gerenciador do Servidor → Ferramentas → Gerenciamento de Política de Grupo
Localizar a OU desejada
Botão direito na OU → Criar um GPO neste domínio e vinculá-lo aqui
Nomear → Botão direito na GPO → Editar
```
 
**Ocultar unidade C::**
```
Configuração do Usuário → Políticas → Modelos Administrativos
→ Componentes do Windows → Explorador de Arquivos
→ Ocultar estas unidades específicas em Meu Computador
```
 
**Impedir acesso ao disco C::**
```
(mesmo caminho acima)
→ Impedir o acesso a unidades do Meu Computador → Habilitar → OK
```
 
**Bloquear CMD:**
```
Configuração do Usuário → Modelos Administrativos → Sistema
→ Impedir o acesso ao Prompt de Comando → Habilitar
```
 
**Bloquear PowerShell:**
```
(mesmo caminho acima)
→ Não executar aplicativos especificados do Windows
Adicionar: powershell.exe | powershell_ise.exe | pwsh.exe
```
 
**Forçar atualização da GPO:**
```cmd
gpupdate /force
```
 
---
 
## Adicionar computador ao domínio
 
```
Configurações → Sistema → Sobre
Configurações avançadas do sistema
Aba: Nome do computador → Alterar
Selecionar: Domínio
Digitar: gabrielbispo.tec
```
 
---
 
## Resumo dos componentes
 
| Componente | Função |
|---|---|
| Active Directory (AD) | Centraliza usuários, computadores e políticas da rede |
| Domain Controller (DC) | Servidor que executa o AD e controla o domínio |
| RODC | Controlador somente leitura (usado em filiais) |
| DHCP | Distribui IPs automaticamente na rede |
| NIC Teaming | Une placas de rede para redundância e desempenho |
| RAID 1 | Espelhamento de disco — foco em segurança |
| RAID 5 | Distribuição com paridade — equilíbrio entre espaço e segurança |
| DNS | Resolução de nomes — instalado automaticamente com o AD |
| Grupos de Segurança | Controlam permissões de acesso a pastas e recursos |
| Grupos de Distribuição | Listas de e-mail dentro do domínio |
| Compartilhamento Avançado | Controle granular de acesso a pastas por usuário/grupo |
| Script de Logon | Executa comandos automáticos ao usuário fazer login |
| Pasta Base (HOME) | Pasta pessoal de rede para cada usuário (home$) |
| GPO | Políticas para controlar e restringir usuários e computadores |
| Enumeração por Acesso | Oculta arquivos/pastas que o usuário não tem permissão de ver |