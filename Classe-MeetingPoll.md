Votação aberta pelo presidente numa reunião, com pergunta, descrição, as opções (secreta, troca de voto e resultado parcial) e encerramento; fecha pelo presidente ou no fim da reunião, sem tarefa agendada (closingTime e isClosedAt).

**Camada:** API (model). **Arquivo:** [model/MeetingPoll.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/model/MeetingPoll.java#L17).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador único da votação, gerado automaticamente. |
| `meeting` | `Meeting` | Reunião em que a votação foi aberta. |
| `question` | `String` | Pergunta da votação, de até 150 caracteres. |
| `description` | `String` | Descrição opcional, de até 500 caracteres. |
| `openedBy` | `User` | Presidente que abriu a votação. |
| `openedAt` | `LocalDateTime` | Data e hora da abertura, com a reunião em andamento. |
| `closedAt` | `LocalDateTime` | Data e hora em que o presidente encerrou a votação; nulo quando ela está aberta ou fechou sozinha no término da reunião. |
| `closedBy` | `User` | Presidente que encerrou a votação; nulo quando ela está aberta ou fechou sozinha no término da reunião. |
| `secret` | `boolean` | Votação secreta, escolhida na abertura: ninguém vê quem votou em quê nem a contagem antes do encerramento, a abstenção não leva justificativa e não há resultado parcial. Padrão falso. |
| `allowVoteChange` | `boolean` | Permite trocar o voto enquanto a votação está aberta, escolhido na abertura: o mesmo registro de poll_votes é atualizado e a troca é auditada sem a escolha. Padrão falso. |
| `showPartialResult` | `boolean` | Mostra a contagem a todos enquanto a votação está aberta, escolhido na abertura; não vale para a votação secreta. Padrão falso. |

## Métodos ou funções declarados

### `MeetingPoll`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `MeetingPoll`: Instância de `MeetingPoll` inicializada com as entradas indicadas nesta linha.

### `MeetingPoll`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
- `meeting: Meeting` (Reunião em que a votação foi aberta)
- `question: String` (Pergunta da votação, de até 150 caracteres)
- `description: String` (Descrição opcional, de até 500 caracteres)
- `openedBy: User` (Presidente que abriu a votação)
- `openedAt: LocalDateTime` (Data e hora da abertura, com a reunião em andamento)

#### Retorno
- `MeetingPoll`: Instância de `MeetingPoll` inicializada com as entradas indicadas nesta linha.

### `closingTime`
Obtém o encerramento efetivo da votação, incluindo o término da reunião. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Horário do encerramento manual; na ausência, o cancelamento anterior ao fim da reunião ou o horário final da reunião.

### `isClosedAt`
Confere se a votação está encerrada no instante informado. Visibilidade: público.

#### Entrada
- `now: LocalDateTime` (instante de referência usado no cálculo)

#### Retorno
- `boolean`: True se houve encerramento manual ou se a reunião está ENDED/CANCELED no instante recebido; false caso contrário.

### `getId`
Retorna o campo `id`: identificador único da votação, gerado automaticamente. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador único da votação, gerado automaticamente.

### `setId`
Altera o campo `id`: identificador único da votação, gerado automaticamente. Visibilidade: público.

#### Entrada
- `id: Long` (Identificador único da votação, gerado automaticamente)

#### Retorno
- `void`: sem valor de retorno.

### `getMeeting`
Retorna o campo `meeting`: reunião em que a votação foi aberta. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Meeting`: Reunião em que a votação foi aberta.

### `setMeeting`
Altera o campo `meeting`: reunião em que a votação foi aberta. Visibilidade: público.

#### Entrada
- `meeting: Meeting` (Reunião em que a votação foi aberta)

#### Retorno
- `void`: sem valor de retorno.

### `getQuestion`
Retorna o campo `question`: pergunta da votação, de até 150 caracteres. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Pergunta da votação, de até 150 caracteres.

### `setQuestion`
Altera o campo `question`: pergunta da votação, de até 150 caracteres. Visibilidade: público.

#### Entrada
- `question: String` (Pergunta da votação, de até 150 caracteres)

#### Retorno
- `void`: sem valor de retorno.

### `getDescription`
Retorna o campo `description`: descrição opcional, de até 500 caracteres. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Descrição opcional, de até 500 caracteres.

### `setDescription`
Altera o campo `description`: descrição opcional, de até 500 caracteres. Visibilidade: público.

#### Entrada
- `description: String` (Descrição opcional, de até 500 caracteres)

#### Retorno
- `void`: sem valor de retorno.

### `getOpenedBy`
Retorna o campo `openedBy`: presidente que abriu a votação. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `User`: Presidente que abriu a votação.

### `setOpenedBy`
Altera o campo `openedBy`: presidente que abriu a votação. Visibilidade: público.

#### Entrada
- `openedBy: User` (Presidente que abriu a votação)

#### Retorno
- `void`: sem valor de retorno.

### `getOpenedAt`
Retorna o campo `openedAt`: data e hora da abertura, com a reunião em andamento. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Data e hora da abertura, com a reunião em andamento.

### `setOpenedAt`
Altera o campo `openedAt`: data e hora da abertura, com a reunião em andamento. Visibilidade: público.

#### Entrada
- `openedAt: LocalDateTime` (Data e hora da abertura, com a reunião em andamento)

#### Retorno
- `void`: sem valor de retorno.

### `getClosedAt`
Retorna o campo `closedAt`: data e hora em que o presidente encerrou a votação; nulo quando ela está aberta ou fechou sozinha no término da reunião. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Data e hora em que o presidente encerrou a votação; nulo quando ela está aberta ou fechou sozinha no término da reunião.

### `setClosedAt`
Altera o campo `closedAt`: data e hora em que o presidente encerrou a votação; nulo quando ela está aberta ou fechou sozinha no término da reunião. Visibilidade: público.

#### Entrada
- `closedAt: LocalDateTime` (Data e hora em que o presidente encerrou a votação; nulo quando ela está aberta ou fechou sozinha no término da reunião)

#### Retorno
- `void`: sem valor de retorno.

### `getClosedBy`
Retorna o campo `closedBy`: presidente que encerrou a votação; nulo quando ela está aberta ou fechou sozinha no término da reunião. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `User`: Presidente que encerrou a votação; nulo quando ela está aberta ou fechou sozinha no término da reunião.

### `setClosedBy`
Altera o campo `closedBy`: presidente que encerrou a votação; nulo quando ela está aberta ou fechou sozinha no término da reunião. Visibilidade: público.

#### Entrada
- `closedBy: User` (Presidente que encerrou a votação; nulo quando ela está aberta ou fechou sozinha no término da reunião)

#### Retorno
- `void`: sem valor de retorno.

### `isSecret`
Retorna o indicador `secret`: votação secreta, escolhida na abertura: ninguém vê quem votou em quê nem a contagem antes do encerramento, a abstenção não leva justificativa e não há resultado parcial. Padrão falso. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: Votação secreta, escolhida na abertura: ninguém vê quem votou em quê nem a contagem antes do encerramento, a abstenção não leva justificativa e não há resultado parcial. Padrão falso.

### `setSecret`
Altera o campo `secret`: votação secreta, escolhida na abertura: ninguém vê quem votou em quê nem a contagem antes do encerramento, a abstenção não leva justificativa e não há resultado parcial. Padrão falso. Visibilidade: público.

#### Entrada
- `secret: boolean` (Votação secreta, escolhida na abertura: ninguém vê quem votou em quê nem a contagem antes do encerramento, a abstenção não leva justificativa e não há resultado parcial. Padrão falso)

#### Retorno
- `void`: sem valor de retorno.

### `isAllowVoteChange`
Retorna o indicador `allowVoteChange`: permite trocar o voto enquanto a votação está aberta, escolhido na abertura: o mesmo registro de poll_votes é atualizado e a troca é auditada sem a escolha. Padrão falso. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: Permite trocar o voto enquanto a votação está aberta, escolhido na abertura: o mesmo registro de poll_votes é atualizado e a troca é auditada sem a escolha. Padrão falso.

### `setAllowVoteChange`
Altera o campo `allowVoteChange`: permite trocar o voto enquanto a votação está aberta, escolhido na abertura: o mesmo registro de poll_votes é atualizado e a troca é auditada sem a escolha. Padrão falso. Visibilidade: público.

#### Entrada
- `allowVoteChange: boolean` (Permite trocar o voto enquanto a votação está aberta, escolhido na abertura: o mesmo registro de poll_votes é atualizado e a troca é auditada sem a escolha. Padrão falso)

#### Retorno
- `void`: sem valor de retorno.

### `isShowPartialResult`
Retorna o indicador `showPartialResult`: mostra a contagem a todos enquanto a votação está aberta, escolhido na abertura; não vale para a votação secreta. Padrão falso. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: Mostra a contagem a todos enquanto a votação está aberta, escolhido na abertura; não vale para a votação secreta. Padrão falso.

### `setShowPartialResult`
Altera o campo `showPartialResult`: mostra a contagem a todos enquanto a votação está aberta, escolhido na abertura; não vale para a votação secreta. Padrão falso. Visibilidade: público.

#### Entrada
- `showPartialResult: boolean` (Mostra a contagem a todos enquanto a votação está aberta, escolhido na abertura; não vale para a votação secreta. Padrão falso)

#### Retorno
- `void`: sem valor de retorno.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
