Regra de repetição de uma reunião e os dados copiados para cada nova data.

**Camada:** API (model). **Arquivo:** [model/MeetingSeries.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/model/MeetingSeries.java#L20).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador único da série de repetição, gerado automaticamente. |
| `committee` | `Committee` | Comissão das reuniões geradas pela série de repetição. |
| `createdBy` | `User` | Presidente que agendou a série. |
| `frequency` | `Frequency` | `DAILY` (dias), `WEEKLY` (semanas), `MONTHLY` (meses) ou `YEARLY` (anos). |
| `repeatInterval` | `int` | Repetir a cada quantas unidades da frequência, de 1 a 99. |
| `weekDays` | `String` | Dias da semana da regra semanal, de 1 (segunda) a 7 (domingo), separados por vírgula; nulo nas outras frequências. |
| `monthlyByWeekday` | `boolean` | Na regra mensal, verdadeiro repete no mesmo dia da semana do mês (toda primeira segunda) e falso no mesmo dia do mês (todo dia 2). Padrão falso. |
| `endDate` | `LocalDate` | Último dia em que a reunião se repete; nulo quando termina após um número de vezes ou nunca. |
| `maxOccurrences` | `Integer` | Quantas vezes a reunião acontece, de 1 a 365; nulo quando termina em uma data ou nunca. |
| `firstStartsAt` | `LocalDateTime` | Data e hora escolhidas no agendamento; as datas da regra são contadas a partir delas. |
| `durationMinutes` | `long` | Duração de cada reunião da série, em minutos. |
| `lastStartsAt` | `LocalDateTime` | Início da última reunião já criada; o servidor continua a partir dela. |
| `createdCount` | `int` | Quantas reuniões da série já foram criadas. |
| `finished` | `boolean` | Verdadeiro quando a regra não tem mais datas a criar. Padrão falso. |
| `title` | `String` | Título copiado para cada nova data, de 2 a 100 caracteres. |
| `agenda` | `String` | Pauta copiada para cada nova data, opcional. |
| `location` | `String` | Local copiado para cada nova data, opcional. |
| `link` | `String` | Link copiado para cada nova data, opcional. |
| `modality` | `Meeting.MeetingModality` | Modalidade copiada para cada nova data: `IN_PERSON`, `ONLINE` ou `HYBRID`. |
| `priority` | `Meeting.MeetingPriority` | Prioridade copiada para cada nova data: `LOW`, `MEDIUM` ou `HIGH`. |
| `allDay` | `boolean` | Verdadeiro quando cada reunião da série ocupa os dias inteiros. Padrão falso. |
| `attachment` | `MeetingFile` | Arquivo anexado à pauta, compartilhado pelas datas da série; nulo quando não há anexo. |
| `invitedUserIds` | `String` | Identificadores dos convidados persistidos em CSV; os acessores convertem para Set<Long>. |
| `createdAt` | `LocalDateTime` | Data e hora de criação, preenchida pelo Java ao salvar. |

## Métodos ou funções declarados

### `MeetingSeries`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `MeetingSeries`: Instância de `MeetingSeries` inicializada com as entradas indicadas nesta linha.

### `onCreate`
Inicializa os campos do registro no callback @PrePersist, antes da inserção. Visibilidade: protegido.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `getId`
Retorna o campo `id`: identificador único da série de repetição, gerado automaticamente. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador único da série de repetição, gerado automaticamente.

### `setId`
Altera o campo `id`: identificador único da série de repetição, gerado automaticamente. Visibilidade: público.

#### Entrada
- `id: Long` (Identificador único da série de repetição, gerado automaticamente)

#### Retorno
- `void`: sem valor de retorno.

### `getCommittee`
Retorna o campo `committee`: comissão das reuniões geradas pela série de repetição. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Committee`: Comissão das reuniões geradas pela série de repetição.

### `setCommittee`
Altera o campo `committee`: comissão das reuniões geradas pela série de repetição. Visibilidade: público.

#### Entrada
- `committee: Committee` (Comissão das reuniões geradas pela série de repetição)

#### Retorno
- `void`: sem valor de retorno.

### `getCreatedBy`
Retorna o campo `createdBy`: presidente que agendou a série. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `User`: Presidente que agendou a série.

### `setCreatedBy`
Altera o campo `createdBy`: presidente que agendou a série. Visibilidade: público.

#### Entrada
- `createdBy: User` (Presidente que agendou a série)

#### Retorno
- `void`: sem valor de retorno.

### `getFrequency`
Retorna o campo `frequency`: `DAILY` (dias), `WEEKLY` (semanas), `MONTHLY` (meses) ou `YEARLY` (anos). Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Frequency`: `DAILY` (dias), `WEEKLY` (semanas), `MONTHLY` (meses) ou `YEARLY` (anos).

### `setFrequency`
Altera o campo `frequency`: `DAILY` (dias), `WEEKLY` (semanas), `MONTHLY` (meses) ou `YEARLY` (anos). Visibilidade: público.

#### Entrada
- `frequency: Frequency` (`DAILY` (dias), `WEEKLY` (semanas), `MONTHLY` (meses) ou `YEARLY` (anos))

#### Retorno
- `void`: sem valor de retorno.

### `getRepeatInterval`
Retorna o campo `repeatInterval`: repetir a cada quantas unidades da frequência, de 1 a 99. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `int`: Repetir a cada quantas unidades da frequência, de 1 a 99.

### `setRepeatInterval`
Altera o campo `repeatInterval`: repetir a cada quantas unidades da frequência, de 1 a 99. Visibilidade: público.

#### Entrada
- `repeatInterval: int` (Repetir a cada quantas unidades da frequência, de 1 a 99)

#### Retorno
- `void`: sem valor de retorno.

### `getWeekDays`
Retorna o campo `weekDays`: dias da semana da regra semanal, de 1 (segunda) a 7 (domingo), separados por vírgula; nulo nas outras frequências. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Dias da semana da regra semanal, de 1 (segunda) a 7 (domingo), separados por vírgula; nulo nas outras frequências.

### `setWeekDays`
Altera o campo `weekDays`: dias da semana da regra semanal, de 1 (segunda) a 7 (domingo), separados por vírgula; nulo nas outras frequências. Visibilidade: público.

#### Entrada
- `weekDays: String` (Dias da semana da regra semanal, de 1 (segunda) a 7 (domingo), separados por vírgula; nulo nas outras frequências)

#### Retorno
- `void`: sem valor de retorno.

### `isMonthlyByWeekday`
Retorna o indicador `monthlyByWeekday`: na regra mensal, verdadeiro repete no mesmo dia da semana do mês (toda primeira segunda) e falso no mesmo dia do mês (todo dia 2). Padrão falso. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: Na regra mensal, verdadeiro repete no mesmo dia da semana do mês (toda primeira segunda) e falso no mesmo dia do mês (todo dia 2). Padrão falso.

### `setMonthlyByWeekday`
Altera o campo `monthlyByWeekday`: na regra mensal, verdadeiro repete no mesmo dia da semana do mês (toda primeira segunda) e falso no mesmo dia do mês (todo dia 2). Padrão falso. Visibilidade: público.

#### Entrada
- `monthlyByWeekday: boolean` (Na regra mensal, verdadeiro repete no mesmo dia da semana do mês (toda primeira segunda) e falso no mesmo dia do mês (todo dia 2). Padrão falso)

#### Retorno
- `void`: sem valor de retorno.

### `getEndDate`
Retorna o campo `endDate`: último dia em que a reunião se repete; nulo quando termina após um número de vezes ou nunca. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDate`: Último dia em que a reunião se repete; nulo quando termina após um número de vezes ou nunca.

### `setEndDate`
Altera o campo `endDate`: último dia em que a reunião se repete; nulo quando termina após um número de vezes ou nunca. Visibilidade: público.

#### Entrada
- `endDate: LocalDate` (Último dia em que a reunião se repete; nulo quando termina após um número de vezes ou nunca)

#### Retorno
- `void`: sem valor de retorno.

### `getMaxOccurrences`
Retorna o campo `maxOccurrences`: quantas vezes a reunião acontece, de 1 a 365; nulo quando termina em uma data ou nunca. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Integer`: Quantas vezes a reunião acontece, de 1 a 365; nulo quando termina em uma data ou nunca.

### `setMaxOccurrences`
Altera o campo `maxOccurrences`: quantas vezes a reunião acontece, de 1 a 365; nulo quando termina em uma data ou nunca. Visibilidade: público.

#### Entrada
- `maxOccurrences: Integer` (Quantas vezes a reunião acontece, de 1 a 365; nulo quando termina em uma data ou nunca)

#### Retorno
- `void`: sem valor de retorno.

### `getFirstStartsAt`
Retorna o campo `firstStartsAt`: data e hora escolhidas no agendamento; as datas da regra são contadas a partir delas. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Data e hora escolhidas no agendamento; as datas da regra são contadas a partir delas.

### `setFirstStartsAt`
Altera o campo `firstStartsAt`: data e hora escolhidas no agendamento; as datas da regra são contadas a partir delas. Visibilidade: público.

#### Entrada
- `firstStartsAt: LocalDateTime` (Data e hora escolhidas no agendamento; as datas da regra são contadas a partir delas)

#### Retorno
- `void`: sem valor de retorno.

### `getDurationMinutes`
Retorna o campo `durationMinutes`: duração de cada reunião da série, em minutos. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `long`: Duração de cada reunião da série, em minutos.

### `setDurationMinutes`
Altera o campo `durationMinutes`: duração de cada reunião da série, em minutos. Visibilidade: público.

#### Entrada
- `durationMinutes: long` (Duração de cada reunião da série, em minutos)

#### Retorno
- `void`: sem valor de retorno.

### `getLastStartsAt`
Retorna o campo `lastStartsAt`: início da última reunião já criada; o servidor continua a partir dela. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Início da última reunião já criada; o servidor continua a partir dela.

### `setLastStartsAt`
Altera o campo `lastStartsAt`: início da última reunião já criada; o servidor continua a partir dela. Visibilidade: público.

#### Entrada
- `lastStartsAt: LocalDateTime` (Início da última reunião já criada; o servidor continua a partir dela)

#### Retorno
- `void`: sem valor de retorno.

### `getCreatedCount`
Retorna o campo `createdCount`: quantas reuniões da série já foram criadas. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `int`: Quantas reuniões da série já foram criadas.

### `setCreatedCount`
Altera o campo `createdCount`: quantas reuniões da série já foram criadas. Visibilidade: público.

#### Entrada
- `createdCount: int` (Quantas reuniões da série já foram criadas)

#### Retorno
- `void`: sem valor de retorno.

### `isFinished`
Retorna o indicador `finished`: verdadeiro quando a regra não tem mais datas a criar. Padrão falso. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: Verdadeiro quando a regra não tem mais datas a criar. Padrão falso.

### `setFinished`
Altera o campo `finished`: verdadeiro quando a regra não tem mais datas a criar. Padrão falso. Visibilidade: público.

#### Entrada
- `finished: boolean` (Verdadeiro quando a regra não tem mais datas a criar. Padrão falso)

#### Retorno
- `void`: sem valor de retorno.

### `getTitle`
Retorna o campo `title`: título copiado para cada nova data, de 2 a 100 caracteres. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Título copiado para cada nova data, de 2 a 100 caracteres.

### `setTitle`
Altera o campo `title`: título copiado para cada nova data, de 2 a 100 caracteres. Visibilidade: público.

#### Entrada
- `title: String` (Título copiado para cada nova data, de 2 a 100 caracteres)

#### Retorno
- `void`: sem valor de retorno.

### `getAgenda`
Retorna o campo `agenda`: pauta copiada para cada nova data, opcional. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Pauta copiada para cada nova data, opcional.

### `setAgenda`
Altera o campo `agenda`: pauta copiada para cada nova data, opcional. Visibilidade: público.

#### Entrada
- `agenda: String` (Pauta copiada para cada nova data, opcional)

#### Retorno
- `void`: sem valor de retorno.

### `getLocation`
Retorna o campo `location`: local copiado para cada nova data, opcional. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Local copiado para cada nova data, opcional.

### `setLocation`
Altera o campo `location`: local copiado para cada nova data, opcional. Visibilidade: público.

#### Entrada
- `location: String` (Local copiado para cada nova data, opcional)

#### Retorno
- `void`: sem valor de retorno.

### `getLink`
Retorna o campo `link`: link copiado para cada nova data, opcional. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Link copiado para cada nova data, opcional.

### `setLink`
Altera o campo `link`: link copiado para cada nova data, opcional. Visibilidade: público.

#### Entrada
- `link: String` (Link copiado para cada nova data, opcional)

#### Retorno
- `void`: sem valor de retorno.

### `getModality`
Retorna o campo `modality`: modalidade copiada para cada nova data: `IN_PERSON`, `ONLINE` ou `HYBRID`. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Meeting.MeetingModality`: Modalidade copiada para cada nova data: `IN_PERSON`, `ONLINE` ou `HYBRID`.

### `setModality`
Altera o campo `modality`: modalidade copiada para cada nova data: `IN_PERSON`, `ONLINE` ou `HYBRID`. Visibilidade: público.

#### Entrada
- `modality: Meeting.MeetingModality` (Modalidade copiada para cada nova data: `IN_PERSON`, `ONLINE` ou `HYBRID`)

#### Retorno
- `void`: sem valor de retorno.

### `getPriority`
Retorna o campo `priority`: prioridade copiada para cada nova data: `LOW`, `MEDIUM` ou `HIGH`. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Meeting.MeetingPriority`: Prioridade copiada para cada nova data: `LOW`, `MEDIUM` ou `HIGH`.

### `setPriority`
Altera o campo `priority`: prioridade copiada para cada nova data: `LOW`, `MEDIUM` ou `HIGH`. Visibilidade: público.

#### Entrada
- `priority: Meeting.MeetingPriority` (Prioridade copiada para cada nova data: `LOW`, `MEDIUM` ou `HIGH`)

#### Retorno
- `void`: sem valor de retorno.

### `isAllDay`
Retorna o indicador `allDay`: verdadeiro quando cada reunião da série ocupa os dias inteiros. Padrão falso. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: Verdadeiro quando cada reunião da série ocupa os dias inteiros. Padrão falso.

### `setAllDay`
Altera o campo `allDay`: verdadeiro quando cada reunião da série ocupa os dias inteiros. Padrão falso. Visibilidade: público.

#### Entrada
- `allDay: boolean` (Verdadeiro quando cada reunião da série ocupa os dias inteiros. Padrão falso)

#### Retorno
- `void`: sem valor de retorno.

### `getAttachment`
Retorna o campo `attachment`: arquivo anexado à pauta, compartilhado pelas datas da série; nulo quando não há anexo. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `MeetingFile`: Arquivo anexado à pauta, compartilhado pelas datas da série; nulo quando não há anexo.

### `setAttachment`
Altera o campo `attachment`: arquivo anexado à pauta, compartilhado pelas datas da série; nulo quando não há anexo. Visibilidade: público.

#### Entrada
- `attachment: MeetingFile` (Arquivo anexado à pauta, compartilhado pelas datas da série; nulo quando não há anexo)

#### Retorno
- `void`: sem valor de retorno.

### `getInvitedUserIds`
Retorna o campo `invitedUserIds`: identificadores dos convidados persistidos em CSV; os acessores convertem para Set<Long>. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Set<Long>`: Conjunto de ids Long convertido do CSV persistido, preservando a ordem e removendo duplicatas; vazio quando o texto está ausente ou em branco.

### `setInvitedUserIds`
Altera o campo `invitedUserIds`: identificadores dos convidados persistidos em CSV; os acessores convertem para Set<Long>. Visibilidade: público.

#### Entrada
- `ids: Set<Long>` (Identificadores dos convidados persistidos em CSV; os acessores convertem para Set<Long>)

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

## Tipo interno `MeetingSeries.Frequency`

Frequência da repetição da série de reuniões.

**Camada:** API (model). **Arquivo:** [model/MeetingSeries.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/model/MeetingSeries.java#L24).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `DAILY` | `Frequency` | Repetição a cada intervalo de dias. |
| `WEEKLY` | `Frequency` | Repetição a cada intervalo de semanas nos dias escolhidos. |
| `MONTHLY` | `Frequency` | Repetição a cada intervalo de meses. |
| `YEARLY` | `Frequency` | Repetição a cada intervalo de anos. |

### Métodos ou funções declarados

Sem operações declaradas nesta unidade.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
