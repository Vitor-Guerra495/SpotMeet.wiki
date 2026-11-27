Dados de agendar e editar reunião, com as validações e o https:// acrescentado ao link.

**Camada:** API (dto). **Arquivo:** [dto/MeetingRequestDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/MeetingRequestDTO.java#L23).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `LINK_PATTERN` | `String` | Expressão que aceita o endereço online da reunião. |
| `title` | `String` | Título apresentado. |
| `agenda` | `String` | Pauta da reunião. |
| `location` | `String` | Local físico da reunião. |
| `link` | `String` | Endereço da reunião online. |
| `priority` | `MeetingPriority` | Prioridade da reunião. |
| `modality` | `MeetingModality` | Modalidade presencial, online ou híbrida. |
| `allDay` | `Boolean` | Indicação de reunião de dia inteiro. |
| `invitedUserIds` | `List<Long>` | Identificadores dos usuários convidados. |
| `startsAt` | `LocalDateTime` | Data e hora local de início da reunião. |
| `endsAt` | `LocalDateTime` | Data e hora local de término da reunião. |
| `attachmentFileId` | `Long` | Identificador do anexo da pauta. |
| `recurrence` | `MeetingRecurrenceDTO` | Regra de repetição. |

## Métodos ou funções declarados

### `MeetingRequestDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `MeetingRequestDTO`: Instância de `MeetingRequestDTO` inicializada com as entradas indicadas nesta linha.

### `isEndAfterStart`
Confere se o término informado é posterior ao início para a validação do corpo da requisição. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: True para horários ausentes (validados separadamente); com ambos presentes, exige fim depois do início, ou data final não anterior à inicial quando é dia inteiro.

### `getTitle`
Retorna o campo `title`: título apresentado. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Título apresentado.

### `setTitle`
Altera o campo `title`: título apresentado. Visibilidade: público.

#### Entrada
- `title: String` (Título apresentado)

#### Retorno
- `void`: sem valor de retorno.

### `getAgenda`
Retorna o campo `agenda`: pauta da reunião. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Pauta da reunião.

### `setAgenda`
Altera o campo `agenda`: pauta da reunião. Visibilidade: público.

#### Entrada
- `agenda: String` (Pauta da reunião)

#### Retorno
- `void`: sem valor de retorno.

### `getLocation`
Retorna o campo `location`: local físico da reunião. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Local físico da reunião.

### `setLocation`
Altera o campo `location`: local físico da reunião. Visibilidade: público.

#### Entrada
- `location: String` (Local físico da reunião)

#### Retorno
- `void`: sem valor de retorno.

### `getLink`
Retorna o campo `link`: endereço da reunião online. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Endereço da reunião online.

### `setLink`
Altera o campo `link`: endereço da reunião online. Visibilidade: público.

#### Entrada
- `link: String` (Endereço da reunião online)

#### Retorno
- `void`: sem valor de retorno.

### `getPriority`
Retorna o campo `priority`: prioridade da reunião. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `MeetingPriority`: Prioridade da reunião.

### `setPriority`
Altera o campo `priority`: prioridade da reunião. Visibilidade: público.

#### Entrada
- `priority: MeetingPriority` (Prioridade da reunião)

#### Retorno
- `void`: sem valor de retorno.

### `getModality`
Retorna o campo `modality`: modalidade presencial, online ou híbrida. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `MeetingModality`: Modalidade presencial, online ou híbrida.

### `setModality`
Altera o campo `modality`: modalidade presencial, online ou híbrida. Visibilidade: público.

#### Entrada
- `modality: MeetingModality` (Modalidade presencial, online ou híbrida)

#### Retorno
- `void`: sem valor de retorno.

### `wholeDay`
Interpreta o campo allDay, tratando ausência como false. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: True somente quando allDay é Boolean.TRUE; false para false ou null.

### `getAllDay`
Retorna o campo `allDay`: indicação de reunião de dia inteiro. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Boolean`: Indicação de reunião de dia inteiro.

### `setAllDay`
Altera o campo `allDay`: indicação de reunião de dia inteiro. Visibilidade: público.

#### Entrada
- `allDay: Boolean` (Indicação de reunião de dia inteiro)

#### Retorno
- `void`: sem valor de retorno.

### `getInvitedUserIds`
Retorna o campo `invitedUserIds`: identificadores dos usuários convidados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `List<Long>`: Identificadores dos usuários convidados.

### `setInvitedUserIds`
Altera o campo `invitedUserIds`: identificadores dos usuários convidados. Visibilidade: público.

#### Entrada
- `invitedUserIds: List<Long>` (Identificadores dos usuários convidados)

#### Retorno
- `void`: sem valor de retorno.

### `getStartsAt`
Retorna o campo `startsAt`: data e hora local de início da reunião. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Data e hora local de início da reunião.

### `setStartsAt`
Altera o campo `startsAt`: data e hora local de início da reunião. Visibilidade: público.

#### Entrada
- `startsAt: LocalDateTime` (Data e hora local de início da reunião)

#### Retorno
- `void`: sem valor de retorno.

### `getEndsAt`
Retorna o campo `endsAt`: data e hora local de término da reunião. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Data e hora local de término da reunião.

### `setEndsAt`
Altera o campo `endsAt`: data e hora local de término da reunião. Visibilidade: público.

#### Entrada
- `endsAt: LocalDateTime` (Data e hora local de término da reunião)

#### Retorno
- `void`: sem valor de retorno.

### `getAttachmentFileId`
Retorna o campo `attachmentFileId`: identificador do anexo da pauta. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador do anexo da pauta.

### `setAttachmentFileId`
Altera o campo `attachmentFileId`: identificador do anexo da pauta. Visibilidade: público.

#### Entrada
- `attachmentFileId: Long` (Identificador do anexo da pauta)

#### Retorno
- `void`: sem valor de retorno.

### `getRecurrence`
Retorna o campo `recurrence`: regra de repetição. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `MeetingRecurrenceDTO`: Regra de repetição.

### `setRecurrence`
Altera o campo `recurrence`: regra de repetição. Visibilidade: público.

#### Entrada
- `recurrence: MeetingRecurrenceDTO` (Regra de repetição)

#### Retorno
- `void`: sem valor de retorno.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
