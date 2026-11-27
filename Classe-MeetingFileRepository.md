Acesso à tabela meeting_files e exclusão dos arquivos sem uso.

**Camada:** API (repository). **Arquivo:** [repository/MeetingFileRepository.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/repository/MeetingFileRepository.java#L12).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

### `deleteUnusedBefore`
Exclui anexos anteriores ao instante informado que não são usados por reunião nem por série. Visibilidade: público.

#### Entrada
- `before: LocalDateTime` (valor anterior)

#### Retorno
- `int`: Quantidade de arquivos apagados, criados antes do limite e sem referência de reunião ou série; zero quando nenhum foi apagado.

## Operações herdadas usadas nas sequências

A interface herda as operações do Spring Data JPA. T é `MeetingFile`, ID é `Long` e S é um subtipo de T. Não são métodos reimplementados pelo serviço.

| Operação herdada | Entradas | Saída |
|---|---|---|
| `save` | `entity: S`: instância de `MeetingFile` a inserir ou atualizar. | `S`: entidade persistida, incluindo o identificador atribuído quando aplicável. |
| `saveAll` | `entities: Iterable<S>`: conjunto de entidades a inserir ou atualizar. | `List<S>`: entidades resultantes da persistência. |
| `findById` | `id: Long`: identificador de `MeetingFile` procurado. | `Optional<MeetingFile>`: entidade encontrada, ou Optional vazio quando não existe. |
| `delete` | `entity: MeetingFile`: entidade cujo registro será removido. | `void`: sem valor de retorno; remove o registro indicado. |
| `deleteAll` | `entities: Iterable<? extends MeetingFile>`: entidades a remover; sem argumento, abrange todos os registros dessa entidade. | `void`: sem valor de retorno após a exclusão solicitada. |
| `deleteAllInBatch` | Nenhuma entrada: abrange todos os registros de `MeetingFile`. | `void`: sem valor de retorno; executa a exclusão em lote. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
