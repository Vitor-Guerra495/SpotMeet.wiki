Tipos e rótulos da ata, limites dos campos, textos da contagem, do resultado e da regra do empate, datas no formato da ata e leitura conferida da resposta da API, com as versões reprovadas.

**Camada:** Aplicativo (utilitário). **Arquivo:** [utils/minutes.ts](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/utils/minutes.ts#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `MINUTES_LABELS` | `Record<MinutesStatus, string>` | Nomes em português dos estados da ata. |
| `MAX_TOPICS` | `4000` | Limite de caracteres dos assuntos e decisões da ata. |
| `MAX_NOTES` | `2000` | Limite de caracteres das observações da ata. |
| `MAX_REASON` | `300` | Limite de caracteres do motivo de reprovação da ata. |

## Métodos ou funções declarados

### `formatMoment`
Formata o instante da ata para apresentação em português. Visibilidade: público.

#### Entrada
- `value: string | null` (data e hora locais do evento da ata, ou null quando ausentes)

#### Retorno
- `string`: Dia e mês por extenso seguidos do horário local; texto vazio quando o instante está ausente.

### `countText`
Monta o texto de quantidade de aprovações, reprovações ou pendências da ata. Visibilidade: público.

#### Entrada
- `minutes: Pick<Minutes, 'totalApproved' | 'totalRejected' | 'totalPending'>` (ata da reunião)

#### Retorno
- `string`: Frase com quantidades de aprovações, reprovações e respostas pendentes, usando singular ou plural.

### `tieRuleText`
Monta a frase da regra do empate escolhida pelo presidente no envio. Visibilidade: público.

#### Entrada
- `tieApproves: boolean` (regra do empate da ata: true aprova no empate e false reprova)

#### Retorno
- `string`: "No empate, a ata é aprovada." quando a regra aprova no empate; "No empate, a ata é reprovada." caso contrário.

### `approvalText`
Explica a aprovação da ata encerrada: a maioria de quem respondeu aprovou ou houve empate e a regra do envio aprova. Visibilidade: público.

#### Entrada
- `minutes: Pick<Minutes, 'totalApproved' | 'totalRejected'>` (ata da reunião)

#### Retorno
- `string`: "Houve empate, e a regra escolhida no envio aprova a ata." quando aprovações e reprovações empatam; "A maioria de quem respondeu aprovou." caso contrário.

### `rejectionText`
Monta a explicação da reprovação da ata, incluindo a ausência de maioria de aprovações. Visibilidade: público.

#### Entrada
- `minutes: Pick<Minutes, 'totalApproved' | 'totalRejected'>` (ata da reunião)

#### Retorno
- `string`: Explicação da reprovação: ausência de respostas, empate ou maioria contrária entre quem respondeu.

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

### `textOrNull`
Confere um campo textual que também pode estar ausente. Visibilidade: módulo.

#### Entrada
- `value: unknown` (valor ainda sem tipo confiável, que será validado ou normalizado segundo o contrato de saída desta função)

#### Retorno
- `string | null`: A string recebida, incluindo texto vazio, ou null para valores de outros tipos.

### `count`
Confere se o valor é uma contagem numérica válida. Visibilidade: módulo.

#### Entrada
- `value: unknown` (valor ainda sem tipo confiável, que será validado ou normalizado segundo o contrato de saída desta função)

#### Retorno
- `number`: O número recebido quando é inteiro seguro não negativo; zero para qualquer outro valor.

### `readPeople`
Valida a lista de pessoas presentes usada na aprovação da ata. Visibilidade: módulo.

#### Entrada
- `value: unknown` (lista de presentes ou ausentes da ata recebida da API)

#### Retorno
- `MinutesPerson[]`: Lista de identificador e nome das pessoas com dados válidos; lista vazia se a entrada não for um vetor.

### `readAnswer`
Valida uma resposta individual à aprovação da ata. Visibilidade: módulo.

#### Entrada
- `value: unknown` (resposta individual de um participante à aprovação da ata)

#### Retorno
- `MinutesAnswer | null`: Resposta com identificação da pessoa, decisão, motivo e instante, ou null quando identificador/nome são inválidos.

### `readAnswers`
Valida a lista de respostas recebida da API, descartando os itens sem identificação válida. Visibilidade: módulo.

#### Entrada
- `value: unknown` (lista de respostas à ata recebida da API, ainda sem validação)

#### Retorno
- `MinutesAnswer[] | null`: Lista das respostas com identificação válida; null quando a entrada não é um vetor.

### `readVersions`
Valida as versões reprovadas recebidas da API, com textos, datas, regra do empate, totais e respostas. Visibilidade: módulo.

#### Entrada
- `value: unknown` (lista de versões reprovadas da ata recebida da API, ainda sem validação)

#### Retorno
- `MinutesVersion[]`: Versões com número positivo, textos e datas normalizados, regra do empate, totais e respostas conferidas; lista vazia quando a entrada não é um vetor.

### `readMinutes`
Valida o conteúdo da ata, estado, respostas e permissões devolvidos pela API. Visibilidade: público.

#### Entrada
- `data: unknown` (corpo da resposta com texto, situação, participantes e decisões da ata)

#### Retorno
- `Minutes`: Ata com campos normalizados, listas de presentes e ausentes, contadores, permissões de resposta, regra do empate e versões reprovadas; lança erro se meetingId for inválido.

## Tipo TypeScript `MinutesStatus`

`MinutesStatus = 'DRAFT' | 'IN_APPROVAL' | 'APPROVED' | 'REJECTED'`

## Tipo TypeScript `MinutesPerson`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `userId` | `number` | Sim | Identificador da conta do participante. |
| `userName` | `string` | Sim | Nome do participante. |

## Tipo TypeScript `MinutesAnswer`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `userId` | `number` | Sim | Identificador da conta de quem respondeu à ata. |
| `userName` | `string` | Sim | Nome de quem respondeu à ata. |
| `approved` | `boolean \| null` | Sim | True para aprovação, false para reprovação e null quando a pessoa ainda não respondeu à ata. |
| `reason` | `string \| null` | Sim | Motivo da reprovação dado por quem respondeu à ata; null na aprovação. |
| `respondedAt` | `string \| null` | Sim | Instante em que a resposta foi registrada. |

## Tipo TypeScript `MinutesVersion`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `number` | `number` | Sim | Número da versão reprovada na ata, a partir de 1. |
| `topics` | `string \| null` | Sim | Assuntos tratados da versão reprovada. |
| `decisions` | `string \| null` | Sim | Decisões tomadas da versão reprovada. |
| `notes` | `string \| null` | Sim | Observações da versão reprovada; null quando não havia. |
| `submittedAt` | `string \| null` | Sim | Instante em que a versão foi enviada para aprovação. |
| `closedAt` | `string \| null` | Sim | Instante em que a aprovação da versão foi encerrada, com a reprovação. |
| `replacedAt` | `string \| null` | Sim | Instante em que o presidente reenviou o texto corrigido e a versão foi guardada. |
| `tieApproves` | `boolean` | Sim | Regra do empate que valia para a versão: true aprovava no empate; false reprovava. |
| `totalApproved` | `number` | Sim | Quantidade de aprovações que a versão recebeu. |
| `totalRejected` | `number` | Sim | Quantidade de reprovações que a versão recebeu. |
| `totalPending` | `number` | Sim | Quantidade de pessoas presentes, o presidente incluído, que não responderam à versão. |
| `myAnswer` | `MinutesAnswer \| null` | Sim | Resposta de quem consulta à versão; null quando essa pessoa não respondeu. |
| `answers` | `MinutesAnswer[] \| null` | Sim | Respostas dadas à versão, com nome, decisão, motivo e instante; só para o presidente e null para os demais. |

## Tipo TypeScript `Minutes`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `meetingId` | `number` | Sim | Identificador da reunião da ata. |
| `status` | `MinutesStatus \| null` | Sim | Situação da ata. |
| `topics` | `string \| null` | Sim | Assuntos tratados na ata. |
| `decisions` | `string \| null` | Sim | Decisões registradas na ata. |
| `notes` | `string \| null` | Sim | Observações adicionais da ata. |
| `writtenByName` | `string \| null` | Sim | Nome de conta que redigiu a ata. |
| `updatedAt` | `string \| null` | Sim | Instante da última alteração da ata. |
| `submittedAt` | `string \| null` | Sim | Instante de envio da ata para aprovação. |
| `closedAt` | `string \| null` | Sim | Instante de encerramento da ata. |
| `tieApproves` | `boolean` | Sim | Regra do empate da ata, lida da API: true aprova no empate; false reprova. |
| `present` | `MinutesPerson[]` | Sim | Participantes com entrada registrada. |
| `absent` | `MinutesPerson[]` | Sim | Participantes sem entrada registrada. |
| `totalApproved` | `number` | Sim | Quantidade de respostas favoráveis à aprovação da ata. |
| `totalRejected` | `number` | Sim | Quantidade de respostas contrárias à aprovação da ata. |
| `totalPending` | `number` | Sim | Quantidade de participantes aptos a responder à ata que ainda não enviaram sua decisão. |
| `viewerPresent` | `boolean` | Sim | Indicação de entrada registrada por quem consulta a ata. |
| `canAnswer` | `boolean` | Sim | Permissão atual para responder à ata. |
| `myAnswer` | `MinutesAnswer \| null` | Sim | Resposta do usuário atual à ata. |
| `answers` | `MinutesAnswer[] \| null` | Sim | Respostas de aprovação ou reprovação da ata. |
| `versions` | `MinutesVersion[]` | Sim | Versões reprovadas da ata, lidas da API e conferidas; lista vazia quando não há. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
