Tipos da votação, rótulos Sim, Não e Abstenção, limites dos campos, porcentagens pelo maior resto, textos do resultado, contagem das votações pendentes e leitura das respostas da API.

**Camada:** Aplicativo (utilitário). **Arquivo:** [utils/polls.ts](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/utils/polls.ts#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `CHOICE_LABELS` | `Record<VoteChoice, string>` | Rótulos Sim, Não e Abstenção das opções de voto. |
| `MAX_QUESTION` | `150` | Limite de caracteres da pergunta da votação. |
| `MAX_DESCRIPTION` | `500` | Limite de caracteres da descrição da votação. |
| `MAX_JUSTIFICATION` | `280` | Limite de caracteres da justificativa da abstenção. |

## Métodos ou funções declarados

### `percentages`
Calcula os percentuais de Sim, Não e Abstenção a partir das quantidades. Visibilidade: público.

#### Entrada
- `counts: number[]` (quantidades de votos de cada opção, na ordem em que os percentuais serão apresentados)

#### Retorno
- `number[]`: Percentuais inteiros na ordem recebida, cuja soma é 100 quando há votos; vetor de zeros quando o total é zero.

### `plural`
Escolhe a forma singular ou plural conforme a quantidade. Visibilidade: módulo.

#### Entrada
- `value: number` (quantidade que determina o uso do rótulo singular ou plural)
- `one: string` (texto para uma ocorrência)
- `many: string` (texto para várias ocorrências)

#### Retorno
- `string`: Quantidade seguida do rótulo singular quando vale 1, ou do rótulo plural nos demais casos.

### `resultTitle`
Escolhe o título do resultado da votação. Visibilidade: público.

#### Entrada
- `poll: Poll` (votação encerrada cujo resultado é escrito)

#### Retorno
- `string`: Título com placar de aprovação ou rejeição e abstenções, ou Empate/Sem votos conforme o resultado.

### `resultShort`
Monta o resumo curto do resultado da votação. Visibilidade: público.

#### Entrada
- `poll: Poll` (votação encerrada cujo resultado é escrito)

#### Retorno
- `string`: Resumo do resultado; no empate inclui o placar igual das duas opções.

### `resultDetail`
Monta a explicação detalhada da contagem e do resultado da votação. Visibilidade: público.

#### Entrada
- `poll: Poll` (votação encerrada cujo resultado é escrito)

#### Retorno
- `string`: Frase com votos sim, não e abstenções; explica ausência de vencedor no empate ou ausência de votos.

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

### `countOrNull`
Confere uma contagem numérica ou a ausência permitida do valor. Visibilidade: módulo.

#### Entrada
- `value: unknown` (valor ainda sem tipo confiável, que será validado ou normalizado segundo o contrato de saída desta função)

#### Retorno
- `number | null`: O número recebido quando é inteiro seguro não negativo; null para qualquer outro valor.

### `isChoice`
Confere se o voto recebido é Sim, Não ou Abstenção. Visibilidade: módulo.

#### Entrada
- `value: unknown` (valor da escolha de voto recebido da API, a conferir como YES, NO ou ABSTAIN)

#### Retorno
- `value is VoteChoice`: True somente para YES, NO ou ABSTAIN; false para qualquer outra entrada.

### `readVote`
Valida a representação de um voto recebido da API. Visibilidade: módulo.

#### Entrada
- `value: unknown` (voto individual recebido na consulta da votação)

#### Retorno
- `PollVote | null`: Voto normalizado com pessoa, escolha, justificativa e instante, ou null quando os campos essenciais são inválidos.

### `readPoll`
Valida uma votação, seus contadores, resultado e permissões. Visibilidade: módulo.

#### Entrada
- `value: unknown` (item de votação recebido da API)

#### Retorno
- `Poll`: Votação normalizada com pergunta, encerramento, permissões, voto do usuário e resultados visíveis; lança erro para id/pergunta inválidos.

### `pendingPolls`
Conta as votações abertas que esperam a pessoa: para o presidente, todas as abertas; para os demais, as que ela pode votar e ainda não votou. Visibilidade: público.

#### Entrada
- `polls: Poll[]` (votações da reunião aberta, como a API devolveu para a pessoa)
- `president: boolean` (indica se a pessoa preside a comissão da reunião)

#### Retorno
- `number`: Quantidade de votações abertas que esperam a pessoa, mostrada no número da aba Votações.

### `readPolls`
Valida a lista de votações recebida da API. Visibilidade: público.

#### Entrada
- `data: unknown` (corpo da resposta com as votações da reunião)

#### Retorno
- `Poll[]`: Vetor de votações convertido por readPoll; lança erro se a resposta não for um vetor ou alguma votação for inválida.

## Tipo TypeScript `VoteChoice`

`VoteChoice = 'YES' | 'NO' | 'ABSTAIN'`

## Tipo TypeScript `PollResult`

`PollResult = 'APPROVED' | 'REJECTED' | 'TIE' | 'NO_VOTES'`

## Tipo TypeScript `PollVote`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `userId` | `number` | Sim | Identificador da conta de quem votou. |
| `userName` | `string` | Sim | Nome de quem votou. |
| `choice` | `VoteChoice` | Sim | Voto registrado: YES, NO ou ABSTAIN. |
| `justification` | `string \| null` | Sim | Justificativa opcional da abstenção, desconsiderada nos votos sim e não. |
| `votedAt` | `string \| null` | Sim | Instante do voto. |

## Tipo TypeScript `PollPerson`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `userId` | `number` | Sim | Identificador da conta de quem ainda não votou. |
| `userName` | `string` | Sim | Nome de quem ainda não votou. |

## Tipo TypeScript `Poll`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `id` | `number` | Sim | Identificador da votação. |
| `question` | `string` | Sim | Pergunta submetida à votação. |
| `description` | `string \| null` | Sim | Descrição da votação. |
| `openedByName` | `string` | Sim | Nome de conta que abriu a votação. |
| `openedAt` | `string` | Sim | Instante de abertura da votação. |
| `closed` | `boolean` | Sim | Indicação de votação encerrada. |
| `closedAt` | `string \| null` | Sim | Instante de encerramento da votação. |
| `closedByName` | `string \| null` | Sim | Nome de conta que encerrou a votação. |
| `closedAutomatically` | `boolean` | Sim | Indicação de encerramento pelo término da reunião. |
| `secret` | `boolean` | Sim | Indica votação secreta: o aplicativo não mostra quem votou em quê e só mostra a contagem no encerramento. |
| `allowVoteChange` | `boolean` | Sim | Indica que a pessoa presente pode trocar o voto enquanto a votação estiver aberta. |
| `showPartialResult` | `boolean` | Sim | Indica que a contagem aparece a todos durante a votação, sem os nomes. |
| `eligible` | `number` | Sim | Quantidade de presentes habilitados a votar. |
| `totalVotes` | `number` | Sim | Quantidade total de votos registrados. |
| `canVote` | `boolean` | Sim | Indica se quem consulta pode votar agora: a votação está aberta, a pessoa está na reunião e ainda não votou, ou já votou e a votação permite trocar o voto. |
| `myVote` | `PollVote \| null` | Sim | Voto da conta que consulta a votação, sempre visível para ela, também na votação secreta; null quando ainda não votou. |
| `result` | `PollResult \| null` | Sim | Resultado da votação encerrada: aprovada, rejeitada, empate ou sem votos; null enquanto está aberta. |
| `yes` | `number \| null` | Sim | Quantidade de votos Sim; null enquanto a contagem está oculta para quem consulta. |
| `no` | `number \| null` | Sim | Quantidade de votos Não; null enquanto a contagem está oculta para quem consulta. |
| `abstain` | `number \| null` | Sim | Quantidade de abstenções; null enquanto a contagem está oculta para quem consulta. |
| `votes` | `PollVote[] \| null` | Sim | Votos com o nome de quem votou: vão ao presidente durante a votação e a todos depois do encerramento, nunca na votação secreta; null quando ocultos. |
| `notVoted` | `PollPerson[] \| null` | Sim | Presentes que ainda não votaram. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
