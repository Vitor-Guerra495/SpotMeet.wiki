Rotas de agendar, editar, encerrar, cancelar e consultar reuniões e de contar os convites sem resposta.

**Camada:** API (controller). **Arquivo:** [controller/MeetingController.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/controller/MeetingController.java#L21).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `meetingService` | `MeetingService` | Dependência `MeetingService`: Regras de agendar (inclusive as séries), editar, encerrar, cancelar e consultar reuniões, escolha dos convidados, e-mails e criação das datas seguintes a cada hora |

## Métodos ou funções declarados

### `getEmail`
Obtém o e-mail da identidade autenticada para identificar o executor nas regras do serviço. Visibilidade: privado.

#### Entrada
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `String`: E-mail extraído de Authentication. Sem autenticação ou nome, lança SecurityException; não devolve uma resposta HTTP diretamente.

### `createMeeting`
Recebe POST no caminho `/api/committees/{committeeId}/meetings` do controller e encaminha a operação a `meetingService.createMeeting`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `committeeId: Long` (identificador da comissão)
- `dto: MeetingRequestDTO` (Dados de agendar e editar reunião, com as validações e o https:// acrescentado ao link)
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<MeetingResponseDTO>`: HTTP 201 com MeetingResponseDTO da reunião criada, ou da primeira ocorrência quando o pedido cria uma série.

### `listCommitteeMeetings`
Recebe GET no caminho `/api/committees/{committeeId}/meetings` do controller e encaminha a operação a `meetingService.listCommitteeMeetings`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `committeeId: Long` (identificador da comissão)
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<List<MeetingResponseDTO>>`: HTTP 200 com lista de MeetingResponseDTO das reuniões da comissão visíveis ao solicitante.

### `listMyMeetings`
Recebe GET no caminho `/api/meetings/mine` do controller e encaminha a operação a `meetingService.listMyMeetings`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<List<MeetingResponseDTO>>`: HTTP 200 com lista de MeetingResponseDTO das reuniões acessíveis ao solicitante.

### `countPendingInvitations`
Recebe GET no caminho `/api/meetings/invitations/pending` do controller e encaminha a operação a `meetingService.countPendingInvitations`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<Map<String, Long>>`: HTTP 200 com JSON count contendo a quantidade de convites ainda sem resposta em reuniões não terminadas nem canceladas.

### `getMeeting`
Recebe GET no caminho `/api/meetings/{meetingId}` do controller e encaminha a operação a `meetingService.getMeeting`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<MeetingResponseDTO>`: HTTP 200 com MeetingResponseDTO detalhado, incluindo participantes e dados visíveis ao solicitante.

### `updateMeeting`
Recebe PUT no caminho `/api/meetings/{meetingId}` do controller e encaminha a operação a `meetingService.updateMeeting`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `dto: MeetingRequestDTO` (Dados de agendar e editar reunião, com as validações e o https:// acrescentado ao link)
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<MeetingResponseDTO>`: HTTP 200 com MeetingResponseDTO da ocorrência atualizada.

### `endMeeting`
Recebe POST no caminho `/api/meetings/{meetingId}/end` do controller e encaminha a operação a `meetingService.endMeeting`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<MeetingResponseDTO>`: HTTP 200 com MeetingResponseDTO da reunião encerrada, com o novo término e as saídas registradas.

### `cancelMeeting`
Recebe POST no caminho `/api/meetings/{meetingId}/cancel` do controller e encaminha a operação a `meetingService.cancelMeeting`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `body: MeetingCancelDTO` (corpo enviado na requisição)
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<MeetingResponseDTO>`: HTTP 200 com MeetingResponseDTO da reunião cancelada.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
