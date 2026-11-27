Acesso à tabela meeting_series.

**Camada:** API (repository). **Arquivo:** [repository/MeetingSeriesRepository.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/repository/MeetingSeriesRepository.java#L9).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

### `findByFinishedFalse`
Consulta séries de reunião que ainda não foram finalizadas. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `List<MeetingSeries>`: Lista de séries ainda não marcadas como concluídas; vazia quando não há correspondências.

### `existsByAttachmentId`
Verifica a existência de registros de `MeetingSeries`, filtrando por identificador de anexo da pauta. Visibilidade: público.

#### Entrada
- `fileId: Long` (identificador do arquivo)

#### Retorno
- `boolean`: True quando existe série que utiliza o anexo recebido; false caso contrário.

## Operações herdadas usadas nas sequências

A interface herda as operações do Spring Data JPA. T é `MeetingSeries`, ID é `Long` e S é um subtipo de T. Não são métodos reimplementados pelo serviço.

| Operação herdada | Entradas | Saída |
|---|---|---|
| `save` | `entity: S`: instância de `MeetingSeries` a inserir ou atualizar. | `S`: entidade persistida, incluindo o identificador atribuído quando aplicável. |
| `saveAll` | `entities: Iterable<S>`: conjunto de entidades a inserir ou atualizar. | `List<S>`: entidades resultantes da persistência. |
| `findById` | `id: Long`: identificador de `MeetingSeries` procurado. | `Optional<MeetingSeries>`: entidade encontrada, ou Optional vazio quando não existe. |
| `delete` | `entity: MeetingSeries`: entidade cujo registro será removido. | `void`: sem valor de retorno; remove o registro indicado. |
| `deleteAll` | `entities: Iterable<? extends MeetingSeries>`: entidades a remover; sem argumento, abrange todos os registros dessa entidade. | `void`: sem valor de retorno após a exclusão solicitada. |
| `deleteAllInBatch` | Nenhuma entrada: abrange todos os registros de `MeetingSeries`. | `void`: sem valor de retorno; executa a exclusão em lote. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
