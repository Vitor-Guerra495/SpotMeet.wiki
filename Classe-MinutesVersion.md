Versão reprovada de uma ata, guardada no reenvio: número, texto, datas do envio, do encerramento e da substituição, regra do empate e totais.

**Camada:** API (model). **Arquivo:** [model/MinutesVersion.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/model/MinutesVersion.java#L13).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador único da versão reprovada da ata, gerado automaticamente. |
| `minutes` | `MeetingMinutes` | Ata a que a versão reprovada pertence. |
| `number` | `int` | Número da versão reprovada na ata, a partir de 1. |
| `topics` | `String` | Assuntos tratados da versão reprovada. |
| `decisions` | `String` | Decisões tomadas da versão reprovada. |
| `notes` | `String` | Observações da versão reprovada; null quando não havia. |
| `submittedAt` | `LocalDateTime` | Instante em que a versão foi enviada para aprovação. |
| `closedAt` | `LocalDateTime` | Instante em que a aprovação da versão foi encerrada, com a reprovação. |
| `replacedAt` | `LocalDateTime` | Instante em que o presidente reenviou o texto corrigido e a versão foi guardada. |
| `tieApproves` | `boolean` | Regra do empate que valia para a versão: true aprovava no empate; false reprovava. |
| `approvals` | `int` | Quantidade de aprovações que a versão recebeu. |
| `rejections` | `int` | Quantidade de reprovações que a versão recebeu. |
| `pending` | `int` | Quantidade de pessoas presentes, o presidente incluído, que não responderam à versão. |

## Métodos ou funções declarados

### `MinutesVersion`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `MinutesVersion`: Instância de `MinutesVersion` inicializada com as entradas indicadas nesta linha.

### `MinutesVersion`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
- `minutes: MeetingMinutes` (ata reprovada cujo texto, datas e regra do empate são copiados)
- `number: int` (número da nova versão: uma a mais que as versões já guardadas da ata)
- `replacedAt: LocalDateTime` (instante do reenvio que substitui a versão)

#### Retorno
- `MinutesVersion`: Instância de `MinutesVersion` inicializada com as entradas indicadas nesta linha.

### `getId`
Retorna o campo `id`: identificador único da versão reprovada da ata, gerado automaticamente. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador único da versão reprovada da ata, gerado automaticamente.

### `setId`
Altera o campo `id`: identificador único da versão reprovada da ata, gerado automaticamente. Visibilidade: público.

#### Entrada
- `id: Long` (Identificador único da versão reprovada da ata, gerado automaticamente)

#### Retorno
- `void`: sem valor de retorno.

### `getMinutes`
Retorna o campo `minutes`: ata a que a versão reprovada pertence. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `MeetingMinutes`: Ata a que a versão reprovada pertence.

### `getNumber`
Retorna o campo `number`: número da versão reprovada na ata, a partir de 1. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `int`: Número da versão reprovada na ata, a partir de 1.

### `getTopics`
Retorna o campo `topics`: assuntos tratados da versão reprovada. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Assuntos tratados da versão reprovada.

### `getDecisions`
Retorna o campo `decisions`: decisões tomadas da versão reprovada. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Decisões tomadas da versão reprovada.

### `getNotes`
Retorna o campo `notes`: observações da versão reprovada; null quando não havia. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Observações da versão reprovada; null quando não havia.

### `getSubmittedAt`
Retorna o campo `submittedAt`: instante em que a versão foi enviada para aprovação. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Instante em que a versão foi enviada para aprovação.

### `getClosedAt`
Retorna o campo `closedAt`: instante em que a aprovação da versão foi encerrada, com a reprovação. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Instante em que a aprovação da versão foi encerrada, com a reprovação.

### `getReplacedAt`
Retorna o campo `replacedAt`: instante em que o presidente reenviou o texto corrigido e a versão foi guardada. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Instante em que o presidente reenviou o texto corrigido e a versão foi guardada.

### `isTieApproves`
Retorna o indicador `tieApproves`: regra do empate que valia para a versão: true aprovava no empate; false reprovava. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: Regra do empate que valia para a versão: true aprovava no empate; false reprovava.

### `getApprovals`
Retorna o campo `approvals`: quantidade de aprovações que a versão recebeu. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `int`: Quantidade de aprovações que a versão recebeu.

### `setApprovals`
Altera o campo `approvals`: quantidade de aprovações que a versão recebeu. Visibilidade: público.

#### Entrada
- `approvals: int` (Quantidade de aprovações que a versão recebeu)

#### Retorno
- `void`: sem valor de retorno.

### `getRejections`
Retorna o campo `rejections`: quantidade de reprovações que a versão recebeu. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `int`: Quantidade de reprovações que a versão recebeu.

### `setRejections`
Altera o campo `rejections`: quantidade de reprovações que a versão recebeu. Visibilidade: público.

#### Entrada
- `rejections: int` (Quantidade de reprovações que a versão recebeu)

#### Retorno
- `void`: sem valor de retorno.

### `getPending`
Retorna o campo `pending`: quantidade de pessoas presentes, o presidente incluído, que não responderam à versão. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `int`: Quantidade de pessoas presentes, o presidente incluído, que não responderam à versão.

### `setPending`
Altera o campo `pending`: quantidade de pessoas presentes, o presidente incluído, que não responderam à versão. Visibilidade: público.

#### Entrada
- `pending: int` (Quantidade de pessoas presentes, o presidente incluído, que não responderam à versão)

#### Retorno
- `void`: sem valor de retorno.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
