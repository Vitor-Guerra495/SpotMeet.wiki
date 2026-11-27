Pergunta (até 150 caracteres), descrição opcional (até 500) e opções de uma nova votação (secreta, troca de voto e resultado parcial), com as validações.

**Camada:** API (dto). **Arquivo:** [dto/PollRequestDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/PollRequestDTO.java#L7).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `question` | `String` | Pergunta submetida à votação. |
| `description` | `String` | Descrição da votação a abrir. |
| `secret` | `boolean` | Votação secreta escolhida pelo presidente: ninguém vê quem votou em quê nem a contagem antes do encerramento. |
| `allowVoteChange` | `boolean` | Permite trocar o voto enquanto a votação estiver aberta. |
| `showPartialResult` | `boolean` | Mostra a contagem a todos enquanto a votação está aberta; ignorado na votação secreta. |

## Métodos ou funções declarados

### `PollRequestDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `PollRequestDTO`: Instância de `PollRequestDTO` inicializada com as entradas indicadas nesta linha.

### `getQuestion`
Retorna o campo `question`: pergunta submetida à votação. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Pergunta submetida à votação.

### `setQuestion`
Altera o campo `question`: pergunta submetida à votação. Visibilidade: público.

#### Entrada
- `question: String` (Pergunta submetida à votação)

#### Retorno
- `void`: sem valor de retorno.

### `getDescription`
Retorna o campo `description`: descrição da votação a abrir. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Descrição da votação a abrir.

### `setDescription`
Altera o campo `description`: descrição da votação a abrir. Visibilidade: público.

#### Entrada
- `description: String` (Descrição da votação a abrir)

#### Retorno
- `void`: sem valor de retorno.

### `isSecret`
Retorna o indicador `secret`: votação secreta escolhida pelo presidente: ninguém vê quem votou em quê nem a contagem antes do encerramento. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: Votação secreta escolhida pelo presidente: ninguém vê quem votou em quê nem a contagem antes do encerramento.

### `setSecret`
Altera o campo `secret`: votação secreta escolhida pelo presidente: ninguém vê quem votou em quê nem a contagem antes do encerramento. Visibilidade: público.

#### Entrada
- `secret: boolean` (Votação secreta escolhida pelo presidente: ninguém vê quem votou em quê nem a contagem antes do encerramento)

#### Retorno
- `void`: sem valor de retorno.

### `isAllowVoteChange`
Retorna o indicador `allowVoteChange`: permite trocar o voto enquanto a votação estiver aberta. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: Permite trocar o voto enquanto a votação estiver aberta.

### `setAllowVoteChange`
Altera o campo `allowVoteChange`: permite trocar o voto enquanto a votação estiver aberta. Visibilidade: público.

#### Entrada
- `allowVoteChange: boolean` (Permite trocar o voto enquanto a votação estiver aberta)

#### Retorno
- `void`: sem valor de retorno.

### `isShowPartialResult`
Retorna o indicador `showPartialResult`: mostra a contagem a todos enquanto a votação está aberta; ignorado na votação secreta. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: Mostra a contagem a todos enquanto a votação está aberta; ignorado na votação secreta.

### `setShowPartialResult`
Altera o campo `showPartialResult`: mostra a contagem a todos enquanto a votação está aberta; ignorado na votação secreta. Visibilidade: público.

#### Entrada
- `showPartialResult: boolean` (Mostra a contagem a todos enquanto a votação está aberta; ignorado na votação secreta)

#### Retorno
- `void`: sem valor de retorno.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
