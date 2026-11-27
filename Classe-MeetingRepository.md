Acesso à tabela meetings.

**Camada:** API (repository). **Arquivo:** [repository/MeetingRepository.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/repository/MeetingRepository.java#L10).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

### `findByCommitteeIdOrderByStartsAtDesc`
Consulta registros de `Meeting`, filtrando por identificador da comissão; ordena por data e hora local de início da reunião em ordem decrescente. Visibilidade: público.

#### Entrada
- `committeeId: Long` (identificador da comissão)

#### Retorno
- `List<Meeting>`: Lista de reuniões da comissão, por início decrescente; vazia quando não há correspondências.

### `findBySeriesIdOrderByStartsAtAsc`
Consulta registros de `Meeting`, filtrando por identificador da série; ordena por data e hora local de início da reunião em ordem crescente. Visibilidade: público.

#### Entrada
- `seriesId: Long` (identificador da série)

#### Retorno
- `List<Meeting>`: Lista de reuniões da série, por início crescente; vazia quando não há correspondências.

### `existsByAttachmentId`
Verifica a existência de registros de `Meeting`, filtrando por identificador de anexo da pauta. Visibilidade: público.

#### Entrada
- `fileId: Long` (identificador do arquivo)

#### Retorno
- `boolean`: True quando existe reunião que utiliza o anexo recebido; false caso contrário.

### `existsByCommitteeIdAndTitleIgnoreCaseAndStartsAtAndEndsAtAndCanceledAtIsNull`
Verifica se a comissão já tem uma reunião não cancelada com o mesmo título, sem diferença de maiúsculas, e o mesmo início e término (reunião repetida). Visibilidade: público.

#### Entrada
- `committeeId: Long` (identificador da comissão)
- `title: String` (título apresentado)
- `startsAt: LocalDateTime` (data e hora local de início da reunião)
- `endsAt: LocalDateTime` (data e hora local de término da reunião)

#### Retorno
- `boolean`: True quando a comissão já tem uma reunião não cancelada com o mesmo título, sem diferença de maiúsculas, e o mesmo início e término; false caso contrário.

## Operações herdadas usadas nas sequências

A interface herda as operações do Spring Data JPA. T é `Meeting`, ID é `Long` e S é um subtipo de T. Não são métodos reimplementados pelo serviço.

| Operação herdada | Entradas | Saída |
|---|---|---|
| `save` | `entity: S`: instância de `Meeting` a inserir ou atualizar. | `S`: entidade persistida, incluindo o identificador atribuído quando aplicável. |
| `saveAll` | `entities: Iterable<S>`: conjunto de entidades a inserir ou atualizar. | `List<S>`: entidades resultantes da persistência. |
| `findById` | `id: Long`: identificador de `Meeting` procurado. | `Optional<Meeting>`: entidade encontrada, ou Optional vazio quando não existe. |
| `delete` | `entity: Meeting`: entidade cujo registro será removido. | `void`: sem valor de retorno; remove o registro indicado. |
| `deleteAll` | `entities: Iterable<? extends Meeting>`: entidades a remover; sem argumento, abrange todos os registros dessa entidade. | `void`: sem valor de retorno após a exclusão solicitada. |
| `deleteAllInBatch` | Nenhuma entrada: abrange todos os registros de `Meeting`. | `void`: sem valor de retorno; executa a exclusão em lote. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
