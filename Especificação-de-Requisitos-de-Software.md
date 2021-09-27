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
| 1. Cliente informa seu e-mail e CPF e solicita o serviço | 2. Sistema Cratay busca por e-mail e CPF por cadastro anterior <br/> 3. Sistema exibe formulário identificação do candidato (nome, sexo, data nascimento, nacionalidade, endereço residencial) , CEP e forma de pagamento |
| 4. Cliente preenche formulário de identificação e submete | 5. Sistema recebe e armazena os dados <br/> 6. Sistema exibe espera de confirmação do formulário do Perfil a ser cadastrado |
| 7.   Cliente valida o formulário e submete  | 8.	Sistema valida e armazena os dados <br/> 9.	Sistema exibe termo de compromisso com a plataforma Cratay  |
| 10. Cliente aceita os termos e condições estabelecidas no pela plataforma Cratay | 11. Sistema armazena o aceite e muda a situação do candidato para “Aguardando Validação” <br/> 12.	Sistema envia e-mail de validação do e-mail do candidato <br/> 13.	Sistema exibe mensagem solicitando a validação do e-mail informado com tempo determinado |
| 14. Cliente acessa seu e-mail e valida o e-mail clicando no link de validação enviado por e-mail  | 15.	Sistema atualiza situação do candidato para “Aguardando aprovação” <br/> 16.	Sistema informa a situação do candidato que está esperando a aprovação de sua afiliação pela Cratay e deve receber um retorno |
| 17.	Cliente informa os motivos da solicitação | 18.	Sistema recebe motivo da solicitação <br/> 19.	Sistema analisa se a solicitação é urgente <br/> 20.	Sistema envia retorno ao cliente sobre a solicitação via e-mail|

***

## Fluxos Alternativos

#### Fluxo Alternativo – (Passo 2) – E-mail ou CPF não encontrado 
| Ações do Ator | Ações do Sistema |
| - | - |
| | 2.	Sistema informa que não existe dados armazenados no sistema <br/> 3.	Sistema volta para página de solicitação |

#### Fluxo Alternativo - (Passo 5) - Dados Inválidos ou Não Informados
| Ações do Ator | Ações do Sistema |
| - | - |
| | 5.   Sistema informa que existem campos do formulário inconsistentes e os marca vermelho <br/> 6.   Sistema continua no passo 4|

#### Fluxo Alternativo - (Passo 11) - Não aceita os Termos e condições de uso
| Ações do Ator | Ações do Sistema |
| - | - |
| | 11.  Sistema informa que os termos não foram aceitos no formulário <br/> 12.  Sistema exibe mensagem informando o encerramento do processo do aplicativo |

#### Fluxo Alternativo - (Passo 15) – E-mail se torna inválido
| Ações do Ator | Ações do Sistema |
| - | - |
| | 15.	Sistema informa que o e-mail não é mais válido para a aprovação <br/> 16.	Sistema volta para o passo 14 |

***

# Histórico de Revisão
| Data       | Versão | Descrição                | Autor                         |
| - | - | - | - |
| 23/09/2021 | 1.0    | Especificação do Cenário | Pedro Henrique Novicov |

***

# Casos de Solicita Serviço – Visão Cliente 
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
| 23/09/2021 | 1.0    | Especificação do Cenário | Thayná Gomes |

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
| Pré-condições | Técnico ter realizado o serviço |
| Pós-condição | Efetivação do serviço e realização do relatório |
| Pontos de Inclusão | Não há |
| Pontos de Extensão | Não há |

***

## Fluxo Principal
| Ações do Ator | Ações do Sistema |
| - | - |
| 1. Técnico abre sistema e informa dados | 2. Sistema identifica técnico <br/> 3. Sistema identifica serviço solicitado |
| 4. Técnico cria relatório de serviço | 5. Sistema inicia cadastro de relatório de determinado serviço |
| 6. Técnico especifica relatório de serviço | 7. Sistema exige que o técnico detalhe todo o serviço realizado <br/> 8. Sistema pergunta se o problema foi resolvido ou não |
| 9. Técnico informa confirmação ou não confirmação de realização de serviço | 10. Sistema recebe confirmação de realização de serviço ou de não realização de serviço |
| 11. Técnico envia relatório para Cratay | 12. Sistema recebe relatório do Técnico <br/> 13. Sistema armazena relatório <br/> 14. Sistema avalia se precisa repassar para outro técnico |

***

## Fluxos Alternativos
#### Fluxo Alternativo – (Passo 2) – Identificação do técnico não encontrada
| Ações do Ator | Ações do Sistema |
| - | - |
|  | 2. Sistema informa que não existe dados armazenados no sistema <br/> 3. Sistema volta para página de cadastro |

#### Fluxo Alternativo – (Passo 4) – Técnico não cadastra relatório
| Ações do Ator | Ações do Sistema |
| - | - |
| 4. Técnico não cadastra relatório | 5. Sistema não armazena o relatório |

***







