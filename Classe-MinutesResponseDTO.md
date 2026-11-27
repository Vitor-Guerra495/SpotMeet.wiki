Ata como o aplicativo a exibe: situação, texto (o rascunho só para o presidente), presentes e ausentes, contagem (o presidente incluído), regra do empate, resposta do usuário, versões reprovadas e, para o presidente, a resposta de cada pessoa, também nas versões.

**Camada:** API (dto). **Arquivo:** [dto/MinutesResponseDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/MinutesResponseDTO.java#L23).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `meetingId` | `Long` | Identificador da reunião da ata. |
| `status` | `MinutesStatus` | Situação da ata. |
| `topics` | `String` | Assuntos tratados na ata. |
| `decisions` | `String` | Decisões registradas na ata. |
| `notes` | `String` | Observações adicionais da ata. |
| `writtenByName` | `String` | Nome de conta que redigiu a ata. |
| `updatedAt` | `LocalDateTime` | Instante da última alteração da ata. |
| `submittedAt` | `LocalDateTime` | Instante de envio da ata para aprovação. |
| `closedAt` | `LocalDateTime` | Instante de encerramento da ata. |
| `tieApproves` | `boolean` | Regra do empate da ata: true aprova no empate; false reprova, também nas atas gravadas antes de 27/11/2026, sem a regra. |
| `present` | `List<Person>` | Participantes com entrada registrada. |
| `absent` | `List<Person>` | Participantes sem entrada registrada. |
| `totalApproved` | `int` | Quantidade de respostas favoráveis à aprovação da ata. |
| `totalRejected` | `int` | Quantidade de respostas contrárias à aprovação da ata. |
| `totalPending` | `int` | Quantidade de participantes aptos a responder à ata que ainda não enviaram sua decisão. |
| `viewerPresent` | `boolean` | Indicação de entrada registrada por quem consulta a ata. |
| `canAnswer` | `boolean` | Permissão atual para responder à ata. |
| `myAnswer` | `Answer` | Resposta do usuário atual à ata. |
| `answers` | `List<Answer>` | Respostas de aprovação ou reprovação da ata. |
| `versions` | `List<Version>` | Versões reprovadas da ata, da mais antiga para a mais recente; lista vazia quando a ata nunca foi reenviada. |

## Métodos ou funções declarados

### `MinutesResponseDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `MinutesResponseDTO`: Instância de `MinutesResponseDTO` inicializada com as entradas indicadas nesta linha.

### `from`
Monta o objeto de resposta a partir dos dados recebidos. Visibilidade: público, estático.

#### Entrada
- `meetingId: Long` (Identificador da reunião da ata)
- `minutes: MeetingMinutes` (ata da reunião a converter para a resposta da API; null quando ainda não foi escrita)
- `participants: List<MeetingParticipant>` (participantes da reunião)
- `responses: List<MinutesResponse>` (respostas registradas para a ata)
- `versions: List<MinutesVersion>` (Versão reprovada de uma ata, guardada no reenvio: número, texto, datas do envio, do encerramento e da substituição, regra do empate e totais)
- `versionAnswers: List<MinutesVersionAnswer>` (Resposta dada a uma versão reprovada, copiada da rodada: pessoa, decisão, motivo e data)
- `viewerId: Long` (identificador de quem consulta)
- `president: boolean` (indica se o destinatário é o presidente)

#### Retorno
- `MinutesResponseDTO`: Novo DTO com presentes/ausentes, a regra do empate e as permissões do observador. Sem ata, mantém os dados de presença e situação null; rascunho só revela texto ao presidente. Após envio, inclui totais (o presidente presente também conta), a resposta do observador e as versões reprovadas; a lista individual de respostas, também nas versões, é preenchida somente para o presidente.

### `getMeetingId`
Retorna o campo `meetingId`: identificador da reunião da ata. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador da reunião da ata.

### `getStatus`
Retorna o campo `status`: situação da ata. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `MinutesStatus`: Situação da ata.

### `getTopics`
Retorna o campo `topics`: assuntos tratados na ata. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Assuntos tratados na ata.

### `getDecisions`
Retorna o campo `decisions`: decisões registradas na ata. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Decisões registradas na ata.

### `getNotes`
Retorna o campo `notes`: observações adicionais da ata. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Observações adicionais da ata.

### `getWrittenByName`
Retorna o campo `writtenByName`: nome de conta que redigiu a ata. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Nome de conta que redigiu a ata.

### `getUpdatedAt`
Retorna o campo `updatedAt`: instante da última alteração da ata. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Instante da última alteração da ata.

### `getSubmittedAt`
Retorna o campo `submittedAt`: instante de envio da ata para aprovação. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Instante de envio da ata para aprovação.

### `getClosedAt`
Retorna o campo `closedAt`: instante de encerramento da ata. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Instante de encerramento da ata.

### `isTieApproves`
Retorna o indicador `tieApproves`: regra do empate da ata: true aprova no empate; false reprova, também nas atas gravadas antes de 27/11/2026, sem a regra. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: Regra do empate da ata: true aprova no empate; false reprova, também nas atas gravadas antes de 27/11/2026, sem a regra.

### `getPresent`
Retorna o campo `present`: participantes com entrada registrada. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `List<Person>`: Participantes com entrada registrada.

### `getAbsent`
Retorna o campo `absent`: participantes sem entrada registrada. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `List<Person>`: Participantes sem entrada registrada.

### `getTotalApproved`
Retorna o campo `totalApproved`: quantidade de respostas favoráveis à aprovação da ata. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `int`: Quantidade de respostas favoráveis à aprovação da ata.

### `getTotalRejected`
Retorna o campo `totalRejected`: quantidade de respostas contrárias à aprovação da ata. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `int`: Quantidade de respostas contrárias à aprovação da ata.

### `getTotalPending`
Retorna o campo `totalPending`: quantidade de participantes aptos a responder à ata que ainda não enviaram sua decisão. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `int`: Quantidade de participantes aptos a responder à ata que ainda não enviaram sua decisão.

### `isViewerPresent`
Retorna o indicador `viewerPresent`: indicação de entrada registrada por quem consulta a ata. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: Indicação de entrada registrada por quem consulta a ata.

### `isCanAnswer`
Retorna o indicador `canAnswer`: permissão atual para responder à ata. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: Permissão atual para responder à ata.

### `getMyAnswer`
Retorna o campo `myAnswer`: resposta do usuário atual à ata. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Answer`: Resposta do usuário atual à ata.

### `getAnswers`
Retorna o campo `answers`: respostas de aprovação ou reprovação da ata. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `List<Answer>`: Respostas de aprovação ou reprovação da ata.

### `getVersions`
Retorna o campo `versions`: versões reprovadas da ata, da mais antiga para a mais recente; lista vazia quando a ata nunca foi reenviada. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `List<Version>`: Versões reprovadas da ata, da mais antiga para a mais recente; lista vazia quando a ata nunca foi reenviada.

## Tipo interno `MinutesResponseDTO.Person`

Participante da reunião listado na ata como presente ou ausente.

**Camada:** API (dto). **Arquivo:** [dto/MinutesResponseDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/MinutesResponseDTO.java#L25).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `userId` | `Long` | Identificador da conta do participante. |
| `userName` | `String` | Nome do participante. |

### Métodos ou funções declarados

#### `userId`
Devolve identificador da conta do participante. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `Long`: Identificador da conta do participante.

#### `userName`
Devolve nome do participante. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Nome do participante.

O Java também fornece o construtor canônico, equals, hashCode e toString do record. A ficha enumera os acessores e as operações próprias, sem repetir os métodos padrão de Object.

## Tipo interno `MinutesResponseDTO.Answer`

Resposta de um participante à ata: aprovação ou reprovação, motivo e instante.

**Camada:** API (dto). **Arquivo:** [dto/MinutesResponseDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/MinutesResponseDTO.java#L28).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `userId` | `Long` | Identificador da conta de quem respondeu à ata. |
| `userName` | `String` | Nome de quem respondeu à ata. |
| `approved` | `Boolean` | True para aprovação, false para reprovação e null quando a pessoa ainda não respondeu à ata. |
| `reason` | `String` | Motivo da reprovação dado por quem respondeu à ata; null na aprovação. |
| `respondedAt` | `LocalDateTime` | Instante em que a resposta foi registrada. |

### Métodos ou funções declarados

#### `userId`
Devolve identificador da conta de quem respondeu à ata. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `Long`: Identificador da conta de quem respondeu à ata.

#### `userName`
Devolve nome de quem respondeu à ata. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Nome de quem respondeu à ata.

#### `approved`
Devolve true para aprovação, false para reprovação e null quando a pessoa ainda não respondeu à ata. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `Boolean`: True para aprovação, false para reprovação e null quando a pessoa ainda não respondeu à ata.

#### `reason`
Devolve motivo da reprovação dado por quem respondeu à ata; null na aprovação. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Motivo da reprovação dado por quem respondeu à ata; null na aprovação.

#### `respondedAt`
Devolve instante em que a resposta foi registrada. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `LocalDateTime`: Instante em que a resposta foi registrada.

O Java também fornece o construtor canônico, equals, hashCode e toString do record. A ficha enumera os acessores e as operações próprias, sem repetir os métodos padrão de Object.

## Tipo interno `MinutesResponseDTO.Version`

Versão reprovada da ata, guardada no reenvio: texto, datas, regra do empate, totais e respostas.

**Camada:** API (dto). **Arquivo:** [dto/MinutesResponseDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/MinutesResponseDTO.java#L31).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `number` | `int` | Número da versão reprovada na ata, a partir de 1. |
| `topics` | `String` | Assuntos tratados da versão reprovada. |
| `decisions` | `String` | Decisões tomadas da versão reprovada. |
| `notes` | `String` | Observações da versão reprovada; null quando não havia. |
| `submittedAt` | `LocalDateTime` | Instante em que a versão foi enviada para aprovação. |
| `closedAt` | `LocalDateTime` | Instante em que a aprovação da versão foi encerrada, com a reprovação. |
| `replacedAt` | `LocalDateTime` | Instante em que o presidente reenviou o texto corrigido e a versão foi guardada. |
| `tieApproves` | `boolean` | Regra do empate que valia para a versão: true aprovava no empate; false reprovava. |
| `totalApproved` | `int` | Quantidade de aprovações que a versão recebeu. |
| `totalRejected` | `int` | Quantidade de reprovações que a versão recebeu. |
| `totalPending` | `int` | Quantidade de pessoas presentes, o presidente incluído, que não responderam à versão. |
| `myAnswer` | `Answer` | Resposta de quem consulta à versão; null quando essa pessoa não respondeu. |
| `answers` | `List<Answer>` | Respostas dadas à versão, com nome, decisão, motivo e instante; só para o presidente e null para os demais. |

### Métodos ou funções declarados

#### `number`
Devolve número da versão reprovada na ata, a partir de 1. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `int`: Número da versão reprovada na ata, a partir de 1.

#### `topics`
Devolve assuntos tratados da versão reprovada. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Assuntos tratados da versão reprovada.

#### `decisions`
Devolve decisões tomadas da versão reprovada. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Decisões tomadas da versão reprovada.

#### `notes`
Devolve observações da versão reprovada; null quando não havia. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Observações da versão reprovada; null quando não havia.

#### `submittedAt`
Devolve instante em que a versão foi enviada para aprovação. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `LocalDateTime`: Instante em que a versão foi enviada para aprovação.

#### `closedAt`
Devolve instante em que a aprovação da versão foi encerrada, com a reprovação. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `LocalDateTime`: Instante em que a aprovação da versão foi encerrada, com a reprovação.

#### `replacedAt`
Devolve instante em que o presidente reenviou o texto corrigido e a versão foi guardada. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `LocalDateTime`: Instante em que o presidente reenviou o texto corrigido e a versão foi guardada.

#### `tieApproves`
Devolve regra do empate que valia para a versão: true aprovava no empate; false reprovava. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `boolean`: Regra do empate que valia para a versão: true aprovava no empate; false reprovava.

#### `totalApproved`
Devolve quantidade de aprovações que a versão recebeu. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `int`: Quantidade de aprovações que a versão recebeu.

#### `totalRejected`
Devolve quantidade de reprovações que a versão recebeu. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `int`: Quantidade de reprovações que a versão recebeu.

#### `totalPending`
Devolve quantidade de pessoas presentes, o presidente incluído, que não responderam à versão. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `int`: Quantidade de pessoas presentes, o presidente incluído, que não responderam à versão.

#### `myAnswer`
Devolve resposta de quem consulta à versão; null quando essa pessoa não respondeu. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `Answer`: Resposta de quem consulta à versão; null quando essa pessoa não respondeu.

#### `answers`
Devolve respostas dadas à versão, com nome, decisão, motivo e instante; só para o presidente e null para os demais. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `List<Answer>`: Respostas dadas à versão, com nome, decisão, motivo e instante; só para o presidente e null para os demais.

O Java também fornece o construtor canônico, equals, hashCode e toString do record. A ficha enumera os acessores e as operações próprias, sem repetir os métodos padrão de Object.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
