Regras da resposta ao convite.

**Camada:** API (service). **Arquivo:** [service/MeetingInvitationService.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/service/MeetingInvitationService.java#L23).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `participantRepo` | `MeetingParticipantRepository` | Dependência `MeetingParticipantRepository`: Acesso à tabela meeting_participants, inclusive o bloqueio de escrita do participante e a contagem de convites sem resposta |
| `access` | `MeetingAccess` | Serviço compartilhado de acesso, autorização e representação de reuniões. |
| `emailService` | `EmailService` | Dependência `EmailService`: Prepara os e-mails da conta, da organização, da comissão e das reuniões e agenda a entrega após o commit da transação. |

## Métodos ou funções declarados

### `respond`
Registra a decisão de aceitar ou recusar o convite. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `email: String` (e-mail, lido do token da sessão pelo controller, da conta autenticada convidada que responde ao convite)
- `accept: boolean` (decisão de aceitar ou recusar)
- `comment: String` (comentário que justifica a recusa do convite)

#### Retorno
- `MeetingResponseDTO`: Detalhe atualizado da reunião para o convidado, com a resposta ao convite e o comentário salvo quando aplicável.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
