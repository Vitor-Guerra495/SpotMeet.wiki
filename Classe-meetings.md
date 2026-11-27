Tipos, rótulos, datas em português, texto da frequência, validação de link e leitura das respostas da API.

**Camada:** Aplicativo (utilitário). **Arquivo:** [utils/meetings.ts](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/utils/meetings.ts#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `PRIORITY_LABELS` | `Record<MeetingPriority, string>` | Nomes em português das prioridades de reunião. |
| `MODALITY_LABELS` | `Record<MeetingModality, string>` | Nomes em português das modalidades de reunião. |
| `STATUS_LABELS` | `Record<MeetingStatus, string>` | Nomes em português das situações das reuniões. |
| `RESPONSE_LABELS` | `Record<InvitationResponse, string>` | Nomes em português das respostas aos convites. |
| `SITUATION_LABELS` | `Record<AttendanceSituation, string>` | Nomes apresentados para as situações da presença. |
| `MAX_ATTACHMENT_BYTES` | `number` | Limite de tamanho do anexo da pauta em bytes. |

## Métodos ou funções declarados

### `entryAllMessage`
Monta a confirmação de "Entrada de todos que aceitaram": quantas pessoas que aceitaram ainda não entraram e quantas ficam de fora, as que não responderam ao convite e as que recusaram. Visibilidade: público.

#### Entrada
- `meeting: Meeting` (reunião em andamento aberta no detalhe, com os participantes, as respostas ao convite e as entradas)

#### Retorno
- `string`: Texto da confirmação, por exemplo "Registrar agora a entrada de 2 pessoas que aceitaram o convite e ainda não entraram? Ficam de fora 1 pessoa que não respondeu ao convite: se estiverem na reunião, registre a entrada na lista de convidados, uma por uma."; começa por "Todos que aceitaram o convite já têm a entrada registrada." quando não há ninguém para registrar.

### `count`
Confere se o valor é uma contagem numérica válida. Visibilidade: privado.

#### Entrada
- `response: InvitationResponse` (Resposta ao convite)

#### Retorno
- `number`: Valor numérico calculado: Confere se o valor é uma contagem numérica válida.

### `people`
Executa a etapa `people` da responsabilidade desta unidade. Visibilidade: privado.

#### Entrada
- `n: number` (Campo `n` desta unidade; a finalidade geral consta na descrição da classe)

#### Retorno
- `string`: Texto obtido na operação: Executa a etapa `people` da responsabilidade desta unidade.

### `pad`
Completa números de data e hora com zero à esquerda. Visibilidade: módulo.

#### Entrada
- `value: number` (número a apresentar com pelo menos dois caracteres)

#### Retorno
- `string`: Texto do número com pelo menos dois caracteres, completado com zero à esquerda.

### `capitalize`
Coloca a inicial do texto em maiúscula para apresentação. Visibilidade: público.

#### Entrada
- `text: string` (texto formatado da reunião cuja inicial será convertida para maiúscula)

#### Retorno
- `string`: Texto recebido com o primeiro caractere em maiúscula e o restante preservado.

### `parseLocal`
Interpreta a data e hora ISO como horário local, sem aplicar conversão UTC. Visibilidade: público.

#### Entrada
- `value: string` (data ou data e hora locais no padrão YYYY-MM-DD ou YYYY-MM-DDTHH:mm:ss)

#### Retorno
- `Date`: Date com os componentes locais recebidos, sem deslocamento de fuso; data inválida quando o padrão não corresponde.

### `toLocalIso`
Serializa data e hora no formato ISO local usado pela API. Visibilidade: público.

#### Entrada
- `date: Date` (data de referência)

#### Retorno
- `string`: Data e hora locais no formato YYYY-MM-DDTHH:mm:00, sem indicador de fuso.

### `toLocalDate`
Serializa somente a data de calendário no formato usado pela API. Visibilidade: público.

#### Entrada
- `date: Date` (data de referência)

#### Retorno
- `string`: Data local no formato YYYY-MM-DD.

### `sameDay`
Compara somente ano, mês e dia das duas datas. Visibilidade: público.

#### Entrada
- `a: Date` (primeiro valor comparado)
- `b: Date` (segundo valor comparado)

#### Retorno
- `boolean`: True se ano, mês e dia coincidem; os horários não participam da comparação.

### `weekdayName`
Obtém o nome em português do dia da semana. Visibilidade: público.

#### Entrada
- `date: Date` (data de referência)

#### Retorno
- `string`: Nome do dia da semana em português e em minúsculas.

### `formatDay`
Formata a data de calendário para apresentação. Visibilidade: público.

#### Entrada
- `date: Date` (data de referência)

#### Retorno
- `string`: Dia da semana, dia e mês por extenso; inclui o ano somente quando difere do ano atual.

### `formatMonthDay`
Formata mês e dia de forma abreviada. Visibilidade: público.

#### Entrada
- `date: Date` (data de referência)

#### Retorno
- `string`: Dia e mês por extenso, como 15 de dezembro.

### `formatClock`
Formata as horas e minutos do horário local. Visibilidade: público.

#### Entrada
- `date: Date` (data de referência)

#### Retorno
- `string`: Horário local no formato HH:mm.

### `dateBlock`
Monta o bloco visual de dia e mês usado no cartão da reunião. Visibilidade: público.

#### Entrada
- `value: string` (data e hora locais da reunião recebidas do servidor)

#### Retorno
- `{ weekday: string; day: string; month: string; }`: Objeto com weekday e month abreviados em maiúsculas e day com dois dígitos, usado no cartão da reunião.

### `meetingDates`
Monta a descrição das datas inicial e final da reunião. Visibilidade: público.

#### Entrada
- `meeting: Pick<Meeting, 'startsAt' | 'endsAt'>` (reunião cujo início e término são formatados)

#### Retorno
- `string`: Data inicial por extenso; acrescenta a final quando a reunião atravessa dias.

### `meetingTimes`
Monta a descrição do horário ou indica reunião de dia inteiro. Visibilidade: público.

#### Entrada
- `meeting: Pick<Meeting, 'startsAt' | 'endsAt' | 'allDay'>` (reunião cujo início e término são formatados)

#### Retorno
- `string`: Horário inicial e final, Dia inteiro quando aplicável, e datas curtas quando os dias diferem.

### `short`
Produz uma representação abreviada da informação de data. Visibilidade: privado.

#### Entrada
- `date: Date` (data de referência)

#### Retorno
- `string`: Dia e mês locais no formato DD/MM, para o intervalo de horários de uma reunião com mais de um dia.

### `formatDateTime`
Formata a data e hora local em português. Visibilidade: público.

#### Entrada
- `value: string | null` (data e hora locais no padrão enviado pela API, ou null)

#### Retorno
- `string`: Data e hora no formato DD/MM/YYYY HH:mm, ou texto vazio quando não correspondem ao padrão recebido do servidor.

### `formatTime`
Formata o horário local em horas e minutos. Visibilidade: público.

#### Entrada
- `value: string | null` (data e hora contendo o horário a extrair, ou null)

#### Retorno
- `string`: Hora no formato HH:mm, ou o marcador visual de horário indisponível quando não há correspondência.

### `formatSize`
Converte o tamanho em bytes para uma unidade legível. Visibilidade: público.

#### Entrada
- `bytes: number` (tamanho ou conteúdo em bytes)

#### Retorno
- `string`: Tamanho em KB inteiros, com mínimo de 1 KB, ou em MB com uma casa decimal e vírgula.

### `validateLink`
Valida o formato do link online antes do envio do formulário. Visibilidade: público.

#### Entrada
- `value: string` (endereço digitado no campo de link da reunião, podendo estar vazio)

#### Retorno
- `true | string`: True para texto vazio ou endereço aceito com até 300 caracteres; mensagem de validação em português para os demais casos.

### `isOpenableLink`
Confere se o endereço pode ser aberto como link permitido. Visibilidade: público.

#### Entrada
- `value: string | null` (endereço da reunião a verificar antes de oferecer a ação de abertura)

#### Retorno
- `value is string`: True para texto não vazio iniciado por HTTP ou HTTPS e sem espaços; false para os demais valores.

### `displayLink`
Prepara o endereço para exibição sem alterar o destino usado na abertura. Visibilidade: público.

#### Entrada
- `value: string` (URL da reunião que será exibida sem protocolo e sem o prefixo www)

#### Retorno
- `string`: Endereço sem o protocolo HTTP/HTTPS e sem o prefixo www., usado somente para exibição.

### `formatDuration`
Converte a duração em minutos para texto de horas e minutos. Visibilidade: público.

#### Entrada
- `minutes: number | null` (duração em minutos; null indica duração indisponível)

#### Retorno
- `string`: Duração em minutos ou horas e minutos; texto vazio se a duração for null.

### `male`
Seleciona a concordância masculina na descrição da repetição. Visibilidade: módulo.

#### Entrada
- `weekday: number` (dia da semana JavaScript, de 0 (domingo) a 6 (sábado))

#### Retorno
- `boolean`: True para domingo (0) ou sábado (6), cujos nomes recebem ordinal masculino; false para os outros dias.

### `isoToJs`
Converte o dia da semana ISO para o índice usado pelo Date do JavaScript. Visibilidade: módulo.

#### Entrada
- `iso: number` (número do dia da semana na convenção ISO, de 1 (segunda) a 7 (domingo))

#### Retorno
- `number`: Dia da semana na convenção JavaScript: domingo vira 0 e os demais números são mantidos.

### `nthWeekday`
Descreve a posição do dia da semana no mês. Visibilidade: módulo.

#### Entrada
- `anchor: Date` (data de referência para determinar o ordinal do dia da semana no mês)

#### Retorno
- `string`: Ordinal e nome do dia da semana da data, com gênero correspondente e limite em última/último.

### `joinNames`
Une os nomes selecionados com vírgula e conjunção final. Visibilidade: módulo.

#### Entrada
- `names: string[]` (nomes que compõem o texto exibido)

#### Retorno
- `string`: Nomes separados por vírgula e pela conjunção e antes do último nome.

### `recurrenceText`
Monta o resumo legível da regra de repetição da reunião. Visibilidade: público.

#### Entrada
- `rule: Recurrence` (regra de repetição recebida)
- `anchor: Date` (elemento usado como referência de posicionamento)

#### Retorno
- `string`: Descrição da frequência e do intervalo em português, com data limite ou quantidade de ocorrências quando informadas.

### `record`
Confere se o valor recebido é um objeto não nulo e não é uma lista. Visibilidade: módulo.

#### Entrada
- `value: unknown` (valor ainda sem tipo confiável, que será validado ou normalizado segundo o contrato de saída desta função)

#### Retorno
- `value is Record<string, unknown>`: True quando o valor é um objeto não nulo e não é vetor; false caso contrário.

### `positive`
Confere se o valor recebido é um identificador inteiro positivo. Visibilidade: módulo.

#### Entrada
- `value: unknown` (valor ainda sem tipo confiável, que será validado ou normalizado segundo o contrato de saída desta função)

#### Retorno
- `boolean`: True quando o valor é um número inteiro seguro maior que zero; false caso contrário.

### `text`
Confere se o valor recebido contém texto. Visibilidade: módulo.

#### Entrada
- `value: unknown` (valor ainda sem tipo confiável, que será validado ou normalizado segundo o contrato de saída desta função)

#### Retorno
- `boolean`: True quando o valor recebido é uma string, incluindo texto vazio.

### `maybeText`
Confere um campo textual opcional da resposta. Visibilidade: módulo.

#### Entrada
- `value: unknown` (valor ainda sem tipo confiável, que será validado ou normalizado segundo o contrato de saída desta função)

#### Retorno
- `boolean`: True para string, null ou undefined; false para valores de outros tipos.

### `validParticipant`
Valida identificadores, resposta e campos de presença recebidos para um participante. Visibilidade: módulo.

#### Entrada
- `value: unknown` (item de participação recebido da API a conferir antes de ler seus campos)

#### Retorno
- `boolean`: True quando identificador, nome, resposta e campos opcionais do participante possuem os tipos conferidos pela função.

### `validMeeting`
Valida os campos obrigatórios e estados da representação de reunião recebida da API. Visibilidade: módulo.

#### Entrada
- `value: unknown` (item de reunião recebido da API a conferir antes de usá-lo na tela)

#### Retorno
- `value is Meeting`: True quando os campos obrigatórios e opcionais conferidos satisfazem a estrutura esperada de uma reunião.

### `readRecurrence`
Valida e converte a regra de repetição recebida da API. Visibilidade: módulo.

#### Entrada
- `value: unknown` (regra de repetição recebida junto com a reunião)

#### Retorno
- `Recurrence | null`: Regra de repetição validada, ou null quando não há uma regra aproveitável na resposta.

### `readAttachment`
Valida a representação do anexo da pauta. Visibilidade: módulo.

#### Entrada
- `value: unknown` (representação opcional do anexo de pauta recebida da API)

#### Retorno
- `MeetingAttachment | null`: Identificador, nome, formato e tamanho do anexo validados, ou null quando a representação é inválida/ausente.

### `readMeeting`
Valida e converte uma reunião recebida da API. Visibilidade: público.

#### Entrada
- `data: unknown` (corpo da resposta de uma reunião, com seus detalhes e informações do usuário atual)

#### Retorno
- `Meeting`: Dados da reunião recebidos da API: identificação, agenda, horários, situação, anexo, repetição e informações de participação do usuário.

### `readMeetings`
Valida e converte a lista de reuniões recebida da API. Visibilidade: público.

#### Entrada
- `data: unknown` (corpo da resposta da listagem de reuniões)

#### Retorno
- `Meeting[]`: Coleção dos resultados da consulta. Dados da reunião recebidos da API: identificação, agenda, horários, situação, anexo, repetição e informações de participação do usuário.

### `readAttachmentResponse`
Valida os dados retornados após o envio de um anexo. Visibilidade: público.

#### Entrada
- `data: unknown` (corpo devolvido pela API após enviar o arquivo de pauta)

#### Retorno
- `MeetingAttachment`: Anexo validado retornado pelo upload; lança erro se não houver uma representação válida.

### `readPresided`
Valida a lista de comissões presididas pelo usuário. Visibilidade: público.

#### Entrada
- `data: unknown` (corpo da resposta com comissões presididas pelo usuário)

#### Retorno
- `PresidedCommittee[]`: Lista validada com identificador/nome das comissões presididas e identificador da organização.

### `readCommitteeMembers`
Valida a lista de integrantes ativos da comissão. Visibilidade: público.

#### Entrada
- `data: unknown` (corpo da resposta com integrantes disponíveis para convite à reunião)

#### Retorno
- `CommitteeMemberRow[]`: Lista validada com identificador/nome dos integrantes e papel na comissão.

### `readAttendanceList`
Valida os participantes e totais da lista de presença recebida. Visibilidade: público.

#### Entrada
- `data: unknown` (corpo da resposta com a lista de presença de uma reunião)

#### Retorno
- `AttendanceList`: Lista validada com reunião, geração, contadores de presença e registros individuais dos convidados.

### `errorText`
Extrai uma mensagem legível da resposta de falha, usando a mensagem alternativa quando necessário. Visibilidade: público.

#### Entrada
- `status: number` (código de situação HTTP da resposta)
- `body: string` (corpo enviado na requisição)
- `fallback: string` (valor usado quando a entrada não é válida)

#### Retorno
- `string`: Mensagem extraída da falha HTTP quando apropriada, ou mensagem alternativa para corpo vazio, inválido ou erro interno.

## Tipo TypeScript `MeetingStatus`

`MeetingStatus = 'SCHEDULED' | 'IN_PROGRESS' | 'ENDED' | 'CANCELED'`

## Tipo TypeScript `MeetingPriority`

`MeetingPriority = 'LOW' | 'MEDIUM' | 'HIGH'`

## Tipo TypeScript `MeetingModality`

`MeetingModality = 'IN_PERSON' | 'ONLINE' | 'HYBRID'`

## Tipo TypeScript `InvitationResponse`

`InvitationResponse = 'PENDING' | 'ACCEPTED' | 'DECLINED'`

## Tipo TypeScript `AttendanceSituation`

`AttendanceSituation = 'PRESENT' | 'EXIT_NOT_RECORDED' | 'ABSENT'`

## Tipo TypeScript `Frequency`

`Frequency = 'DAILY' | 'WEEKLY' | 'MONTHLY' | 'YEARLY'`

## Tipo TypeScript `MeetingParticipant`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `userId` | `number` | Sim | Identificador da conta do convidado. |
| `userName` | `string` | Sim | Nome do convidado. |
| `response` | `InvitationResponse` | Sim | Resposta do convidado ao convite da reunião: pendente, aceito ou recusado. |
| `responseComment` | `string \| null` | Sim | Motivo informado ao recusar o convite. |
| `enteredAt` | `string \| null` | Sim | Instante da entrada registrada na reunião. |
| `enteredByName` | `string \| null` | Sim | Nome de conta que registrou a entrada. |
| `leftAt` | `string \| null` | Sim | Instante da saída registrada da reunião. |
| `leftByName` | `string \| null` | Sim | Nome de conta que registrou a saída. |

## Tipo TypeScript `Recurrence`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `frequency` | `Frequency` | Sim | Frequência de repetição. |
| `interval` | `number` | Sim | Intervalo entre execuções. |
| `weekDays` | `number[]` | Sim | Dias da semana selecionados para a repetição. |
| `monthlyByWeekday` | `boolean` | Sim | Repetição mensal pela posição do dia da semana. |
| `endDate` | `string \| null` | Sim | Data final da repetição. |
| `occurrences` | `number \| null` | Sim | Quantidade de ocorrências da série. |

## Tipo TypeScript `MeetingAttachment`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `id` | `number` | Sim | Identificador do anexo da pauta. |
| `fileName` | `string` | Sim | Nome do arquivo. |
| `contentType` | `string` | Sim | Tipo MIME do conteúdo. |
| `sizeBytes` | `number` | Sim | Tamanho do arquivo em bytes. |

## Tipo TypeScript `Meeting`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `id` | `number` | Sim | Identificador da reunião. |
| `committeeId` | `number` | Sim | Identificador da comissão da reunião. |
| `committeeName` | `string` | Sim | Nome da comissão da reunião. |
| `organizationId` | `number` | Sim | Identificador da organização da reunião. |
| `title` | `string` | Sim | Título da reunião. |
| `agenda` | `string \| null` | Sim | Pauta da reunião. |
| `location` | `string \| null` | Sim | Local físico da reunião. |
| `link` | `string \| null` | Sim | Endereço da reunião online. |
| `priority` | `MeetingPriority` | Sim | Prioridade da reunião. |
| `modality` | `MeetingModality \| null` | Sim | Modalidade presencial, online ou híbrida. |
| `allDay` | `boolean` | Sim | Indicação de reunião de dia inteiro. |
| `startsAt` | `string` | Sim | Data e hora local de início da reunião. |
| `endsAt` | `string` | Sim | Data e hora local de término da reunião. |
| `status` | `MeetingStatus` | Sim | Situação da reunião. |
| `createdByUserId` | `number \| null` | Sim | Identificador da conta criadora da reunião. |
| `createdByName` | `string` | Sim | Nome de conta que criou a reunião ou série. |
| `cancelReason` | `string \| null` | Sim | Motivo do cancelamento da reunião. |
| `seriesId` | `number \| null` | Sim | Identificador da série de repetição da reunião. |
| `recurrence` | `Recurrence \| null` | Sim | Regra de repetição. |
| `attachment` | `MeetingAttachment \| null` | Sim | Anexo da pauta. |
| `attendanceListGeneratedAt` | `string \| null` | Sim | Instante de geração da lista de presença. |
| `myResponse` | `InvitationResponse \| null` | Sim | Resposta do usuário atual ao convite. |
| `myEnteredAt` | `string \| null` | Sim | Instante de entrada do usuário atual. |
| `myLeftAt` | `string \| null` | Sim | Instante de saída do usuário atual. |
| `totalInvited` | `number` | Sim | Quantidade de convidados da reunião. |
| `totalAccepted` | `number` | Sim | Quantidade de convites aceitos da reunião. |
| `totalDeclined` | `number` | Sim | Quantidade de convites recusados da reunião. |
| `totalPending` | `number` | Sim | Quantidade de convidados da reunião que ainda não responderam ao convite. |
| `participants` | `MeetingParticipant[] \| null` | Sim | Participantes da reunião. |
| `declines` | `MeetingParticipant[]` | Sim | Recusas dos convidados, com nome e motivo, exibidas ao presidente. |
| `minutesStatus` | `'DRAFT' \| 'IN_APPROVAL' \| 'APPROVED' \| 'REJECTED' \| null` | Sim | Situação da ata: rascunho, em aprovação, aprovada ou reprovada. |
| `minutesToAnswer` | `boolean` | Sim | Indicação de ata que aguarda resposta do usuário atual. |

## Tipo TypeScript `AttendanceRow`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `userId` | `number` | Sim | Identificador da conta do convidado da linha. |
| `userName` | `string` | Sim | Nome do convidado da linha. |
| `response` | `InvitationResponse` | Sim | Resposta do convidado ao convite da reunião: pendente, aceito ou recusado. |
| `responseComment` | `string \| null` | Sim | Motivo informado ao recusar o convite. |
| `enteredAt` | `string \| null` | Sim | Instante da entrada registrada na reunião. |
| `enteredByName` | `string \| null` | Sim | Nome de conta que registrou a entrada. |
| `leftAt` | `string \| null` | Sim | Instante da saída registrada da reunião. |
| `leftByName` | `string \| null` | Sim | Nome de conta que registrou a saída. |
| `durationMinutes` | `number \| null` | Sim | Minutos entre a entrada e a saída do convidado da linha; null sem os dois registros. |
| `situation` | `AttendanceSituation` | Sim | Situação da presença calculada para o participante. |

## Tipo TypeScript `AttendanceList`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `meetingId` | `number` | Sim | Identificador da reunião da lista. |
| `title` | `string` | Sim | Título da lista de presença. |
| `committeeName` | `string` | Sim | Nome da comissão da lista. |
| `startsAt` | `string` | Sim | Data e hora local de início da reunião. |
| `endsAt` | `string` | Sim | Data e hora local de término da reunião. |
| `generatedAt` | `string \| null` | Sim | Instante de geração da lista de presença. |
| `generatedByName` | `string \| null` | Sim | Nome de quem gerou a lista. |
| `totalInvited` | `number` | Sim | Quantidade de convidados da lista de presença. |
| `totalPresent` | `number` | Sim | Quantidade total de participantes com entrada registrada. |
| `totalAbsent` | `number` | Sim | Quantidade total de participantes sem entrada registrada. |
| `rows` | `AttendanceRow[]` | Sim | Linhas da lista ou do relatório. |

## Tipo TypeScript `PresidedCommittee`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `committeeId` | `number` | Sim | Identificador da comissão presidida pela conta. |
| `committeeName` | `string` | Sim | Nome da comissão presidida pela conta. |
| `organizationId` | `number` | Sim | Identificador da organização da comissão presidida. |

## Tipo TypeScript `CommitteeMemberRow`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `userId` | `number` | Sim | Identificador da conta do integrante da comissão. |
| `userName` | `string` | Sim | Nome do integrante da comissão. |
| `role` | `'COMMITTEE_ADMIN' \| 'MEMBER'` | Sim | Papel da conta ou do vínculo. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
