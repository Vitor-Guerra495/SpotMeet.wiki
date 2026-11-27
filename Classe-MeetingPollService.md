Regras da votação: abertura só pelo presidente com a reunião em andamento e as opções escolhidas, voto de quem está presente, troca do voto quando permitida, encerramento pelo presidente e montagem da lista conforme o perfil e as opções.

**Camada:** API (service). **Arquivo:** [service/MeetingPollService.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/service/MeetingPollService.java#L35).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `pollRepo` | `MeetingPollRepository` | Dependência `MeetingPollRepository`: Acesso à tabela meeting_polls, inclusive o bloqueio de escrita da votação que serializa os votos, as trocas e o encerramento |
| `voteRepo` | `PollVoteRepository` | Dependência `PollVoteRepository`: Acesso à tabela poll_votes: votos das votações da reunião e voto de uma pessoa numa votação, para conferir o voto anterior e trocá-lo |
| `participantRepo` | `MeetingParticipantRepository` | Dependência `MeetingParticipantRepository`: Acesso à tabela meeting_participants, inclusive o bloqueio de escrita do participante e a contagem de convites sem resposta |
| `access` | `MeetingAccess` | Serviço compartilhado de acesso, autorização e representação de reuniões. |

## Métodos ou funções declarados

### `view`
Monta as votações com visibilidade da contagem, resultado nominal e permissão de voto adequada ao solicitante. Visibilidade: privado.

#### Entrada
- `meeting: Meeting` (reunião cujas votações são devolvidas)
- `viewer: User` (usuário que consulta os dados)
- `now: LocalDateTime` (instante de referência usado no cálculo)

#### Retorno
- `List<PollResponseDTO>`: Lista das votações da reunião por abertura crescente, com voto do observador, elegibilidade e resultados conforme sua permissão; vazia se não houver votações.

### `list`
Confere o acesso à reunião e lista suas votações na ordem de abertura. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `email: String` (e-mail, lido do token da sessão pelo controller, da conta autenticada que faz a operação)

#### Retorno
- `List<PollResponseDTO>`: Lista das votações da reunião adaptadas ao usuário autorizado, incluindo situação de encerramento calculada no momento da consulta.

### `open`
Abre uma votação pelo presidente durante a reunião, validando pergunta e horários, e registra auditoria. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `email: String` (e-mail, lido do token da sessão pelo controller, da conta autenticada que abre a votação e precisa presidir a comissão)
- `dto: PollRequestDTO` (Pergunta (até 150 caracteres), descrição opcional (até 500) e opções de uma nova votação (secreta, troca de voto e resultado parcial), com as validações)

#### Retorno
- `List<PollResponseDTO>`: Lista atualizada de todas as votações da reunião, incluindo a votação recém-criada.

### `vote`
Registra o voto de quem registrou entrada e ainda não registrou saída, com a reunião em andamento e a votação aberta. Troca o voto só quando a votação permite e grava a justificativa só na abstenção da votação que não é secreta. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `pollId: Long` (identificador da votação)
- `email: String` (e-mail, lido do token da sessão pelo controller, da conta autenticada presente na reunião que vota ou troca o voto)
- `dto: PollVoteDTO` (Escolha do voto e justificativa opcional (até 280 caracteres), com as validações)

#### Retorno
- `List<PollResponseDTO>`: Lista atualizada de todas as votações da reunião, com o voto do usuário registrado ou, quando a votação permite a troca, trocado.

### `close`
Encerra a votação pelo presidente e registra quem a encerrou e o resultado. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `pollId: Long` (identificador da votação)
- `email: String` (e-mail, lido do token da sessão pelo controller, da conta autenticada que faz a operação)

#### Retorno
- `List<PollResponseDTO>`: Lista atualizada de todas as votações da reunião, incluindo o resultado da votação encerrada pelo presidente.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
