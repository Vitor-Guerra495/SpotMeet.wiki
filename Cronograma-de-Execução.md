O cronograma de execução das tarefas está distribuído na tabela da seção 9.1, que discrimina o requisito entregue em cada semana, o responsável pela entrega, os pré-requisitos e o total de horas previsto para o desenvolvimento do requisito. As semanas seguem o histórico de commits do projeto, de 31/08 a 27/11/2026, e as horas foram estimadas pelo volume de código de cada requisito nesse histórico.

O Incremento 1 foi entregue na semana 4 (25/09) e o Incremento 2 na semana 8 (23/10). O Incremento 3 foi desenvolvido na semana 10 e foi entregue na semana 11 (13/11), que ficou com a revisão da documentação dos três incrementos. As semanas 5 a 7 ficaram com as correções do Incremento 1, a nova interface do aplicativo e o bloqueio biométrico, e as semanas 12 e 13 (16/11 a 27/11) receberam as revisões da apresentação final, o encerramento da reunião (RF49) e a exclusão da conta (RF50).

# 9.1. Planejamento semanal de entregas

| Semana | Requisito | Pré-requisito | Responsável | Total de horas |
|---|---|---|---|---|
| 1 (31/08 a 06/09) | RF19 – Inicializar Sistema | Nenhum | Guilherme | 18 |
| 1 (31/08 a 06/09) | RF01 – Cadastrar Usuário | RF19 | João | 14 |
| 1 (31/08 a 06/09) | RF02 – Autenticar Usuário | RF01 | João | 24 |
| 1 (31/08 a 06/09) | RF06 – Cadastrar Organização | RF02 | Lavínia | 4 |
| 1 (31/08 a 06/09) | RF08 – Gerenciar Organizações | RF06 | Lavínia | 29 |
| 1 (31/08 a 06/09) | RF03 – Solicitar Acesso à Organização | RF08 | João | 14 |
| 1 (31/08 a 06/09) | RF04 – Avaliar Solicitação de Acesso | RF03 | João | 13 |
| 1 (31/08 a 06/09) | RF09 – Cadastrar Comissão | RF08 | Enrico | 7 |
| 2 (07/09 a 13/09) | RF05 – Manter Membros da Organização | RF04 | João | 11 |
| 2 (07/09 a 13/09) | RF11 – Convidar Membro para Comissão | RF09 | Enrico | 9 |
| 2 (07/09 a 13/09) | RF12 – Solicitar Entrada em Comissão | RF09 | Enrico | 7 |
| 2 (07/09 a 13/09) | RF13 – Manter Integrantes da Comissão | RF11 | Enrico | 6 |
| 2 (07/09 a 13/09) | RF14 – Alterar Senha | RF02 | Vitor | 10 |
| 2 (07/09 a 13/09) | RF16 – Alterar Dados Pessoais | RF02 | Vitor | 27 |
| 2 (07/09 a 13/09) | RF21 – Consultar Relatórios | RF02 | Guilherme | 8 |
| 2 (07/09 a 13/09) | RF23 – Resetar Sistema | RF19 | Guilherme | 10 |
| 3 (14/09 a 20/09) | RF07 – Manter Organização | RF06 | Lavínia | 19 |
| 3 (14/09 a 20/09) | RF10 – Manter Comissão | RF09 | Enrico | 10 |
| 3 (14/09 a 20/09) | RF15 – Recuperar Conta | RF01 | Vitor | 14 |
| 3 (14/09 a 20/09) | RF17 – Definir Tema | RF16 | Vitor | 13 |
| 3 (14/09 a 20/09) | RF18 – Alterar E-mail | RF16 | Vitor | 18 |
| 3 (14/09 a 20/09) | RF20 – Consultar Status do Sistema | RF02 | Guilherme | 14 |
| 4 (21/09 a 27/09) | RF22 – Reiniciar Subsistemas | RF20 | Guilherme | 11 |
| 7 (12/10 a 18/10) | RF36 – Configurar Bloqueio Biométrico | RF02 | Vitor | 9 |
| 8 (19/10 a 25/10) | RF24 – Designar Presidente da Comissão | RF13 | Enrico | 4 |
| 8 (19/10 a 25/10) | RF25 – Agendar Reunião | RF24 | Lavínia | 11 |
| 8 (19/10 a 25/10) | RF29 – Convidar Integrantes para a Reunião | RF25 | João | 6 |
| 8 (19/10 a 25/10) | RF26 – Editar Reunião | RF25 | Lavínia | 6 |
| 8 (19/10 a 25/10) | RF27 – Cancelar Reunião | RF25 | Lavínia | 2 |
| 8 (19/10 a 25/10) | RF28 – Consultar Reuniões | RF25 | Lavínia | 8 |
| 8 (19/10 a 25/10) | RF30 – Responder Convite de Reunião | RF29 | João | 4 |
| 8 (19/10 a 25/10) | RF31 – Registrar Entrada na Reunião | RF29 | Guilherme | 4 |
| 8 (19/10 a 25/10) | RF32 – Registrar Saída da Reunião | RF31 | Guilherme | 4 |
| 8 (19/10 a 25/10) | RF33 – Corrigir Registros de Presença | RF31 | Guilherme | 2 |
| 8 (19/10 a 25/10) | RF34 – Gerar Lista de Presença | RF32 | Vitor | 3 |
| 8 (19/10 a 25/10) | RF35 – Consultar Lista de Presença | RF34 | Vitor | 3 |
| 9 (26/10 a 01/11) | RNF14 – Plataforma do aplicativo atualizada (Expo SDK 58) | Nenhum | Vitor | 8 |
| 9 (26/10 a 01/11) | RF02 – Autenticar Usuário (login com Google) | RF01 | João | 5 |
| 10 (02/11 a 08/11) | RF37 – Escrever e Salvar Rascunho da Ata | RF32 | Enrico | 2 |
| 10 (02/11 a 08/11) | RF38 – Enviar Ata para Aprovação | RF37 | Enrico | 3 |
| 10 (02/11 a 08/11) | RF39 – Aprovar ou Reprovar Ata | RF38 | Enrico | 3 |
| 10 (02/11 a 08/11) | RF40 – Encerrar Aprovação da Ata | RF39 | Enrico | 5 |
| 10 (02/11 a 08/11) | RF41 – Corrigir e Reenviar Ata | RF40 | Enrico | 4 |
| 10 (02/11 a 08/11) | RF42 – Consultar Ata | RF38 | Enrico | 8 |
| 10 (02/11 a 08/11) | RF43 – Abrir Votação | RF31 | João | 4 |
| 10 (02/11 a 08/11) | RF44 – Votar | RF43 | João | 4 |
| 10 (02/11 a 08/11) | RF45 – Encerrar Votação | RF44 | João | 3 |
| 10 (02/11 a 08/11) | RF46 – Consultar Resultado da Votação | RF45 | João | 6 |
| 10 (02/11 a 08/11) | RF47 – Consultar Meu Relatório de Reuniões | RF32 | Lavínia | 11 |
| 10 (02/11 a 08/11) | RF48 – Consultar a Ajuda | RNF14 | Guilherme | 15 |
| 12 (16/11 a 22/11) | RF49 – Encerrar Reunião | RF32 | Enrico | 2 |
| 13 (23/11 a 27/11) | RF50 – Excluir Conta | RF02 | Vitor | 4 |
| **Total** | | | | **463** |

# 9.2. Total de horas por desenvolvedor

| Desenvolvedor | Total de horas |
|---|---|
| João | 108 |
| Lavínia | 90 |
| Enrico | 70 |
| Vitor | 109 |
| Guilherme | 86 |
| **Total** | **463** |

# 9.3. Total de horas por camada

As horas de cada requisito foram divididas entre as camadas conforme o código alterado em cada uma.

| Camada | Total de horas |
|---|---|
| Aplicativo (telas, componentes e contextos) | 282 |
| Servidor (controllers, serviços e segurança) | 164 |
| Banco de dados (entidades e repositórios) | 17 |
| **Total** | **463** |

Voltar para [Documentação](Documentação).
