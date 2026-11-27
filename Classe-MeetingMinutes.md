Ata de uma reunião (uma por reunião), com assuntos, decisões, observações, situação (MinutesStatus: DRAFT, IN_APPROVAL, APPROVED ou REJECTED), autor, datas de alteração, envio e encerramento e a regra do empate (tieApproves).

**Camada:** API (model). **Arquivo:** [model/MeetingMinutes.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/model/MeetingMinutes.java#L15).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador único da ata, gerado automaticamente. |
| `meeting` | `Meeting` | Reunião da ata; cada reunião tem no máximo uma ata. |
| `topics` | `String` | Assuntos tratados, de até 4000 caracteres; obrigatório para enviar, opcional no rascunho. |
| `decisions` | `String` | Decisões tomadas, de até 4000 caracteres; obrigatório para enviar, opcional no rascunho. |
| `notes` | `String` | Observações opcionais, de até 2000 caracteres. |
| `status` | `MinutesStatus` | Situação da ata: DRAFT, IN_APPROVAL, APPROVED ou REJECTED. |
| `writtenBy` | `User` | Presidente que escreveu ou enviou a ata por último; também responde à ata quando registrou entrada na reunião. |
| `updatedAt` | `LocalDateTime` | Data e hora da última gravação do texto (rascunho ou envio). |
| `submittedAt` | `LocalDateTime` | Data e hora do último envio para aprovação; nulo enquanto a ata é só rascunho. |
| `closedAt` | `LocalDateTime` | Data e hora em que o presidente encerrou a aprovação; nulo enquanto a ata está em rascunho ou em aprovação. |
| `tieApproves` | `Boolean` | Regra do empate escolhida pelo presidente ao salvar o rascunho, enviar ou reenviar a ata: verdadeiro aprova a ata quando as aprovações e as reprovações empatam; falso reprova. Nulo nas atas gravadas antes de 27/11/2026, tratado como falso. Sem nenhuma resposta, a ata é reprovada em qualquer caso. |

## Métodos ou funções declarados

### `MeetingMinutes`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `MeetingMinutes`: Instância de `MeetingMinutes` inicializada com as entradas indicadas nesta linha.

### `MeetingMinutes`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
- `meeting: Meeting` (Reunião da ata; cada reunião tem no máximo uma ata)
- `writtenBy: User` (Presidente que escreveu ou enviou a ata por último; também responde à ata quando registrou entrada na reunião)

#### Retorno
- `MeetingMinutes`: Instância de `MeetingMinutes` inicializada com as entradas indicadas nesta linha.

### `getId`
Retorna o campo `id`: identificador único da ata, gerado automaticamente. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador único da ata, gerado automaticamente.

### `setId`
Altera o campo `id`: identificador único da ata, gerado automaticamente. Visibilidade: público.

#### Entrada
- `id: Long` (Identificador único da ata, gerado automaticamente)

#### Retorno
- `void`: sem valor de retorno.

### `getMeeting`
Retorna o campo `meeting`: reunião da ata; cada reunião tem no máximo uma ata. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Meeting`: Reunião da ata; cada reunião tem no máximo uma ata.

### `setMeeting`
Altera o campo `meeting`: reunião da ata; cada reunião tem no máximo uma ata. Visibilidade: público.

#### Entrada
- `meeting: Meeting` (Reunião da ata; cada reunião tem no máximo uma ata)

#### Retorno
- `void`: sem valor de retorno.

### `getTopics`
Retorna o campo `topics`: assuntos tratados, de até 4000 caracteres; obrigatório para enviar, opcional no rascunho. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Assuntos tratados, de até 4000 caracteres; obrigatório para enviar, opcional no rascunho.

### `setTopics`
Altera o campo `topics`: assuntos tratados, de até 4000 caracteres; obrigatório para enviar, opcional no rascunho. Visibilidade: público.

#### Entrada
- `topics: String` (Assuntos tratados, de até 4000 caracteres; obrigatório para enviar, opcional no rascunho)

#### Retorno
- `void`: sem valor de retorno.

### `getDecisions`
Retorna o campo `decisions`: decisões tomadas, de até 4000 caracteres; obrigatório para enviar, opcional no rascunho. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Decisões tomadas, de até 4000 caracteres; obrigatório para enviar, opcional no rascunho.

### `setDecisions`
Altera o campo `decisions`: decisões tomadas, de até 4000 caracteres; obrigatório para enviar, opcional no rascunho. Visibilidade: público.

#### Entrada
- `decisions: String` (Decisões tomadas, de até 4000 caracteres; obrigatório para enviar, opcional no rascunho)

#### Retorno
- `void`: sem valor de retorno.

### `getNotes`
Retorna o campo `notes`: observações opcionais, de até 2000 caracteres. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Observações opcionais, de até 2000 caracteres.

### `setNotes`
Altera o campo `notes`: observações opcionais, de até 2000 caracteres. Visibilidade: público.

#### Entrada
- `notes: String` (Observações opcionais, de até 2000 caracteres)

#### Retorno
- `void`: sem valor de retorno.

### `getStatus`
Retorna o campo `status`: situação da ata: DRAFT, IN_APPROVAL, APPROVED ou REJECTED. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `MinutesStatus`: Situação da ata: DRAFT, IN_APPROVAL, APPROVED ou REJECTED.

### `setStatus`
Altera o campo `status`: situação da ata: DRAFT, IN_APPROVAL, APPROVED ou REJECTED. Visibilidade: público.

#### Entrada
- `status: MinutesStatus` (Situação da ata: DRAFT, IN_APPROVAL, APPROVED ou REJECTED)

#### Retorno
- `void`: sem valor de retorno.

### `getWrittenBy`
Retorna o campo `writtenBy`: presidente que escreveu ou enviou a ata por último; também responde à ata quando registrou entrada na reunião. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `User`: Presidente que escreveu ou enviou a ata por último; também responde à ata quando registrou entrada na reunião.

### `setWrittenBy`
Altera o campo `writtenBy`: presidente que escreveu ou enviou a ata por último; também responde à ata quando registrou entrada na reunião. Visibilidade: público.

#### Entrada
- `writtenBy: User` (Presidente que escreveu ou enviou a ata por último; também responde à ata quando registrou entrada na reunião)

#### Retorno
- `void`: sem valor de retorno.

### `getUpdatedAt`
Retorna o campo `updatedAt`: data e hora da última gravação do texto (rascunho ou envio). Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Data e hora da última gravação do texto (rascunho ou envio).

### `setUpdatedAt`
Altera o campo `updatedAt`: data e hora da última gravação do texto (rascunho ou envio). Visibilidade: público.

#### Entrada
- `updatedAt: LocalDateTime` (Data e hora da última gravação do texto (rascunho ou envio))

#### Retorno
- `void`: sem valor de retorno.

### `getSubmittedAt`
Retorna o campo `submittedAt`: data e hora do último envio para aprovação; nulo enquanto a ata é só rascunho. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Data e hora do último envio para aprovação; nulo enquanto a ata é só rascunho.

### `setSubmittedAt`
Altera o campo `submittedAt`: data e hora do último envio para aprovação; nulo enquanto a ata é só rascunho. Visibilidade: público.

#### Entrada
- `submittedAt: LocalDateTime` (Data e hora do último envio para aprovação; nulo enquanto a ata é só rascunho)

#### Retorno
- `void`: sem valor de retorno.

### `getClosedAt`
Retorna o campo `closedAt`: data e hora em que o presidente encerrou a aprovação; nulo enquanto a ata está em rascunho ou em aprovação. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Data e hora em que o presidente encerrou a aprovação; nulo enquanto a ata está em rascunho ou em aprovação.

### `setClosedAt`
Altera o campo `closedAt`: data e hora em que o presidente encerrou a aprovação; nulo enquanto a ata está em rascunho ou em aprovação. Visibilidade: público.

#### Entrada
- `closedAt: LocalDateTime` (Data e hora em que o presidente encerrou a aprovação; nulo enquanto a ata está em rascunho ou em aprovação)

#### Retorno
- `void`: sem valor de retorno.

### `isTieApproves`
Retorna o indicador `tieApproves`: regra do empate escolhida pelo presidente ao salvar o rascunho, enviar ou reenviar a ata: verdadeiro aprova a ata quando as aprovações e as reprovações empatam; falso reprova. Nulo nas atas gravadas antes de 27/11/2026, tratado como falso. Sem nenhuma resposta, a ata é reprovada em qualquer caso. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: Regra do empate escolhida pelo presidente ao salvar o rascunho, enviar ou reenviar a ata: verdadeiro aprova a ata quando as aprovações e as reprovações empatam; falso reprova. Nulo nas atas gravadas antes de 27/11/2026, tratado como falso. Sem nenhuma resposta, a ata é reprovada em qualquer caso.

### `setTieApproves`
Altera o campo `tieApproves`: regra do empate escolhida pelo presidente ao salvar o rascunho, enviar ou reenviar a ata: verdadeiro aprova a ata quando as aprovações e as reprovações empatam; falso reprova. Nulo nas atas gravadas antes de 27/11/2026, tratado como falso. Sem nenhuma resposta, a ata é reprovada em qualquer caso. Visibilidade: público.

#### Entrada
- `tieApproves: boolean` (Regra do empate escolhida pelo presidente ao salvar o rascunho, enviar ou reenviar a ata: verdadeiro aprova a ata quando as aprovações e as reprovações empatam; falso reprova. Nulo nas atas gravadas antes de 27/11/2026, tratado como falso. Sem nenhuma resposta, a ata é reprovada em qualquer caso)

#### Retorno
- `void`: sem valor de retorno.

## Tipo interno `MeetingMinutes.MinutesStatus`

Situação da ata: rascunho, em aprovação, aprovada ou reprovada.

**Camada:** API (model). **Arquivo:** [model/MeetingMinutes.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/model/MeetingMinutes.java#L19).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `DRAFT` | `MinutesStatus` | Ata em rascunho, editável pelo presidente. |
| `IN_APPROVAL` | `MinutesStatus` | Ata enviada para decisão dos participantes aptos. |
| `APPROVED` | `MinutesStatus` | Ata encerrada com mais aprovações que reprovações recebidas. |
| `REJECTED` | `MinutesStatus` | Ata encerrada sem superar o número de reprovações recebidas. |

### Métodos ou funções declarados

Sem operações declaradas nesta unidade.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
