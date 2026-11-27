Resposta de uma pessoa presente à ata na rodada atual, o presidente incluído: aprovação, ou reprovação com motivo, e a data.

**Camada:** API (model). **Arquivo:** [model/MinutesResponse.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/model/MinutesResponse.java#L13).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador único da resposta à ata, gerado automaticamente. |
| `minutes` | `MeetingMinutes` | Ata a que esta resposta se refere. |
| `user` | `User` | Pessoa presente na reunião que aprovou ou reprovou a ata. |
| `approved` | `boolean` | Decisão do participante: true aprova a ata e false reprova. |
| `reason` | `String` | Motivo da reprovação, de até 300 caracteres; obrigatório ao reprovar e nulo ao aprovar. |
| `respondedAt` | `LocalDateTime` | Data e hora da resposta. |

## Métodos ou funções declarados

### `MinutesResponse`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `MinutesResponse`: Instância de `MinutesResponse` inicializada com as entradas indicadas nesta linha.

### `MinutesResponse`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
- `minutes: MeetingMinutes` (Ata a que esta resposta se refere)
- `user: User` (Pessoa presente na reunião que aprovou ou reprovou a ata)
- `approved: boolean` (Decisão do participante: true aprova a ata e false reprova)
- `reason: String` (Motivo da reprovação, de até 300 caracteres; obrigatório ao reprovar e nulo ao aprovar)
- `respondedAt: LocalDateTime` (Data e hora da resposta)

#### Retorno
- `MinutesResponse`: Instância de `MinutesResponse` inicializada com as entradas indicadas nesta linha.

### `getId`
Retorna o campo `id`: identificador único da resposta à ata, gerado automaticamente. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador único da resposta à ata, gerado automaticamente.

### `setId`
Altera o campo `id`: identificador único da resposta à ata, gerado automaticamente. Visibilidade: público.

#### Entrada
- `id: Long` (Identificador único da resposta à ata, gerado automaticamente)

#### Retorno
- `void`: sem valor de retorno.

### `getMinutes`
Retorna o campo `minutes`: ata a que esta resposta se refere. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `MeetingMinutes`: Ata a que esta resposta se refere.

### `setMinutes`
Altera o campo `minutes`: ata a que esta resposta se refere. Visibilidade: público.

#### Entrada
- `minutes: MeetingMinutes` (Ata a que esta resposta se refere)

#### Retorno
- `void`: sem valor de retorno.

### `getUser`
Retorna o campo `user`: pessoa presente na reunião que aprovou ou reprovou a ata. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `User`: Pessoa presente na reunião que aprovou ou reprovou a ata.

### `setUser`
Altera o campo `user`: pessoa presente na reunião que aprovou ou reprovou a ata. Visibilidade: público.

#### Entrada
- `user: User` (Pessoa presente na reunião que aprovou ou reprovou a ata)

#### Retorno
- `void`: sem valor de retorno.

### `isApproved`
Retorna o indicador `approved`: decisão do participante: true aprova a ata e false reprova. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: Decisão do participante: true aprova a ata e false reprova.

### `setApproved`
Altera o campo `approved`: decisão do participante: true aprova a ata e false reprova. Visibilidade: público.

#### Entrada
- `approved: boolean` (Decisão do participante: true aprova a ata e false reprova)

#### Retorno
- `void`: sem valor de retorno.

### `getReason`
Retorna o campo `reason`: motivo da reprovação, de até 300 caracteres; obrigatório ao reprovar e nulo ao aprovar. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Motivo da reprovação, de até 300 caracteres; obrigatório ao reprovar e nulo ao aprovar.

### `setReason`
Altera o campo `reason`: motivo da reprovação, de até 300 caracteres; obrigatório ao reprovar e nulo ao aprovar. Visibilidade: público.

#### Entrada
- `reason: String` (Motivo da reprovação, de até 300 caracteres; obrigatório ao reprovar e nulo ao aprovar)

#### Retorno
- `void`: sem valor de retorno.

### `getRespondedAt`
Retorna o campo `respondedAt`: data e hora da resposta. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Data e hora da resposta.

### `setRespondedAt`
Altera o campo `respondedAt`: data e hora da resposta. Visibilidade: público.

#### Entrada
- `respondedAt: LocalDateTime` (Data e hora da resposta)

#### Retorno
- `void`: sem valor de retorno.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
