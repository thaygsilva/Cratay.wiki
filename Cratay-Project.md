# Fronteira
Contamos com uma plataforma onde os clientes terão acesso aos serviços de Técnicos de TI para instalação de softwares e manutenção de notebooks e computadores. Para os técnicos, será mais fácil encontrar clientes e vice-versa.

# Lista de Negócios

Cliente
+ Acessa a plataforma de serviço
+ Se cadastra na plataforma, informando seus dados pessoais, endereço e forma de pagamento
+ Detalha o motivo da ocorrência
+ Recebe confirmação de agendamento
+ Aguarda técnico
+ Avalia serviço
+ Faz o pagamento

Cratay
+ Recebe dados do cliente
+ Recebe motivo da solicitação
+ Analisa se é urgente
+ Verifica horários e técnicos disponíveis
+ Agenda visita
+ Salva agendamento
+ Verifica qual região o cliente mora
+ Verifica técnicos disponíveis na região
+ Envia solicitação para técnico
+ Envia confirmação de agendamento para cliente
+ Encaminha data de urgência ou data de agendamento
+ Recebe relatório de serviço
+ Encerra ordem de serviço
+ Repassa o problema para outro técnico

Técnico
+ Recebe solicitação
+ Analisa a solicitação
+ Confirma agendamento
+ Vai ao local de serviço
+ Executar serviço
+ Cria relatório de serviço

# Cenário do Projeto

Nosso cenário é baseado em um sistema de serviço para reparos e atualizações em computadores e notebooks. Diante da intensificação do Home-office, diversos setores tiveram que adequar seus negócios para que continuassem no mercado. Aproveitando essa oportunidade, a Cratay surgiu como uma solução para quem precisa dessa assistência técnica. Nosso serviço atende grande parte da cidade de São Paulo, com técnicos altamente qualificados e treinados para resolver o seu problema.

|                                           |              Positivo                  |               Negativo                 |
|    -------------------------------------- | -------------------------------------- | -------------------------------------- |
|    Fatores internos                       |       Serviço de reparo imediato       |    Existe a possibilidade de não haver um técnico disponível em sua região.    |
|    Fatores externos                       |       Aumento do Home Office, aumento no uso das tecnologias           |     Insegurança em certas regiões      |
                                                                                              

# Fluxo de Atividades de Negócios

![](https://github.com/thaygsilva/Cratay/blob/main/Fluxo_Atividades_de_Negócio_(Cratay).png)
Disponível para melhor visualização em: [https://github.com/thaygsilva/Cratay/blob/main/Fluxo_Atividades_de_Negócio_(Cratay).png](https://github.com/thaygsilva/Cratay/blob/main/Fluxo_Atividades_de_Negócio_(Cratay).png)

# Fluxo de Casos de Uso
![](https://github.com/thaygsilva/Cratay/blob/59ed38f2aad40c7e8fa302e8fb565ff565e91b89/Fluxo_caso_de_uso.png)

Cliente
+ Irá solicitar o serviço da Cratay
+ Informa seus dados, endereço e forma de pagamento do serviço
+ Realiza pagamento do serviço

Cratay
+ Analisa a urgência da solicitação do cliente
+ Verifica horários e técnicos disponíveis
+ Registra a solicitação e encaminha para o técnico

Técnico
+ Analisa a solicitação do serviço
+ Realiza o serviço solicitado
+ Cria relatório de serviço, indicando se resolveu o problema

# Fluxo de Classes
![](https://github.com/thaygsilva/Cratay/blob/main/Diagrama%20de%20Classes.png)
### Caso de Uso: Solicitar Serviço
![](https://github.com/thaygsilva/Cratay/blob/main/diagrama%20de%20classe%20(Solicita%20Serviço).png)
### Caso de Uso: Cria Relatório
![](https://github.com/thaygsilva/Cratay/blob/cd9ea4c0e5e12a068b1c1f3b4f17dd84ee1bbe7a/DiagramadeClassesCriaRelatorio.png)
### Caso de Uso: Verificar Urgência
![](https://github.com/thaygsilva/Cratay/blob/main/Verifica%20Urgencia_diag.png)

# Dicionário do Fluxo de Classes
## **_Classes:_**
### **Cliente:**
+ Atributos: Usuario, Email e senha.
+ Funções: Realiza pedidos
### **Técnico:**
+ Atributos: idTecnico, Disponibilidade, Endereço, Email e senha
+ Funções: Realiza serviços
### **Relatório:**
+ Atributos: id, DescricaoServico, observacoes e conclusao
+ Função: Esclarecimento pós serviço
### **Ordem de Serviço:**
+ Atributos: tipoServico, Motivo de Solicitação e Urgência
+ Função: Facilitação do serviço
### **Pagamento:**
+ Atributos: Valor e situação
+ Função: Compensar o técnico
### **Avaliação:**
+ Atributos: Classificação e comentários
+ Função: Controle de Qualidade
### **Serviço:**
+ Atributos: Data, Horário, opcaoAgendamento
+ Função: Realizar o serviço emitido pelo cliente

# Diagrama de Sequência
## Caso de Uso: Solicitar Serviço
![](https://github.com/thaygsilva/Cratay/blob/main/diagramaSolicitaServico.png)
![](https://github.com/thaygsilva/Cratay/blob/main/diagrama%20de%20sequencia%20(Solicita%20Serviço).png)
## Caso de Uso: Cria Relatório
![](https://github.com/thaygsilva/Cratay/blob/16efd2201f1721ecee0a725ee566261c4539d7a1/DiagramaSeq1CriaRelatorio.png)
![](https://github.com/thaygsilva/Cratay/blob/9f7faf3bc2b4780d4e710befef1c0f038c5c63cb/diagramaSeqCriaRelatorio.png)

## Caso de Uso: Verificar Urgência
![](https://github.com/thaygsilva/Cratay/blob/main/sd%20Verificar%20Uregencia.png)
![](https://github.com/thaygsilva/Cratay/blob/main/Verificar%20Urgencia%20COMP.png)
