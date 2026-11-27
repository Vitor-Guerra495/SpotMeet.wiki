Regras de entrada, saída, registro em massa e correção de presença.

**Camada:** API (service). **Arquivo:** [service/MeetingAttendanceService.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/service/MeetingAttendanceService.java#L26).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `participantRepo` | `MeetingParticipantRepository` | Dependência `MeetingParticipantRepository`: Acesso à tabela meeting_participants, inclusive o bloqueio de escrita do participante e a contagem de convites sem resposta |
| `minutesRepo` | `MeetingMinutesRepository` | Dependência `MeetingMinutesRepository`: Acesso à tabela meeting_minutes, inclusive o bloqueio de escrita da ata (findForUpdate) e a leitura das atas de várias reuniões |
| `access` | `MeetingAccess` | Serviço compartilhado de acesso, autorização e representação de reuniões. |

## Métodos ou funções declarados

### `requireInProgress`
Exige reunião em andamento para registrar entrada ou saída. Visibilidade: privado.

#### Entrada
- `meeting: Meeting` (reunião em que a entrada ou a saída é registrada)
- `now: LocalDateTime` (instante de referência usado no cálculo)

#### Retorno
- `void`: sem valor de retorno.

### `lockParticipantForRecord`
Confere autorização sobre o participante e bloqueia seu registro durante a alteração. Visibilidade: privado.

#### Entrada
- `meeting: Meeting` (reunião em que a entrada ou a saída é registrada)
- `actor: User` (conta que registra a presença)
- `targetUserId: Long` (identificador do usuário afetado pela operação)
- `now: LocalDateTime` (instante de referência usado no cálculo)

#### Retorno
- `MeetingParticipant`: Registro de participação do destinatário, bloqueado para escrita após as validações; lança exceção se ele não foi convidado.

### `registerEntry`
Registra uma entrada individual, pela própria pessoa ou pelo presidente, e invalida a lista de presença. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `targetUserId: Long` (identificador do usuário afetado pela operação)
- `email: String` (e-mail, lido do token da sessão pelo controller, da conta autenticada que registra a entrada (a própria ou, se presidente, a de um convidado))

#### Retorno
- `MeetingResponseDTO`: Detalhe atualizado da reunião, com a entrada do participante e o autor do registro.

### `registerExit`
Registra uma saída individual após a entrada, pela própria pessoa ou pelo presidente, e invalida a lista. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `targetUserId: Long` (identificador do usuário afetado pela operação)
- `email: String` (e-mail, lido do token da sessão pelo controller, da conta autenticada que registra a saída (a própria ou, se presidente, a de um convidado))

#### Retorno
- `MeetingResponseDTO`: Detalhe atualizado da reunião, com a saída do participante e o autor do registro.

### `registerAllEntries`
Registra pelo presidente as entradas ainda ausentes; altera o carimbo da lista somente se houver mudança. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `email: String` (e-mail, lido do token da sessão pelo controller, da conta autenticada que faz a operação)

#### Retorno
- `MeetingResponseDTO`: Detalhe atualizado da reunião após registrar as entradas dos convidados elegíveis.

### `registerAllExits`
Registra pelo presidente as saídas elegíveis; altera o carimbo da lista somente se houver mudança. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `email: String` (e-mail, lido do token da sessão pelo controller, da conta autenticada que faz a operação)

#### Retorno
- `MeetingResponseDTO`: Detalhe atualizado da reunião após registrar as saídas dos participantes que estavam dentro.

### `resetAttendance`
Limpa entrada e saída pelo presidente, recusando a correção se a ata já foi enviada. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `targetUserId: Long` (identificador do usuário afetado pela operação)
- `email: String` (e-mail, lido do token da sessão pelo controller, da conta autenticada que faz a operação)

#### Retorno
- `MeetingResponseDTO`: Detalhe atualizado da reunião após limpar entrada, saída e responsáveis pelos registros do participante.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
