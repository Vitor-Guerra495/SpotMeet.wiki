Acesso à tabela meeting_participants, inclusive o bloqueio de escrita do participante e a contagem de convites sem resposta.

**Camada:** API (repository). **Arquivo:** [repository/MeetingParticipantRepository.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/repository/MeetingParticipantRepository.java#L17).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

### `findByMeetingIdOrderByUserNameAsc`
Consulta registros de `MeetingParticipant`, filtrando por identificador da reunião; ordena por nome do usuário em ordem crescente. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)

#### Retorno
- `List<MeetingParticipant>`: Lista de registros de participação da reunião, por nome da pessoa crescente; vazia quando não há correspondências.

### `findByMeetingIdIn`
Consulta registros de `MeetingParticipant`, filtrando por identificador da reunião. Visibilidade: público.

#### Entrada
- `meetingIds: Collection<Long>` (identificadores das reuniões consultadas)

#### Retorno
- `List<MeetingParticipant>`: Lista de registros de participação das reuniões recebidas; vazia quando não há correspondências.

### `findByMeetingIdAndUserId`
Consulta registros de `MeetingParticipant`, filtrando por identificador da reunião, identificador da conta de usuário. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `userId: Long` (identificador da conta de usuário)

#### Retorno
- `Optional<MeetingParticipant>`: Optional contendo o registro de participação da pessoa na reunião; vazio quando não há correspondência.

### `findByUserIdAndMeetingStartsAtAfter`
Consulta os convites da pessoa para reuniões que começam depois do instante recebido, apagados na exclusão da conta. Visibilidade: público.

#### Entrada
- `userId: Long` (identificador da conta de usuário)
- `time: LocalDateTime` (instante da exclusão: só as reuniões que começam depois dele)

#### Retorno
- `List<MeetingParticipant>`: Lista de convites da pessoa para reuniões que começam depois do instante recebido; vazia quando não há correspondências.

### `findForUpdate`
Consulta o registro pelos identificadores informados e mantém bloqueio de escrita durante a transação. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `userId: Long` (identificador da conta de usuário)

#### Retorno
- `Optional<MeetingParticipant>`: Optional contendo o registro de participação da pessoa na reunião, bloqueado para escrita; vazio quando não há correspondência.

### `findActiveByUser`
Consulta participações do usuário em reuniões ativas, para montar sua lista de reuniões. Visibilidade: público.

#### Entrada
- `userId: Long` (identificador da conta de usuário)
- `status: CommitteeMembershipStatus` (situação do registro)

#### Retorno
- `List<MeetingParticipant>`: Lista de convites da pessoa em comissões onde seu vínculo está na situação recebida, por início de reunião decrescente; vazia quando não há correspondências.

### `findEnteredByUser`
Consulta participações do usuário com entrada registrada para o relatório individual. Visibilidade: público.

#### Entrada
- `userId: Long` (identificador da conta de usuário)

#### Retorno
- `List<MeetingParticipant>`: Lista de participações da pessoa com entrada registrada, por início de reunião decrescente; vazia quando não há correspondências.

### `countPending`
Conta convites sem resposta do usuário em reuniões ainda disponíveis. Visibilidade: público.

#### Entrada
- `userId: Long` (identificador da conta de usuário)
- `pending: MeetingParticipant.InvitationResponse` (valor da resposta de convite que será contado como pendente)
- `now: LocalDateTime` (instante de referência usado no cálculo)
- `status: CommitteeMembershipStatus` (situação do registro)

#### Retorno
- `long`: Quantidade de convites da pessoa na resposta recebida, para reuniões não canceladas com fim posterior a now, em comissões onde seu vínculo tem a situação recebida; zero quando não há correspondências.

## Operações herdadas usadas nas sequências

A interface herda as operações do Spring Data JPA. T é `MeetingParticipant`, ID é `Long` e S é um subtipo de T. Não são métodos reimplementados pelo serviço.

| Operação herdada | Entradas | Saída |
|---|---|---|
| `save` | `entity: S`: instância de `MeetingParticipant` a inserir ou atualizar. | `S`: entidade persistida, incluindo o identificador atribuído quando aplicável. |
| `saveAll` | `entities: Iterable<S>`: conjunto de entidades a inserir ou atualizar. | `List<S>`: entidades resultantes da persistência. |
| `findById` | `id: Long`: identificador de `MeetingParticipant` procurado. | `Optional<MeetingParticipant>`: entidade encontrada, ou Optional vazio quando não existe. |
| `delete` | `entity: MeetingParticipant`: entidade cujo registro será removido. | `void`: sem valor de retorno; remove o registro indicado. |
| `deleteAll` | `entities: Iterable<? extends MeetingParticipant>`: entidades a remover; sem argumento, abrange todos os registros dessa entidade. | `void`: sem valor de retorno após a exclusão solicitada. |
| `deleteAllInBatch` | Nenhuma entrada: abrange todos os registros de `MeetingParticipant`. | `void`: sem valor de retorno; executa a exclusão em lote. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
