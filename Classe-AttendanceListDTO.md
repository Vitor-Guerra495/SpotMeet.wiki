Lista de presença, com a situação e o tempo de cada convidado.

**Camada:** API (dto). **Arquivo:** [dto/AttendanceListDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/AttendanceListDTO.java#L14).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `meetingId` | `Long` | Identificador da reunião da lista. |
| `title` | `String` | Título da lista de presença. |
| `committeeName` | `String` | Nome da comissão da lista. |
| `startsAt` | `LocalDateTime` | Data e hora local de início da reunião. |
| `endsAt` | `LocalDateTime` | Data e hora local de término da reunião. |
| `generatedAt` | `LocalDateTime` | Instante de geração da lista de presença. |
| `generatedByName` | `String` | Nome de quem gerou a lista. |
| `totalInvited` | `int` | Quantidade de convidados da lista de presença. |
| `totalPresent` | `int` | Quantidade total de participantes com entrada registrada. |
| `totalAbsent` | `int` | Quantidade total de participantes sem entrada registrada. |
| `rows` | `List<Row>` | Linhas da lista ou do relatório. |

## Métodos ou funções declarados

### `AttendanceListDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `AttendanceListDTO`: Instância de `AttendanceListDTO` inicializada com as entradas indicadas nesta linha.

### `from`
Monta o objeto de resposta a partir dos dados recebidos. Visibilidade: público, estático.

#### Entrada
- `meeting: Meeting` (reunião cuja lista de presença é montada)
- `participants: List<MeetingParticipant>` (participantes da reunião)
- `now: LocalDateTime` (instante de referência usado no cálculo)

#### Retorno
- `AttendanceListDTO`: Novo DTO com reunião, dados da geração, linhas dos convidados e totais de convidados/presentes/ausentes; a situação das linhas considera se a reunião já terminou.

### `getMeetingId`
Retorna o campo `meetingId`: identificador da reunião da lista. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador da reunião da lista.

### `getTitle`
Retorna o campo `title`: título da lista de presença. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Título da lista de presença.

### `getCommitteeName`
Retorna o campo `committeeName`: nome da comissão da lista. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Nome da comissão da lista.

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

### `getGeneratedAt`
Retorna o campo `generatedAt`: instante de geração da lista de presença. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Instante de geração da lista de presença.

### `getGeneratedByName`
Retorna o campo `generatedByName`: nome de quem gerou a lista. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Nome de quem gerou a lista.

### `getTotalInvited`
Retorna o campo `totalInvited`: quantidade de convidados da lista de presença. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `int`: Quantidade de convidados da lista de presença.

### `getTotalPresent`
Retorna o campo `totalPresent`: quantidade total de participantes com entrada registrada. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `int`: Quantidade total de participantes com entrada registrada.

### `getTotalAbsent`
Retorna o campo `totalAbsent`: quantidade total de participantes sem entrada registrada. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `int`: Quantidade total de participantes sem entrada registrada.

### `getRows`
Retorna o campo `rows`: linhas da lista ou do relatório. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `List<Row>`: Linhas da lista ou do relatório.

## Tipo interno `AttendanceListDTO.Situation`

Situação de cada convidado na lista de presença: presente, sem saída registrada ou ausente.

**Camada:** API (dto). **Arquivo:** [dto/AttendanceListDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/AttendanceListDTO.java#L16).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `PRESENT` | `Situation` | Entrada registrada, com saída registrada ou reunião ainda não encerrada. |
| `EXIT_NOT_RECORDED` | `Situation` | Entrada registrada e reunião encerrada, mas sem registro de saída. |
| `ABSENT` | `Situation` | Entrada não registrada na reunião. |

### Métodos ou funções declarados

Sem operações declaradas nesta unidade.

## Tipo interno `AttendanceListDTO.Row`

Linha da lista de presença: convidado, resposta ao convite, entrada, saída, duração e situação.

**Camada:** API (dto). **Arquivo:** [dto/AttendanceListDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/AttendanceListDTO.java#L22).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `userId` | `Long` | Identificador da conta do convidado da linha. |
| `userName` | `String` | Nome do convidado da linha. |
| `response` | `InvitationResponse` | Resposta do convidado da linha ao convite da reunião: pendente, aceito ou recusado. |
| `responseComment` | `String` | Motivo informado ao recusar o convite. |
| `enteredAt` | `LocalDateTime` | Instante da entrada registrada na reunião. |
| `enteredByName` | `String` | Nome de conta que registrou a entrada. |
| `leftAt` | `LocalDateTime` | Instante da saída registrada da reunião. |
| `leftByName` | `String` | Nome de conta que registrou a saída. |
| `durationMinutes` | `Long` | Minutos entre a entrada e a saída registradas na linha; null quando falta um dos registros. |
| `situation` | `Situation` | Situação da presença calculada para o participante. |

### Métodos ou funções declarados

#### `Row`
Inicializa a instância com os argumentos declarados. Visibilidade: pacote.

##### Entrada
- `p: MeetingParticipant` (Convidado de uma reunião, com a resposta e os registros de entrada e saída)
- `meetingEnded: boolean` (indicação de reunião já encerrada)

##### Retorno
- `Row`: Instância de `Row` inicializada com as entradas indicadas nesta linha.

#### `getUserId`
Retorna o campo `userId`: identificador da conta do convidado da linha. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `Long`: Identificador da conta do convidado da linha.

#### `getUserName`
Retorna o campo `userName`: nome do convidado da linha. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Nome do convidado da linha.

#### `getResponse`
Retorna o campo `response`: resposta do convidado da linha ao convite da reunião: pendente, aceito ou recusado. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `InvitationResponse`: Resposta do convidado da linha ao convite da reunião: pendente, aceito ou recusado.

#### `getResponseComment`
Retorna o campo `responseComment`: motivo informado ao recusar o convite. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Motivo informado ao recusar o convite.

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

#### `getDurationMinutes`
Retorna o campo `durationMinutes`: minutos entre a entrada e a saída registradas na linha; null quando falta um dos registros. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `Long`: Minutos entre a entrada e a saída registradas na linha; null quando falta um dos registros.

#### `getSituation`
Retorna o campo `situation`: situação da presença calculada para o participante. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `Situation`: Situação da presença calculada para o participante.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
