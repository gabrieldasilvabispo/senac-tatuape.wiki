## Linux 

As principais big techs (como Google, Amazon, Meta, Microsoft e Apple) utilizam sistemas operacionais open source, principalmente baseados em Linux.
 Motivos principais:


- Estabilidade e desempenho — o Linux é rápido, confiável e suporta grandes servidores e datacenters.


- Segurança — o código aberto permite que especialistas do mundo todo encontrem e corrijam falhas rapidamente.


- Custo — por ser gratuito e livre de licenças caras.


- Personalização — cada empresa pode adaptar o sistema conforme suas necessidades (como o Android, baseado em Linux).


- Comunidade e inovação — o software livre evolui rápido graças à colaboração global.




## Estabilidade

O Linux pode ficar anos ligado sem travar ou precisar reiniciar.

Isso é essencial para bancos, governos, servidores e sistemas críticos, onde parar não é opção.

Atualizações podem ser feitas sem derrubar todo o sistema.

### Arquitetura do kernel

Linux: kernel mais modular e robusto. Drivers podem ser carregados/atualizados sem reiniciar.

### Atualizações

Linux: a maioria das atualizações não exige reboot (só em casos raros, como troca do kernel).


### Gerenciamento de memória

Linux: libera memória de forma mais eficiente, evitando vazamentos a longo prazo.

Menos software “acoplado”

Linux instala apenas o necessário.



### Exemplo:


Google usa Linux em seus servidores e o Android é baseado nele.


Amazon (AWS) roda principalmente em Linux.


Meta e Microsoft também utilizam Linux em seus datacenters e serviços em nuvem.

Case Sensitive - o sistema diferencia letras maiúsculas e minúsculas.





### Comandos(terminal)

sites:
- https://guiafoca.org/guiaonline/inicianteintermediario/
- https://ss64.com/bash/
- https://distrosea.com/pt/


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