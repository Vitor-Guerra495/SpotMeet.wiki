Rotas de consultar a ata, salvar o rascunho, enviar ou reenviar, responder e encerrar a aprovação.

**Camada:** API (controller). **Arquivo:** [controller/MeetingMinutesController.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/controller/MeetingMinutesController.java#L16).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `minutesService` | `MeetingMinutesService` | Dependência `MeetingMinutesService`: Regras da ata: só o presidente escreve, depois do fim da reunião; envio com o texto completo e alguém presente além do presidente; uma resposta por rodada, o presidente incluído; resultado pela maioria de quem respondeu e, no empate, pela regra escolhida no envio; reenvio que guarda a versão reprovada e apaga as respostas; e-mails e auditoria |

## Métodos ou funções declarados

### `getEmail`
Obtém o e-mail da identidade autenticada para identificar o executor nas regras do serviço. Visibilidade: privado.

#### Entrada
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `String`: E-mail extraído de Authentication. Sem autenticação ou nome, lança SecurityException; não devolve uma resposta HTTP diretamente.

### `getMinutes`
Recebe GET no caminho `/api/meetings/{meetingId}/minutes` do controller e encaminha a operação a `minutesService.get`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<MinutesResponseDTO>`: HTTP 200 com MinutesResponseDTO contendo a representação visível da ata, inclusive quando ainda não existe, respeitando a visibilidade do solicitante.

### `saveDraft`
Recebe PUT no caminho `/api/meetings/{meetingId}/minutes` do controller e encaminha a operação a `minutesService.saveDraft`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `dto: MinutesRequestDTO` (Texto da ata (assuntos, decisões e observações), com os limites de tamanho, e a regra do empate escolhida pelo presidente (tieApproves))
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<MinutesResponseDTO>`: HTTP 200 com MinutesResponseDTO contendo o rascunho salvo, respeitando a visibilidade do solicitante.

### `submit`
Recebe POST no caminho `/api/meetings/{meetingId}/minutes/submit` do controller e encaminha a operação a `minutesService.submit`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `dto: MinutesRequestDTO` (Texto da ata (assuntos, decisões e observações), com os limites de tamanho, e a regra do empate escolhida pelo presidente (tieApproves))
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<MinutesResponseDTO>`: HTTP 200 com MinutesResponseDTO contendo a ata enviada ou reenviada para aprovação, respeitando a visibilidade do solicitante.

### `answer`
Recebe POST no caminho `/api/meetings/{meetingId}/minutes/answer` do controller e encaminha a operação a `minutesService.answer`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `dto: MinutesAnswerDTO` (Resposta à ata: aprova ou reprova, com motivo de até 300 caracteres)
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<MinutesResponseDTO>`: HTTP 200 com MinutesResponseDTO contendo a ata após a resposta registrada, respeitando a visibilidade do solicitante.

### `close`
Recebe POST no caminho `/api/meetings/{meetingId}/minutes/close` do controller e encaminha a operação a `minutesService.close`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<MinutesResponseDTO>`: HTTP 200 com MinutesResponseDTO contendo a ata com aprovação encerrada, respeitando a visibilidade do solicitante.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
