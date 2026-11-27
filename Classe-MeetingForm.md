Formulário de agendar e editar reunião: datas e horas, dia inteiro, frequência, modalidade, anexo, prioridade e convidados, com validação.

**Camada:** Aplicativo (componente). **Arquivo:** [components/meetings/MeetingForm.tsx](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/components/meetings/MeetingForm.tsx#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `originalStart` | `React.RefObject<number \| null>` | Horário inicial anterior à edição. |
| `committeeId` | `number \| null` | Comissão escolhida para a reunião. |
| `priority` | `MeetingPriority` | Prioridade da reunião. |
| `modality` | `MeetingModality` | Modalidade presencial, online ou híbrida. |
| `allDay` | `boolean` | Indicação de reunião de dia inteiro. |
| `start` | `Date` | Início do intervalo. |
| `end` | `Date` | Fim do intervalo. |
| `recurrence` | `Recurrence \| null` | Regra de repetição. |
| `attachment` | `Attachment` | Anexo da pauta: o já salvo na reunião em edição, o novo arquivo escolhido ou nenhum. |
| `fileError` | `string` | Mensagem de erro do anexo. |
| `members` | `CommitteeMemberRow[] \| null` | Integrantes ativos da comissão escolhida, que podem ser convidados. |
| `membersError` | `string` | Mensagem de falha de integrantes consultados. |
| `invited` | `Set<number>` | Identificadores dos integrantes marcados como convidados; o presidente é sempre incluído no envio. |
| `sheet` | `"frequency" \| "invitees" \| null` | Folha de edição ou detalhe aberta. |
| `tried` | `boolean` | Indicação de formulário cuja validação já foi solicitada. |
| `initialInvited` | `React.RefObject<Set<number>>` | Convidados existentes ao iniciar a edição. |

## Métodos ou funções declarados

### `startOfDay`
Zera horas, minutos, segundos e milissegundos da data selecionada. Visibilidade: módulo.

#### Entrada
- `date: Date` (data de referência)

#### Retorno
- `Date`: Nova data no início do dia selecionado, com horário zerado.

### `withDate`
Aplica o dia selecionado preservando o horário do campo. Visibilidade: módulo.

#### Entrada
- `time: Date` (hora de referência)
- `day: Date` (dia do mês ou da semana no cálculo)

#### Retorno
- `Date`: Nova data que combina o ano, mês e dia escolhidos com as horas e minutos já definidos.

### `withTime`
Aplica o horário selecionado preservando a data do campo. Visibilidade: módulo.

#### Entrada
- `day: Date` (dia do mês ou da semana no cálculo)
- `time: Date` (hora de referência)

#### Retorno
- `Date`: Nova data que preserva o dia escolhido e aplica as horas e minutos recebidos.

### `firstName`
Obtém o primeiro nome para identificação compacta do usuário. Visibilidade: módulo.

#### Entrada
- `name: string` (Nome de exibição)

#### Retorno
- `string`: Primeiro nome da pessoa, usado para identificação compacta no formulário.

### `nextHour`
Calcula o próximo horário inicial sugerido para uma reunião nova. Visibilidade: módulo.

#### Entrada
Nenhuma.

#### Retorno
- `Date`: Próxima hora cheia após o instante atual, com minutos, segundos e milissegundos zerados.

### `MeetingForm`
Formulário de agendar e editar reunião: datas e horas, dia inteiro, frequência, modalidade, anexo, prioridade e convidados, com validação. Visibilidade: público.

#### Entrada
- `{ committees, meeting, busy, error, onSubmit, onCancel }: Props` (dados e callbacks de entrada de `MeetingForm`, detalhados na ficha do tipo Props desta unidade)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `moveStart`
Atualiza o início e ajusta o término do formulário quando necessário. Visibilidade: privado.

#### Entrada
- `next: Date` (próximo valor ou estado do fluxo)

#### Retorno
- `void`: sem valor de retorno.

### `changeEndDate`
Atualiza a data de término preservando o horário selecionado. Visibilidade: privado.

#### Entrada
- `day: Date` (dia do mês ou da semana no cálculo)

#### Retorno
- `void`: sem valor de retorno.

### `changeEndTime`
Atualiza a hora de término preservando a data selecionada. Visibilidade: privado.

#### Entrada
- `time: Date` (hora de referência)

#### Retorno
- `void`: sem valor de retorno.

### `pickFile`
Abre o seletor de documento e valida nome e tamanho do anexo escolhido. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `send`
Monta o corpo do agendamento ou da edição (horários locais, local ou link conforme a modalidade, convidados com o presidente e anexo) e o entrega a onSubmit com a comissão escolhida. Visibilidade: privado.

#### Entrada
- `values: Fields` (campos de texto do formulário: título, pauta, local e link)
- `committee: number` (identificador da comissão escolhida para a reunião)
- `rows: CommitteeMemberRow[]` (integrantes ativos da comissão, usados para montar a lista de convidados)

#### Retorno
- `void`: sem valor de retorno.

### `input`
Monta o campo da reunião com controle, limite de tamanho e mensagens de validação. Visibilidade: privado.

#### Entrada
- `name: keyof Fields` (nome de exibição)
- `label: string` (rótulo visível)
- `placeholder: string` (texto de orientação do campo vazio)
- `rules: RegisterOptions<Fields, keyof Fields>` (regras de validação do campo)
- `props?: Record<string, unknown>` (propriedades adicionais do campo textual do formulário de reunião)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `chips`
Renderiza as opções de modalidade, prioridade ou outra escolha do formulário. Visibilidade: privado.

Genéricos: `T extends string`.

#### Entrada
- `values: T[]` (valores usados na seleção ou atualização)
- `current: T` (operação ou valor corrente)
- `labels: Record<T, string>` (rótulos das opções de seleção)
- `onPick: (value: T) => void` (Recebe a opção escolhida)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

## Referências chamáveis e callbacks JSX

São funções recebidas, aliases ou funções anônimas identificadas pela propriedade JSX. Não são novos métodos de uma classe nem implementações próprias de APIs externas. O tipo explicita as entradas e a saída.

| Nome usado | Vínculo no código | Tipo da função |
|---|---|---|
| `handleSubmit` | `handleSubmit` | `UseFormHandleSubmit<Fields, Fields>` |
| `submit` | `submit` | `(e?: React.BaseSyntheticEvent) => Promise<void \| undefined>` |
| `onPress` | `FormButton.onPress` | `(e?: React.BaseSyntheticEvent) => Promise<void \| undefined>` |
| `onPress` | `FormButton.onPress` | `() => void` |
| `onChangeText` | `FormField.onChangeText` | `(...event: any[]) => void` |
| `onBlur` | `FormField.onBlur` | `Noop` |
| `onPress` | `TouchableOpacity.onPress` | `() => void` |
| `onChange` | `DateTimeField.onChange` | `(day: Date) => void` |
| `onChange` | `DateTimeField.onChange` | `(time: Date) => void` |
| `onPress` | `PickerField.onPress` | `() => void` |
| `onPress` | `TouchableOpacity.onPress` | `() => undefined` |
| `onDone` | `FrequencySheet.onDone` | `(value: Recurrence \| null) => void` |
| `onClose` | `FrequencySheet.onClose` | `() => void` |
| `onDone` | `InviteesSheet.onDone` | `(value: Set<number>) => void` |
| `onClose` | `InviteesSheet.onClose` | `() => void` |

## Tipo TypeScript `PendingFile`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `uri` | `string` | Sim | Endereço local do arquivo. |
| `name` | `string` | Sim | Nome do arquivo de pauta escolhido no aparelho para envio. |
| `size` | `number` | Sim | Tamanho solicitado. |
| `mimeType` | `string \| null` | Sim | Tipo MIME do arquivo. |

## Tipo TypeScript `MeetingPayload`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `committeeId` | `number` | Sim | Comissão escolhida para a reunião. |
| `body` | `{ title: string; agenda: string \| null; location: string \| null; link: string \| null; priority: MeetingPriority; modality: MeetingModality; allDay: boolean; startsAt: string; endsAt: string; invitedUserIds: number[]; attachmentFileId: number \| null; recurrence?: Recurrence; }` | Sim | Dados do agendamento ou edição: título, pauta, local, link, prioridade, modalidade, horários, convidados, anexo e repetição opcional. |
| `upload` | `PendingFile \| null` | Sim | Arquivo escolhido para envio. |

## Tipo TypeScript `Fields`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `title` | `string` | Sim | Título da reunião em edição. |
| `location` | `string` | Sim | Local físico da reunião. |
| `link` | `string` | Sim | Endereço da reunião online. |
| `agenda` | `string` | Sim | Pauta da reunião. |

## Tipo TypeScript `Props`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `committees` | `PresidedCommittee[]` | Sim | Comissões presididas pela conta, oferecidas na escolha da comissão da reunião. |
| `meeting` | `Meeting \| null` | Sim | Reunião em edição; null quando o formulário agenda uma reunião nova. |
| `busy` | `boolean` | Sim | Indicação de operação em andamento. |
| `error` | `string` | Sim | Mensagem ou objeto da falha. |
| `onSubmit` | `(payload: MeetingPayload) => void` | Sim | Envia os dados do formulário. |
| `onCancel` | `() => void` | Sim | Cancela a operação sem confirmar os dados. |

## Tipo TypeScript `Attachment`

`Attachment = { kind: 'saved'; file: MeetingAttachment } | { kind: 'new'; file: PendingFile } | null`

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
