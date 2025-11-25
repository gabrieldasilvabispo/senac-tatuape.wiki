### instalação do Windows 11 em pcs não compatíveis 

Instalação personalizado do Windows 11 para PCs que não tem os recursos obrigatórios:
Após a escolha da versão do Windows, se aparecer a mensagem que não é possível instalar, voltar para a tela de escolha da versão e pressionar <shift> <F10> para abrir o prompt de comando.

Digitar: regedit

No registro do Windows, expandir:
HKey_Local_Machine
System
Setup
*** Selecionar o Setup com botão direito do mouse e criar uma chave de nome: LabConfig

No lado direito (em branco) criar 4 Valor DWORD (32bits)

ByPassTPMCheck
ByPassSecureBootCheck
ByPassRAMCheck
ByPassStorageCheck
ByPassCPUCheck

Modificar os valores hexadecimal para 1

Fechar o registro do Windows e prosseguir

____________________________________________
Instalação do Windows sem internet

<shift><F10>
digitar: oobe\bypassnro






