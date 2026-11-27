Regras de agendar (inclusive as séries), editar, encerrar, cancelar e consultar reuniões, escolha dos convidados, e-mails e criação das datas seguintes a cada hora.

**Camada:** API (service). **Arquivo:** [service/MeetingService.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/service/MeetingService.java#L44).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `SERIES_MONTHS` | `int` | Quantidade de meses de ocorrências geradas antecipadamente. |
| `OVERLAP` | `String` | Mensagem de sobreposição entre ocorrências da série. |
| `EMPTY` | `String` | Mensagem para regra de repetição sem ocorrência válida. |
| `DUPLICATE` | `String` | Mensagem da reunião repetida: a comissão já tem uma reunião não cancelada com o mesmo título e horário. |
| `AUDIT_TIME` | `DateTimeFormatter` | Formato dia/mês/ano hora:minuto do término previsto gravado na auditoria do encerramento da reunião. |
| `meetingRepo` | `MeetingRepository` | Dependência `MeetingRepository`: Acesso à tabela meetings |
| `participantRepo` | `MeetingParticipantRepository` | Dependência `MeetingParticipantRepository`: Acesso à tabela meeting_participants, inclusive o bloqueio de escrita do participante e a contagem de convites sem resposta |
| `committeeMemberRepo` | `CommitteeMemberRepository` | Dependência `CommitteeMemberRepository`: Acesso à tabela committee_members: vínculo por usuário e comissão, listagens por status e contagens. |
| `organizationMemberRepo` | `OrganizationMemberRepository` | Dependência `OrganizationMemberRepository`: Acesso à tabela organization_members, para conferir o papel e a participação do usuário na organização. |
| `committeeRepo` | `CommitteeRepository` | Dependência `CommitteeRepository`: Acesso à tabela committees, incluindo existsByNormalizedName (duplicidade sem diferenciar caixa e espaços extras). |
| `seriesRepo` | `MeetingSeriesRepository` | Dependência `MeetingSeriesRepository`: Acesso à tabela meeting_series |
| `fileService` | `MeetingFileService` | Dependência `MeetingFileService`: Conferência do tipo e do tamanho do anexo, gravação, download e limpeza dos arquivos sem uso |
| `emailService` | `EmailService` | Dependência `EmailService`: Prepara os e-mails da conta, da organização, da comissão e das reuniões e agenda a entrega após o commit da transação. |
| `access` | `MeetingAccess` | Serviço compartilhado de acesso, autorização e representação de reuniões. |

## Métodos ou funções declarados

### `range`
Valida o intervalo de início e término, normalizando as reuniões de dia inteiro. Visibilidade: privado.

#### Entrada
- `dto: MeetingRequestDTO` (Dados de agendar e editar reunião, com as validações e o https:// acrescentado ao link)

#### Retorno
- `Range`: Par início/fim recebido; para dia inteiro, início às 00:00 e fim às 23:59:59 das datas informadas.

### `requireFutureStart`
Exige início futuro para reunião comum ou data não anterior a hoje para reunião de dia inteiro. Visibilidade: privado.

#### Entrada
- `dto: MeetingRequestDTO` (Dados de agendar e editar reunião, com as validações e o https:// acrescentado ao link)
- `now: LocalDateTime` (instante de referência usado no cálculo)

#### Retorno
- `void`: sem valor de retorno.

### `activeMembers`
Indexa por usuário os integrantes ativos da comissão. Visibilidade: privado.

#### Entrada
- `committeeId: Long` (identificador da comissão)

#### Retorno
- `Map<Long, User>`: Mapa que associa cada id de integrante ativo da comissão à sua entidade User.

### `resolveInvitees`
Valida os identificadores dos convidados contra os integrantes ativos e inclui o presidente. Visibilidade: privado.

#### Entrada
- `committeeId: Long` (identificador da comissão)
- `president: User` (conta do presidente da comissão)
- `selected: List<Long>` (identificadores escolhidos para convite; null seleciona todos os integrantes ativos da comissão)

#### Retorno
- `Map<Long, User>`: Mapa id → User dos convidados válidos, incluindo o presidente; selected null seleciona todos os integrantes ativos.

### `modality`
Confere os campos obrigatórios de local e link conforme a modalidade. Visibilidade: privado, estático.

#### Entrada
- `dto: MeetingRequestDTO` (Dados de agendar e editar reunião, com as validações e o https:// acrescentado ao link)

#### Retorno
- `MeetingModality`: Modalidade informada; se ausente, HYBRID quando há local e link, ONLINE quando há somente link e IN_PERSON nos demais casos.

### `applyFields`
Copia os campos editáveis do pedido para a reunião, normalizando textos e horários. Visibilidade: privado.

#### Entrada
- `meeting: Meeting` (reunião criada ou editada nesta operação)
- `dto: MeetingRequestDTO` (Dados de agendar e editar reunião, com as validações e o https:// acrescentado ao link)
- `range: Range` (intervalo entre início e término)

#### Retorno
- `void`: sem valor de retorno.

### `invite`
Cria os registros de participação; o presidente entra com convite aceito e os demais ficam pendentes. Visibilidade: privado.

#### Entrada
- `meeting: Meeting` (reunião criada ou editada nesta operação)
- `invitees: Collection<User>` (contas selecionadas como convidadas)
- `accepted: Set<Long>` (indicação de resposta inicial aceita para o participante)
- `now: LocalDateTime` (instante de referência usado no cálculo)

#### Retorno
- `List<MeetingParticipant>`: Lista dos registros de participação criados e salvos para os convidados recebidos, com aceite do presidente quando aplicável.

### `appLink`
Monta o endereço do servidor que abre a reunião no aplicativo. Visibilidade: pacote, estático.

#### Entrada
- `meetingId: Long` (identificador da reunião)

#### Retorno
- `String`: URL absoluta da página que abre a reunião no app; null quando não há uma requisição HTTP corrente.

### `emailInvitations`
Envia o aviso de convocação aos convidados da reunião. Visibilidade: privado.

#### Entrada
- `meeting: Meeting` (reunião criada ou editada nesta operação)
- `guests: Collection<User>` (convidados que receberão o aviso)
- `sender: User` (remetente do e-mail)

#### Retorno
- `void`: sem valor de retorno.

### `createMeeting`
Confere presidente, organização aprovada, horários, reunião repetida (mesmo título, início e término numa reunião não cancelada da comissão), anexo e convidados; cria a reunião ou a série e agenda os e-mails. Visibilidade: público.

#### Entrada
- `committeeId: Long` (identificador da comissão)
- `email: String` (e-mail, lido do token da sessão pelo controller, da conta autenticada que agenda a reunião e precisa presidir a comissão)
- `dto: MeetingRequestDTO` (Dados de agendar e editar reunião, com as validações e o https:// acrescentado ao link)

#### Retorno
- `MeetingResponseDTO`: Detalhe da reunião criada; quando há recorrência, corresponde à primeira reunião criada na série.

### `createSeries`
Grava a regra de repetição e cria as ocorrências da janela inicial. Visibilidade: privado.

#### Entrada
- `committee: Committee` (comissão das reuniões geradas pela série)
- `president: User` (conta do presidente da comissão)
- `dto: MeetingRequestDTO` (Dados de agendar e editar reunião, com as validações e o https:// acrescentado ao link)
- `invitees: Map<Long, User>` (contas selecionadas como convidadas)
- `attachment: MeetingFile` (anexo da pauta)
- `now: LocalDateTime` (instante de referência usado no cálculo)

#### Retorno
- `MeetingResponseDTO`: Detalhe da primeira ocorrência criada para a série, visto pelo presidente.

### `applyRule`
Valida e grava frequência, intervalo, dias selecionados e limite da repetição. Visibilidade: privado.

#### Entrada
- `series: MeetingSeries` (série de repetição da reunião)
- `rule: MeetingRecurrenceDTO` (regra de repetição recebida)
- `firstDay: LocalDate` (primeiro dia considerado)

#### Retorno
- `void`: sem valor de retorno.

### `extend`
Cria as próximas ocorrências da série até o limite da janela, mantendo o término de dia inteiro em 23:59:59. Visibilidade: privado.

#### Entrada
- `series: MeetingSeries` (série de repetição da reunião)
- `now: LocalDateTime` (instante de referência usado no cálculo)
- `strict: boolean` (indicação de rejeitar a regra sem ocorrência válida, em vez de apenas encerrar a expansão)

#### Retorno
- `List<Meeting>`: Lista somente das novas ocorrências criadas na janela processada; pode ser vazia.

### `fromSeries`
Monta uma ocorrência com os dados e horários calculados a partir da série. Visibilidade: privado, estático.

#### Entrada
- `series: MeetingSeries` (série de repetição da reunião)
- `start: LocalDateTime` (início do intervalo)
- `end: LocalDateTime` (fim do intervalo)

#### Retorno
- `Meeting`: Nova entidade Meeting preenchida com os dados da série e os horários recebidos; este método não a salva.

### `seriesInvitees`
Recupera os convidados ainda ativos para as novas ocorrências da série. Visibilidade: privado.

#### Entrada
- `series: MeetingSeries` (série de repetição da reunião)

#### Retorno
- `Map<Long, User>`: Mapa id → User dos convidados da série que continuam ativos, incluindo os presidentes ativos da comissão.

### `presidents`
Identifica as comissões presididas ativamente pela conta solicitante. Visibilidade: privado.

#### Entrada
- `committeeId: Long` (identificador da comissão)

#### Retorno
- `Set<Long>`: Conjunto de ids dos integrantes ativos com papel COMMITTEE_ADMIN na comissão; vazio se não houver.

### `extendSeries`
Amplia as séries abertas, criando as próximas ocorrências e seus convites. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `listCommitteeMeetings`
Confere acesso à comissão e lista suas reuniões, com os dados visíveis ao solicitante. Visibilidade: público.

#### Entrada
- `committeeId: Long` (identificador da comissão)
- `email: String` (e-mail, lido do token da sessão pelo controller, da conta autenticada que faz a operação)

#### Retorno
- `List<MeetingResponseDTO>`: Resumos das reuniões da comissão, do início mais recente para o mais antigo, adaptados ao observador; lista vazia se não houver reuniões.

### `listMyMeetings`
Lista reuniões convidadas, presididas ou visíveis por liderança da organização e monta seus resumos. Visibilidade: público.

#### Entrada
- `email: String` (e-mail, lido do token da sessão pelo controller, da conta autenticada cujas reuniões são listadas)

#### Retorno
- `List<MeetingResponseDTO>`: Resumos sem duplicações dos convites do usuário em comissões nas quais está ativo, das comissões que preside e das comissões de organizações onde é dono, vice ou subdono; ordenados por início decrescente. A liderança da organização dá acesso de leitura, sem conceder o papel de presidente.

### `countPendingInvitations`
Conta convites ainda sem resposta em reuniões que não terminaram nem foram canceladas. Visibilidade: público.

#### Entrada
- `email: String` (e-mail, lido do token da sessão pelo controller, da conta autenticada que faz a operação)

#### Retorno
- `long`: Quantidade de convites PENDING do usuário para reuniões não canceladas e ainda não encerradas em comissões nas quais continua ativo; zero se não houver.

### `getMeeting`
Localiza a reunião e a conta, exige autorização de consulta e monta os detalhes da reunião para esse usuário. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `email: String` (e-mail, lido do token da sessão pelo controller, da conta autenticada que faz a operação)

#### Retorno
- `MeetingResponseDTO`: Detalhe atual da reunião para o usuário autorizado, incluindo participantes e situação da ata.

### `updateMeeting`
Altera a ocorrência pelo presidente, preservando registros de presença e validando convidados, horários e anexo. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `email: String` (e-mail, lido do token da sessão pelo controller, da conta autenticada que faz a operação)
- `dto: MeetingRequestDTO` (Dados de agendar e editar reunião, com as validações e o https:// acrescentado ao link)

#### Retorno
- `MeetingResponseDTO`: Detalhe da reunião depois da atualização e da sincronização dos convidados.

### `syncInvitees`
Acrescenta novos convidados e remove os retirados, recusando a remoção de quem já registrou entrada. Visibilidade: privado.

#### Entrada
- `meeting: Meeting` (reunião criada ou editada nesta operação)
- `invitees: Map<Long, User>` (contas selecionadas como convidadas)

#### Retorno
- `List<User>`: Lista somente dos usuários acrescentados aos convidados; não inclui os que já estavam convidados.

### `emailChanges`
Monta as diferenças entre os dados anteriores e atuais e envia os avisos de alteração. Visibilidade: privado.

#### Entrada
- `meeting: Meeting` (reunião criada ou editada nesta operação)
- `before: MeetingText.Mail` (valor anterior)
- `added: List<User>` (convidados acrescentados durante a edição)
- `president: User` (conta do presidente da comissão)

#### Retorno
- `void`: sem valor de retorno.

### `compare`
Acrescenta uma diferença ao aviso quando o valor exibido mudou. Visibilidade: privado, estático.

#### Entrada
- `changes: List<String[]>` (alterações anteriores e atuais que compõem o aviso)
- `label: String` (rótulo visível)
- `before: String` (valor anterior)
- `after: String` (valor posterior)

#### Retorno
- `void`: sem valor de retorno.

### `endMeeting`
Encerra agora a reunião em andamento (só o presidente): registra a saída de quem ainda está presente, muda o término para o instante atual, invalida a lista de presença e registra MEETING_ENDED na auditoria. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `email: String` (e-mail, lido do token da sessão pelo controller, da conta autenticada que encerra a reunião e precisa presidir a comissão)

#### Retorno
- `MeetingResponseDTO`: Detalhe da reunião encerrada para o presidente, com o término no instante do encerramento e as saídas registradas.

### `cancelMeeting`
Cancela a reunião permitida ao presidente, grava motivo e instante e avisa os convidados. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `email: String` (e-mail, lido do token da sessão pelo controller, da conta autenticada que cancela a reunião e precisa presidir a comissão)

#### Retorno
- `MeetingResponseDTO`: Detalhe da reunião após o cancelamento, com situação CANCELED, data do cancelamento e motivo quando informado.

### `cancelMeeting`
Cancela a reunião permitida ao presidente, grava motivo e instante e avisa os convidados. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `email: String` (e-mail, lido do token da sessão pelo controller, da conta autenticada que cancela a reunião e precisa presidir a comissão)
- `reason: String` (justificativa da decisão)

#### Retorno
- `MeetingResponseDTO`: Detalhe da reunião após o cancelamento, com situação CANCELED, data do cancelamento e motivo quando informado.

## Tipo interno `MeetingService.Range`

Início e término de uma ocorrência da reunião.

**Camada:** API (service). **Arquivo:** [service/MeetingService.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/service/MeetingService.java#L53).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `start` | `LocalDateTime` | Início do intervalo. |
| `end` | `LocalDateTime` | Fim do intervalo. |

### Métodos ou funções declarados

#### `start`
Devolve início do intervalo. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `LocalDateTime`: Início do intervalo.

#### `end`
Devolve fim do intervalo. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `LocalDateTime`: Fim do intervalo.

O Java também fornece o construtor canônico, equals, hashCode e toString do record. A ficha enumera os acessores e as operações próprias, sem repetir os métodos padrão de Object.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
