Convidado de uma reunião, com a resposta e os registros de entrada e saída.

**Camada:** API (model). **Arquivo:** [model/MeetingParticipant.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/model/MeetingParticipant.java#L14).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador único do convite da reunião, gerado automaticamente. |
| `meeting` | `Meeting` | Reunião para a qual a conta foi convidada. |
| `user` | `User` | Conta convidada para a reunião, cuja resposta e presença este registro guarda. |
| `response` | `InvitationResponse` | Resposta do convidado ao convite da reunião: pendente, aceito ou recusado. |
| `responseComment` | `String` | Comentário opcional da recusa, de até 200 caracteres; apagado quando o convite é aceito. |
| `respondedAt` | `LocalDateTime` | Data e hora da resposta ao convite; nulo enquanto o convite está sem resposta. |
| `enteredAt` | `LocalDateTime` | Data e hora da entrada na reunião; nulo enquanto não registrada. |
| `enteredBy` | `User` | Quem registrou a entrada (a própria pessoa ou o presidente). |
| `leftAt` | `LocalDateTime` | Data e hora da saída da reunião; nulo enquanto não registrada. |
| `leftBy` | `User` | Quem registrou a saída (a própria pessoa ou o presidente). |

## Métodos ou funções declarados

### `MeetingParticipant`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `MeetingParticipant`: Instância de `MeetingParticipant` inicializada com as entradas indicadas nesta linha.

### `MeetingParticipant`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
- `meeting: Meeting` (Reunião para a qual a conta foi convidada)
- `user: User` (Conta convidada para a reunião, cuja resposta e presença este registro guarda)

#### Retorno
- `MeetingParticipant`: Instância de `MeetingParticipant` inicializada com as entradas indicadas nesta linha.

### `getId`
Retorna o campo `id`: identificador único do convite da reunião, gerado automaticamente. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador único do convite da reunião, gerado automaticamente.

### `setId`
Altera o campo `id`: identificador único do convite da reunião, gerado automaticamente. Visibilidade: público.

#### Entrada
- `id: Long` (Identificador único do convite da reunião, gerado automaticamente)

#### Retorno
- `void`: sem valor de retorno.

### `getMeeting`
Retorna o campo `meeting`: reunião para a qual a conta foi convidada. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Meeting`: Reunião para a qual a conta foi convidada.

### `setMeeting`
Altera o campo `meeting`: reunião para a qual a conta foi convidada. Visibilidade: público.

#### Entrada
- `meeting: Meeting` (Reunião para a qual a conta foi convidada)

#### Retorno
- `void`: sem valor de retorno.

### `getUser`
Retorna o campo `user`: conta convidada para a reunião, cuja resposta e presença este registro guarda. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `User`: Conta convidada para a reunião, cuja resposta e presença este registro guarda.

### `setUser`
Altera o campo `user`: conta convidada para a reunião, cuja resposta e presença este registro guarda. Visibilidade: público.

#### Entrada
- `user: User` (Conta convidada para a reunião, cuja resposta e presença este registro guarda)

#### Retorno
- `void`: sem valor de retorno.

### `getResponse`
Retorna o campo `response`: resposta do convidado ao convite da reunião: pendente, aceito ou recusado. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `InvitationResponse`: Resposta do convidado ao convite da reunião: pendente, aceito ou recusado.

### `setResponse`
Altera o campo `response`: resposta do convidado ao convite da reunião: pendente, aceito ou recusado. Visibilidade: público.

#### Entrada
- `response: InvitationResponse` (Resposta do convidado ao convite da reunião: pendente, aceito ou recusado)

#### Retorno
- `void`: sem valor de retorno.

### `getResponseComment`
Retorna o campo `responseComment`: comentário opcional da recusa, de até 200 caracteres; apagado quando o convite é aceito. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Comentário opcional da recusa, de até 200 caracteres; apagado quando o convite é aceito.

### `setResponseComment`
Altera o campo `responseComment`: comentário opcional da recusa, de até 200 caracteres; apagado quando o convite é aceito. Visibilidade: público.

#### Entrada
- `responseComment: String` (Comentário opcional da recusa, de até 200 caracteres; apagado quando o convite é aceito)

#### Retorno
- `void`: sem valor de retorno.

### `getRespondedAt`
Retorna o campo `respondedAt`: data e hora da resposta ao convite; nulo enquanto o convite está sem resposta. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Data e hora da resposta ao convite; nulo enquanto o convite está sem resposta.

### `setRespondedAt`
Altera o campo `respondedAt`: data e hora da resposta ao convite; nulo enquanto o convite está sem resposta. Visibilidade: público.

#### Entrada
- `respondedAt: LocalDateTime` (Data e hora da resposta ao convite; nulo enquanto o convite está sem resposta)

#### Retorno
- `void`: sem valor de retorno.

### `getEnteredAt`
Retorna o campo `enteredAt`: data e hora da entrada na reunião; nulo enquanto não registrada. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Data e hora da entrada na reunião; nulo enquanto não registrada.

### `setEnteredAt`
Altera o campo `enteredAt`: data e hora da entrada na reunião; nulo enquanto não registrada. Visibilidade: público.

#### Entrada
- `enteredAt: LocalDateTime` (Data e hora da entrada na reunião; nulo enquanto não registrada)

#### Retorno
- `void`: sem valor de retorno.

### `getEnteredBy`
Retorna o campo `enteredBy`: quem registrou a entrada (a própria pessoa ou o presidente). Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `User`: Quem registrou a entrada (a própria pessoa ou o presidente).

### `setEnteredBy`
Altera o campo `enteredBy`: quem registrou a entrada (a própria pessoa ou o presidente). Visibilidade: público.

#### Entrada
- `enteredBy: User` (Quem registrou a entrada (a própria pessoa ou o presidente))

#### Retorno
- `void`: sem valor de retorno.

### `getLeftAt`
Retorna o campo `leftAt`: data e hora da saída da reunião; nulo enquanto não registrada. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Data e hora da saída da reunião; nulo enquanto não registrada.

### `setLeftAt`
Altera o campo `leftAt`: data e hora da saída da reunião; nulo enquanto não registrada. Visibilidade: público.

#### Entrada
- `leftAt: LocalDateTime` (Data e hora da saída da reunião; nulo enquanto não registrada)

#### Retorno
- `void`: sem valor de retorno.

### `getLeftBy`
Retorna o campo `leftBy`: quem registrou a saída (a própria pessoa ou o presidente). Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `User`: Quem registrou a saída (a própria pessoa ou o presidente).

### `setLeftBy`
Altera o campo `leftBy`: quem registrou a saída (a própria pessoa ou o presidente). Visibilidade: público.

#### Entrada
- `leftBy: User` (Quem registrou a saída (a própria pessoa ou o presidente))

#### Retorno
- `void`: sem valor de retorno.

## Tipo interno `MeetingParticipant.InvitationResponse`

Resposta do convidado ao convite da reunião.

**Camada:** API (model). **Arquivo:** [model/MeetingParticipant.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/model/MeetingParticipant.java#L21).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `PENDING` | `InvitationResponse` | Convite da reunião ainda sem resposta. |
| `ACCEPTED` | `InvitationResponse` | Convite da reunião aceito. |
| `DECLINED` | `InvitationResponse` | Convite da reunião recusado. |

### Métodos ou funções declarados

Sem operações declaradas nesta unidade.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
