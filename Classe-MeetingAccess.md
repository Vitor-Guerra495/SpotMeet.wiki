Componente compartilhado: busca de usuário, comissão e reunião, verificação de papel (visualizador, integrante ativo, presidente), registro das saídas de quem ainda está presente, auditoria e invalidação da lista.

**Camada:** API (service). **Arquivo:** [service/MeetingAccess.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/service/MeetingAccess.java#L28).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `meetingRepo` | `MeetingRepository` | Dependência `MeetingRepository`: Acesso à tabela meetings |
| `participantRepo` | `MeetingParticipantRepository` | Dependência `MeetingParticipantRepository`: Acesso à tabela meeting_participants, inclusive o bloqueio de escrita do participante e a contagem de convites sem resposta |
| `committeeRepo` | `CommitteeRepository` | Dependência `CommitteeRepository`: Acesso à tabela committees, incluindo existsByNormalizedName (duplicidade sem diferenciar caixa e espaços extras). |
| `committeeMemberRepo` | `CommitteeMemberRepository` | Dependência `CommitteeMemberRepository`: Acesso à tabela committee_members: vínculo por usuário e comissão, listagens por status e contagens. |
| `userRepo` | `UserRepository` | Dependência `UserRepository`: Acesso à tabela users (findByEmail e findByEmailForUpdate, com bloqueio de linha; findInviteCandidates, que busca pessoas para o convite por parte do nome ou do e-mail). |
| `auditLogRepo` | `AuditLogRepository` | Dependência `AuditLogRepository`: Acesso à tabela audit_logs (save, count, findTop100ByOrderByCreatedAtDesc, deleteAllExceptAdminLogs). |
| `committeeService` | `CommitteeService` | Dependência `CommitteeService`: Regras de comissão: autorização do líder (requireOrganizationLeader), validação e unicidade do nome, estados do vínculo (convite, solicitação, ativo, recusado), contadores e auditoria. |
| `minutesRepo` | `MeetingMinutesRepository` | Dependência `MeetingMinutesRepository`: Acesso à tabela meeting_minutes, inclusive o bloqueio de escrita da ata (findForUpdate) e a leitura das atas de várias reuniões |
| `responseRepo` | `MinutesResponseRepository` | Dependência `MinutesResponseRepository`: Acesso à tabela minutes_responses: respostas da rodada, respostas do usuário, conferência de resposta repetida e exclusão das respostas no reenvio |

## Métodos ou funções declarados

### `findUser`
Localiza a conta pelo e-mail autenticado ou recusa o acesso. Visibilidade: público.

#### Entrada
- `email: String` (e-mail da conta a localizar, quase sempre o da conta autenticada)

#### Retorno
- `User`: Conta correspondente ao e-mail; lança exceção se não for encontrada.

### `findCommittee`
Obtém a comissão pelo identificador ou informa que não existe. Visibilidade: público.

#### Entrada
- `committeeId: Long` (identificador da comissão)

#### Retorno
- `Committee`: Comissão do identificador informado; lança exceção se não existir.

### `findMeeting`
Obtém a reunião pelo identificador ou informa que não existe. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)

#### Retorno
- `Meeting`: Reunião do identificador informado; lança exceção se não existir.

### `activeMembership`
Consulta o vínculo ativo da conta com a comissão. Visibilidade: público.

#### Entrada
- `user: User` (conta autenticada cuja permissão é conferida)
- `committee: Committee` (comissão da reunião consultada)

#### Retorno
- `Optional<CommitteeMember>`: Optional com o vínculo do usuário somente quando está ACTIVE; vazio se não existir ou não estiver ativo.

### `isOrganizationLeader`
Verifica se a conta é dona ou vice-líder da organização. Visibilidade: privado.

#### Entrada
- `user: User` (conta autenticada cuja permissão é conferida)
- `committee: Committee` (comissão da reunião consultada)

#### Retorno
- `boolean`: True se a validação de liderança da organização permitir a operação; false se ela lançar SecurityException.

### `canView`
Diz se a conta pode ver as reuniões da comissão: integrante ativo da comissão ou líder (dono, vice-líder ou subdono) da organização. Visibilidade: público.

#### Entrada
- `user: User` (conta autenticada cuja permissão é conferida)
- `committee: Committee` (comissão da reunião consultada)

#### Retorno
- `boolean`: True para integrante ativo da comissão ou líder da organização; false caso contrário.

### `requireViewer`
Exige vínculo ativo com a comissão ou autorização de liderança da organização para consultar a reunião. Visibilidade: público.

#### Entrada
- `user: User` (conta autenticada cuja permissão é conferida)
- `committee: Committee` (comissão da reunião consultada)

#### Retorno
- `void`: sem valor de retorno.

### `requireActiveMember`
Exige vínculo ativo do usuário com a comissão. Visibilidade: público.

#### Entrada
- `user: User` (conta autenticada cuja permissão é conferida)
- `committee: Committee` (comissão da reunião consultada)

#### Retorno
- `void`: sem valor de retorno.

### `president`
Obtém o presidente ativo da comissão, se houver. Visibilidade: público.

#### Entrada
- `committee: Committee` (comissão cujo presidente ativo é procurado)

#### Retorno
- `Optional<User>`: Optional com o primeiro usuário de vínculo ACTIVE e papel COMMITTEE_ADMIN encontrado na comissão; vazio se não houver.

### `isPresident`
Verifica se a conta possui vínculo ativo de presidente na comissão. Visibilidade: público.

#### Entrada
- `user: User` (conta autenticada cuja permissão é conferida)
- `committee: Committee` (comissão da reunião consultada)

#### Retorno
- `boolean`: True quando o usuário tem vínculo ativo com papel COMMITTEE_ADMIN nessa comissão; false caso contrário.

### `requirePresident`
Recusa a operação quando a conta não é presidente ativo da comissão. Visibilidade: público.

#### Entrada
- `user: User` (conta autenticada cuja permissão é conferida)
- `committee: Committee` (comissão da reunião consultada)

#### Retorno
- `void`: sem valor de retorno.

### `clean`
Remove espaços das pontas e transforma texto vazio em null. Visibilidade: público.

#### Entrada
- `value: String` (campo textual opcional da reunião, normalizado para null se ficar vazio)

#### Retorno
- `String`: Texto sem espaços nas extremidades; null se a entrada for null ou ficar vazia.

### `audit`
Registra a ação no log de auditoria. Visibilidade: público.

#### Entrada
- `user: User` (conta autenticada que executou a ação registrada)
- `action: String` (ação solicitada ou registrada na auditoria)
- `meeting: Meeting` (reunião em que a ação foi feita)
- `extra: String` (informação adicional ou ação extra da confirmação)

#### Retorno
- `void`: sem valor de retorno.

### `detail`
Monta o detalhe autorizado da reunião, incluindo participantes, recusas e situação da ata. Visibilidade: público.

#### Entrada
- `meeting: Meeting` (reunião a devolver ao aplicativo)
- `viewer: User` (conta autenticada que consulta a reunião; decide a resposta e as informações da pessoa)
- `now: LocalDateTime` (instante de referência usado no cálculo)

#### Retorno
- `MeetingResponseDTO`: Detalhe da reunião para o observador, com participantes, situação da ata e indicação de resposta pendente.

### `summaries`
Monta os resumos das reuniões com consultas agrupadas de participantes e atas. Visibilidade: público.

#### Entrada
- `meetings: List<Meeting>` (reuniões consultadas)
- `viewer: User` (usuário que consulta os dados)
- `now: LocalDateTime` (instante de referência usado no cálculo)

#### Retorno
- `List<MeetingResponseDTO>`: Lista de resumos das reuniões recebidas, adaptados ao observador, sem a lista completa de participantes; vazia para entrada vazia.

### `summarize`
Combina reunião, participantes, atas e respostas nos dados visíveis ao usuário. Visibilidade: privado.

#### Entrada
- `meetings: List<Meeting>` (reuniões consultadas)
- `viewer: User` (usuário que consulta os dados)
- `now: LocalDateTime` (instante de referência usado no cálculo)
- `includeParticipants: boolean` (indicação de inclusão dos participantes no detalhe)

#### Retorno
- `List<MeetingResponseDTO>`: Lista de reuniões com contagens, resposta do observador e situação da ata; includeParticipants controla a inclusão dos participantes. A entrada vazia produz lista vazia.

### `closeOpenExits`
Registra a saída, no instante informado e em nome do presidente, de quem entrou e ainda não saiu, e invalida a lista de presença se alguém saiu. Visibilidade: público.

#### Entrada
- `meeting: Meeting` (reunião em andamento, na saída de todos (RF32) ou no encerramento (RF49))
- `president: User` (presidente que registra a saída de todos ou encerra a reunião, gravado como quem registrou as saídas)
- `now: LocalDateTime` (horário registrado nas saídas de quem ainda está presente)

#### Retorno
- `int`: Quantidade de saídas registradas; zero quando ninguém estava presente.

### `invalidateList`
Limpa os carimbos de geração da lista quando a presença muda. Visibilidade: público.

#### Entrada
- `meeting: Meeting` (reunião cuja lista de presença ficou desatualizada)

#### Retorno
- `void`: sem valor de retorno.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
