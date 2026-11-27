Votação como o aplicativo a exibe: situação, opções, contagem e votos conforme o perfil e as opções, quem não votou e o resultado calculado (PollResult); declara os tipos internos Vote e Person.

**Camada:** API (dto). **Arquivo:** [dto/PollResponseDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/PollResponseDTO.java#L23).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador da votação. |
| `question` | `String` | Pergunta submetida à votação. |
| `description` | `String` | Descrição da votação. |
| `openedByName` | `String` | Nome de conta que abriu a votação. |
| `openedAt` | `LocalDateTime` | Instante de abertura da votação. |
| `closed` | `boolean` | Indicação de votação encerrada. |
| `closedAt` | `LocalDateTime` | Instante de encerramento da votação. |
| `closedByName` | `String` | Nome de conta que encerrou a votação. |
| `closedAutomatically` | `boolean` | Indicação de encerramento pelo término da reunião. |
| `secret` | `boolean` | Indica votação secreta: a resposta não traz os votos com nome e só traz a contagem depois do encerramento. |
| `allowVoteChange` | `boolean` | Indica que quem está na reunião pode trocar o voto enquanto a votação estiver aberta. |
| `showPartialResult` | `boolean` | Indica que a contagem aparece a todos durante a votação, sem os nomes. |
| `eligible` | `int` | Quantidade de presentes habilitados a votar. |
| `totalVotes` | `int` | Quantidade total de votos registrados. |
| `canVote` | `boolean` | Indica se quem consulta pode votar agora: a votação está aberta, a pessoa está na reunião e ainda não votou, ou já votou e a votação permite trocar o voto. |
| `myVote` | `Vote` | Voto da conta que consulta a votação, sempre visível para ela, também na votação secreta; null quando ainda não votou. |
| `result` | `PollResult` | Resultado da votação encerrada: aprovada, rejeitada, empate ou sem votos; null enquanto está aberta. |
| `yes` | `Integer` | Quantidade de votos Sim; null enquanto a contagem está oculta para quem consulta. |
| `no` | `Integer` | Quantidade de votos Não; null enquanto a contagem está oculta para quem consulta. |
| `abstain` | `Integer` | Quantidade de abstenções; null enquanto a contagem está oculta para quem consulta. |
| `votes` | `List<Vote>` | Votos com o nome de quem votou: vão ao presidente durante a votação e a todos depois do encerramento, nunca na votação secreta; null quando ocultos. |
| `notVoted` | `List<Person>` | Presentes que ainda não votaram. |

## Métodos ou funções declarados

### `PollResponseDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `PollResponseDTO`: Instância de `PollResponseDTO` inicializada com as entradas indicadas nesta linha.

### `from`
Monta o objeto de resposta a partir dos dados recebidos. Visibilidade: público, estático.

#### Entrada
- `poll: MeetingPoll` (votação a converter para a resposta da API)
- `participants: List<MeetingParticipant>` (participantes da reunião)
- `pollVotes: List<PollVote>` (votos registrados na votação)
- `viewerId: Long` (identificador de quem consulta)
- `president: boolean` (indica se o destinatário é o presidente)
- `now: LocalDateTime` (instante de referência usado no cálculo)

#### Retorno
- `PollResponseDTO`: Novo DTO da votação para quem consulta: pergunta, opções (secreta, troca de voto e resultado parcial), abertura e encerramento, aptos, total de votos, o próprio voto e se pode votar agora. A contagem vai para todos depois do encerramento; antes, vai ao presidente e, com o resultado parcial, aos demais, nunca na secreta. Os votos com nome vão ao presidente ou depois do encerramento, nunca na secreta. O resultado (APPROVED, REJECTED, TIE ou NO_VOTES) só existe depois do encerramento.

### `inside`
Diz se o participante está na reunião agora: registrou entrada e ainda não registrou saída. Visibilidade: privado, estático.

#### Entrada
- `p: MeetingParticipant` (Convidado de uma reunião, com a resposta e os registros de entrada e saída)

#### Retorno
- `boolean`: True quando o participante tem entrada e ainda não tem saída; false caso contrário.

### `presentAt`
Diz se o participante estava na reunião no instante informado: entrou até esse instante e não tinha saído antes dele. Visibilidade: privado, estático.

#### Entrada
- `p: MeetingParticipant` (Convidado de uma reunião, com a resposta e os registros de entrada e saída)
- `time: LocalDateTime` (hora de referência)

#### Retorno
- `boolean`: True quando o participante entrou até o instante informado e não saiu antes dele; false caso contrário.

### `getId`
Retorna o campo `id`: identificador da votação. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador da votação.

### `getQuestion`
Retorna o campo `question`: pergunta submetida à votação. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Pergunta submetida à votação.

### `getDescription`
Retorna o campo `description`: descrição da votação. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Descrição da votação.

### `getOpenedByName`
Retorna o campo `openedByName`: nome de conta que abriu a votação. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Nome de conta que abriu a votação.

### `getOpenedAt`
Retorna o campo `openedAt`: instante de abertura da votação. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Instante de abertura da votação.

### `isClosed`
Retorna o indicador `closed`: indicação de votação encerrada. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: Indicação de votação encerrada.

### `getClosedAt`
Retorna o campo `closedAt`: instante de encerramento da votação. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Instante de encerramento da votação.

### `getClosedByName`
Retorna o campo `closedByName`: nome de conta que encerrou a votação. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Nome de conta que encerrou a votação.

### `isClosedAutomatically`
Retorna o indicador `closedAutomatically`: indicação de encerramento pelo término da reunião. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: Indicação de encerramento pelo término da reunião.

### `isSecret`
Retorna o indicador `secret`: indica votação secreta: a resposta não traz os votos com nome e só traz a contagem depois do encerramento. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: Indica votação secreta: a resposta não traz os votos com nome e só traz a contagem depois do encerramento.

### `isAllowVoteChange`
Retorna o indicador `allowVoteChange`: indica que quem está na reunião pode trocar o voto enquanto a votação estiver aberta. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: Indica que quem está na reunião pode trocar o voto enquanto a votação estiver aberta.

### `isShowPartialResult`
Retorna o indicador `showPartialResult`: indica que a contagem aparece a todos durante a votação, sem os nomes. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: Indica que a contagem aparece a todos durante a votação, sem os nomes.

### `getEligible`
Retorna o campo `eligible`: quantidade de presentes habilitados a votar. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `int`: Quantidade de presentes habilitados a votar.

### `getTotalVotes`
Retorna o campo `totalVotes`: quantidade total de votos registrados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `int`: Quantidade total de votos registrados.

### `isCanVote`
Retorna o indicador `canVote`: indica se quem consulta pode votar agora: a votação está aberta, a pessoa está na reunião e ainda não votou, ou já votou e a votação permite trocar o voto. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: Indica se quem consulta pode votar agora: a votação está aberta, a pessoa está na reunião e ainda não votou, ou já votou e a votação permite trocar o voto.

### `getMyVote`
Retorna o campo `myVote`: voto da conta que consulta a votação, sempre visível para ela, também na votação secreta; null quando ainda não votou. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Vote`: Voto da conta que consulta a votação, sempre visível para ela, também na votação secreta; null quando ainda não votou.

### `getResult`
Retorna o campo `result`: resultado da votação encerrada: aprovada, rejeitada, empate ou sem votos; null enquanto está aberta. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `PollResult`: Resultado da votação encerrada: aprovada, rejeitada, empate ou sem votos; null enquanto está aberta.

### `getYes`
Retorna o campo `yes`: quantidade de votos Sim; null enquanto a contagem está oculta para quem consulta. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Integer`: Quantidade de votos Sim; null enquanto a contagem está oculta para quem consulta.

### `getNo`
Retorna o campo `no`: quantidade de votos Não; null enquanto a contagem está oculta para quem consulta. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Integer`: Quantidade de votos Não; null enquanto a contagem está oculta para quem consulta.

### `getAbstain`
Retorna o campo `abstain`: quantidade de abstenções; null enquanto a contagem está oculta para quem consulta. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Integer`: Quantidade de abstenções; null enquanto a contagem está oculta para quem consulta.

### `getVotes`
Retorna o campo `votes`: votos com o nome de quem votou: vão ao presidente durante a votação e a todos depois do encerramento, nunca na votação secreta; null quando ocultos. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `List<Vote>`: Votos com o nome de quem votou: vão ao presidente durante a votação e a todos depois do encerramento, nunca na votação secreta; null quando ocultos.

### `getNotVoted`
Retorna o campo `notVoted`: presentes que ainda não votaram. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `List<Person>`: Presentes que ainda não votaram.

## Tipo interno `PollResponseDTO.PollResult`

Resultado da votação encerrada: aprovada, rejeitada, empate ou sem votos.

**Camada:** API (dto). **Arquivo:** [dto/PollResponseDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/PollResponseDTO.java#L25).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `APPROVED` | `PollResult` | Mais votos sim que não. |
| `REJECTED` | `PollResult` | Mais votos não que sim. |
| `TIE` | `PollResult` | Mesma quantidade de votos sim e não, havendo votos contabilizados. |
| `NO_VOTES` | `PollResult` | Nenhum voto registrado na votação. |

### Métodos ou funções declarados

Sem operações declaradas nesta unidade.

## Tipo interno `PollResponseDTO.Vote`

Voto com o nome de quem votou, a escolha, a justificativa e o instante. Volta em myVote para a própria pessoa, inclusive na votação secreta; a lista votes, com o voto de cada um, só existe na votação que não é secreta, para o presidente ou depois do encerramento.

**Camada:** API (dto). **Arquivo:** [dto/PollResponseDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/PollResponseDTO.java#L32).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `userId` | `Long` | Identificador da conta de quem votou. |
| `userName` | `String` | Nome de quem votou. |
| `choice` | `VoteChoice` | Escolha do voto: sim, não ou abstenção. |
| `justification` | `String` | Justificativa opcional da abstenção, desconsiderada nos votos sim e não. |
| `votedAt` | `LocalDateTime` | Instante do voto. |

### Métodos ou funções declarados

#### `userId`
Devolve identificador da conta de quem votou. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `Long`: Identificador da conta de quem votou.

#### `userName`
Devolve nome de quem votou. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Nome de quem votou.

#### `choice`
Devolve escolha do voto: sim, não ou abstenção. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `VoteChoice`: Escolha do voto: sim, não ou abstenção.

#### `justification`
Devolve justificativa opcional da abstenção, desconsiderada nos votos sim e não. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Justificativa opcional da abstenção, desconsiderada nos votos sim e não.

#### `votedAt`
Devolve instante do voto. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `LocalDateTime`: Instante do voto.

O Java também fornece o construtor canônico, equals, hashCode e toString do record. A ficha enumera os acessores e as operações próprias, sem repetir os métodos padrão de Object.

## Tipo interno `PollResponseDTO.Person`

Pessoa presente que ainda não votou, mostrada ao presidente e no encerramento.

**Camada:** API (dto). **Arquivo:** [dto/PollResponseDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/PollResponseDTO.java#L34).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `userId` | `Long` | Identificador da conta de quem ainda não votou. |
| `userName` | `String` | Nome de quem ainda não votou. |

### Métodos ou funções declarados

#### `userId`
Devolve identificador da conta de quem ainda não votou. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `Long`: Identificador da conta de quem ainda não votou.

#### `userName`
Devolve nome de quem ainda não votou. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Nome de quem ainda não votou.

O Java também fornece o construtor canônico, equals, hashCode e toString do record. A ficha enumera os acessores e as operações próprias, sem repetir os métodos padrão de Object.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
