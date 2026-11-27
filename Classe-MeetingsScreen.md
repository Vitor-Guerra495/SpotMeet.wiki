Aba "Reuniões": lista com "Acontecendo agora", filtros e convites para responder; detalhe da reunião em abas ("Detalhes", "Presença", "Votações" e "Ata"), com o voltar de cada página para a sua aba; encerramento, cancelamento com motivo, envio e download do anexo e lista de presença; envia as requisições de escrita uma de cada vez.

**Camada:** Aplicativo (tela). **Arquivo:** [screens/MeetingsScreen.tsx](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/screens/MeetingsScreen.tsx#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `meetings` | `Meeting[]` | Reuniões das comissões da conta autenticada, lidas de GET /meetings/mine e separadas na lista em andamento, próximas e anteriores. |
| `presided` | `PresidedCommittee[]` | Comissões presididas pela conta autenticada, em que ela pode agendar reuniões. |
| `loading` | `boolean` | Indicação de carregamento em andamento. |
| `loadError` | `string` | Mensagem da falha de carregamento. |
| `refreshing` | `boolean` | Indicação de atualização manual em andamento. |
| `filter` | `Filter` | Filtro aplicado à listagem. |
| `page` | `"list" \| "invites"` | Página interna atualmente aberta. |
| `detail` | `Meeting \| null` | Reunião aberta no detalhe, com participantes e informações da pessoa; null quando nenhuma reunião está aberta. |
| `view` | `DetailView` | Página ou recurso atualmente exibido. |
| `tab` | `MeetingTab` | Aba da reunião aberta escolhida pela pessoa: Detalhes, Presença, Votações ou Ata; volta para Detalhes quando a aba não existe na situação da reunião. |
| `pendingVotes` | `number` | Número de votações abertas que esperam a pessoa na reunião aberta, informado pelo MeetingPolls (onPending) e mostrado na aba Votações. |
| `attendanceList` | `AttendanceList \| null` | Lista de presença gerada da reunião aberta; null enquanto não foi gerada ou depois de ser invalidada. |
| `form` | `FormState` | Estado e métodos do formulário. |
| `busy` | `boolean` | Indicação de operação em andamento. |
| `actionError` | `string` | Mensagem de falha de ação solicitada ou registrada na auditoria. |
| `allGuests` | `boolean` | Indica se o detalhe mostra todos os convidados da reunião aberta ou só os primeiros. |
| `cancelReason` | `string` | Motivo do cancelamento da reunião. |
| `detailRef` | `React.RefObject<Meeting \| null>` | Referência persistente entre renderizações para detalhe da reunião selecionada. |
| `busyRef` | `React.RefObject<boolean>` | Referência persistente entre renderizações para indicação de operação em andamento. |
| `pageRef` | `React.RefObject<"list" \| "invites">` | Referência persistente entre renderizações para página interna atualmente aberta. |

## Métodos ou funções declarados

### `safeName`
Substitui caracteres proibidos em nomes de arquivo, limita a 150 caracteres e usa anexo quando o nome fica vazio. Visibilidade: módulo.

#### Entrada
- `name: string` (nome de exibição)

#### Retorno
- `string`: Nome com caracteres proibidos substituídos por sublinhado, limitado a 150 caracteres; anexo se o resultado for vazio.

### `attachmentsFolder`
Obtém o diretório temporário usado nos downloads de anexos. Visibilidade: módulo.

#### Entrada
Nenhuma.

#### Retorno
- `Directory`: Diretório anexos dentro do cache do aplicativo, criado se ainda não existir.

### `MeetingsScreen`
Aba "Reuniões": lista com "Acontecendo agora", filtros e convites para responder; detalhe da reunião em abas ("Detalhes", "Presença", "Votações" e "Ata"), com o voltar de cada página para a sua aba; encerramento, cancelamento com motivo, envio e download do anexo e lista de presença; envia as requisições de escrita uma de cada vez. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `loadDetail`
Consulta e valida o detalhe da reunião, fechando o detalhe quando a leitura falha. Visibilidade: privado.

#### Entrada
- `meetingId: number` (identificador da reunião)

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `load`
Consulta reuniões e comissões presididas e atualiza a tela somente para a sessão ainda ativa. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void | undefined>`: Sem valor de resultado; a função realiza a ação descrita quando suas condições de execução estão atendidas.

### `openDetail`
Seleciona a reunião e abre sua folha de detalhes com uma nova consulta. Visibilidade: privado.

#### Entrada
- `meeting: Meeting` (reunião tocada na lista, que passa a ser a aberta no detalhe)

#### Retorno
- `void`: sem valor de retorno.

### `openById`
Localiza e abre a reunião solicitada por link, mantendo a autorização da API. Visibilidade: privado.

#### Entrada
- `meetingId: number` (identificador da reunião)

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `handleRefresh`
Atualiza manualmente as listas e o detalhe aberto. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `send`
Envia uma operação de reunião com o limite de 30 segundos (fetchWithin), trata a resposta e atualiza as consultas afetadas; sem resposta, mostra NO_ANSWER e lê a lista de novo, porque a operação pode ter sido gravada. Visibilidade: privado.

#### Entrada
- `path: string` (caminho da requisição)
- `method: 'POST' | 'PUT' | 'DELETE'` (método HTTP)
- `body?: unknown` (corpo enviado na requisição)
- `success?: string` (mensagem opcional de sucesso apresentada depois de a API aceitar a operação)

#### Retorno
- `Promise<unknown | undefined>`: Corpo JSON recebido no sucesso, null quando o corpo não é JSON, ou undefined se já existe envio, ocorre falha HTTP ou não há resposta em 30 segundos.

### `act`
Executa a ação sobre a reunião e apresenta sua confirmação ou falha. Visibilidade: privado.

#### Entrada
- `path: string` (caminho da requisição)
- `method: 'POST' | 'PUT' | 'DELETE'` (método HTTP)
- `body?: unknown` (corpo enviado na requisição)
- `success?: string` (mensagem opcional de sucesso passada ao envio da operação de reunião)

#### Retorno
- `Promise<boolean>`: True quando o envio é bem-sucedido; false quando send devolve undefined. O detalhe e a lista são atualizados quando possível.

### `confirm`
Abre a confirmação antes de executar uma ação que afeta os participantes. Visibilidade: privado.

#### Entrada
- `title: string` (título apresentado)
- `message: string` (mensagem apresentada ou enviada)
- `label: string` (rótulo visível)
- `action: () => void | Promise<void>` (ação solicitada ou registrada na auditoria)
- `destructive?: boolean` (indicação de ação que remove dados ou vínculos)

#### Retorno
- `void`: sem valor de retorno.

### `closeDetail`
Fecha o detalhe da reunião e limpa sua página interna. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `closeForm`
Fecha o formulário de reunião, conferindo o descarte dos dados quando necessário. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `uploadFile`
Envia o anexo da pauta e valida o identificador retornado antes de gravar a reunião. Visibilidade: privado.

#### Entrada
- `committeeId: number` (identificador da comissão)
- `file: PendingFile` (arquivo da operação)

#### Retorno
- `Promise<number | undefined>`: Identificador do anexo confirmado pela API; undefined quando há outro envio em andamento ou ocorre falha.

### `submitForm`
Envia criação ou edição da reunião, associando o anexo e os convidados selecionados. Visibilidade: privado.

#### Entrada
- `payload: MeetingPayload` (dados transportados na mensagem)

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `showList`
Consulta e abre a lista de presença já gerada. Visibilidade: privado.

#### Entrada
- `meeting: Meeting` (reunião aberta no detalhe, sobre a qual a ação é feita)

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `generateList`
Solicita confirmação, gera a lista de presença e atualiza o detalhe da reunião. Visibilidade: privado.

#### Entrada
- `meeting: Meeting` (reunião aberta no detalhe, sobre a qual a ação é feita)

#### Retorno
- `void`: sem valor de retorno.

### `downloadAttachment`
Baixa o anexo autorizado para o aparelho e abre a opção de compartilhamento. Visibilidade: privado.

#### Entrada
- `meeting: Meeting` (reunião aberta no detalhe, sobre a qual a ação é feita)

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `endMeeting`
Pede confirmação e, aceita, envia POST /meetings/{id}/end: a reunião em andamento termina agora, quem ainda está presente tem a saída registrada, as votações abertas são encerradas e a ata fica liberada. Visibilidade: privado.

#### Entrada
- `meeting: Meeting` (reunião em andamento aberta no detalhe, que o presidente encerra)

#### Retorno
- `void`: sem valor de retorno.

### `cancelMeeting`
Cancela a ocorrência de reunião escolhida. Visibilidade: privado.

#### Entrada
- `meeting: Meeting` (reunião aberta no detalhe, que o presidente cancela)

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `resetPerson`
Solicita a limpeza da presença do participante escolhido após confirmação. Visibilidade: privado.

#### Entrada
- `meeting: Meeting` (reunião aberta no detalhe, sobre a qual a ação é feita)
- `person: MeetingParticipant` (participante ou integrante exibido na linha)

#### Retorno
- `void`: sem valor de retorno.

### `openLink`
Confere o endereço da reunião e solicita sua abertura no aplicativo apropriado. Visibilidade: privado.

#### Entrada
- `link: string` (endereço da reunião online)

#### Retorno
- `void`: sem valor de retorno.

### `entry`
Registra a entrada do próprio usuário ou do participante escolhido pelo presidente. Visibilidade: privado.

#### Entrada
- `meeting: Meeting` (reunião aberta no detalhe, sobre a qual a ação é feita)
- `target: number` (alvo da ação ou elemento que receberá foco)

#### Retorno
- `undefined`: Sem valor de resultado; a função realiza a ação descrita quando suas condições de execução estão atendidas.

### `exit`
Registra a saída do próprio usuário ou do participante escolhido pelo presidente. Visibilidade: privado.

#### Entrada
- `meeting: Meeting` (reunião aberta no detalhe, sobre a qual a ação é feita)
- `target: number` (alvo da ação ou elemento que receberá foco)

#### Retorno
- `undefined`: Sem valor de resultado; a função realiza a ação descrita quando suas condições de execução estão atendidas.

### `isOpen`
Indica reunião agendada ou em andamento, excluindo encerradas e canceladas. Visibilidade: privado.

#### Entrada
- `meeting: Meeting` (reunião da lista a classificar)

#### Retorno
- `boolean`: True para reunião SCHEDULED ou IN_PROGRESS; false para encerrada ou cancelada.

### `plural`
Escolhe a forma singular ou plural conforme a quantidade. Visibilidade: privado.

#### Entrada
- `count: number` (quantidade calculada)
- `one: string` (texto para uma ocorrência)
- `many: string` (texto para várias ocorrências)

#### Retorno
- `string`: Quantidade seguida do rótulo singular quando vale 1, ou do rótulo plural nos demais casos.

### `viewOnly`
Indica a reunião que o líder só visualiza: ele não preside a comissão nem foi convidado. Visibilidade: privado.

#### Entrada
- `meeting: Meeting` (reunião aberta no detalhe, a conferir para a pessoa atual)

#### Retorno
- `boolean`: True para líder que pode consultar a reunião, mas não preside a comissão nem está na lista de convidados.

### `openMinutes`
Abre a página de ata no detalhe da reunião escolhida. Visibilidade: privado.

#### Entrada
- `meeting: Meeting` (reunião da lista de atas a responder, aberta direto na ata)

#### Retorno
- `void`: sem valor de retorno.

### `statusColor`
Escolhe a cor associada à situação da reunião. Visibilidade: privado.

#### Entrada
- `status: MeetingStatus` (situação do registro)

#### Retorno
- `string | undefined`: Cor de sucesso para reunião em andamento, perigo para cancelada e texto secundário para encerrada; undefined para agendada.

### `statusIcon`
Escolhe o ícone associado à situação da reunião. Visibilidade: privado.

#### Entrada
- `status: MeetingStatus` (situação do registro)

#### Retorno
- `"ban-outline" | "calendar-outline" | "checkmark-done-outline" | "radio-button-on"`: Nome do ícone correspondente à situação: calendário, transmissão, confirmação ou cancelamento.

### `priorityColor`
Escolhe a cor associada à prioridade da reunião. Visibilidade: privado.

#### Entrada
- `priority: MeetingPriority` (prioridade da reunião)

#### Retorno
- `string`: Cor do tema correspondente à prioridade baixa, média ou alta da reunião.

### `endsText`
Monta a indicação de término exibida no cartão de reunião em andamento. Visibilidade: privado.

#### Entrada
- `meeting: Meeting` (reunião cujo término é escrito)

#### Retorno
- `string`: Texto Dia inteiro ou indicação de horário/data de término, conforme a reunião termina hoje ou em outra data.

### `meetingCard`
Renderiza o cartão comum da reunião, com datas, prioridade, resposta e ações disponíveis. Visibilidade: privado.

#### Entrada
- `meeting: Meeting` (reunião da lista mostrada no cartão)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `liveCard`
Renderiza o cartão de reunião em andamento com a ação de abrir o detalhe. Visibilidade: privado.

#### Entrada
- `meeting: Meeting` (reunião em andamento mostrada no cartão de destaque)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `attendanceLocked`
Indica se o envio da ata impede corrigir a presença. Visibilidade: privado.

#### Entrada
- `meeting: Meeting` (reunião aberta no detalhe, sobre a qual a ação é feita)

#### Retorno
- `boolean`: True quando a ata tem estado diferente de DRAFT e não é null; false enquanto não há ata ou ela é rascunho.

### `personRow`
Renderiza o convidado, sua resposta e os controles de presença permitidos ao presidente. Visibilidade: privado.

#### Entrada
- `meeting: Meeting` (reunião aberta no detalhe, sobre a qual a ação é feita)
- `person: MeetingParticipant` (participante ou integrante exibido na linha)
- `president: boolean` (indica se o destinatário é o presidente)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `info`
Monta uma linha de informação do detalhe com rótulo e valor. Visibilidade: privado.

#### Entrada
- `icon: React.ComponentProps<typeof Ionicons>['name']` (nome do ícone)
- `text: string` (texto informativo mostrado nos detalhes da reunião)
- `sub?: string | null` (texto complementar de uma linha de informação)
- `onPress?: () => void` (Trata o toque no componente)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `openPage`
Troca a página interna da folha de reunião para ata, votação, presença ou dados. Visibilidade: privado.

#### Entrada
- `page: MinutesPage | PollPage` (página interna atualmente aberta)

#### Retorno
- `void`: sem valor de retorno.

### `refreshDetail`
Atualiza o detalhe aberto e a lista após uma alteração na ata ou votação. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `back`
Trata o botão voltar do detalhe: uma página da reunião volta para a sua aba, uma aba volta para Detalhes e Detalhes fecha a reunião; não faz nada durante um envio. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `renderTabs`
Desenha a barra de abas da reunião aberta (as de meetingTabs), com o número de pendências nas abas Votações e Ata e a aba atual marcada. Visibilidade: privado.

#### Entrada
- `meeting: Meeting` (reunião aberta no detalhe, cujas abas são desenhadas)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `renderDetail`
Renderiza a página selecionada do detalhe da reunião e seus controles autorizados. Visibilidade: privado.

#### Entrada
- `meeting: Meeting` (reunião aberta no detalhe, desenhada com as suas abas)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `panel`
Mostra só o painel da aba atual e esconde os outros, que continuam montados para não carregar de novo as votações e a ata. Visibilidade: privado.

#### Entrada
- `name: MeetingTab` (nome de exibição)

#### Retorno
- `{ marginTop: number; display?: undefined; } | { display: "none"; marginTop?: undefined; }`: Estilo do painel da aba: margem superior quando é a aba atual; display none nas outras, que continuam montadas.

### `renderCancel`
Renderiza a confirmação do cancelamento e o campo de motivo. Visibilidade: privado.

#### Entrada
- `meeting: Meeting` (reunião aberta no detalhe, sobre a qual a ação é feita)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

## Referências chamáveis e callbacks JSX

São funções recebidas, aliases ou funções anônimas identificadas pela propriedade JSX. Não são novos métodos de uma classe nem implementações próprias de APIs externas. O tipo explicita as entradas e a saída.

| Nome usado | Vínculo no código | Tipo da função |
|---|---|---|
| `onPress` | `TouchableOpacity.onPress` | `() => void` |
| `onEntry` | `MeetingAttendancePanel.onEntry` | `(target: number) => undefined` |
| `onExit` | `MeetingAttendancePanel.onExit` | `(target: number) => undefined` |
| `onEntryAll` | `MeetingAttendancePanel.onEntryAll` | `() => undefined` |
| `onExitAll` | `MeetingAttendancePanel.onExitAll` | `() => undefined` |
| `onShowList` | `MeetingAttendancePanel.onShowList` | `() => void` |
| `onGenerateList` | `MeetingAttendancePanel.onGenerateList` | `() => void` |
| `onPress` | `FormButton.onPress` | `() => void` |
| `onPress` | `MeetingAction.onPress` | `() => undefined` |
| `onPress` | `MeetingAction.onPress` | `() => void` |
| `onPress` | `TouchableOpacity.onPress` | `() => undefined` |
| `onAccept` | `MeetingInvitationActions.onAccept` | `() => undefined` |
| `onDecline` | `MeetingInvitationActions.onDecline` | `(comment: string) => undefined` |
| `onEntryAll` | `MeetingAttendancePanel.onEntryAll` | `() => void` |
| `onExitAll` | `MeetingAttendancePanel.onExitAll` | `() => void` |
| `onShowList` | `MeetingAttendancePanel.onShowList` | `() => undefined` |
| `onPage` | `MeetingPolls.onPage` | `(page: MinutesPage \| PollPage) => void` |
| `onChanged` | `MeetingPolls.onChanged` | `() => void` |
| `onPending` | `MeetingPolls.onPending` | `React.Dispatch<React.SetStateAction<number>>` |
| `onPage` | `MinutesSection.onPage` | `(page: MinutesPage \| PollPage) => void` |
| `onChanged` | `MinutesSection.onChanged` | `() => void` |
| `onChangeText` | `FormField.onChangeText` | `React.Dispatch<React.SetStateAction<string>>` |
| `onPress` | `TouchableOpacity.onPress` | `() => any` |
| `onPress` | `TouchableOpacity.onPress` | `() => Promise<void>` |
| `onRefresh` | `RefreshControl.onRefresh` | `() => Promise<void>` |
| `onPress` | `MeetingAction.onPress` | `() => Promise<void>` |
| `onRequestClose` | `Modal.onRequestClose` | `() => void` |
| `onSubmit` | `MeetingForm.onSubmit` | `(payload: MeetingPayload) => undefined` |
| `onCancel` | `MeetingForm.onCancel` | `() => void` |

## Tipo TypeScript `Filter`

`Filter = 'all' | 'upcoming' | 'past'`

## Tipo TypeScript `FormState`

`FormState = { mode: 'create' } | { mode: 'edit'; meeting: Meeting } | null`

## Tipo TypeScript `DetailView`

`DetailView = 'detail' | 'list' | 'cancel' | Exclude<MinutesPage, 'card'> | Exclude<PollPage, 'card'>`

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
