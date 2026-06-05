# 🖥️ Windows Server — Curso Técnico de Informática | Senac Tatuapé
 
> Documentação de referência sobre Windows Server, Active Directory, RAID, GPO e muito mais.
 
---
 
## Sumário
 
- [O que é Windows Server](#o-que-é-windows-server)
- [Versões do Windows Server](#versões-do-windows-server)
- [Instalação do Windows Server](#instalação-do-windows-server)
- [Configuração de Rede (NIC Teaming)](#configuração-de-rede-nic-teaming)
- [RAID — RAID 1 e RAID 5](#raid--raid-1-e-raid-5)
- [Rede Cliente-Servidor e Active Directory](#rede-cliente-servidor-e-active-directory)
- [Instalação do Active Directory](#instalação-do-active-directory)
- [Instalação e Configuração do DHCP](#instalação-e-configuração-do-dhcp)
- [Usuários, Grupos e Permissões de Pasta](#usuários-grupos-e-permissões-de-pasta)
- [Script de Logon e Mapeamento de Rede](#script-de-logon-e-mapeamento-de-rede)
- [Pasta Base (HOME)](#pasta-base-home)
- [GPO — Group Policy Objects](#gpo--group-policy-objects)
---
 
## O que é Windows Server
 
O Windows Server é um sistema operacional da Microsoft criado especialmente para **gerenciar redes, usuários e serviços** dentro de empresas.
 
---
 
## Versões do Windows Server
 
| Versão | Indicado para | Características |
|---|---|---|
| **Standard** | Pequenas e médias empresas | Menos recursos avançados; suporta virtualização com limitações |
| **Datacenter** | Grandes empresas e data centers | Versão mais completa; todos os recursos; ideal para ambientes com muita virtualização |
 
---
 
## Instalação do Windows Server
 
1. Iniciar a instalação pelo ISO
2. Escolher idioma e avançar normalmente
3. Na escolha da versão, selecione:
```
Datacenter (Experiência com área de trabalho)
```
 
> Esta opção inclui interface gráfica.
 
---
 
## Configuração de Rede (NIC Teaming)
 
O **NIC Teaming** permite unir várias placas de rede em uma só, aumentando desempenho e redundância.
 
### Criar equipe de rede
 
```
Gerenciador do Servidor → Servidor Local
Em "Agrupamento NIC", clique em: Desabilitado
Clique em: Tarefas → Nova Equipe
Defina um nome (ex: NICgabrielbispo)
Selecione as placas de rede disponíveis
```
 
### Configurações recomendadas
 
| Configuração | Valor |
|---|---|
| Modo de agrupamento | Alternar independente |
| Balanceamento de carga | Dinâmico |
| Adaptador em espera | Nenhum (todos ativos) |
| Interface primária | Padrão |
 
---
 
## RAID — RAID 1 e RAID 5
 
O RAID é uma tecnologia que utiliza vários discos para melhorar **segurança**, **desempenho** e **disponibilidade** dos dados.
 
### RAID 1 — Espelhamento
 
- Mínimo de **2 discos**
- Um disco é cópia exata do outro — tudo que acontece em um reflete no outro automaticamente
#### Configurar RAID 1
 
```
Botão direito no menu Iniciar → Gerenciamento de Disco
```
 
**Inicializar os discos:** escolha entre MBR ou GPT.
 
| Tipo | Limite | Recomendação |
|---|---|---|
| MBR | Até 2 TB | Sistemas legados |
| GPT | Sem limite prático | ✅ Recomendado |
 
```
Botão direito no disco → Novo volume espelhado
(Se não aparecer: converta para Disco Dinâmico)
Adicione o segundo disco → Avance → Formate → Concluir
```
 
#### Se um HD falhar
 
```
Gerenciamento de Disco
→ Clique no volume espelhado
→ Remover espelho
→ Escolha o disco com problema
```
 
#### Refazer o espelho
 
```
Clique no disco ativo
→ Adicionar espelho
→ Escolha o novo disco
→ Confirme
```
 
---
 
### RAID 5 — Paridade
 
- Mínimo de **3 discos**
- Os dados são distribuídos entre os discos com informação de paridade, permitindo recuperação em caso de falha
#### Configurar RAID 5
 
```
Gerenciamento de Disco
→ Botão direito em um disco
→ Novo volume RAID-5
→ Adicione pelo menos 3 discos
→ Avance → Formate → Concluir
```
 
#### Se um HD falhar
 
> O sistema **continua funcionando** e os dados permanecem acessíveis, mas a segurança fica reduzida até a substituição do disco.
 
```
Gerenciamento de Disco
→ Clique no volume RAID
→ Reparar volume
→ Escolha um novo disco
→ Confirme
```
 
---
 
## Rede Cliente-Servidor e Active Directory
 
É uma rede centralizada onde um servidor controla tudo por meio do **Active Directory (AD)**.
 
### Active Directory (AD)
 
Ao instalar o AD, o servidor se torna um **Controlador de Domínio (Domain Controller — DC)**, o centro de controle da rede.
 
### Estrutura de Domínio
 
```
gabrielbispo.tec          → domínio principal (matriz)
sp.gabrielbispo.tec       → filial SP
sc.gabrielbispo.tec       → filial SC
```
 
Essa hierarquia é chamada de **árvore de domínio**.
 
### RODC (Read-Only Domain Controller)
 
Controlador de domínio **somente leitura** — funciona como uma cópia do servidor principal para filiais ou locais menos seguros.
 
---
 
## Instalação do Active Directory
 
### Pré-requisitos
 
- ✅ Nome do servidor definido (sem Ç, traços, acentos ou pontos)
- ✅ IP fixo configurado
- ✅ Espaço em disco disponível
- ✅ DNS (instalado automaticamente junto com o AD)
> ⚠️ **ATENÇÃO:** O nome do servidor deve conter apenas letras e números, sem caracteres especiais.
 
### Instalar a função AD DS
 
```
Gerenciador do Servidor
→ Gerenciar → Adicionar funções e recursos
→ Avançar até selecionar o servidor
→ Marcar: Serviços de Domínio Active Directory
→ Adicionar recursos
→ Avançar até Instalar
```
 
Após a instalação, clique em: **Promover este servidor a um controlador de domínio**
 
### Configurar o Active Directory
 
```
Escolher: Adicionar uma nova floresta
→ Definir o domínio (ex: gabrielbispo.tec)
→ Escolher nível funcional (versão do servidor)
→ Criar senha de recuperação
→ Avançar até Instalar
```
 
> O servidor reiniciará automaticamente ao concluir.
 
---
 
## Instalação e Configuração do DHCP
 
### Instalar a função DHCP
 
```
Gerenciador do Servidor
→ Gerenciar → Adicionar funções e recursos
→ Selecionar: Servidor DHCP
→ Avançar até Instalar
→ Concluir configuração
```
 
### Informações necessárias para o escopo (exemplo)
 
| Campo | Valor |
|---|---|
| IP inicial | `192.168.17.100` |
| IP final | `192.168.17.200` |
| Duração da concessão | 2 horas |
| DNS | `192.168.17.10` |
| Gateway | `192.168.17.1` |
 
### Criar escopo DHCP
 
```
Ferramentas → DHCP
→ Botão direito em IPv4
→ Novo Escopo
→ Configurar: nome, intervalo de IP, tempo de concessão, gateway e DNS
```
 
> Ignore a configuração de WINS — não é necessária.
 
---
 
## Usuários, Grupos e Permissões de Pasta
 
### Criar Unidade Organizacional (OU)
 
```
Ferramentas → Usuários e Computadores do Active Directory
→ Botão direito no domínio
→ Novo → Unidade Organizacional
→ Defina um nome (ex: TI, Financeiro, Projetos)
```
 
### Criar Usuário
 
```
Dentro da OU criada
→ Novo → Usuário
→ Preencha: Nome, Sobrenome e Nome de logon
```
 
### Criar cópia do Administrador
 
```
Ferramentas → Usuários e Computadores do Active Directory
→ Users → botão direito em: Administrador
→ Copiar → Crie o novo usuário
```
 
> ✅ Marque: **A senha nunca expira**
 
### Criar Grupo
 
```
Dentro da OU
→ Novo → Grupo
→ Defina um nome
```
 
### Tipos de grupo
 
| Tipo | Uso |
|---|---|
| **Segurança** | Permissões de acesso a pastas e arquivos |
| **Distribuição** | Listas de e-mail |
 
### Escopo do grupo
 
| Escopo | Uso |
|---|---|
| Domínio Local | Dentro do domínio específico |
| Global | Dentro do domínio — ✅ recomendado para usuários |
| Universal | Em toda a floresta |
 
### Adicionar usuários ao grupo
 
```
Duplo clique no grupo
→ Membros → Adicionar
→ Digite os nomes → Verificar nomes → OK → Aplicar → OK
```
 
> Também é possível adicionar grupos dentro de grupos.
 
### Adicionar computador ao domínio
 
```
Configurações → Sistema → Sobre
→ Configurações avançadas do sistema
→ Aba: Nome do computador → Alterar
→ Selecione: Domínio
→ Digite: gabrielbispo.tec
```
 
Verificar no servidor: **Active Directory → Computers** — o computador aparecerá na lista.
 
---
 
### Compartilhamento simples de pasta
 
```
Botão direito na pasta
→ Conceder acesso a → Pessoas específicas
→ Selecione: Todos
→ Permissão: Leitura/Gravação
→ Compartilhar
```
 
### Compartilhamento avançado (controle real)
 
**Aba Compartilhamento:**
 
```
Botão direito na pasta → Propriedades → Compartilhamento → Compartilhamento Avançado
→ Marcar: Compartilhar esta pasta
→ Permissões → Remover: Todos
→ Adicionar: Usuários do domínio → Marcar: Alteração → OK
```
 
**Aba Segurança:**
 
```
Segurança → Avançadas
→ Desabilitar herança → Converter permissões herdadas
→ Editar → Remover: Usuários
→ Adicionar → Adicionar usuários ou grupos desejados
→ Marcar: Modificar → OK
```
 
---
 
## Script de Logon e Mapeamento de Rede
 
### Onde salvar o script
 
```
C:\Windows\SYSVOL\sysvol\NOMEDODOMINIO\scripts
```
 
### Criar o script de logon
 
Abra o Bloco de Notas e escreva os comandos desejados:
 
```batch
net use P: \\SRV-ARQUIVOS\Projetos
start "C:\Program Files\Google\Chrome\Application\chrome.exe"
start https://www.google.com
```
 
| Comando | Função |
|---|---|
| `net use P: \\SERVIDOR\PASTA` | Mapeia uma pasta de rede na letra P: |
| `start "caminho\app.exe"` | Abre um programa automaticamente |
| `start https://site.com` | Abre um site automaticamente |
 
Salvar como:
- Local: `C:\Windows\SYSVOL\sysvol\NOMEDODOMINIO\scripts`
- Nome: `logon.cmd` ou `logon.bat`
- Tipo: **Todos os arquivos**
### Vincular script ao usuário
 
```
Usuários e Computadores do Active Directory
→ Botão direito no usuário → Propriedades
→ Aba: Perfil → Script de logon
→ Digite: logon.cmd (igual ao nome do arquivo)
```
 
### Enumeração baseada em acesso
 
Faz com que o usuário **veja apenas o que tem permissão** de acessar.
 
```
Gerenciador do Servidor
→ Serviços de Arquivo e Armazenamento → Compartilhamentos
→ Selecione a pasta → Propriedades → Configurações
→ Ativar: Habilitar enumeração baseada em acesso
```
 
---
 
## Pasta Base (HOME)
 
A Pasta Base funciona como uma **gaveta pessoal** de cada usuário na rede.
 
### Criar e compartilhar a pasta HOME
 
```
Criar pasta com nome: HOME
→ Botão direito → Propriedades → Compartilhamento → Compartilhamento Avançado
→ Marcar: Compartilhar esta pasta
→ Nome: home$
→ Permissões → Remover: Todos
→ Adicionar: Usuários do domínio → Marcar: Alteração → OK
```
 
> ⚠️ Colocar `$` no final do nome de compartilhamento **oculta a pasta** na rede.
 
### Configuração de segurança da Pasta Base
 
```
Botão direito na pasta home$ → Segurança → Avançadas
→ Desabilitar herança → Remover todas as permissões herdadas
→ Adicionar → Selecionar entidade: Usuários
→ Aplicável a: Esta pasta somente
→ Permissões: Marcar Modificar → OK
```
 
### Vincular Pasta Base ao usuário
 
```
Usuários e Computadores do AD
→ Botão direito no usuário → Propriedades → Aba: Perfil
→ Pasta Base → Marcar: Conectar
→ Escolher letra (ex: Z:)
→ Caminho: \\NOMEDODOMINIO\home$\%USERNAME%
```
 
---
 
## GPO — Group Policy Objects
 
As GPOs são políticas do Active Directory para **controlar e padronizar** o ambiente de usuários e computadores.
 
### Onde se aplica
 
- Unidade Organizacional (OU)
- Domínio
- Site
### Políticas x Preferências
 
| Tipo | Descrição |
|---|---|
| **Políticas** | Regras obrigatórias — o usuário **não pode** alterar |
| **Preferências** | Configurações iniciais — o usuário **pode** alterar depois |
 
### Criar uma GPO
 
```
Gerenciador do Servidor
→ Ferramentas → Gerenciamento de Política de Grupo
→ Localizar a OU desejada
→ Botão direito na OU: Criar um GPO neste domínio e vinculá-lo aqui
→ Nomear a GPO
→ Botão direito na GPO → Editar
```
 
### Exemplos de políticas comuns
 
#### Ocultar unidade C:
 
```
Configuração do Usuário
→ Políticas → Modelos Administrativos
→ Componentes do Windows → Explorador de Arquivos
→ Ocultar estas unidades específicas em Meu Computador
```
 
#### Impedir acesso ao disco C:
 
No mesmo local:
 
```
Impedir o acesso a unidades do Meu Computador → Habilitar → Aplicar → OK
```
 
#### Bloquear CMD
 
```
Configuração do Usuário → Modelos Administrativos → Sistema
→ Impedir o acesso ao Prompt de Comando
```
 
#### Bloquear PowerShell
 
```
Não executar aplicativos especificados do Windows
```
 
Adicionar à lista:
 
```
powershell.exe
powershell_ise.exe
pwsh.exe
```
 
### Forçar atualização da GPO
 
No CMD do cliente:
 
```cmd
gpupdate /force
```
 
---
 
*Documentação produzida durante o Curso Técnico de Informática — Senac Tatuapé*
 

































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