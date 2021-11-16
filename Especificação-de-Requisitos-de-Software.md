# Regras de Negócio Casos de Uso
|      Número        |             Regra de Negócio           |       
| ------------------ | -------------------------------------- |
|      RN1           | Tanto o técnico quanto o Usuário só poderão usar a plataforma quando seus dados forem comprovados |
|      RN2           | Os Técnicos pessoas físicas não poderão ter antecedentes criminais|      
|      RN3           | O cliente terá que deixar um cartão registrado(Provisório) |
|      RN4           | Técnicos pessoas jurídicas devem entregar certidões negativas de probidade administrativa e inelegibilidade |                       

***

# Histórico de Revisão
| Data       | Versão | Descrição                | Autor                         |
| - | - | - | - |
| 23/09/2021 | 1.0    | Especificação do Cenário | Claudionor Domingues da Silva |

***

# Casos de Solicita Serviço – Visão Cliente 
| | |
| - | - |
| Identificador | UC001 |
| Nome | Solicita Serviço |
| Atores | Cliente(principal) |
| Sumário | Permitir o Cliente solicitar |
| Complexidade | Alta |
| Regras de Negócio | RN1,RN2,RN3 |
| Pré-condições | Possuir um cadastro mediante a forma de pagamento |
| Pós-condição | Solicitação efeituada e armazenada no sistema
| Pontos de Inclusão | Não há |
| Pontos de Extensão | Não há |

***

## Fluxo Principal
| Ações do Ator | Ações do Sistema |
| - | - |
| 1.	Cliente informa se a solicitação é urgente | 2.	Sistema solicita informações sobre o agendamento |
| 3.	Cliente informa o Endereço, tipo de serviço e Data com dia da semana para começar | 4. Sistema informa Datas e Horários disponíveis <br/> 5. Sistema informa Horário, Nome e ID de Técnicos conforme a Data <br/> 6. Sistema solicita confirmação do agendamento |
| 7. Cliente confere os dados e procede | 8. Sistema armazena o agendamento |

***

## Fluxos Alternativos

#### Fluxo Alternativo - (Passo 3) - Dados Inválidos ou Não Informados
| Ações do Ator | Ações do Sistema |
| - | - |
| | 3.   Sistema informa que existem campos do formulário inconsistentes e os marca vermelho <br/> 4.   Sistema continua no passo 2|

#### Fluxo Alternativo - (Passo 3) - A data do agendamento é inválida
| Ações do Ator | Ações do Sistema |
| - | - |
| | 3.  Sistema informa que a Data do agendamento é inválida <br/> 4.  Sistema exibe mensagem informando que a Data deve ser maior ou igual a hoje. |

#### Fluxo Alternativo - (Passo 1) - O cliente escolhe solicita serviço urgente
| Ações do Ator | Ações do Sistema |
| - | - |
| | 2.	Sistema solicita o motivo da solicitação <br/> 3. Sistema localiza técnico mais próximo <br/> 4. Sistema confirma com técnico |
| 5. Cliente recebe localização, distância e horário do técnico.

#### Fluxo Alternativo - (Passo 1) - Motivo ignorado
| Ações do Ator | Ações do Sistema |
| - | - |
| | 1. Sistema informa ao cliente que a solicitação foi negada por falta de compreensão <br/> 10. Sistema continua no passo 1|

#### Fluxo Alternativo - (Passo 3) - Técnico não localizado
| Ações do Ator | Ações do Sistema |
| - | - |
| | 4. Sistema informa ao cliente que não foi possível encontrar um técnico próximo a região <br/> 11. Sistema continua no passo 1|

#### Fluxo Alternativo - (Passo 4) - Técnico ocioso
| Ações do Ator | Ações do Sistema |
| - | - |
| | 5. Sistema informa ao cliente que a conexão com o técnico foi perdida  <br/> 11. Sistema continua no passo 1|

***

# Histórico de Revisão
| Data       | Versão | Descrição                | Autor                         |
| - | - | - | - |
| 23/09/2021 | 1.0    | Especificação do Cenário | Pedro Henrique Novicov |

***

# Casos de Analisa a Urgência – Visão Cratay
| | |
| - | - |
| Identificador | UC002 |
| Nome | Analisa a Urgência |
| Atores | Cratay |
| Sumário | Verificar se o cliente é necessário um técnico de imediato |
| Complexidade | baixa |
| Regras de Negócio | RN1,RN2,RN3,RN4 |
| Pré-condições | Ter um problema |
| Pós-condição | A informação da Urgência é guardada para ser utilizada no próximo passo |
| Pontos de Inclusão | Não há |
| Pontos de Extensão | Não há |

***

## Fluxo Principal
| Ações do Ator | Ações do Sistema |
| - | - |
| 1. O cliente indica se o problema necessita de um conserto imediato ou se quer marcar um horário | 2. O sistema detecta a decisão do cliente <br/> 3. O sistema bate as informações dadas para chamar um técnico mais perto no horário disponível (imediato se urgente ou em horário marcado) |
| 4. Técnico aceita solicitação do sistema e analisa a solicitação do cliente | 5. As informações do serviço são registrada  |

***

## Fluxos Alternativos
#### Fluxo Alternativo – (Passo 1) – Erro no recebimento
| Ações do Ator | Ações do Sistema |
| - | - |
|  | 2. Sistema informa erro pede para reenviar a informação |

#### Fluxo Alternativo – (Passo 4) – O técnico recusa
| Ações do Ator | Ações do Sistema |
| - | - |
| 4. O técnico recusa o pedido | 5. O sistema procura outro técnico |

***

# Histórico de Revisão
| Data       | Versão | Descrição                | Autor                         |
| - | - | - | - |
| 19/10/2021 | 1.0    | Especificação do Cenário | Thayná Gomes |

***

# Casos de Cria relatório – Visão Técnico
| | |
| - | - |
| Identificador | UC003 |
| Nome | Cria relatório |
| Atores | Técnico |
| Sumário | Permitir que o técnico crie o relatório após realizar o serviço |
| Complexidade | Média |
| Regras de Negócio | RN1,RN2,RN4 |
| Pré-condições | Técnico tentou realizar o serviço |
| Pós-condição | Relatório é salvo na plataforma  |
| Pontos de Inclusão | Não há |
| Pontos de Extensão | Não há |

***

## Fluxo Principal
| Ações do Ator | Ações do Sistema |
| - | - |
| 1. Técnico cria relatório de serviço | 2. Sistema inicia cadastro de relatório de determinado serviço |
| 3. Técnico especifica relatório de serviço | 4. Sistema exige que o técnico detalhe todo o serviço realizado <br/> 5. Sistema pergunta se houve algum custo adicional ao serviço realizado <br/> | 6. Sistema pergunta se o problema foi resolvido ou não |
| 7. Técnico informa confirmação ou não confirmação de realização de serviço | 8. Sistema recebe confirmação de realização de serviço ou de não realização de serviço | 
| 9. Técnico envia relatório para Cratay | 10. Sistema recebe relatório do Técnico <br/> 11. Sistema armazena relatório <br/> 12. Sistema avalia se precisa repassar para outro técnico ou encerrar a ordem de trabalho |

***

## Fluxos Alternativos
#### Fluxo Alternativo – (Passo 2) – Detalhes insuficientes do relatório
| Ações do Ator | Ações do Sistema |
| - | - |
| 4. Técnico não preenche todas informações necessárias do relatório  | 1. Sistema não completa criação de relatório |

#### Fluxo Alternativo – (Passo 4) – Técnico não cadastra relatório
| Ações do Ator | Ações do Sistema |
| - | - |
| 1. Técnico não cadastra relatório | 11. Sistema não armazena o relatório |






