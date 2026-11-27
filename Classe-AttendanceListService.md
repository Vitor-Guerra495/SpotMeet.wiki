Regras de geração e consulta da lista de presença.

**Camada:** API (service). **Arquivo:** [service/AttendanceListService.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/service/AttendanceListService.java#L22).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `meetingRepo` | `MeetingRepository` | Dependência `MeetingRepository`: Acesso à tabela meetings |
| `participantRepo` | `MeetingParticipantRepository` | Dependência `MeetingParticipantRepository`: Acesso à tabela meeting_participants, inclusive o bloqueio de escrita do participante e a contagem de convites sem resposta |
| `access` | `MeetingAccess` | Serviço compartilhado de acesso, autorização e representação de reuniões. |

## Métodos ou funções declarados

### `generate`
Gera a lista pelo presidente, grava instante e responsável pela geração e registra auditoria. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `email: String` (e-mail, lido do token da sessão pelo controller, da conta autenticada que gera a lista de presença e precisa presidir a comissão)

#### Retorno
- `AttendanceListDTO`: Lista de presença gerada com dados da reunião, responsável, data de geração, linhas dos convidados e totais.

### `get`
Confere o acesso à reunião e devolve a lista de presença já gerada. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `email: String` (e-mail, lido do token da sessão pelo controller, da conta autenticada que consulta a lista de presença)

#### Retorno
- `AttendanceListDTO`: Lista de presença calculada com os registros atuais e os dados da última geração; lança exceção se ainda não tiver sido gerada.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
