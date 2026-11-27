Reunião agendada por um presidente, com dia inteiro, modalidade, motivo do cancelamento, série e anexo; a situação é calculada pelo relógio.

**Camada:** API (model). **Arquivo:** [model/Meeting.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/model/Meeting.java#L18).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador único da reunião, gerado automaticamente. |
| `committee` | `Committee` | Comissão que realiza a reunião; o presidente dela é quem agenda e edita. |
| `title` | `String` | Título da reunião, de 2 a 100 caracteres. |
| `agenda` | `String` | Pauta da reunião, opcional. |
| `location` | `String` | Local da reunião, opcional. Vazio na reunião online. |
| `link` | `String` | Link da reunião online, opcional; o servidor acrescenta https:// quando o endereço vem sem ele. Vazio na reunião presencial. |
| `priority` | `MeetingPriority` | `LOW`, `MEDIUM` ou `HIGH`. Padrão `MEDIUM`, definido no Java. |
| `startsAt` | `LocalDateTime` | Data e hora de início, sem fuso (horário do servidor); no agendamento deve ser futura. Em reunião de dia inteiro, 00:00 da data inicial, que pode ser hoje. |
| `endsAt` | `LocalDateTime` | Data e hora de término, sem fuso (horário do servidor); deve ser depois do início. Em dia inteiro, 23:59:59 da data final, também nas datas de uma série. |
| `allDay` | `boolean` | Verdadeiro quando a reunião ocupa os dias inteiros, das 00:00 da data inicial às 23:59 da data final. Padrão falso, definido no banco. |
| `modality` | `MeetingModality` | Modalidade: `IN_PERSON` (presencial), `ONLINE` ou `HYBRID` (híbrida). Nulo nas reuniões criadas antes da modalidade existir. |
| `canceledAt` | `LocalDateTime` | Data e hora do cancelamento; nulo enquanto a reunião não foi cancelada. |
| `cancelReason` | `String` | Motivo opcional do cancelamento, de até 300 caracteres, enviado no e-mail aos convidados. |
| `series` | `MeetingSeries` | Série de repetição que criou a reunião; nulo na reunião que não se repete. |
| `attachment` | `MeetingFile` | Arquivo anexado à pauta; nulo quando não há anexo. |
| `attendanceListGeneratedAt` | `LocalDateTime` | Data e hora em que o presidente gerou a lista de presença; nulo quando a lista não foi gerada ou foi invalidada por uma alteração de presença. |
| `attendanceListGeneratedBy` | `User` | Presidente que gerou a lista de presença; nulo quando não há lista gerada. |
| `createdBy` | `User` | Presidente que agendou a reunião. |
| `createdAt` | `LocalDateTime` | Data e hora de criação, preenchida pelo Java ao salvar. |

## Métodos ou funções declarados

### `Meeting`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Meeting`: Instância de `Meeting` inicializada com as entradas indicadas nesta linha.

### `onCreate`
Inicializa os campos do registro no callback @PrePersist, antes da inserção. Visibilidade: protegido.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `statusAt`
Calcula a situação da reunião no instante informado. Visibilidade: público.

#### Entrada
- `now: LocalDateTime` (instante de referência usado no cálculo)

#### Retorno
- `MeetingStatus`: CANCELED se há cancelamento; SCHEDULED antes do início; ENDED depois do fim; IN_PROGRESS no intervalo, inclusive nos instantes exatos de início e fim.

### `getId`
Retorna o campo `id`: identificador único da reunião, gerado automaticamente. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador único da reunião, gerado automaticamente.

### `setId`
Altera o campo `id`: identificador único da reunião, gerado automaticamente. Visibilidade: público.

#### Entrada
- `id: Long` (Identificador único da reunião, gerado automaticamente)

#### Retorno
- `void`: sem valor de retorno.

### `getCommittee`
Retorna o campo `committee`: comissão que realiza a reunião; o presidente dela é quem agenda e edita. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Committee`: Comissão que realiza a reunião; o presidente dela é quem agenda e edita.

### `setCommittee`
Altera o campo `committee`: comissão que realiza a reunião; o presidente dela é quem agenda e edita. Visibilidade: público.

#### Entrada
- `committee: Committee` (Comissão que realiza a reunião; o presidente dela é quem agenda e edita)

#### Retorno
- `void`: sem valor de retorno.

### `getTitle`
Retorna o campo `title`: título da reunião, de 2 a 100 caracteres. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Título da reunião, de 2 a 100 caracteres.

### `setTitle`
Altera o campo `title`: título da reunião, de 2 a 100 caracteres. Visibilidade: público.

#### Entrada
- `title: String` (Título da reunião, de 2 a 100 caracteres)

#### Retorno
- `void`: sem valor de retorno.

### `getAgenda`
Retorna o campo `agenda`: pauta da reunião, opcional. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Pauta da reunião, opcional.

### `setAgenda`
Altera o campo `agenda`: pauta da reunião, opcional. Visibilidade: público.

#### Entrada
- `agenda: String` (Pauta da reunião, opcional)

#### Retorno
- `void`: sem valor de retorno.

### `getLocation`
Retorna o campo `location`: local da reunião, opcional. Vazio na reunião online. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Local da reunião, opcional. Vazio na reunião online.

### `setLocation`
Altera o campo `location`: local da reunião, opcional. Vazio na reunião online. Visibilidade: público.

#### Entrada
- `location: String` (Local da reunião, opcional. Vazio na reunião online)

#### Retorno
- `void`: sem valor de retorno.

### `getLink`
Retorna o campo `link`: link da reunião online, opcional; o servidor acrescenta https:// quando o endereço vem sem ele. Vazio na reunião presencial. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Link da reunião online, opcional; o servidor acrescenta https:// quando o endereço vem sem ele. Vazio na reunião presencial.

### `setLink`
Altera o campo `link`: link da reunião online, opcional; o servidor acrescenta https:// quando o endereço vem sem ele. Vazio na reunião presencial. Visibilidade: público.

#### Entrada
- `link: String` (Link da reunião online, opcional; o servidor acrescenta https:// quando o endereço vem sem ele. Vazio na reunião presencial)

#### Retorno
- `void`: sem valor de retorno.

### `getPriority`
Retorna o campo `priority`: `LOW`, `MEDIUM` ou `HIGH`. Padrão `MEDIUM`, definido no Java. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `MeetingPriority`: `LOW`, `MEDIUM` ou `HIGH`. Padrão `MEDIUM`, definido no Java.

### `setPriority`
Altera o campo `priority`: `LOW`, `MEDIUM` ou `HIGH`. Padrão `MEDIUM`, definido no Java. Visibilidade: público.

#### Entrada
- `priority: MeetingPriority` (`LOW`, `MEDIUM` ou `HIGH`. Padrão `MEDIUM`, definido no Java)

#### Retorno
- `void`: sem valor de retorno.

### `getStartsAt`
Retorna o campo `startsAt`: data e hora de início, sem fuso (horário do servidor); no agendamento deve ser futura. Em reunião de dia inteiro, 00:00 da data inicial, que pode ser hoje. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Data e hora de início, sem fuso (horário do servidor); no agendamento deve ser futura. Em reunião de dia inteiro, 00:00 da data inicial, que pode ser hoje.

### `setStartsAt`
Altera o campo `startsAt`: data e hora de início, sem fuso (horário do servidor); no agendamento deve ser futura. Em reunião de dia inteiro, 00:00 da data inicial, que pode ser hoje. Visibilidade: público.

#### Entrada
- `startsAt: LocalDateTime` (Data e hora de início, sem fuso (horário do servidor); no agendamento deve ser futura. Em reunião de dia inteiro, 00:00 da data inicial, que pode ser hoje)

#### Retorno
- `void`: sem valor de retorno.

### `getEndsAt`
Retorna o campo `endsAt`: data e hora de término, sem fuso (horário do servidor); deve ser depois do início. Em dia inteiro, 23:59:59 da data final, também nas datas de uma série. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Data e hora de término, sem fuso (horário do servidor); deve ser depois do início. Em dia inteiro, 23:59:59 da data final, também nas datas de uma série.

### `setEndsAt`
Altera o campo `endsAt`: data e hora de término, sem fuso (horário do servidor); deve ser depois do início. Em dia inteiro, 23:59:59 da data final, também nas datas de uma série. Visibilidade: público.

#### Entrada
- `endsAt: LocalDateTime` (Data e hora de término, sem fuso (horário do servidor); deve ser depois do início. Em dia inteiro, 23:59:59 da data final, também nas datas de uma série)

#### Retorno
- `void`: sem valor de retorno.

### `isAllDay`
Retorna o indicador `allDay`: verdadeiro quando a reunião ocupa os dias inteiros, das 00:00 da data inicial às 23:59 da data final. Padrão falso, definido no banco. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: Verdadeiro quando a reunião ocupa os dias inteiros, das 00:00 da data inicial às 23:59 da data final. Padrão falso, definido no banco.

### `setAllDay`
Altera o campo `allDay`: verdadeiro quando a reunião ocupa os dias inteiros, das 00:00 da data inicial às 23:59 da data final. Padrão falso, definido no banco. Visibilidade: público.

#### Entrada
- `allDay: boolean` (Verdadeiro quando a reunião ocupa os dias inteiros, das 00:00 da data inicial às 23:59 da data final. Padrão falso, definido no banco)

#### Retorno
- `void`: sem valor de retorno.

### `getModality`
Retorna o campo `modality`: modalidade: `IN_PERSON` (presencial), `ONLINE` ou `HYBRID` (híbrida). Nulo nas reuniões criadas antes da modalidade existir. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `MeetingModality`: Modalidade: `IN_PERSON` (presencial), `ONLINE` ou `HYBRID` (híbrida). Nulo nas reuniões criadas antes da modalidade existir.

### `setModality`
Altera o campo `modality`: modalidade: `IN_PERSON` (presencial), `ONLINE` ou `HYBRID` (híbrida). Nulo nas reuniões criadas antes da modalidade existir. Visibilidade: público.

#### Entrada
- `modality: MeetingModality` (Modalidade: `IN_PERSON` (presencial), `ONLINE` ou `HYBRID` (híbrida). Nulo nas reuniões criadas antes da modalidade existir)

#### Retorno
- `void`: sem valor de retorno.

### `getCancelReason`
Retorna o campo `cancelReason`: motivo opcional do cancelamento, de até 300 caracteres, enviado no e-mail aos convidados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Motivo opcional do cancelamento, de até 300 caracteres, enviado no e-mail aos convidados.

### `setCancelReason`
Altera o campo `cancelReason`: motivo opcional do cancelamento, de até 300 caracteres, enviado no e-mail aos convidados. Visibilidade: público.

#### Entrada
- `cancelReason: String` (Motivo opcional do cancelamento, de até 300 caracteres, enviado no e-mail aos convidados)

#### Retorno
- `void`: sem valor de retorno.

### `getSeries`
Retorna o campo `series`: série de repetição que criou a reunião; nulo na reunião que não se repete. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `MeetingSeries`: Série de repetição que criou a reunião; nulo na reunião que não se repete.

### `setSeries`
Altera o campo `series`: série de repetição que criou a reunião; nulo na reunião que não se repete. Visibilidade: público.

#### Entrada
- `series: MeetingSeries` (Série de repetição que criou a reunião; nulo na reunião que não se repete)

#### Retorno
- `void`: sem valor de retorno.

### `getAttachment`
Retorna o campo `attachment`: arquivo anexado à pauta; nulo quando não há anexo. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `MeetingFile`: Arquivo anexado à pauta; nulo quando não há anexo.

### `setAttachment`
Altera o campo `attachment`: arquivo anexado à pauta; nulo quando não há anexo. Visibilidade: público.

#### Entrada
- `attachment: MeetingFile` (Arquivo anexado à pauta; nulo quando não há anexo)

#### Retorno
- `void`: sem valor de retorno.

### `getCanceledAt`
Retorna o campo `canceledAt`: data e hora do cancelamento; nulo enquanto a reunião não foi cancelada. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Data e hora do cancelamento; nulo enquanto a reunião não foi cancelada.

### `setCanceledAt`
Altera o campo `canceledAt`: data e hora do cancelamento; nulo enquanto a reunião não foi cancelada. Visibilidade: público.

#### Entrada
- `canceledAt: LocalDateTime` (Data e hora do cancelamento; nulo enquanto a reunião não foi cancelada)

#### Retorno
- `void`: sem valor de retorno.

### `getAttendanceListGeneratedAt`
Retorna o campo `attendanceListGeneratedAt`: data e hora em que o presidente gerou a lista de presença; nulo quando a lista não foi gerada ou foi invalidada por uma alteração de presença. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Data e hora em que o presidente gerou a lista de presença; nulo quando a lista não foi gerada ou foi invalidada por uma alteração de presença.

### `setAttendanceListGeneratedAt`
Altera o campo `attendanceListGeneratedAt`: data e hora em que o presidente gerou a lista de presença; nulo quando a lista não foi gerada ou foi invalidada por uma alteração de presença. Visibilidade: público.

#### Entrada
- `value: LocalDateTime` (Data e hora em que o presidente gerou a lista de presença; nulo quando a lista não foi gerada ou foi invalidada por uma alteração de presença)

#### Retorno
- `void`: sem valor de retorno.

### `getAttendanceListGeneratedBy`
Retorna o campo `attendanceListGeneratedBy`: presidente que gerou a lista de presença; nulo quando não há lista gerada. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `User`: Presidente que gerou a lista de presença; nulo quando não há lista gerada.

### `setAttendanceListGeneratedBy`
Altera o campo `attendanceListGeneratedBy`: presidente que gerou a lista de presença; nulo quando não há lista gerada. Visibilidade: público.

#### Entrada
- `user: User` (Presidente que gerou a lista de presença; nulo quando não há lista gerada)

#### Retorno
- `void`: sem valor de retorno.

### `getCreatedBy`
Retorna o campo `createdBy`: presidente que agendou a reunião. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `User`: Presidente que agendou a reunião.

### `setCreatedBy`
Altera o campo `createdBy`: presidente que agendou a reunião. Visibilidade: público.

#### Entrada
- `createdBy: User` (Presidente que agendou a reunião)

#### Retorno
- `void`: sem valor de retorno.

### `getCreatedAt`
Retorna o campo `createdAt`: data e hora de criação, preenchida pelo Java ao salvar. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Data e hora de criação, preenchida pelo Java ao salvar.

### `setCreatedAt`
Altera o campo `createdAt`: data e hora de criação, preenchida pelo Java ao salvar. Visibilidade: público.

#### Entrada
- `createdAt: LocalDateTime` (Data e hora de criação, preenchida pelo Java ao salvar)

#### Retorno
- `void`: sem valor de retorno.

## Tipo interno `Meeting.MeetingStatus`

Situação da reunião, calculada pelo horário e pelo cancelamento.

**Camada:** API (model). **Arquivo:** [model/Meeting.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/model/Meeting.java#L22).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `SCHEDULED` | `MeetingStatus` | Reunião agendada cujo horário de início ainda não chegou. |
| `IN_PROGRESS` | `MeetingStatus` | Reunião em andamento, do início até o instante de término, inclusive. |
| `ENDED` | `MeetingStatus` | Reunião cujo horário atual é posterior ao término. |
| `CANCELED` | `MeetingStatus` | Reunião cancelada pelo presidente. |

### Métodos ou funções declarados

Sem operações declaradas nesta unidade.

## Tipo interno `Meeting.MeetingPriority`

Prioridade da reunião escolhida pelo presidente.

**Camada:** API (model). **Arquivo:** [model/Meeting.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/model/Meeting.java#L29).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `LOW` | `MeetingPriority` | Prioridade baixa. |
| `MEDIUM` | `MeetingPriority` | Prioridade média. |
| `HIGH` | `MeetingPriority` | Prioridade alta. |

### Métodos ou funções declarados

Sem operações declaradas nesta unidade.

## Tipo interno `Meeting.MeetingModality`

Modalidade da reunião: presencial, online ou híbrida.

**Camada:** API (model). **Arquivo:** [model/Meeting.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/model/Meeting.java#L35).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `IN_PERSON` | `MeetingModality` | Reunião presencial. |
| `ONLINE` | `MeetingModality` | Reunião online. |
| `HYBRID` | `MeetingModality` | Reunião com participação presencial e online. |

### Métodos ou funções declarados

Sem operações declaradas nesta unidade.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
