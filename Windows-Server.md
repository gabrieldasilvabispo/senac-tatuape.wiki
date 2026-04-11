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


















