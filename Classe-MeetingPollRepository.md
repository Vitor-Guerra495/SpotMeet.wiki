Acesso à tabela meeting_polls, inclusive o bloqueio de escrita da votação que serializa os votos, as trocas e o encerramento.

**Camada:** API (repository). **Arquivo:** [repository/MeetingPollRepository.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/repository/MeetingPollRepository.java#L14).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

### `findByMeetingIdOrderByOpenedAtAsc`
Consulta registros de `MeetingPoll`, filtrando por identificador da reunião; ordena por instante de abertura da votação em ordem crescente. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)

#### Retorno
- `List<MeetingPoll>`: Lista de votações da reunião por abertura crescente; vazia quando não há correspondências.

### `findForUpdate`
Consulta o registro pelos identificadores informados e mantém bloqueio de escrita durante a transação. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `pollId: Long` (identificador da votação)

#### Retorno
- `Optional<MeetingPoll>`: Optional contendo a votação cujos ids de votação e reunião correspondem aos parâmetros, bloqueada para escrita; vazio quando não há correspondência.

## Operações herdadas usadas nas sequências

A interface herda as operações do Spring Data JPA. T é `MeetingPoll`, ID é `Long` e S é um subtipo de T. Não são métodos reimplementados pelo serviço.

| Operação herdada | Entradas | Saída |
|---|---|---|
| `save` | `entity: S`: instância de `MeetingPoll` a inserir ou atualizar. | `S`: entidade persistida, incluindo o identificador atribuído quando aplicável. |
| `saveAll` | `entities: Iterable<S>`: conjunto de entidades a inserir ou atualizar. | `List<S>`: entidades resultantes da persistência. |
| `findById` | `id: Long`: identificador de `MeetingPoll` procurado. | `Optional<MeetingPoll>`: entidade encontrada, ou Optional vazio quando não existe. |
| `delete` | `entity: MeetingPoll`: entidade cujo registro será removido. | `void`: sem valor de retorno; remove o registro indicado. |
| `deleteAll` | `entities: Iterable<? extends MeetingPoll>`: entidades a remover; sem argumento, abrange todos os registros dessa entidade. | `void`: sem valor de retorno após a exclusão solicitada. |
| `deleteAllInBatch` | Nenhuma entrada: abrange todos os registros de `MeetingPoll`. | `void`: sem valor de retorno; executa a exclusão em lote. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
