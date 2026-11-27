Tipos e rótulos do relatório (períodos e papéis), datas de cada período, formatação do tempo ("58 min" ou "7 h 58 min") e leitura da resposta da API.

**Camada:** Aplicativo (utilitário). **Arquivo:** [utils/report.ts](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/utils/report.ts#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `ORGANIZATION_ROLE_LABELS` | `Record<string, string>` | Nomes em português dos papéis na organização (Dono, Vice-líder, Subdono e Membro), mostrados em "Onde você participa". |
| `COMMITTEE_ROLE_LABELS` | `Record<string, string>` | Nomes em português dos papéis na comissão (Presidente e Integrante), mostrados em "Onde você participa". |
| `PERIOD_LABELS` | `Record<ReportPeriod, string>` | Rótulos dos períodos do relatório individual. |

## Métodos ou funções declarados

### `periodRange`
Calcula as datas inicial e final do período escolhido para o relatório. Visibilidade: público.

#### Entrada
- `period: ReportPeriod` (período selecionado para o relatório)
- `today: Date` (data usada como referência)
- `custom?: { from: Date; to: Date }` (intervalo personalizado ou regra personalizada em edição)

#### Retorno
- `{ from: string | null; to: string | null }`: Datas from/to em formato local, ou ambas null para todo o período; o intervalo personalizado usa as datas fornecidas.

### `formatTotal`
Formata a soma de minutos de participação no relatório. Visibilidade: público.

#### Entrada
- `minutes: number` (duração total de presença, em minutos)

#### Retorno
- `string`: Duração apresentada em horas e minutos, omitindo a parcela de horas quando ela é zero.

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

### `count`
Confere se o valor é uma contagem numérica válida. Visibilidade: módulo.

#### Entrada
- `value: unknown` (valor ainda sem tipo confiável, que será validado ou normalizado segundo o contrato de saída desta função)

#### Retorno
- `number`: O número recebido quando é inteiro seguro não negativo; zero para qualquer outro valor.

### `text`
Confere se o valor recebido contém texto. Visibilidade: módulo.

#### Entrada
- `value: unknown` (valor ainda sem tipo confiável, que será validado ou normalizado segundo o contrato de saída desta função)

#### Retorno
- `string`: Texto obtido na operação: Confere se o valor recebido contém texto.

### `list`
Lê da resposta só os itens que são objetos, ou uma lista vazia quando o valor não é uma lista. Visibilidade: módulo.

#### Entrada
- `value: unknown` (valor recebido para leitura ou alteração)

#### Retorno
- `Record<string, unknown>[]`: Itens da lista que são objetos; lista vazia para qualquer outro valor.

### `readReport`
Valida linhas, totais e filtros do relatório individual recebido. Visibilidade: público.

#### Entrada
- `data: unknown` (resposta do relatório individual de presença, ainda sem validação estrutural)

#### Retorno
- `AttendanceReport`: Totais de reuniões, minutos e comissões, indicação de saída faltante, linhas de presença e comissões para filtro.

## Tipo TypeScript `ReportPeriod`

`ReportPeriod = 'month' | 'quarter' | 'year' | 'all' | 'custom'`

## Tipo TypeScript `ReportRow`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `meetingId` | `number` | Sim | Identificador da reunião da reunião. |
| `title` | `string` | Sim | Título da reunião da linha. |
| `committeeId` | `number` | Sim | Identificador da comissão da reunião. |
| `committeeName` | `string` | Sim | Nome da comissão da reunião. |
| `organizationId` | `number` | Sim | Identificador da organização da comissão da reunião. |
| `organizationName` | `string` | Sim | Nome da organização da comissão da reunião. |
| `startsAt` | `string` | Sim | Data e hora local de início da reunião. |
| `enteredAt` | `string` | Sim | Instante da entrada registrada na reunião. |
| `leftAt` | `string \| null` | Sim | Instante da saída registrada da reunião. |
| `durationMinutes` | `number \| null` | Sim | Minutos entre a entrada e a saída da conta na reunião da linha; null sem saída registrada. |
| `accessible` | `boolean` | Sim | Indica se a conta ainda pode abrir a reunião da linha; só as linhas abertas têm o toque que leva à reunião. |

## Tipo TypeScript `ReportOrganization`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `organizationId` | `number` | Sim | Identificador da organização oferecida no filtro do relatório. |
| `organizationName` | `string` | Sim | Nome da organização oferecida no filtro do relatório. |

## Tipo TypeScript `ReportCommittee`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `committeeId` | `number` | Sim | Identificador da comissão oferecida no filtro do relatório. |
| `committeeName` | `string` | Sim | Nome da comissão oferecida no filtro do relatório. |
| `organizationId` | `number` | Sim | Identificador da organização da comissão oferecida no filtro. |
| `organizationName` | `string` | Sim | Nome da organização da comissão oferecida no filtro. |

## Tipo TypeScript `ReportMembership`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `organizationId` | `number` | Sim | Identificador da organização de que a conta participa. |
| `organizationName` | `string` | Sim | Nome da organização de que a conta participa. |
| `role` | `string` | Sim | Papel da conta ou do vínculo. |
| `committees` | `{ committeeId: number; committeeName: string; role: string }[]` | Sim | Comissões consultadas. |

## Tipo TypeScript `AttendanceReport`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `totalMeetings` | `number` | Sim | Quantidade total de reuniões consultadas. |
| `totalMinutes` | `number` | Sim | Soma das durações de participação em minutos. |
| `totalCommittees` | `number` | Sim | Quantidade total de comissões consultadas. |
| `missingExit` | `boolean` | Sim | Indicação de participação sem saída registrada. |
| `rows` | `ReportRow[]` | Sim | Linhas da lista ou do relatório. |
| `organizations` | `ReportOrganization[]` | Sim | Organizações consultadas. |
| `committees` | `ReportCommittee[]` | Sim | Comissões consultadas. |
| `memberships` | `ReportMembership[]` | Sim | Onde a conta participa hoje, mostrado no cartão "Onde você participa": organizações com o papel e as comissões ativas. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
