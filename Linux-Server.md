> Documentação de referência rápida sobre Linux, servidores e redes.
 
---
 
## Sumário
 
- [Referência Rápida de Comandos](#referência-rápida-de-comandos)
- [Nomes e Siglas](#nomes-e-siglas)
- [Instalação do Debian 13 Server](#instalação-do-debian-13-server)
- [Instalação do SSH](#instalação-do-ssh)
- [Instalação do Debian — Servidor Web](#instalação-do-debian--servidor-web)
- [Configurando IP Fixo no Debian](#configurando-ip-fixo-no-debian)
- [Instalação do LinuxLogo](#instalação-do-linuxlogo)
- [Instalação do WordPress](#instalação-do-wordpress)
- [Projeto Tomcat — Servidor de Aplicações Java](#projeto-tomcat--servidor-de-aplicações-java)
- [Tomcat — MySQL, Workbench e Backup](#tomcat--mysql-workbench-e-backup)
- [NAT, Firewall e Bloqueio de Sites](#nat-firewall-e-bloqueio-de-sites)
---
 
## Referência Rápida de Comandos
 
### Sistema
 
| Comando | Descrição |
|---|---|
| `shutdown -h now` | Desligar o sistema |
| `reboot` | Reiniciar o sistema |
| `exit` | Fazer logoff |
| `hostnamectl` | Informações do sistema |
| `history` | Exibir os últimos 1000 comandos digitados |
 
### Navegação e Arquivos
 
| Comando | Descrição |
|---|---|
| `pwd` | Exibir o diretório atual |
| `cd` | Voltar para o diretório pessoal (`~`) |
| `cd /` | Ir para a raiz do sistema |
| `cd ..` | Voltar um nível |
| `ls` | Listar arquivos e diretórios |
| `ls -l` | Listar com permissões |
| `cp <origem> <destino>` | Criar uma cópia de arquivo |
| `rm <arquivo>` | Excluir um arquivo |
| `cat <arquivo>` | Exibir o conteúdo de um arquivo no terminal |
| `nano <arquivo>` | Editar um arquivo no terminal |
 
### Rede
 
| Comando | Descrição |
|---|---|
| `ip a` | Exibir informações de rede |
| `link/ether` | Endereço MAC da interface |
 
### Serviços (systemctl)
 
| Comando | Descrição |
|---|---|
| `systemctl status <serviço>` | Verificar o status do serviço |
| `systemctl start <serviço>` | Iniciar o serviço |
| `systemctl stop <serviço>` | Parar o serviço |
| `systemctl restart <serviço>` | Reiniciar o serviço |
| `systemctl enable <serviço>` | Habilitar o serviço na inicialização |
 
> **Cliente SSH recomendado:** PuTTY
 
---
 
## Nomes e Siglas
 
| Símbolo / Termo | Significado |
|---|---|
| `ssh` | Acesso remoto seguro ao servidor |
| `/etc` | Diretório de configuração do sistema |
| `~` | Diretório padrão do usuário (`/home/usuario`) |
| `#` | Indica usuário **root** (administrador) |
| `$` | Indica usuário comum |
| `/home` | Diretório dos usuários |
| `/lost+found` | Recuperação de arquivos em caso de erros no disco |
 
---
 
## Instalação do Debian 13 Server
 
### Passo 1 — Iniciar o instalador
 
Selecione `Graphical Install` para usar a interface gráfica.
 
### Passo 2 — Configurações regionais e de rede
 
Configure:
- Idioma
- Região
- Teclado
- Rede (o nome de domínio pode ficar em branco por ora)
### Passo 3 — Senha do administrador
 
Defina a senha do usuário `root`.
 
### Passo 4 — Particionamento de disco
 
Selecione:
 
```
Assistido — usar disco inteiro e configurar LVM
```
 
> O LVM (Logical Volume Manager) permite gerenciar discos de forma mais flexível.
 
### Passo 5 — Esquema de partições
 
Selecione:
 
```
Partições /home, /var e /tmp separadas
```
 
| Partição | Função |
|---|---|
| `/home` | Arquivos dos usuários |
| `/var` | Logs e dados variáveis do sistema |
| `/tmp` | Arquivos temporários |
 
### Passo 6 — Gerenciador de pacotes
 
- **Ler mídia adicional:** `NÃO`
- **Espelho (mirror):** escolha o primeiro da lista
- **Proxy HTTP:** deixe em branco se não usar proxy
**Seleção de software** — marque apenas:
 
- ✅ Servidor SSH
- ✅ Utilitários de sistema padrão
---
 
## Instalação do SSH
 
```bash
apt install openssh-server
systemctl start ssh
systemctl status ssh
```
 
---
 
## Instalação do Debian — Servidor Web
 
### Nome de domínio
 
Quando solicitado, digite:
 
```
domain.com.br
```
 
### Outras opções
 
```
Ler mídia adicional: NÃO
Proxy: deixe em branco
Demais perguntas (Sim/Não): pode confirmar com Sim
```
 
### Seleção de software
 
- ✅ Servidor Web
- ✅ Servidor SSH
- ✅ Utilitários de sistema padrão
---
 
## Configurando IP Fixo no Debian
 
> **Antes de começar:** identifique o IP da máquina, a máscara de rede e o gateway da rede.
 
### Passo 1 — Acessar o diretório de rede
 
```bash
cd /etc/network
```
 
### Passo 2 — Editar o arquivo de interfaces
 
```bash
cp interfaces interfaces.bkp     # backup
nano interfaces
```
 
Altere a linha `iface enp0s3 inet dhcp` para `static` e adicione:
 
```
iface enp0s3 inet static
  address 10.26.44.X/24       # substitua X pelo seu IP
  netmask 255.255.255.0
  gateway 10.26.44.1
```
 
Salvar e sair: `Ctrl+O` → `Enter` → `Ctrl+X`
 
### Passo 3 — Instalar e configurar o DNS
 
```bash
apt install systemd-resolved
cd /etc/systemd
cp resolved.conf resolved.conf.bkp
nano resolved.conf
```
 
Adicione abaixo da linha `[Resolve]`:
 
```
DNS=8.8.8.8 8.8.4.4
```
 
Reiniciar o serviço:
 
```bash
systemctl restart systemd-resolved
```
 
### Passo 4 — Reiniciar a rede
 
```bash
systemctl restart networking
# ou
reboot
```
 
---
 
## Instalação do LinuxLogo
 
```bash
apt install linuxlogo
cd /etc
cat issue.linuxlogo > issue
```
 
---
 
## Instalação do WordPress
 
### Passo 1 — Instalar o Linux
 
Instalar o Debian como **Servidor Web** e fixar o IP (conforme seções anteriores).
 
### Passo 2 — Verificar o Apache
 
```bash
systemctl status apache2
systemctl start apache2    # se não estiver rodando
```
 
### Passo 3 — Instalar o MariaDB
 
```bash
apt install mariadb-server
systemctl status mariadb
mariadb-secure-installation
```
 
### Passo 4 — Criar banco de dados e usuário
 
```bash
mariadb
```
 
```sql
CREATE DATABASE wordpress;
CREATE USER 'admin'@'localhost' IDENTIFIED BY '123@senac';
GRANT ALL PRIVILEGES ON wordpress.* TO 'admin'@'localhost';
FLUSH PRIVILEGES;
SELECT User, Db, Host FROM mysql.db;   -- confirmar configuração
QUIT;
```
 
### Passo 5 — Instalar o PHP
 
```bash
apt install php phpmyadmin
systemctl restart apache2
php -v
```
 
Acesse o phpMyAdmin pelo navegador: `http://IP_DO_SERVIDOR/phpmyadmin`  
Usuário: `admin` | Senha: `123@senac`
 
#### Ajustar limite de memória do PHP
 
```bash
cd /etc/php/8.x/apache2    # substitua x pela sua versão
cp php.ini php.ini.bkp
nano php.ini               # procure por: memory_limit
```
 
| Uso | Valor recomendado |
|---|---|
| Padrão | `128M` |
| Uso comum | `256M` |
| E-commerce | `512M` |
 
### Passo 6 — Instalar o WordPress
 
```bash
cd /var/www/html
rm index.html
cd ..
 
wget http://wordpress.org/latest.tar.gz
tar -xzvf latest.tar.gz
rsync -avP wordpress/ /var/www/html
chown -R www-data:www-data /var/www/html
```
 
---
 
## Projeto Tomcat — Servidor de Aplicações Java
 
> O Apache Tomcat é um servidor que executa aplicações Java na web.
 
### Passo 1 — Instalar o Linux
 
- 1 placa de rede (modo bridge)
- Instalar apenas **sistema básico** e **SSH** (⚠️ **não instalar Servidor Web**)
- Configurar LinuxLogo e IP fixo
- Testar: `ping google.com`
**Particionamento:** Assistido com LVM → `/home`, `/var` e `/tmp` separados  
**Seleção de software:** Servidor SSH + Utilitários padrão
 
### Passo 2 — Instalar o Java
 
```bash
apt install default-jdk
java -version
javac -version
```
 
### Passo 3 — Instalar o Apache Tomcat 11
 
```bash
apt install tomcat11 tomcat11-admin tomcat11-examples tomcat11-docs
systemctl status tomcat11
```
 
### Passo 4 — Criar usuário administrador do Tomcat
 
```bash
cd /etc/tomcat11
cp tomcat-users.xml tomcat-users.xml.bkp
nano tomcat-users.xml
```
 
Remova os comentários `<!--` e `-->` ao redor da tag de usuário e edite:
 
```xml
<user username="admin" password="sua_senha" roles="manager-gui,admin-gui"/>
```
 
```bash
systemctl restart tomcat11
```
 
### Passo 5 — Instalar o MySQL (Oracle)
 
```bash
apt install gnupg
wget https://dev.mysql.com/get/mysql-apt-config_0.8.36-1_all.deb
dpkg -i mysql-apt-config*.deb
apt update
apt install mysql-server
mysql -V
```
 
> Após instalar: `mysql_secure_installation`
 
#### Criar banco de dados da aplicação
 
```bash
mysql -u root -p
```
 
```sql
SHOW DATABASES;
CREATE DATABASE agenda;
USE agenda;
 
CREATE TABLE contatos (
  idcon  INT PRIMARY KEY AUTO_INCREMENT,
  nome   VARCHAR(30) NOT NULL,
  fone   VARCHAR(15) NOT NULL,
  email  VARCHAR(30)
);
 
DESCRIBE contatos;
-- Ctrl+D para sair
```
 
### Passo 6 — Implantar a aplicação no Tomcat
 
1. Acesse: `http://IP_DO_SERVIDOR:8080`
2. Clique em **Manager App** e faça login com o usuário `admin`
3. Na seção **WAR file to deploy**, selecione o arquivo `.war` e clique em **Deploy**
4. A aplicação ficará disponível em: `http://IP_DO_SERVIDOR:8080/agenda`
---
 
## Tomcat — MySQL, Workbench e Backup
 
### Criar usuário administrador no MySQL
 
```bash
mysql -u root -p
```
 
```sql
CREATE USER 'dba'@'%' IDENTIFIED BY '123@senac';
GRANT ALL PRIVILEGES ON *.* TO 'dba'@'%';
FLUSH PRIVILEGES;
```
 
> `%` permite acesso de qualquer IP. Em produção, prefira: `'dba'@'192.168.0.%'`
 
### MySQL Workbench
 
Ferramenta gráfica para gerenciar bancos de dados MySQL.
 
**Criar conexão:**
1. Clique em `+` (Nova conexão)
2. Preencha: nome, host (IP do servidor), usuário (`dba`)
3. Clique em **OK** e depois na conexão para conectar
**Comandos úteis no Workbench:**
 
```sql
SHOW DATABASES;
USE agenda;
SELECT * FROM contatos;
```
 
> ⚠️ No Workbench, use `Ctrl+Enter` para executar comandos.
 
### Backup do banco de dados
 
```
Administration → Data Export
→ Selecione o banco (ex: agenda)
→ Dump Structure and Data
→ Start Export
```
 
### Restaurar backup
 
> ⚠️ Crie o banco antes de restaurar!
 
```sql
CREATE DATABASE agenda;
```
 
```
Administration → Data Import/Restore
→ Selecione o arquivo de backup
→ Escolha o banco (agenda)
→ Start Import
```
 
### Apagar banco de dados
 
```sql
DROP DATABASE agenda;
```
 
---
 
## NAT, Firewall e Bloqueio de Sites
 
### Passo 1 — Instalar o Linux
 
No VirtualBox, habilite **2 placas de rede**:
- **Adaptador 1:** NAT
- **Adaptador 2:** Rede interna
Instalar apenas sistema básico e SSH.
 
### Passo 2 — Configurar as interfaces de rede
 
```bash
cd /etc/network
cp interfaces interfaces.bkp
lspci
ip a
nano interfaces
```
 
Adicione a segunda interface com IP fixo:
 
```
# LAN
allow-hotplug enp0s8
iface enp0s8 inet static
address 192.168.17.1/24
```
 
```bash
reboot   # ou: systemctl restart networking
```
 
### Passo 3 — Instalar e configurar o DNS (dnsmasq)
 
```bash
apt install dnsmasq
systemctl status dnsmasq
cd /etc
mv dnsmasq.conf dnsmasq.conf.bkp
nano dnsmasq.conf
```
 
Conteúdo do arquivo:
 
```
# LAN
interface=enp0s8
bind-interfaces
 
# DNS
listen-address=192.168.17.1
server=8.8.8.8
server=8.8.4.4
cache-size=1000
```
 
```bash
systemctl restart dnsmasq
systemctl status dnsmasq
```
 
### Passo 4 — Ativar NAT (encaminhamento IPv4)
 
```bash
cd /etc/sysctl.d
nano sysctl.conf
```
 
Adicione:
 
```
# NAT
net.ipv4.ip_forward=1
```
 
```bash
sysctl --system
```
 
### Passo 5 — Configurar o Firewall (nftables)
 
```bash
systemctl start nftables
systemctl enable nftables
systemctl status nftables
nft list ruleset
```
 
```bash
cd /etc
cp nftables.conf nftables.conf.bkp
nano nftables.conf
```
 
Adicione ao final do arquivo:
 
```
table ip nat {
    chain postrouting {
        type nat hook postrouting priority 100;
        policy accept;
        oif "enp0s3" masquerade;
    }
}
```
 
```bash
systemctl restart nftables
nft list ruleset
```
 
### Passo 6 — Bloqueio de sites (Blacklist DNS)
 
```bash
cd /etc/dnsmasq.d
nano blacklist.conf
```
 
Conteúdo:
 
```
# Lista negra
address=/netflix.com/0.0.0.0
address=/facebook.com/0.0.0.0
```
 
Vincular ao dnsmasq:
 
```bash
nano /etc/dnsmasq.conf
```
 
Adicione:
 
```
# Blacklist
domain-needed
conf-file=/etc/dnsmasq.d/blacklist.conf
```
 
```bash
systemctl restart dnsmasq
systemctl status dnsmasq
```
 
---
 
*Documentação produzida durante o Curso Técnico de Informática — Senac Tatuapé*






































---


































































# Resumo dos Programas e Serviços
 
---
 
## Apache HTTP Server
 
**O que é:** Servidor web open source, um dos mais usados no mundo. Responsável por servir páginas e arquivos pela internet (ou rede local).
 
**Para que serve:** Hospedar sites, aplicações web e servir o WordPress.
 
**Comandos principais:**
```bash
apt install apache2
systemctl start apache2
systemctl status apache2
systemctl restart apache2
```
 
**Diretório padrão de hospedagem:** `/var/www/html`
 
---
 
## MariaDB
 
**O que é:** Sistema de gerenciamento de banco de dados relacional (SGBD), derivado do MySQL. Armazena e organiza dados em tabelas.
 
**Para que serve:** Banco de dados do WordPress (e outras aplicações).
 
**Comandos principais:**
```bash
apt install mariadb-server
systemctl status mariadb
mariadb-secure-installation   # script de segurança pós-instalação
 
mariadb                       # entrar no banco
CREATE DATABASE nome;
CREATE USER 'usuario'@'localhost' IDENTIFIED BY 'senha';
GRANT ALL PRIVILEGES ON banco.* TO 'usuario'@'localhost';
FLUSH PRIVILEGES;
QUIT;
```
 
---
 
## PHP
 
**O que é:** Linguagem de programação server-side amplamente usada para desenvolvimento web.
 
**Para que serve:** O WordPress é escrito em PHP — sem ele, o WordPress não funciona.
 
**Comandos principais:**
```bash
apt install php phpmyadmin
php -v                        # verificar versão instalada
systemctl restart apache2     # sempre reiniciar o Apache após instalar o PHP
```
 
**Ajuste de memória:** editar `memory_limit` em `/etc/php/8.x/apache2/php.ini`
- 128M → padrão
- 256M → uso comum
- 512M → e-commerce
---
 
## phpMyAdmin
 
**O que é:** Interface web para administrar bancos de dados MySQL/MariaDB sem precisar usar o terminal.
 
**Para que serve:** Criar, visualizar e gerenciar bancos de dados pelo navegador.
 
**Acesso:** `http://<IP_DO_SERVIDOR>/phpmyadmin`
 
**Instalação:** incluído no comando `apt install php phpmyadmin`
 
---
 
## WordPress
 
**O que é:** CMS (sistema de gerenciamento de conteúdo) open source, escrito em PHP. Um dos mais populares para criação de sites e blogs.
 
**Para que serve:** Criar e gerenciar sites sem necessidade de programar.
 
**Depende de:** Apache + PHP + MariaDB (stack LAMP)
 
**Instalação resumida:**
```bash
wget https://wordpress.org/latest.tar.gz
tar -xzvf latest.tar.gz
rsync -avP wordpress/ /var/www/html
chown -R www-data:www-data /var/www/html
```
 
---
 
## OpenSSH Server
 
**O que é:** Implementação do protocolo SSH que permite acesso remoto seguro ao servidor via terminal.
 
**Para que serve:** Acessar e administrar o servidor remotamente sem precisar estar fisicamente na máquina.
 
**Comandos principais:**
```bash
apt install openssh-server
systemctl start ssh
systemctl status ssh
```
 
**Cliente recomendado:** PuTTY (Windows)
 
---
 
## Apache Tomcat
 
**O que é:** Servidor de aplicações Java. Executa aplicações web desenvolvidas em Java (arquivos `.war`).
 
**Para que serve:** Hospedar sistemas Java na web, como sistemas internos, ERPs, aplicações corporativas.
 
**Comandos principais:**
```bash
apt install tomcat11 tomcat11-admin tomcat11-examples tomcat11-docs
systemctl status tomcat11
systemctl restart tomcat11
```
 
**Acesso:** `http://<IP>:8080`
 
**Configuração de admin:** `/etc/tomcat11/tomcat-users.xml`
```xml
<user username="admin" password="SUA_SENHA" roles="manager-gui,admin-gui"/>
```
 
---
 
## MySQL (Oracle)
 
**O que é:** Sistema de gerenciamento de banco de dados relacional da Oracle. Similar ao MariaDB, mas com suporte comercial oficial.
 
**Para que serve:** Banco de dados do projeto Tomcat (aplicação Java).
 
**Comandos principais:**
```bash
wget https://dev.mysql.com/get/mysql-apt-config_0.8.36-1_all.deb
dpkg -i mysql-apt-config*.deb
apt update
apt install mysql-server
mysql_secure_installation
 
mysql -u root -p             # entrar no banco
SHOW DATABASES;
CREATE DATABASE nome;
USE nome;
SHOW TABLES;
```
 
**Criar usuário com acesso remoto:**
```sql
CREATE USER 'dba'@'%' IDENTIFIED BY '123@senac';
GRANT ALL PRIVILEGES ON *.* TO 'dba'@'%';
FLUSH PRIVILEGES;
```
 
> Em produção, limite o acesso por IP: `'dba'@'192.168.0.%'`
 
---
 
## MySQL Workbench
 
**O que é:** Ferramenta gráfica oficial da Oracle para gerenciar bancos de dados MySQL.
 
**Para que serve:** Administrar bancos, executar queries, fazer backup e restaurar dados — tudo com interface visual, sem precisar do terminal.
 
**Criar conexão:**
```
Clique em + → preencher Host (IP do servidor) e usuário
OK → clicar na conexão para conectar
```
 
**Comandos úteis:**
```sql
SHOW DATABASES;
USE agenda;
SELECT * FROM contatos;
```
 
> Usar `Ctrl + Enter` para executar comandos (diferente do terminal).
 
**Backup:**
```
Administration → Data Export → selecionar banco
Dump Structure and Data → Start Export
```
 
**Restaurar:**
```
Criar o banco antes: CREATE DATABASE agenda;
Administration → Data Import/Restore → selecionar arquivo → Start Import
```
 
---
 
## systemd-resolved
 
**O que é:** Serviço de resolução de nomes (DNS) integrado ao systemd, padrão em distribuições Linux modernas.
 
**Para que serve:** Permite que o servidor resolva nomes de domínio (ex: transformar `google.com` em um IP), necessário após configurar IP fixo.
 
**Comandos principais:**
```bash
apt install systemd-resolved
systemctl restart systemd-resolved
```
 
**Configuração:** `/etc/systemd/resolved.conf`
```
DNS=8.8.8.8 8.8.4.4
```
 
---
 
## linuxlogo
 
**O que é:** Utilitário que exibe um logo do Linux com informações do sistema na tela de login do terminal.
 
**Para que serve:** Personalizar a tela de boas-vindas do servidor.
 
**Instalação:**
```bash
apt install linuxlogo
cd /etc
cat issue.linuxlogo > issue
```
 
---
 
## dnsmasq
 
**O que é:** Servidor DNS e DHCP leve, muito usado em redes locais e servidores Linux.
 
**Para que serve:** No projeto NAT, atua como DNS da rede interna — resolve nomes de domínio para os clientes da LAN e permite bloquear sites via blacklist.
 
**Comandos principais:**
```bash
apt install dnsmasq
systemctl restart dnsmasq
systemctl status dnsmasq
```
 
**Arquivos de configuração:**
- Principal: `/etc/dnsmasq.conf`
- Blacklist: `/etc/dnsmasq.d/blacklist.conf`
**Bloquear um site:**
```
address=/facebook.com/0.0.0.0
```
 
---
 
## NFTables (Firewall)
 
**O que é:** Ferramenta de firewall padrão no Linux moderno, substituta do iptables.
 
**Para que serve:** Controlar o tráfego de rede — no projeto NAT, é usado para ativar o mascaramento (masquerade), permitindo que os clientes da rede interna acessem a internet através do servidor.
 
**Comandos principais:**
```bash
systemctl start nftables
systemctl enable nftables
systemctl restart nftables
nft list ruleset          # ver regras ativas
```
 
**Arquivo de configuração:** `/etc/nftables.conf`
 
**Regra NAT (masquerade):**
```
table ip nat {
    chain postrouting {
        type nat hook postrouting priority 100;
        oif "enp0s3" masquerade;
    }
}
```
 
---
 
## Tabela resumo
 
| Programa | Tipo | Porta padrão | Para que serve |
|---|---|---|---|
| Apache | Servidor web | 80 / 443 | Servir sites e o WordPress |
| MariaDB | Banco de dados | 3306 | Banco do WordPress |
| MySQL | Banco de dados | 3306 | Banco do projeto Java |
| MySQL Workbench | Interface gráfica | — | Gerenciar MySQL visualmente, backup e restore |
| PHP | Linguagem | — | Executar o WordPress |
| phpMyAdmin | Interface web | 80 | Gerenciar bancos pelo navegador |
| WordPress | CMS | 80 | Gerenciar sites |
| OpenSSH | Acesso remoto | 22 | Administrar o servidor remotamente |
| Tomcat | Servidor Java | 8080 | Hospedar aplicações Java |
| systemd-resolved | DNS | 53 | Resolução de nomes (IP fixo) |
| dnsmasq | DNS/DHCP | 53 | DNS da LAN + bloqueio de sites |
| NFTables | Firewall | — | Firewall e NAT/masquerade |
| linuxlogo | Utilitário | — | Banner de login no terminal |
 