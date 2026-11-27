Reunião com contadores de convites, a frequência, o anexo (AttachmentDTO) e, no detalhe, a lista de participantes.

**Camada:** API (dto). **Arquivo:** [dto/MeetingResponseDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/MeetingResponseDTO.java#L18).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador da reunião. |
| `committeeId` | `Long` | Identificador da comissão da reunião. |
| `committeeName` | `String` | Nome da comissão da reunião. |
| `organizationId` | `Long` | Identificador da organização da reunião. |
| `title` | `String` | Título da reunião. |
| `agenda` | `String` | Pauta da reunião. |
| `location` | `String` | Local físico da reunião. |
| `link` | `String` | Endereço da reunião online. |
| `priority` | `MeetingPriority` | Prioridade da reunião. |
| `startsAt` | `LocalDateTime` | Data e hora local de início da reunião. |
| `endsAt` | `LocalDateTime` | Data e hora local de término da reunião. |
| `allDay` | `boolean` | Indicação de reunião de dia inteiro. |
| `modality` | `MeetingModality` | Modalidade presencial, online ou híbrida. |
| `status` | `MeetingStatus` | Situação da reunião. |
| `createdByUserId` | `Long` | Identificador da conta criadora da reunião. |
| `createdByName` | `String` | Nome de conta que criou a reunião ou série. |
| `canceledAt` | `LocalDateTime` | Instante do cancelamento da reunião. |
| `cancelReason` | `String` | Motivo do cancelamento da reunião. |
| `seriesId` | `Long` | Identificador da série de repetição da reunião. |
| `recurrence` | `MeetingRecurrenceDTO` | Regra de repetição. |
| `attachment` | `AttachmentDTO` | Anexo da pauta. |
| `attendanceListGeneratedAt` | `LocalDateTime` | Instante de geração da lista de presença. |
| `myResponse` | `InvitationResponse` | Resposta do usuário atual ao convite. |
| `myEnteredAt` | `LocalDateTime` | Instante de entrada do usuário atual. |
| `myLeftAt` | `LocalDateTime` | Instante de saída do usuário atual. |
| `totalInvited` | `int` | Quantidade de convidados da reunião. |
| `totalAccepted` | `int` | Quantidade de convites aceitos da reunião. |
| `totalDeclined` | `int` | Quantidade de convites recusados da reunião. |
| `totalPending` | `int` | Quantidade de convidados da reunião que ainda não responderam ao convite. |
| `participants` | `List<ParticipantDTO>` | Participantes da reunião. |
| `declines` | `List<ParticipantDTO>` | Recusas dos convidados, com nome e motivo, exibidas ao presidente. |
| `minutesStatus` | `MinutesStatus` | Situação da ata: rascunho, em aprovação, aprovada ou reprovada. |
| `minutesToAnswer` | `boolean` | Indicação de ata que aguarda resposta do usuário atual. |

## Métodos ou funções declarados

### `MeetingResponseDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `MeetingResponseDTO`: Instância de `MeetingResponseDTO` inicializada com as entradas indicadas nesta linha.

### `from`
Monta o objeto de resposta a partir dos dados recebidos. Visibilidade: público, estático.

#### Entrada
- `meeting: Meeting` (reunião a converter para a resposta da API)
- `participants: List<MeetingParticipant>` (participantes da reunião)
- `viewerId: Long` (identificador de quem consulta)
- `includeParticipants: boolean` (indicação de inclusão dos participantes no detalhe)
- `now: LocalDateTime` (instante de referência usado no cálculo)

#### Retorno
- `MeetingResponseDTO`: Novo DTO com dados da reunião, situação no instante recebido, contagens de respostas e dados do próprio observador. Série/anexo permanecem null quando ausentes; a lista completa de participantes só é preenchida se includeParticipants for true.

### `getId`
Retorna o campo `id`: identificador da reunião. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador da reunião.

### `getCommitteeId`
Retorna o campo `committeeId`: identificador da comissão da reunião. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador da comissão da reunião.

### `getCommitteeName`
Retorna o campo `committeeName`: nome da comissão da reunião. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Nome da comissão da reunião.

### `getOrganizationId`
Retorna o campo `organizationId`: identificador da organização da reunião. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador da organização da reunião.

### `getTitle`
Retorna o campo `title`: título da reunião. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Título da reunião.

### `getAgenda`
Retorna o campo `agenda`: pauta da reunião. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Pauta da reunião.

### `getLocation`
Retorna o campo `location`: local físico da reunião. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Local físico da reunião.

### `getLink`
Retorna o campo `link`: endereço da reunião online. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Endereço da reunião online.

### `getPriority`
Retorna o campo `priority`: prioridade da reunião. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `MeetingPriority`: Prioridade da reunião.

### `getStartsAt`
Retorna o campo `startsAt`: data e hora local de início da reunião. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Data e hora local de início da reunião.

### `getEndsAt`
Retorna o campo `endsAt`: data e hora local de término da reunião. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Data e hora local de término da reunião.

### `isAllDay`
Retorna o indicador `allDay`: indicação de reunião de dia inteiro. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: Indicação de reunião de dia inteiro.

### `getModality`
Retorna o campo `modality`: modalidade presencial, online ou híbrida. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `MeetingModality`: Modalidade presencial, online ou híbrida.

### `getStatus`
Retorna o campo `status`: situação da reunião. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `MeetingStatus`: Situação da reunião.

### `getCreatedByUserId`
Retorna o campo `createdByUserId`: identificador da conta criadora da reunião. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador da conta criadora da reunião.

### `getCreatedByName`
Retorna o campo `createdByName`: nome de conta que criou a reunião ou série. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Nome de conta que criou a reunião ou série.

### `getCanceledAt`
Retorna o campo `canceledAt`: instante do cancelamento da reunião. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Instante do cancelamento da reunião.

### `getCancelReason`
Retorna o campo `cancelReason`: motivo do cancelamento da reunião. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Motivo do cancelamento da reunião.

### `getSeriesId`
Retorna o campo `seriesId`: identificador da série de repetição da reunião. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador da série de repetição da reunião.

### `getRecurrence`
Retorna o campo `recurrence`: regra de repetição. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `MeetingRecurrenceDTO`: Regra de repetição.

### `getAttachment`
Retorna o campo `attachment`: anexo da pauta. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `AttachmentDTO`: Anexo da pauta.

### `getAttendanceListGeneratedAt`
Retorna o campo `attendanceListGeneratedAt`: instante de geração da lista de presença. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Instante de geração da lista de presença.

### `getMyResponse`
Retorna o campo `myResponse`: resposta do usuário atual ao convite. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `InvitationResponse`: Resposta do usuário atual ao convite.

### `getMyEnteredAt`
Retorna o campo `myEnteredAt`: instante de entrada do usuário atual. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Instante de entrada do usuário atual.

### `getMyLeftAt`
Retorna o campo `myLeftAt`: instante de saída do usuário atual. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Instante de saída do usuário atual.

### `getTotalInvited`
Retorna o campo `totalInvited`: quantidade de convidados da reunião. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `int`: Quantidade de convidados da reunião.

### `getTotalAccepted`
Retorna o campo `totalAccepted`: quantidade de convites aceitos da reunião. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `int`: Quantidade de convites aceitos da reunião.

### `getTotalDeclined`
Retorna o campo `totalDeclined`: quantidade de convites recusados da reunião. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `int`: Quantidade de convites recusados da reunião.

### `getTotalPending`
Retorna o campo `totalPending`: quantidade de convidados da reunião que ainda não responderam ao convite. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `int`: Quantidade de convidados da reunião que ainda não responderam ao convite.

### `getParticipants`
Retorna o campo `participants`: participantes da reunião. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `List<ParticipantDTO>`: Participantes da reunião.

### `getDeclines`
Retorna o campo `declines`: recusas dos convidados, com nome e motivo, exibidas ao presidente. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `List<ParticipantDTO>`: Recusas dos convidados, com nome e motivo, exibidas ao presidente.

### `getMinutesStatus`
Retorna o campo `minutesStatus`: situação da ata: rascunho, em aprovação, aprovada ou reprovada. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `MinutesStatus`: Situação da ata: rascunho, em aprovação, aprovada ou reprovada.

### `isMinutesToAnswer`
Retorna o indicador `minutesToAnswer`: indicação de ata que aguarda resposta do usuário atual. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: Indicação de ata que aguarda resposta do usuário atual.

### `withDeclines`
Acrescenta ao resumo os convidados que recusaram, com o motivo; usado só para o presidente. Visibilidade: público.

#### Entrada
- `declined: List<MeetingParticipant>` (convidados que recusaram o convite)

#### Retorno
- `MeetingResponseDTO`: A mesma instância do DTO, com declines substituído pelos participantes recebidos convertidos em ParticipantDTO.

### `withMinutes`
Acrescenta a situação da ata e a indicação de resposta pendente ao resumo da reunião. Visibilidade: público.

#### Entrada
- `status: MinutesStatus` (situação do registro)
- `toAnswer: boolean` (indicação de ata pendente de resposta do usuário)

#### Retorno
- `MeetingResponseDTO`: A mesma instância do DTO, com situação da ata e indicação de resposta pendente substituídas pelos valores recebidos.

## Tipo interno `MeetingResponseDTO.ParticipantDTO`

Convidado da reunião: conta, resposta ao convite, motivo da recusa e registros de entrada e saída.

**Camada:** API (dto). **Arquivo:** [dto/MeetingResponseDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/MeetingResponseDTO.java#L20).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `userId` | `Long` | Identificador da conta do convidado. |
| `userName` | `String` | Nome do convidado. |
| `response` | `InvitationResponse` | Resposta do convidado ao convite da reunião: pendente, aceito ou recusado. |
| `responseComment` | `String` | Motivo informado ao recusar o convite. |
| `respondedAt` | `LocalDateTime` | Instante em que a resposta foi registrada. |
| `enteredAt` | `LocalDateTime` | Instante da entrada registrada na reunião. |
| `enteredByName` | `String` | Nome de conta que registrou a entrada. |
| `leftAt` | `LocalDateTime` | Instante da saída registrada da reunião. |
| `leftByName` | `String` | Nome de conta que registrou a saída. |

### Métodos ou funções declarados

#### `ParticipantDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

##### Entrada
- `p: MeetingParticipant` (Convidado de uma reunião, com a resposta e os registros de entrada e saída)

##### Retorno
- `ParticipantDTO`: Instância de `ParticipantDTO` inicializada com as entradas indicadas nesta linha.

#### `getUserId`
Retorna o campo `userId`: identificador da conta do convidado. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `Long`: Identificador da conta do convidado.

#### `getUserName`
Retorna o campo `userName`: nome do convidado. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Nome do convidado.

#### `getResponse`
Retorna o campo `response`: resposta do convidado ao convite da reunião: pendente, aceito ou recusado. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `InvitationResponse`: Resposta do convidado ao convite da reunião: pendente, aceito ou recusado.

#### `getResponseComment`
Retorna o campo `responseComment`: motivo informado ao recusar o convite. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Motivo informado ao recusar o convite.

#### `getRespondedAt`
Retorna o campo `respondedAt`: instante em que a resposta foi registrada. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `LocalDateTime`: Instante em que a resposta foi registrada.

#### `getEnteredAt`
Retorna o campo `enteredAt`: instante da entrada registrada na reunião. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `LocalDateTime`: Instante da entrada registrada na reunião.

#### `getEnteredByName`
Retorna o campo `enteredByName`: nome de conta que registrou a entrada. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Nome de conta que registrou a entrada.

#### `getLeftAt`
Retorna o campo `leftAt`: instante da saída registrada da reunião. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `LocalDateTime`: Instante da saída registrada da reunião.

#### `getLeftByName`
Retorna o campo `leftByName`: nome de conta que registrou a saída. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Nome de conta que registrou a saída.

## Tipo interno `MeetingResponseDTO.AttachmentDTO`

Metadados do anexo da pauta: identificador, nome, tipo de conteúdo e tamanho, sem os bytes.

**Camada:** API (dto). **Arquivo:** [dto/MeetingResponseDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/MeetingResponseDTO.java#L55).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador do anexo da pauta. |
| `fileName` | `String` | Nome do arquivo. |
| `contentType` | `String` | Tipo MIME do conteúdo. |
| `sizeBytes` | `long` | Tamanho do arquivo em bytes. |

### Métodos ou funções declarados

#### `from`
Monta o objeto de resposta a partir dos dados recebidos. Visibilidade: pacote, estático.

##### Entrada
- `file: MeetingFile` (arquivo da operação)

##### Retorno
- `AttachmentDTO`: Metadados id/nome/MIME/tamanho do arquivo recebido; null se o arquivo for null.

#### `id`
Devolve identificador do anexo da pauta. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `Long`: Identificador do anexo da pauta.

#### `fileName`
Devolve nome do arquivo. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Nome do arquivo.

#### `contentType`
Devolve tipo MIME do conteúdo. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Tipo MIME do conteúdo.

#### `sizeBytes`
Devolve tamanho do arquivo em bytes. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `long`: Tamanho do arquivo em bytes.

O Java também fornece o construtor canônico, equals, hashCode e toString do record. A ficha enumera os acessores e as operações próprias, sem repetir os métodos padrão de Object.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
