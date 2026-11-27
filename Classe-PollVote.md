Voto (Sim, Não ou Abstenção) de uma pessoa presente, com a justificativa opcional da abstenção fora da votação secreta; um por pessoa e votação, atualizado na troca.

**Camada:** API (model). **Arquivo:** [model/PollVote.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/model/PollVote.java#L13).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador único do voto, gerado automaticamente. |
| `poll` | `MeetingPoll` | Votação em que este voto foi dado. |
| `user` | `User` | Pessoa presente na reunião que deu o voto, guardada também na votação secreta para impedir um segundo voto. |
| `choice` | `VoteChoice` | Voto registrado: YES, NO ou ABSTAIN. |
| `justification` | `String` | Justificativa opcional, de até 280 caracteres; só é gravada na abstenção e nunca na votação secreta. |
| `votedAt` | `LocalDateTime` | Data e hora do voto; na troca, a da última troca. |

## Métodos ou funções declarados

### `PollVote`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `PollVote`: Instância de `PollVote` inicializada com as entradas indicadas nesta linha.

### `PollVote`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
- `poll: MeetingPoll` (Votação em que este voto foi dado)
- `user: User` (Pessoa presente na reunião que deu o voto, guardada também na votação secreta para impedir um segundo voto)
- `choice: VoteChoice` (Voto registrado: YES, NO ou ABSTAIN)
- `justification: String` (Justificativa opcional, de até 280 caracteres; só é gravada na abstenção e nunca na votação secreta)
- `votedAt: LocalDateTime` (Data e hora do voto; na troca, a da última troca)

#### Retorno
- `PollVote`: Instância de `PollVote` inicializada com as entradas indicadas nesta linha.

### `getId`
Retorna o campo `id`: identificador único do voto, gerado automaticamente. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador único do voto, gerado automaticamente.

### `setId`
Altera o campo `id`: identificador único do voto, gerado automaticamente. Visibilidade: público.

#### Entrada
- `id: Long` (Identificador único do voto, gerado automaticamente)

#### Retorno
- `void`: sem valor de retorno.

### `getPoll`
Retorna o campo `poll`: votação em que este voto foi dado. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `MeetingPoll`: Votação em que este voto foi dado.

### `setPoll`
Altera o campo `poll`: votação em que este voto foi dado. Visibilidade: público.

#### Entrada
- `poll: MeetingPoll` (Votação em que este voto foi dado)

#### Retorno
- `void`: sem valor de retorno.

### `getUser`
Retorna o campo `user`: pessoa presente na reunião que deu o voto, guardada também na votação secreta para impedir um segundo voto. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `User`: Pessoa presente na reunião que deu o voto, guardada também na votação secreta para impedir um segundo voto.

### `setUser`
Altera o campo `user`: pessoa presente na reunião que deu o voto, guardada também na votação secreta para impedir um segundo voto. Visibilidade: público.

#### Entrada
- `user: User` (Pessoa presente na reunião que deu o voto, guardada também na votação secreta para impedir um segundo voto)

#### Retorno
- `void`: sem valor de retorno.

### `getChoice`
Retorna o campo `choice`: voto registrado: YES, NO ou ABSTAIN. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `VoteChoice`: Voto registrado: YES, NO ou ABSTAIN.

### `setChoice`
Altera o campo `choice`: voto registrado: YES, NO ou ABSTAIN. Visibilidade: público.

#### Entrada
- `choice: VoteChoice` (Voto registrado: YES, NO ou ABSTAIN)

#### Retorno
- `void`: sem valor de retorno.

### `getJustification`
Retorna o campo `justification`: justificativa opcional, de até 280 caracteres; só é gravada na abstenção e nunca na votação secreta. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Justificativa opcional, de até 280 caracteres; só é gravada na abstenção e nunca na votação secreta.

### `setJustification`
Altera o campo `justification`: justificativa opcional, de até 280 caracteres; só é gravada na abstenção e nunca na votação secreta. Visibilidade: público.

#### Entrada
- `justification: String` (Justificativa opcional, de até 280 caracteres; só é gravada na abstenção e nunca na votação secreta)

#### Retorno
- `void`: sem valor de retorno.

### `getVotedAt`
Retorna o campo `votedAt`: data e hora do voto; na troca, a da última troca. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Data e hora do voto; na troca, a da última troca.

### `setVotedAt`
Altera o campo `votedAt`: data e hora do voto; na troca, a da última troca. Visibilidade: público.

#### Entrada
- `votedAt: LocalDateTime` (Data e hora do voto; na troca, a da última troca)

#### Retorno
- `void`: sem valor de retorno.

## Tipo interno `PollVote.VoteChoice`

Escolha do voto: sim, não ou abstenção.

**Camada:** API (model). **Arquivo:** [model/PollVote.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/model/PollVote.java#L20).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `YES` | `VoteChoice` | Voto favorável à pergunta. |
| `NO` | `VoteChoice` | Voto contrário à pergunta. |
| `ABSTAIN` | `VoteChoice` | Abstenção, com justificativa opcional. |

### Métodos ou funções declarados

Sem operações declaradas nesta unidade.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
