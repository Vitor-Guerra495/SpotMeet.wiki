Acesso à tabela meeting_minutes, inclusive o bloqueio de escrita da ata (findForUpdate) e a leitura das atas de várias reuniões.

**Camada:** API (repository). **Arquivo:** [repository/MeetingMinutesRepository.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/repository/MeetingMinutesRepository.java#L15).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

### `findByMeetingId`
Consulta registros de `MeetingMinutes`, filtrando por identificador da reunião. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)

#### Retorno
- `Optional<MeetingMinutes>`: Optional contendo a ata da reunião recebida; vazio quando não há correspondência.

### `findByMeetingIdIn`
Consulta registros de `MeetingMinutes`, filtrando por identificador da reunião. Visibilidade: público.

#### Entrada
- `meetingIds: Collection<Long>` (identificadores das reuniões consultadas)

#### Retorno
- `List<MeetingMinutes>`: Lista de atas das reuniões cujos ids foram recebidos; vazia quando não há correspondências.

### `findForUpdate`
Consulta o registro pelos identificadores informados e mantém bloqueio de escrita durante a transação. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)

#### Retorno
- `Optional<MeetingMinutes>`: Optional contendo a ata da reunião, bloqueada para escrita; vazio quando não há correspondência.

## Operações herdadas usadas nas sequências

A interface herda as operações do Spring Data JPA. T é `MeetingMinutes`, ID é `Long` e S é um subtipo de T. Não são métodos reimplementados pelo serviço.

| Operação herdada | Entradas | Saída |
|---|---|---|
| `save` | `entity: S`: instância de `MeetingMinutes` a inserir ou atualizar. | `S`: entidade persistida, incluindo o identificador atribuído quando aplicável. |
| `saveAll` | `entities: Iterable<S>`: conjunto de entidades a inserir ou atualizar. | `List<S>`: entidades resultantes da persistência. |
| `findById` | `id: Long`: identificador de `MeetingMinutes` procurado. | `Optional<MeetingMinutes>`: entidade encontrada, ou Optional vazio quando não existe. |
| `delete` | `entity: MeetingMinutes`: entidade cujo registro será removido. | `void`: sem valor de retorno; remove o registro indicado. |
| `deleteAll` | `entities: Iterable<? extends MeetingMinutes>`: entidades a remover; sem argumento, abrange todos os registros dessa entidade. | `void`: sem valor de retorno após a exclusão solicitada. |
| `deleteAllInBatch` | Nenhuma entrada: abrange todos os registros de `MeetingMinutes`. | `void`: sem valor de retorno; executa a exclusão em lote. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
