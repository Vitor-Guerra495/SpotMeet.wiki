Prepara os e-mails da conta, da organização, da comissão e das reuniões e agenda a entrega após o commit da transação.

**Camada:** API (service). **Arquivo:** [service/EmailService.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/service/EmailService.java#L29).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `log` | `Logger` | Registrador de eventos e falhas do servidor. |
| `PT_BR` | `Locale` | Localidade brasileira usada para formatar os textos e datas. |
| `DAY` | `DateTimeFormatter` | Formato da data de calendário nos avisos. |
| `MOMENT` | `DateTimeFormatter` | Formato de data e hora do evento nos avisos. |
| `DAY_TIME` | `DateTimeFormatter` | Formato de dia e horário nos e-mails. |
| `SECURITY` | `String` | Orientação de segurança incluída nos avisos da conta. |
| `PRIVACY` | `String` | Orientação de privacidade incluída nos e-mails. |
| `TEAM` | `String` | Identificação da equipe usada na assinatura do e-mail. |
| `NOT_SCHEDULED` | `String` | Texto usado quando o envio de e-mail não pode ser agendado. |
| `deliveryService` | `EmailDeliveryService` | Dependência `EmailDeliveryService`: Envia o e-mail (HTML com texto simples alternativo) em segundo plano pelo SMTP, ou registra o código no log quando o SMTP não está configurado. |

## Métodos ou funções declarados

### `sendVerificationEmail`
Monta e agenda, após a confirmação da transação, o e-mail de confirmação do cadastro com código de seis dígitos. Visibilidade: público.

#### Entrada
- `recipient: String` (destinatário do e-mail)
- `name: String` (nome de exibição)
- `code: String` (código de verificação informado)
- `expiresAt: LocalDateTime` (instante de expiração)

#### Retorno
- `void`: sem valor de retorno.

### `sendPasswordRecoveryEmail`
Monta e agenda, após a confirmação da transação, o e-mail de recuperação de senha com código de seis dígitos. Visibilidade: público.

#### Entrada
- `recipient: String` (destinatário do e-mail)
- `name: String` (nome de exibição)
- `recoveryToken: String` (código de recuperação da senha)
- `expiresAt: LocalDateTime` (instante de expiração)

#### Retorno
- `void`: sem valor de retorno.

### `sendCurrentEmailChangeCode`
Monta e agenda, após a confirmação da transação, o e-mail de primeira etapa da troca de e-mail, ao endereço atual. Visibilidade: público.

#### Entrada
- `recipient: String` (destinatário do e-mail)
- `name: String` (nome de exibição)
- `code: String` (código de verificação informado)
- `expiresAt: LocalDateTime` (instante de expiração)

#### Retorno
- `void`: sem valor de retorno.

### `sendNewEmailConfirmationCode`
Monta e agenda, após a confirmação da transação, o e-mail de confirmação do endereço de e-mail novo. Visibilidade: público.

#### Entrada
- `recipient: String` (destinatário do e-mail)
- `name: String` (nome de exibição)
- `code: String` (código de verificação informado)
- `expiresAt: LocalDateTime` (instante de expiração)

#### Retorno
- `void`: sem valor de retorno.

### `sendPasswordChangedEmail`
Monta e agenda, após a confirmação da transação, o e-mail de aviso de senha alterada. Visibilidade: público.

#### Entrada
- `recipient: String` (destinatário do e-mail)
- `name: String` (nome de exibição)
- `origin: PasswordOrigin` (origem da operação ou do aviso)

#### Retorno
- `void`: sem valor de retorno.

### `sendEmailChangedEmail`
Monta e agenda, após a confirmação da transação, o e-mail de aviso de e-mail alterado. Visibilidade: público.

#### Entrada
- `previousEmail: String` (endereço de e-mail anterior)
- `name: String` (nome de exibição)
- `newEmail: String` (novo endereço de e-mail solicitado)

#### Retorno
- `void`: sem valor de retorno.

### `sendAccessApprovedEmail`
Monta e agenda, após a confirmação da transação, o e-mail de aprovação do pedido de acesso à organização. Visibilidade: público.

#### Entrada
- `recipient: String` (destinatário do e-mail)
- `name: String` (nome de exibição)
- `organization: String` (nome da organização citada no e-mail)
- `approvedBy: String` (nome de quem aprovou o pedido)

#### Retorno
- `void`: sem valor de retorno.

### `sendAccessRejectedEmail`
Monta e agenda, após a confirmação da transação, o e-mail de recusa do pedido de acesso à organização. Visibilidade: público.

#### Entrada
- `recipient: String` (destinatário do e-mail)
- `name: String` (nome de exibição)
- `organization: String` (nome da organização citada no e-mail)
- `requestedAt: LocalDateTime` (instante do pedido)
- `decidedBy: String` (nome de quem tomou a decisão sobre o pedido)

#### Retorno
- `void`: sem valor de retorno.

### `sendCommitteeInvitationEmail`
Monta e agenda, após a confirmação da transação, o e-mail de convite para participar da comissão. Visibilidade: público.

#### Entrada
- `recipient: String` (destinatário do e-mail)
- `name: String` (nome de exibição)
- `organization: String` (nome da organização citada no e-mail)
- `committee: String` (nome da comissão para a qual a pessoa foi convidada)
- `invitedBy: String` (conta que enviou o convite)

#### Retorno
- `void`: sem valor de retorno.

### `sendOrganizationApprovedEmail`
Monta e agenda, após a confirmação da transação, o e-mail de aprovação administrativa da organização. Visibilidade: público.

#### Entrada
- `recipient: String` (destinatário do e-mail)
- `name: String` (nome de exibição)
- `organization: String` (nome da organização citada no e-mail)

#### Retorno
- `void`: sem valor de retorno.

### `sendOrganizationRejectedEmail`
Monta e agenda, após a confirmação da transação, o e-mail de recusa administrativa da organização e seu motivo. Visibilidade: público.

#### Entrada
- `recipient: String` (destinatário do e-mail)
- `name: String` (nome de exibição)
- `organization: String` (nome da organização citada no e-mail)
- `reason: String` (justificativa da decisão)

#### Retorno
- `void`: sem valor de retorno.

### `sendOrganizationInvitationEmail`
Monta e agenda, após a confirmação da transação, o e-mail de convite para ingressar na organização. Visibilidade: público.

#### Entrada
- `recipient: String` (destinatário do e-mail)
- `name: String` (nome de exibição)
- `organization: String` (nome da organização citada no e-mail)
- `invitedBy: String` (conta que enviou o convite)
- `expiresAt: Instant` (instante de expiração)

#### Retorno
- `void`: sem valor de retorno.

### `sendOrganizationBlockedEmail`
Monta e agenda, após a confirmação da transação, o e-mail de bloqueio administrativo da organização e seu motivo. Visibilidade: público.

#### Entrada
- `recipient: String` (destinatário do e-mail)
- `name: String` (nome de exibição)
- `organization: String` (nome da organização citada no e-mail)
- `reason: String` (justificativa da decisão)

#### Retorno
- `void`: sem valor de retorno.

### `sendOrganizationReactivatedEmail`
Monta e agenda, após a confirmação da transação, o e-mail de reativação da organização. Visibilidade: público.

#### Entrada
- `recipient: String` (destinatário do e-mail)
- `name: String` (nome de exibição)
- `organization: String` (nome da organização citada no e-mail)

#### Retorno
- `void`: sem valor de retorno.

### `sendMeetingInvitationEmail`
Monta e agenda, após a confirmação da transação, o e-mail de convocação para a reunião com horários, pauta e link do aplicativo. Visibilidade: público.

#### Entrada
- `recipient: String` (destinatário do e-mail)
- `name: String` (nome de exibição)
- `meeting: MeetingText.Mail` (dados da reunião do aviso, já formatados em português para o e-mail)
- `invitedBy: String` (conta que enviou o convite)

#### Retorno
- `void`: sem valor de retorno.

### `sendMeetingChangedEmail`
Monta e agenda, após a confirmação da transação, o e-mail de alterações dos dados da reunião. Visibilidade: público.

#### Entrada
- `recipient: String` (destinatário do e-mail)
- `name: String` (nome de exibição)
- `meeting: MeetingText.Mail` (dados da reunião do aviso, já formatados em português para o e-mail)
- `changedBy: String` (nome de quem alterou a reunião)
- `changes: List<String[]>` (alterações anteriores e atuais que compõem o aviso)

#### Retorno
- `void`: sem valor de retorno.

### `sendMeetingCanceledEmail`
Monta e agenda, após a confirmação da transação, o e-mail de cancelamento da reunião. Visibilidade: público.

#### Entrada
- `recipient: String` (destinatário do e-mail)
- `name: String` (nome de exibição)
- `meeting: MeetingText.Mail` (dados da reunião do aviso, já formatados em português para o e-mail)
- `canceledBy: String` (nome de quem cancelou a reunião)
- `reason: String` (justificativa da decisão)

#### Retorno
- `void`: sem valor de retorno.

### `sendInvitationDeclinedEmail`
Monta e agenda, após a confirmação da transação, o e-mail de recusa do convite de reunião, destinado ao presidente. Visibilidade: público.

#### Entrada
- `recipient: String` (destinatário do e-mail)
- `name: String` (nome de exibição)
- `meeting: MeetingText.Mail` (dados da reunião do aviso, já formatados em português para o e-mail)
- `declinedBy: String` (nome de quem recusou o convite)
- `reason: String` (justificativa da decisão)

#### Retorno
- `void`: sem valor de retorno.

### `sendMinutesForApprovalEmail`
Monta e agenda, após a confirmação da transação, o e-mail de ata disponível para aprovação pelos presentes. Visibilidade: público.

#### Entrada
- `recipient: String` (destinatário do e-mail)
- `name: String` (nome de exibição)
- `meeting: MeetingText.Mail` (dados da reunião do aviso, já formatados em português para o e-mail)
- `writer: String` (nome de quem redigiu a ata)
- `sentAt: LocalDateTime` (instante de envio)

#### Retorno
- `void`: sem valor de retorno.

### `sendMinutesApprovedEmail`
Monta e agenda, após a confirmação da transação, o e-mail de resultado de aprovação da ata. Visibilidade: público.

#### Entrada
- `recipient: String` (destinatário do e-mail)
- `name: String` (nome de exibição)
- `meeting: MeetingText.Mail` (dados da reunião do aviso, já formatados em português para o e-mail)
- `result: String` (resultado calculado)
- `why: String` (explicação do resultado da aprovação)
- `closedAt: LocalDateTime` (instante de encerramento)

#### Retorno
- `void`: sem valor de retorno.

### `sendMinutesRejectedEmail`
Monta e agenda, após a confirmação da transação, o e-mail de resultado de reprovação da ata. Visibilidade: público.

#### Entrada
- `recipient: String` (destinatário do e-mail)
- `name: String` (nome de exibição)
- `meeting: MeetingText.Mail` (dados da reunião do aviso, já formatados em português para o e-mail)
- `result: String` (resultado calculado)
- `why: String` (explicação do resultado da aprovação)
- `reasons: List<String[]>` (motivos informados nas reprovações)
- `closedAt: LocalDateTime` (instante de encerramento)
- `president: boolean` (indica se o destinatário é o presidente)

#### Retorno
- `void`: sem valor de retorno.

### `cancelDetails`
Monta os detalhes do cancelamento da reunião para o e-mail. Visibilidade: privado, estático.

#### Entrada
- `meeting: MeetingText.Mail` (dados da reunião do aviso, já formatados em português para o e-mail)

#### Retorno
- `String[]`: Vetor de pares rótulo/valor com data e horário da reunião, incluindo local quando informado.

### `committeeFooter`
Monta o rodapé que identifica a organização e a comissão da reunião. Visibilidade: privado, estático.

#### Entrada
- `meeting: MeetingText.Mail` (dados da reunião do aviso, já formatados em português para o e-mail)

#### Retorno
- `String`: Frase de rodapé que explica o vínculo do destinatário com a comissão.

### `now`
Formata o instante atual usado no aviso. Visibilidade: privado, estático.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Data/hora local atual formatada para os e-mails, com inicial maiúscula.

### `format`
Formata uma data e hora para leitura no e-mail. Visibilidade: privado, estático.

#### Entrada
- `formatter: DateTimeFormatter` (formatador aplicado à data e hora)
- `value: LocalDateTime` (data e hora locais a apresentar no aviso por e-mail)

#### Retorno
- `String`: Data/hora formatada pelo formatador recebido, com a primeira letra maiúscula.

### `sendCodeAfterCommit`
Agenda o e-mail com código somente após a confirmação da transação. Visibilidade: privado.

#### Entrada
- `recipient: String` (destinatário do e-mail)
- `email: Email` (mensagem já montada, com assunto, texto simples e HTML)
- `code: String` (código de verificação informado)
- `expiresAt: LocalDateTime` (instante de expiração)

#### Retorno
- `void`: sem valor de retorno.

### `sendNoticeAfterCommit`
Agenda um aviso sem código somente após a confirmação da transação. Visibilidade: privado.

#### Entrada
- `recipient: String` (destinatário do e-mail)
- `email: Email` (mensagem já montada, com assunto, texto simples e HTML)
- `rejectionMessage: String` (mensagem registrada quando a tarefa de envio não pode ser agendada)

#### Retorno
- `void`: sem valor de retorno.

### `afterCommit`
Registra a tarefa para depois do commit ou a executa quando não há sincronização transacional ativa. Visibilidade: privado.

#### Entrada
- `send: Runnable` (tarefa responsável por enviar o e-mail)
- `rejectionMessage: String` (mensagem registrada quando a tarefa de envio não pode ser agendada)

#### Retorno
- `void`: sem valor de retorno.

## Tipo interno `EmailService.PasswordOrigin`

Origem da troca de senha mostrada no aviso por e-mail: Ajustes do aplicativo ou recuperação da senha.

**Camada:** API (service). **Arquivo:** [service/EmailService.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/service/EmailService.java#L45).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `APP` | `PasswordOrigin` | Troca de senha feita nas configurações da conta. |
| `RECOVERY` | `PasswordOrigin` | Troca de senha concluída pelo fluxo de recuperação. |

### Métodos ou funções declarados

Sem operações declaradas nesta unidade.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
