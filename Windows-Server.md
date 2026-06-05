> Documentação de referência sobre Windows Server, Active Directory, RAID, GPO e muito mais — com explicações detalhadas de cada conceito e etapa.
 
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
 
O Windows Server é um sistema operacional da Microsoft criado especialmente para **gerenciar redes, usuários e serviços** dentro de empresas. Diferente do Windows comum (voltado para o uso pessoal), o Windows Server oferece:
 
- Gerenciamento centralizado de usuários e computadores
- Compartilhamento seguro de arquivos e impressoras
- Serviços de rede como DNS e DHCP
- Políticas de segurança para toda a rede
- Alta disponibilidade para aplicações críticas
---
 
## Versões do Windows Server
 
| Versão | Indicado para | Características |
|---|---|---|
| **Standard** | Pequenas e médias empresas | Recursos essenciais; suporta virtualização com limitações (até 2 VMs por licença) |
| **Datacenter** | Grandes empresas e data centers | Todos os recursos; virtualização ilimitada; ideal para ambientes com muitas VMs |
 
> 💡 Para o curso e laboratório, usamos a versão **Datacenter com Experiência de Área de Trabalho** (interface gráfica), que é mais intuitiva para aprendizado.
 
---
 
## Instalação do Windows Server
 
1. Iniciar a instalação pelo arquivo ISO
2. Escolher idioma, formato de hora e teclado
3. Avançar normalmente
**Na escolha da edição, selecione:**
 
```
Windows Server Datacenter (Experiência de Área de Trabalho)
```
 
> 💡 A opção "Experiência de Área de Trabalho" inclui interface gráfica. A opção "Core" é só linha de comando — mais leve, mas exige mais conhecimento.
 
---
 
## Configuração de Rede (NIC Teaming)
 
O **NIC Teaming** (agrupamento de placas de rede) une duas ou mais interfaces de rede em uma só lógica, trazendo dois benefícios principais:
 
- **Redundância:** se uma placa falhar, a outra assume automaticamente
- **Aumento de banda:** as placas trabalham juntas, somando a velocidade
### Criar equipe de rede
 
```
Gerenciador do Servidor → Servidor Local
Em "Agrupamento NIC", clique em: Desabilitado
Clique em: Tarefas → Nova Equipe
Defina um nome (ex: NICgabrielbispo)
Selecione as placas de rede disponíveis
```
 
### Configurações recomendadas
 
| Configuração | Valor recomendado | Por quê |
|---|---|---|
| Modo de agrupamento | Alternar independente | Funciona sem configuração especial no switch |
| Balanceamento de carga | Dinâmico | Distribui o tráfego automaticamente entre as placas |
| Adaptador em espera | Nenhum (todos ativos) | Todas as placas trabalham ao mesmo tempo |
| Interface primária | Padrão | Deixa o sistema escolher a principal |
 
---
 
## RAID — RAID 1 e RAID 5
 
O RAID (Redundant Array of Independent Disks) usa vários discos físicos para melhorar a **segurança** e/ou o **desempenho** do armazenamento. Em caso de falha de hardware, os dados podem ser recuperados.
 
> ⚠️ RAID **não substitui backup**. RAID protege contra falha de disco, mas não contra exclusão acidental, vírus ou falha do servidor inteiro.
 
---
 
### RAID 1 — Espelhamento
 
- Mínimo de **2 discos**
- Cada disco é uma cópia exata do outro em tempo real
- Se um disco falhar, o outro continua funcionando normalmente
- **Desvantagem:** você usa 50% da capacidade total (ex: 2 HDs de 1TB = apenas 1TB disponível)
#### Como configurar o RAID 1
 
```
Botão direito no menu Iniciar → Gerenciamento de Disco
```
 
**Inicializar os discos novos** — escolha o tipo de tabela de partição:
 
| Tipo | Limite de capacidade | Recomendação |
|---|---|---|
| MBR | Até 2 TB por disco | Sistemas mais antigos |
| GPT | Sem limite prático (suporta até 9,4 ZB) | ✅ Recomendado para servidores modernos |
 
```
Botão direito no disco → Novo volume espelhado
(Se a opção não aparecer: clique com botão direito → Converter em Disco Dinâmico)
→ Adicione o segundo disco → Avance → Formate → Concluir
```
 
#### Se um HD falhar
 
```
Gerenciamento de Disco
→ Clique no volume espelhado com falha
→ Remover espelho
→ Escolha o disco com problema para removê-lo
```
 
#### Reconstruir o espelho com um disco novo
 
```
Clique no disco que ainda está ativo
→ Adicionar espelho
→ Escolha o novo disco inserido
→ Confirme — o Windows inicia a sincronização automaticamente
```
 
> 💡 Durante a sincronização o sistema continua funcionando normalmente, mas pode ficar mais lento.
 
---
 
### RAID 5 — Paridade Distribuída
 
- Mínimo de **3 discos**
- Os dados e a informação de paridade são distribuídos entre todos os discos
- Se **1 disco falhar**, os dados são reconstruídos automaticamente usando a paridade
- **Vantagem:** melhor aproveitamento de espaço que o RAID 1 (perde apenas 1 disco de capacidade)
- **Desvantagem:** se 2 discos falharem ao mesmo tempo, os dados são perdidos
> 💡 Exemplo: 3 HDs de 1TB em RAID 5 = 2TB utilizáveis (1TB "perdido" para paridade).
 
#### Como configurar o RAID 5
 
```
Gerenciamento de Disco
→ Botão direito em um disco dinâmico
→ Novo volume RAID-5
→ Adicione pelo menos 3 discos
→ Avance → Formate → Concluir
```
 
#### Se um HD falhar
 
> O sistema **continua funcionando** com os dados acessíveis, mas fica **vulnerável** — uma segunda falha causaria perda total. Substitua o disco com urgência.
 
```
Gerenciamento de Disco
→ Clique no volume RAID com falha
→ Reparar volume
→ Escolha o novo disco para substituição
→ Confirme — o Windows reconstrói a paridade automaticamente
```
 
---
 
## Rede Cliente-Servidor e Active Directory
 
Em uma rede cliente-servidor, existe um servidor central que **autentica, controla e gerencia** todos os usuários e computadores. Sem o servidor, os usuários não conseguem fazer login.
 
### Active Directory (AD)
 
O Active Directory é o serviço da Microsoft que implementa esse modelo. Ao instalá-lo, o servidor vira um **Controlador de Domínio (Domain Controller — DC)**.
 
**O que o AD permite fazer:**
- Criar e gerenciar usuários com uma única senha para toda a rede
- Definir permissões de acesso a pastas e recursos
- Aplicar políticas de segurança (GPOs) para todos os computadores
- Organizar usuários em grupos e departamentos
### Estrutura de Domínio
 
```
gabrielbispo.tec              → domínio raiz (matriz)
├── sp.gabrielbispo.tec       → subdomínio (filial SP)
└── sc.gabrielbispo.tec       → subdomínio (filial SC)
```
 
Essa hierarquia é chamada de **árvore de domínio**. Várias árvores juntas formam uma **floresta**.
 
### RODC (Read-Only Domain Controller)
 
Controlador de domínio **somente leitura** — contém uma cópia do AD, mas não pode fazer alterações. Indicado para filiais com menor segurança física, onde o risco de comprometimento do servidor é maior.
 
---
 
## Instalação do Active Directory
 
### Pré-requisitos obrigatórios
 
- ✅ Nome do servidor definido e limpo (sem Ç, acentos, traços ou pontos)
- ✅ IP fixo configurado no servidor
- ✅ Espaço em disco disponível
- ✅ DNS (instalado automaticamente junto com o AD)
> ⚠️ **ATENÇÃO:** O nome do servidor é definitivo após a instalação do AD. Use apenas letras e números — ex: `SRV-GABRIEL` ou `SRVDC01`.
 
### Instalar a função AD DS
 
```
Gerenciador do Servidor
→ Gerenciar → Adicionar funções e recursos
→ Avançar até a seleção de funções
→ Marcar: Serviços de Domínio Active Directory (AD DS)
→ Clique em Adicionar recursos (quando solicitado)
→ Avançar até Instalar
```
 
Após a instalação, aparecerá um aviso amarelo no Gerenciador do Servidor. Clique em:
 
```
Promover este servidor a um controlador de domínio
```
 
### Configurar o Active Directory
 
```
Escolher: Adicionar uma nova floresta
→ Nome do domínio raiz (ex: gabrielbispo.tec)
→ Nível funcional: escolha a versão mais recente disponível
→ Criar senha de recuperação (DSRM — usada para restaurar o AD em emergências)
→ Avançar até Instalar
```
 
> 💡 O servidor reiniciará automaticamente. Após o reboot, faça login com `DOMINIO\Administrador`.
 
---
 
## Instalação e Configuração do DHCP
 
O DHCP (Dynamic Host Configuration Protocol) distribui IPs automaticamente para os computadores da rede, eliminando a necessidade de configurar IP manualmente em cada máquina.
 
### Instalar a função DHCP
 
```
Gerenciador do Servidor
→ Gerenciar → Adicionar funções e recursos
→ Selecionar: Servidor DHCP
→ Avançar até Instalar
→ Concluir configuração (autorizar o servidor DHCP no AD)
```
 
> 💡 O DHCP precisa ser **autorizado no Active Directory** para funcionar — isso evita que servidores DHCP não autorizados distribuam IPs errados na rede.
 
### Informações necessárias para o escopo
 
| Campo | Valor de exemplo | O que significa |
|---|---|---|
| IP inicial | `192.168.17.100` | Primeiro IP a ser distribuído |
| IP final | `192.168.17.200` | Último IP a ser distribuído |
| Duração da concessão | 2 horas | Após esse tempo, o cliente renova o IP |
| DNS | `192.168.17.10` | IP do servidor AD/DNS |
| Gateway | `192.168.17.1` | IP do roteador da rede |
 
### Criar escopo DHCP
 
```
Ferramentas → DHCP
→ Expandir o servidor → Botão direito em IPv4
→ Novo Escopo → Avançar
→ Configurar: nome, intervalo de IPs, exclusões (IPs reservados), tempo de concessão
→ Gateway e DNS
→ Ativar o escopo → Concluir
```
 
> 💡 IPs de equipamentos fixos (servidores, impressoras, câmeras) devem ser **excluídos do escopo** ou configurados com reservas para não serem distribuídos para outros dispositivos.
 
> Ignore a configuração de WINS — tecnologia obsoleta, não é necessária em redes modernas.
 
---
 
## Usuários, Grupos e Permissões de Pasta
 
### Criar Unidade Organizacional (OU)
 
As OUs funcionam como **pastas** dentro do AD para organizar usuários, computadores e grupos por departamento ou função.
 
```
Ferramentas → Usuários e Computadores do Active Directory
→ Botão direito no domínio (ex: gabrielbispo.tec)
→ Novo → Unidade Organizacional
→ Defina um nome (ex: TI, Financeiro, Projetos, Aula1-Senac)
```
 
### Criar Usuário
 
```
Dentro da OU desejada
→ Botão direito → Novo → Usuário
→ Preencha: Nome, Sobrenome, Nome de logon
→ Defina senha → Configure opções de senha
```
 
### Criar cópia do Administrador
 
Útil para criar novos administradores com as mesmas permissões sem configurar tudo do zero.
 
```
Ferramentas → Usuários e Computadores do AD
→ Users → Botão direito em: Administrador
→ Copiar → Preencha os dados do novo usuário
```
 
> ✅ Marque sempre: **A senha nunca expira** para contas de administrador.
 
### Adicionar computador ao domínio
 
No computador cliente (Windows):
 
```
Configurações → Sistema → Sobre
→ Configurações avançadas do sistema
→ Aba: Nome do computador → Alterar
→ Selecione: Domínio
→ Digite: gabrielbispo.tec
→ Informe usuário e senha do administrador do domínio
→ Reinicie o computador
```
 
Verificar no servidor:
 
```
Active Directory → Computers
```
 
O computador aparecerá na lista após ingressar no domínio.
 
---
 
### Grupos — Tipos e Escopos
 
#### Tipos de grupo
 
| Tipo | Uso | Exemplo |
|---|---|---|
| **Segurança** | Controle de acesso a pastas, arquivos e recursos | Grupo "TI" com acesso à pasta de projetos |
| **Distribuição** | Listas de e-mail (não serve para permissões) | Lista de e-mail do departamento |
 
#### Escopo do grupo
 
| Escopo | Onde funciona | Recomendação |
|---|---|---|
| Domínio Local | Apenas dentro deste domínio | Para permissões locais |
| **Global** | Dentro do domínio e em domínios confiantes | ✅ Para agrupar usuários do mesmo domínio |
| Universal | Em toda a floresta de domínios | Para empresas com múltiplos domínios |
 
### Adicionar usuários ao grupo
 
```
Duplo clique no grupo
→ Aba: Membros → Adicionar
→ Digite os nomes dos usuários → Verificar nomes → OK → Aplicar → OK
```
 
> 💡 Também é possível adicionar **grupos dentro de grupos** (aninhamento). Isso facilita o gerenciamento — basta mover o usuário de grupo para alterar todas as suas permissões.
 
---
 
### Compartilhamento simples de pasta
 
Indicado para compartilhamentos rápidos e internos — menos controle.
 
```
Botão direito na pasta
→ Conceder acesso a → Pessoas específicas
→ Selecione: Todos (ou usuários específicos)
→ Defina permissão: Leitura ou Leitura/Gravação
→ Compartilhar
```
 
### Compartilhamento avançado (controle real)
 
Usado em ambientes corporativos — permite controle fino sobre quem acessa e o que pode fazer.
 
**Aba Compartilhamento (permissões de rede):**
 
```
Botão direito na pasta → Propriedades → Compartilhamento → Compartilhamento Avançado
→ Marcar: Compartilhar esta pasta (defina o nome de compartilhamento)
→ Permissões → Remover: Todos
→ Adicionar: Usuários do domínio → Marcar: Alteração → OK
```
 
**Aba Segurança (permissões NTFS — controle local):**
 
```
Propriedades → Segurança → Avançadas
→ Desabilitar herança → Converter permissões herdadas em explícitas
→ Editar → Remover: Usuários (permissão genérica)
→ Adicionar os grupos ou usuários desejados
→ Marcar: Modificar → OK
```
 
> 💡 As permissões de compartilhamento controlam o acesso **pela rede**. As permissões NTFS controlam o acesso **localmente e pela rede**. A permissão efetiva é sempre a **mais restritiva** entre as duas.
 
---
 
## Script de Logon e Mapeamento de Rede
 
Scripts de logon são executados automaticamente quando o usuário faz login — servem para mapear pastas de rede, abrir programas e configurar o ambiente de trabalho.
 
### Onde salvar o script
 
```
C:\Windows\SYSVOL\sysvol\NOMEDODOMINIO\scripts
```
 
> 💡 Essa pasta é replicada automaticamente para todos os controladores de domínio e acessível pelos clientes via rede — por isso é o local correto para scripts de logon.
 
### Comandos disponíveis para o script
 
| Comando | Função | Exemplo |
|---|---|---|
| `net use P: \\SERVIDOR\PASTA` | Mapeia uma pasta de rede como unidade de disco | `net use P: \\SRV-ARQUIVOS\Projetos` |
| `start "caminho\app.exe"` | Abre um programa automaticamente no logon | `start "C:\Program Files\...chrome.exe"` |
| `start https://site.com` | Abre um site no navegador padrão | `start https://www.google.com` |
 
### Criar o arquivo de script
 
Abra o Bloco de Notas e escreva:
 
```batch
net use P: \\SRV-ARQUIVOS\Projetos
start "C:\Program Files\Google\Chrome\Application\chrome.exe"
start https://www.google.com
```
 
Salvar como:
- **Local:** `C:\Windows\SYSVOL\sysvol\NOMEDODOMINIO\scripts`
- **Nome:** `logon.cmd` ou `logon.bat`
- **Tipo:** Todos os arquivos (não pode salvar como `.txt`)
> ⚠️ Se salvar como `.txt` por engano, o script não será executado. Confirme a extensão antes de salvar.
 
### Vincular o script ao usuário
 
```
Usuários e Computadores do AD
→ Botão direito no usuário → Propriedades
→ Aba: Perfil → Campo: Script de logon
→ Digite apenas o nome do arquivo: logon.cmd
```
 
> 💡 Não é necessário digitar o caminho completo — o Windows sabe procurar na pasta SYSVOL automaticamente.
 
### Enumeração baseada em acesso
 
Faz com que o usuário **veja somente as pastas que tem permissão** de acessar — pastas sem permissão ficam invisíveis, não apenas inacessíveis.
 
```
Gerenciador do Servidor
→ Serviços de Arquivo e Armazenamento → Compartilhamentos
→ Selecione a pasta compartilhada → Propriedades → Configurações
→ Ativar: Habilitar enumeração baseada em acesso
```
 
---
 
## Pasta Base (HOME)
 
A Pasta Base cria automaticamente uma **pasta pessoal exclusiva** para cada usuário dentro do servidor — como uma gaveta individual na rede. O usuário acessa sempre pela mesma letra de unidade (ex: `Z:`), mas cada um vê apenas a própria pasta.
 
### Criar e compartilhar a pasta HOME
 
```
Criar pasta com nome: HOME (em qualquer disco do servidor)
→ Botão direito → Propriedades → Compartilhamento → Compartilhamento Avançado
→ Marcar: Compartilhar esta pasta
→ Nome do compartilhamento: home$
→ Permissões → Remover: Todos
→ Adicionar: Usuários do domínio → Marcar: Alteração → OK
```
 
> 💡 O `$` no final do nome **oculta o compartilhamento** na rede — quem navegar pelo Explorador de Arquivos não verá a pasta `home$` listada, mas quem souber o caminho consegue acessar. Isso aumenta a segurança.
 
### Configuração de segurança da Pasta Base (NTFS)
 
```
Botão direito na pasta HOME → Segurança → Avançadas
→ Desabilitar herança → Remover todas as permissões herdadas
→ Adicionar → Selecionar: Usuários do domínio
→ Aplicável a: Esta pasta somente
→ Permissões: Marcar Modificar → OK
```
 
> 💡 "Esta pasta somente" é importante — permite que o sistema crie subpastas individuais para cada usuário sem dar acesso entre eles.
 
### Vincular a Pasta Base ao usuário
 
```
Usuários e Computadores do AD
→ Botão direito no usuário → Propriedades → Aba: Perfil
→ Pasta Base → Marcar: Conectar
→ Escolher letra (ex: Z:)
→ Caminho: \\NOMEDODOMINIO\home$\%USERNAME%
```
 
> 💡 `%USERNAME%` é uma variável que o Windows substitui automaticamente pelo nome de login de cada usuário — assim, cada um tem sua própria subpasta criada automaticamente no primeiro login.
 
---
 
## GPO — Group Policy Objects
 
As GPOs (Objetos de Política de Grupo) são regras aplicadas pelo Active Directory para **controlar, padronizar e restringir** o comportamento de usuários e computadores em toda a rede — sem precisar configurar cada máquina individualmente.
 
### Onde as GPOs são aplicadas
 
| Nível | Afeta | Exemplo de uso |
|---|---|---|
| Site | Todos os objetos de um site físico | Políticas de segurança para uma filial inteira |
| Domínio | Todos os objetos do domínio | Política de senha obrigatória para todos |
| **OU** | Apenas objetos da OU específica | ✅ Mais comum — restrições por departamento |
 
> 💡 GPOs são aplicadas em ordem: Site → Domínio → OU. A OU tem prioridade — pode sobrescrever políticas do domínio.
 
### Políticas x Preferências
 
| Tipo | Comportamento | Quem pode alterar |
|---|---|---|
| **Políticas** | Regras obrigatórias e permanentes | Apenas administradores |
| **Preferências** | Configurações iniciais (padrão) | O próprio usuário pode mudar depois |
 
### Criar uma GPO
 
```
Gerenciador do Servidor
→ Ferramentas → Gerenciamento de Política de Grupo
→ Expandir: Domínio → OU desejada
→ Botão direito na OU → Criar um GPO neste domínio e vinculá-lo aqui
→ Dê um nome descritivo à GPO (ex: "Bloquear CMD - TI")
→ Botão direito na GPO → Editar
```
 
### Exemplos de políticas comuns
 
#### Ocultar unidade C: (usuário vê o disco, mas não acessa)
 
```
Configuração do Usuário
→ Políticas → Modelos Administrativos
→ Componentes do Windows → Explorador de Arquivos
→ Ocultar estas unidades específicas em Meu Computador
→ Habilitar → Selecionar: Restringir apenas unidade C
```
 
#### Impedir acesso ao disco C: (usuário não vê nem acessa)
 
No mesmo local:
 
```
Impedir o acesso a unidades do Meu Computador
→ Habilitar → Selecionar: Restringir apenas unidade C
→ Aplicar → OK
```
 
> 💡 Diferença: "ocultar" esconde o disco no Explorador, mas quem souber o caminho (`C:\`) ainda acessa. "Impedir acesso" bloqueia completamente — mesmo digitando o caminho direto.
 
#### Bloquear Prompt de Comando (CMD)
 
```
Configuração do Usuário → Modelos Administrativos → Sistema
→ Impedir o acesso ao Prompt de Comando
→ Habilitar → Também desabilitar o processamento de script: Sim
```
 
#### Bloquear PowerShell e aplicativos específicos
 
```
Configuração do Usuário → Modelos Administrativos → Sistema
→ Não executar aplicativos especificados do Windows
→ Habilitar → Lista de aplicativos não permitidos → Adicionar:
```
 
| Executável | Programa bloqueado |
|---|---|
| `powershell.exe` | Windows PowerShell (versão clássica) |
| `powershell_ise.exe` | PowerShell ISE (editor integrado) |
| `pwsh.exe` | PowerShell 7+ (versão moderna) |
 
### Forçar atualização imediata da GPO
 
Por padrão, as GPOs são atualizadas nos clientes a cada 90 minutos. Para aplicar imediatamente, execute no CMD do cliente (ou remotamente):
 
```cmd
gpupdate /force
```
 
> 💡 Use `gpupdate /force` sempre que fizer alterações em GPOs e precisar testar imediatamente, sem esperar o ciclo automático.
 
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