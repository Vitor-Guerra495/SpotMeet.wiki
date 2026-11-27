Cartão "Votações" da aba de mesmo nome e páginas "Abrir votação" e "Votação": abrir com as opções (secreta, troca de voto e resultado parcial), votar e trocar o voto com confirmação, contagem do presidente, resultado parcial, encerrar e resultado; informa à tela o número de votações pendentes.

**Camada:** Aplicativo (componente). **Arquivo:** [components/meetings/MeetingPolls.tsx](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/components/meetings/MeetingPolls.tsx#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `polls` | `Poll[] \| null` | Votações da reunião aberta, lidas da API; null antes da primeira leitura. |
| `loadFailed` | `boolean` | Indica que a leitura das votações da reunião falhou; o cartão mostra o erro e tenta de novo na próxima consulta. |
| `busy` | `boolean` | Indicação de operação em andamento. |
| `error` | `string` | Mensagem ou objeto da falha. |
| `question` | `string` | Pergunta digitada no formulário de abrir votação. |
| `description` | `string` | Descrição opcional digitada no formulário de abrir votação. |
| `questionError` | `string` | Mensagem de falha de pergunta submetida à votação. |
| `secret` | `boolean` | Opção "Votação secreta" marcada no formulário de abrir votação. |
| `allowChange` | `boolean` | Opção "Permitir trocar o voto" marcada no formulário de abrir votação. |
| `partial` | `boolean` | Opção "Mostrar resultado parcial" marcada no formulário de abrir votação; desligada na votação secreta. |
| `choice` | `VoteChoice \| null` | Escolha do voto: sim, não ou abstenção. |
| `justification` | `string` | Justificativa opcional da abstenção, desconsiderada nos votos sim e não. |
| `busyRef` | `React.RefObject<boolean>` | Referência persistente entre renderizações para indicação de operação em andamento. |

## Métodos ou funções declarados

### `pollTitle`
Escolhe o título da página interna da votação. Visibilidade: público.

#### Entrada
- `page: PollPage` (Página da votação aberta: o cartão, a abertura de votação ou uma votação escolhida)

#### Retorno
- `string`: Título em português correspondente à página interna da votação selecionada.

### `plural`
Escolhe a forma singular ou plural conforme a quantidade. Visibilidade: módulo.

#### Entrada
- `value: number` (quantidade que determina o uso do rótulo singular ou plural)
- `one: string` (texto para uma ocorrência)
- `many: string` (texto para várias ocorrências)

#### Retorno
- `string`: Quantidade seguida do rótulo singular quando vale 1, ou do rótulo plural nos demais casos.

### `MeetingPolls`
Cartão "Votações" da aba de mesmo nome e páginas "Abrir votação" e "Votação": abrir com as opções (secreta, troca de voto e resultado parcial), votar e trocar o voto com confirmação, contagem do presidente, resultado parcial, encerrar e resultado; informa à tela o número de votações pendentes. Visibilidade: público.

#### Entrada
- `{ meeting, president, userId, token, page, onPage, onChanged, onPending }: Props` (dados e callbacks de entrada de `MeetingPolls`, detalhados na ficha do tipo Props desta unidade)

#### Retorno
- `React.JSX.Element | null`: Conteúdo visual produzido pela função; null indica que não há conteúdo a mostrar.

### `send`
Envia a operação de votação e valida a lista retornada, exibindo sucesso ou falha. Visibilidade: privado.

#### Entrada
- `path: string` (caminho da requisição)
- `body: unknown` (corpo enviado na requisição)
- `title: string` (título apresentado)
- `message: string` (mensagem apresentada ou enviada)

#### Retorno
- `Promise<Poll[] | null>`: Pergunta da votação, período de resposta, totais e resultado, com o voto do usuário atual; a ausência representa recurso não encontrado ou operação sem resultado.

### `choiceColor`
Escolhe a cor associada à opção de voto. Visibilidade: privado.

#### Entrada
- `value: VoteChoice` (opção YES, NO ou ABSTAIN cuja cor será usada no resultado)

#### Retorno
- `string`: Cor do tema correspondente a sim, não ou abstenção.

### `resultColor`
Escolhe a cor do resultado da votação. Visibilidade: privado.

#### Entrada
- `poll: Poll` (votação encerrada cujo resultado define a cor)

#### Retorno
- `string`: Cor do tema correspondente ao resultado da votação.

### `openPoll`
Valida a pergunta e envia a abertura da votação, retornando à página de acompanhamento após sucesso. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `option`
Desenha uma caixa de marcar das opções da votação (secreta, troca de voto e resultado parcial), com a explicação abaixo; fica bloqueada com a reunião encerrada. Visibilidade: privado.

#### Entrada
- `value: boolean` (indica se a opção está marcada)
- `label: string` (nome da opção mostrado ao lado da caixa)
- `hint: string` (explicação da opção mostrada abaixo dela)
- `onChange: (next: boolean) => void` (função que recebe o novo valor da opção)
- `locked?: boolean` (bloqueia a opção, como o resultado parcial na votação secreta)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `bars`
Renderiza as barras da contagem de votos quando o usuário pode vê-la. Visibilidade: privado.

#### Entrada
- `label: string` (rótulo visível)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `voteRows`
Renderiza os votos nominais disponíveis no resultado da votação. Visibilidade: privado.

#### Entrada
- `label: string` (rótulo visível)

#### Retorno
- `React.JSX.Element | null`: Conteúdo visual produzido pela função; null indica que não há conteúdo a mostrar.

### `missing`
Renderiza os presentes que ainda não registraram voto. Visibilidade: privado.

#### Entrada
- `label: string` (rótulo visível)
- `badge: string` (selo exibido junto à informação)

#### Retorno
- `React.JSX.Element | null`: Conteúdo visual produzido pela função; null indica que não há conteúdo a mostrar.

### `vote`
Confere a opção e a justificativa da abstenção e pede confirmação antes de registrar o voto. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `pick`
Marca a escolha do voto; ao escolher de novo a abstenção já dada, recupera a justificativa enviada para ela não se perder. Visibilidade: privado.

#### Entrada
- `value: VoteChoice` (escolha tocada: sim, não ou abstenção)

#### Retorno
- `void`: sem valor de retorno.

### `closePoll`
Pede confirmação com a contagem atual e solicita o encerramento da votação. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

## Referências chamáveis e callbacks JSX

São funções recebidas, aliases ou funções anônimas identificadas pela propriedade JSX. Não são novos métodos de uma classe nem implementações próprias de APIs externas. O tipo explicita as entradas e a saída.

| Nome usado | Vínculo no código | Tipo da função |
|---|---|---|
| `onPress` | `TouchableOpacity.onPress` | `() => void` |
| `onPress` | `MeetingAction.onPress` | `() => void` |
| `onChangeText` | `FormField.onChangeText` | `(value: string) => void` |
| `onChangeText` | `FormField.onChangeText` | `React.Dispatch<React.SetStateAction<string>>` |
| `onPress` | `FormButton.onPress` | `() => Promise<void>` |
| `onPress` | `FormButton.onPress` | `() => void` |

## Tipo TypeScript `PollPage`

`PollPage = 'card' | 'poll-open' | &#96;poll-${number}&#96;`

## Tipo TypeScript `Props`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `meeting` | `Meeting` | Sim | Reunião aberta no detalhe, cujas votações o cartão e as páginas mostram. |
| `president` | `boolean` | Sim | Indica se o usuário atual preside a comissão da reunião. |
| `userId` | `number \| null` | Sim | Identificador da conta de usuário. |
| `token` | `string \| null` | Sim | Token JWT da sessão SpotMeet. |
| `page` | `PollPage` | Sim | Página da votação aberta: o cartão, a abertura de votação ou uma votação escolhida. |
| `onPage` | `(page: PollPage) => void` | Sim | Seleciona a página interna da reunião. |
| `onChanged` | `() => void` | Sim | Recarrega os dados após uma alteração concluída. |
| `onPending` | `(count: number) => void` | Não | Informa à tela o número de votações abertas que esperam a pessoa, para o número da aba Votações. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
