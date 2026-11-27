Escolha do voto e justificativa opcional (até 280 caracteres), com as validações.

**Camada:** API (dto). **Arquivo:** [dto/PollVoteDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/PollVoteDTO.java#L8).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `choice` | `VoteChoice` | Escolha do voto: sim, não ou abstenção. |
| `justification` | `String` | Justificativa opcional da abstenção, desconsiderada nos votos sim e não. |

## Métodos ou funções declarados

### `PollVoteDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `PollVoteDTO`: Instância de `PollVoteDTO` inicializada com as entradas indicadas nesta linha.

### `getChoice`
Retorna o campo `choice`: escolha do voto: sim, não ou abstenção. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `VoteChoice`: Escolha do voto: sim, não ou abstenção.

### `setChoice`
Altera o campo `choice`: escolha do voto: sim, não ou abstenção. Visibilidade: público.

#### Entrada
- `choice: VoteChoice` (Escolha do voto: sim, não ou abstenção)

#### Retorno
- `void`: sem valor de retorno.

### `getJustification`
Retorna o campo `justification`: justificativa opcional da abstenção, desconsiderada nos votos sim e não. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Justificativa opcional da abstenção, desconsiderada nos votos sim e não.

### `setJustification`
Altera o campo `justification`: justificativa opcional da abstenção, desconsiderada nos votos sim e não. Visibilidade: público.

#### Entrada
- `justification: String` (Justificativa opcional da abstenção, desconsiderada nos votos sim e não)

#### Retorno
- `void`: sem valor de retorno.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
