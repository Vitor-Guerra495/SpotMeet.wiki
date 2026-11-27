Frequência escolhida no formulário e devolvida no detalhe.

**Camada:** API (dto). **Arquivo:** [dto/MeetingRecurrenceDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/MeetingRecurrenceDTO.java#L19).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `frequency` | `Frequency` | Frequência de repetição. |
| `interval` | `Integer` | Intervalo entre execuções. |
| `weekDays` | `List<@Min(value = 1, message = "Dia da semana inv\u00e1lido.") @Max(value = 7, message = "Dia da semana inv\u00e1lido.") Integer>` | Dias da semana selecionados para a repetição. |
| `monthlyByWeekday` | `Boolean` | Repetição mensal pela posição do dia da semana. |
| `endDate` | `LocalDate` | Data final da repetição. |
| `occurrences` | `Integer` | Quantidade de ocorrências da série. |

## Métodos ou funções declarados

### `MeetingRecurrenceDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `MeetingRecurrenceDTO`: Instância de `MeetingRecurrenceDTO` inicializada com as entradas indicadas nesta linha.

### `from`
Monta o objeto de resposta a partir dos dados recebidos. Visibilidade: público, estático.

#### Entrada
- `series: MeetingSeries` (série de repetição da reunião)

#### Retorno
- `MeetingRecurrenceDTO`: Novo DTO da regra de recorrência com frequência, intervalo, dias ISO, regra mensal e limite por data ou quantidade; dias vazios produzem lista vazia, e limites ausentes permanecem null.

### `getFrequency`
Retorna o campo `frequency`: frequência de repetição. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Frequency`: Frequência de repetição.

### `setFrequency`
Altera o campo `frequency`: frequência de repetição. Visibilidade: público.

#### Entrada
- `frequency: Frequency` (Frequência de repetição)

#### Retorno
- `void`: sem valor de retorno.

### `getInterval`
Retorna o campo `interval`: intervalo entre execuções. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Integer`: Intervalo entre execuções.

### `setInterval`
Altera o campo `interval`: intervalo entre execuções. Visibilidade: público.

#### Entrada
- `interval: Integer` (Intervalo entre execuções)

#### Retorno
- `void`: sem valor de retorno.

### `getWeekDays`
Retorna o campo `weekDays`: dias da semana selecionados para a repetição. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `List<Integer>`: Dias da semana selecionados para a repetição.

### `setWeekDays`
Altera o campo `weekDays`: dias da semana selecionados para a repetição. Visibilidade: público.

#### Entrada
- `weekDays: List<Integer>` (Dias da semana selecionados para a repetição)

#### Retorno
- `void`: sem valor de retorno.

### `getMonthlyByWeekday`
Retorna o campo `monthlyByWeekday`: repetição mensal pela posição do dia da semana. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Boolean`: Repetição mensal pela posição do dia da semana.

### `setMonthlyByWeekday`
Altera o campo `monthlyByWeekday`: repetição mensal pela posição do dia da semana. Visibilidade: público.

#### Entrada
- `monthlyByWeekday: Boolean` (Repetição mensal pela posição do dia da semana)

#### Retorno
- `void`: sem valor de retorno.

### `getEndDate`
Retorna o campo `endDate`: data final da repetição. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDate`: Data final da repetição.

### `setEndDate`
Altera o campo `endDate`: data final da repetição. Visibilidade: público.

#### Entrada
- `endDate: LocalDate` (Data final da repetição)

#### Retorno
- `void`: sem valor de retorno.

### `getOccurrences`
Retorna o campo `occurrences`: quantidade de ocorrências da série. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Integer`: Quantidade de ocorrências da série.

### `setOccurrences`
Altera o campo `occurrences`: quantidade de ocorrências da série. Visibilidade: público.

#### Entrada
- `occurrences: Integer` (Quantidade de ocorrências da série)

#### Retorno
- `void`: sem valor de retorno.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
