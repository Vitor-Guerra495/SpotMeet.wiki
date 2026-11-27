Regras da ata: só o presidente escreve, depois do fim da reunião; envio com o texto completo e alguém presente além do presidente; uma resposta por rodada, o presidente incluído; resultado pela maioria de quem respondeu e, no empate, pela regra escolhida no envio; reenvio que guarda a versão reprovada e apaga as respostas; e-mails e auditoria.

**Camada:** API (service). **Arquivo:** [service/MeetingMinutesService.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/service/MeetingMinutesService.java#L37).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `minutesRepo` | `MeetingMinutesRepository` | Dependência `MeetingMinutesRepository`: Acesso à tabela meeting_minutes, inclusive o bloqueio de escrita da ata (findForUpdate) e a leitura das atas de várias reuniões |
| `responseRepo` | `MinutesResponseRepository` | Dependência `MinutesResponseRepository`: Acesso à tabela minutes_responses: respostas da rodada, respostas do usuário, conferência de resposta repetida e exclusão das respostas no reenvio |
| `versionRepo` | `MinutesVersionRepository` | Dependência `MinutesVersionRepository`: Acesso à tabela minutes_versions: versões reprovadas de uma ata, em ordem de número, e quantas já foram guardadas |
| `versionAnswerRepo` | `MinutesVersionAnswerRepository` | Dependência `MinutesVersionAnswerRepository`: Acesso à tabela minutes_version_answers: respostas dadas às versões reprovadas, em ordem de resposta |
| `participantRepo` | `MeetingParticipantRepository` | Dependência `MeetingParticipantRepository`: Acesso à tabela meeting_participants, inclusive o bloqueio de escrita do participante e a contagem de convites sem resposta |
| `emailService` | `EmailService` | Dependência `EmailService`: Prepara os e-mails da conta, da organização, da comissão e das reuniões e agenda a entrega após o commit da transação. |
| `access` | `MeetingAccess` | Serviço compartilhado de acesso, autorização e representação de reuniões. |

## Métodos ou funções declarados

### `requireEnded`
Recusa a operação se a reunião ainda não terminou ou foi cancelada. Visibilidade: privado.

#### Entrada
- `meeting: Meeting` (reunião encerrada cuja ata é consultada ou alterada)
- `now: LocalDateTime` (instante de referência usado no cálculo)

#### Retorno
- `void`: sem valor de retorno.

### `applyText`
Remove espaços das pontas e aplica assuntos, decisões e observações à ata, convertendo textos vazios em null. Visibilidade: privado.

#### Entrada
- `minutes: MeetingMinutes` (ata em edição que recebe os textos)
- `dto: MinutesRequestDTO` (Texto da ata (assuntos, decisões e observações), com os limites de tamanho, e a regra do empate escolhida pelo presidente (tieApproves))

#### Retorno
- `void`: sem valor de retorno.

### `view`
Monta a ata visível ao solicitante com participantes, respostas, permissão de responder, regra do empate e versões reprovadas. Visibilidade: privado.

#### Entrada
- `meeting: Meeting` (reunião encerrada cuja ata é consultada ou alterada)
- `viewer: User` (usuário que consulta os dados)

#### Retorno
- `MinutesResponseDTO`: Representação da ata e das presenças para o observador, com a regra do empate e as versões reprovadas; sem ata cadastrada, devolve o DTO com meetingId e listas de presença, não null. Rascunho e respostas individuais seguem a visibilidade do DTO.

### `presentPeople`
Obtém as contas dos convidados com entrada registrada na reunião. Visibilidade: privado.

#### Entrada
- `meeting: Meeting` (reunião encerrada cuja ata é consultada ou alterada)

#### Retorno
- `List<User>`: Lista de usuários que registraram entrada na reunião, ordenada pelo nome no resultado da consulta; pode ser vazia.

### `get`
Confere o acesso à reunião e devolve a ata conforme a visibilidade do solicitante. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `email: String` (e-mail, lido do token da sessão pelo controller, da conta autenticada que faz a operação)

#### Retorno
- `MinutesResponseDTO`: Representação da ata para o usuário autorizado, incluindo a ausência de ata como DTO com dados de presença.

### `saveDraft`
Permite ao presidente salvar uma ata ainda em rascunho após o término da reunião, com a regra do empate escolhida; rejeita os três textos vazios. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `email: String` (e-mail, lido do token da sessão pelo controller, da conta autenticada que faz a operação)
- `dto: MinutesRequestDTO` (Texto da ata (assuntos, decisões e observações), com os limites de tamanho, e a regra do empate escolhida pelo presidente (tieApproves))

#### Retorno
- `MinutesResponseDTO`: Representação do rascunho salvo, com a regra do empate escolhida, vista pelo presidente.

### `keepRejectedVersion`
Guarda a versão reprovada antes do reenvio: o texto, as datas, a regra do empate, os totais e uma cópia de cada resposta da rodada. Visibilidade: privado.

#### Entrada
- `minutes: MeetingMinutes` (ata reprovada que vai receber o texto corrigido)
- `meeting: Meeting` (reunião encerrada cuja ata é consultada ou alterada)
- `now: LocalDateTime` (instante do reenvio, gravado como data da substituição)

#### Retorno
- `void`: sem valor de retorno.

### `submit`
Envia ou reenvia a ata para aprovação após validar os textos e os presentes; no reenvio, guarda a versão reprovada e limpa as respostas anteriores; grava a regra do empate, registra auditoria e avisa por e-mail os presentes, menos o presidente. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `email: String` (e-mail, lido do token da sessão pelo controller, da conta autenticada que faz a operação)
- `dto: MinutesRequestDTO` (Texto da ata (assuntos, decisões e observações), com os limites de tamanho, e a regra do empate escolhida pelo presidente (tieApproves))

#### Retorno
- `MinutesResponseDTO`: Representação da ata enviada ou reenviada em IN_APPROVAL, com a regra do empate escolhida, a nova rodada de respostas e, no reenvio, a versão reprovada guardada.

### `answer`
Registra uma única aprovação ou reprovação de um presente, o presidente incluído, exigindo motivo na reprovação e ata ainda em aprovação. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `email: String` (e-mail, lido do token da sessão pelo controller, da conta autenticada presente na reunião que aprova ou reprova a ata)
- `dto: MinutesAnswerDTO` (Resposta à ata: aprova ou reprova, com motivo de até 300 caracteres)

#### Retorno
- `MinutesResponseDTO`: Representação da ata para quem respondeu, o presidente incluído, após salvar a aprovação ou a reprovação.

### `close`
Encerra a aprovação pelo presidente; aprova quando as aprovações superam as reprovações recebidas ou, no empate, quando a regra escolhida no envio aprova; sem respostas, reprova. Envia o resultado por e-mail. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `email: String` (e-mail, lido do token da sessão pelo controller, da conta autenticada que faz a operação)

#### Retorno
- `MinutesResponseDTO`: Representação da ata após encerrar a rodada: APPROVED pela maioria ou, no empate, pela regra escolhida no envio; REJECTED caso contrário; com a data de encerramento.

### `resultText`
Monta o resumo das quantidades de aprovações, reprovações e respostas pendentes. Visibilidade: pacote, estático.

#### Entrada
- `approvals: long` (quantidade de aprovações da ata)
- `rejections: long` (quantidade de reprovações da ata)
- `pending: long` (quantidade de participantes aptos que ainda não responderam à ata)

#### Retorno
- `String`: Frase em português com as quantidades de aprovações, reprovações e pessoas sem resposta, com singular/plural ajustado.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
