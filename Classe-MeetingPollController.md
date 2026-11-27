Rotas de consultar, abrir, votar e encerrar as votações da reunião; todas respondem com a lista das votações.

**Camada:** API (controller). **Arquivo:** [controller/MeetingPollController.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/controller/MeetingPollController.java#L19).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `pollService` | `MeetingPollService` | Dependência `MeetingPollService`: Regras da votação: abertura só pelo presidente com a reunião em andamento e as opções escolhidas, voto de quem está presente, troca do voto quando permitida, encerramento pelo presidente e montagem da lista conforme o perfil e as opções |

## Métodos ou funções declarados

### `getEmail`
Obtém o e-mail da identidade autenticada para identificar o executor nas regras do serviço. Visibilidade: privado.

#### Entrada
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `String`: E-mail extraído de Authentication. Sem autenticação ou nome, lança SecurityException; não devolve uma resposta HTTP diretamente.

### `listPolls`
Recebe GET no caminho `/api/meetings/{meetingId}/polls` do controller e encaminha a operação a `pollService.list`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<List<PollResponseDTO>>`: HTTP 200 com lista de PollResponseDTO da reunião, com contagem e votos conforme a visibilidade do solicitante.

### `openPoll`
Recebe POST no caminho `/api/meetings/{meetingId}/polls` do controller e encaminha a operação a `pollService.open`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `dto: PollRequestDTO` (Pergunta (até 150 caracteres), descrição opcional (até 500) e opções de uma nova votação (secreta, troca de voto e resultado parcial), com as validações)
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<List<PollResponseDTO>>`: HTTP 201 com a lista atualizada de PollResponseDTO da reunião, incluindo a votação aberta; o corpo não é apenas a nova votação.

### `vote`
Recebe POST no caminho `/api/meetings/{meetingId}/polls/{pollId}/vote` do controller e encaminha a operação a `pollService.vote`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `pollId: Long` (identificador da votação)
- `dto: PollVoteDTO` (Escolha do voto e justificativa opcional (até 280 caracteres), com as validações)
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<List<PollResponseDTO>>`: HTTP 200 com a lista atualizada de PollResponseDTO da reunião após o voto.

### `closePoll`
Recebe POST no caminho `/api/meetings/{meetingId}/polls/{pollId}/close` do controller e encaminha a operação a `pollService.close`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `pollId: Long` (identificador da votação)
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<List<PollResponseDTO>>`: HTTP 200 com a lista atualizada de PollResponseDTO da reunião após o encerramento.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
