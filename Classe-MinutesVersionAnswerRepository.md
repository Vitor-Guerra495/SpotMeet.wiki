Acesso à tabela minutes_version_answers: respostas dadas às versões reprovadas, em ordem de resposta.

**Camada:** API (repository). **Arquivo:** [repository/MinutesVersionAnswerRepository.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/repository/MinutesVersionAnswerRepository.java#L10).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

### `findByVersionIdInOrderByRespondedAtAsc`
Consulta registros de `MinutesVersionAnswer`, filtrando por identificador de identificador de versão do recurso; ordena por instante em que a resposta foi registrada em ordem crescente. Visibilidade: público.

#### Entrada
- `versionIds: Collection<Long>` (identificadores das versões reprovadas da ata)

#### Retorno
- `List<MinutesVersionAnswer>`: Lista de respostas dadas às versões recebidas, por instante de resposta crescente; vazia quando não há correspondências.

## Operações herdadas usadas nas sequências

A interface herda as operações do Spring Data JPA. T é `MinutesVersionAnswer`, ID é `Long` e S é um subtipo de T. Não são métodos reimplementados pelo serviço.

| Operação herdada | Entradas | Saída |
|---|---|---|
| `save` | `entity: S`: instância de `MinutesVersionAnswer` a inserir ou atualizar. | `S`: entidade persistida, incluindo o identificador atribuído quando aplicável. |
| `saveAll` | `entities: Iterable<S>`: conjunto de entidades a inserir ou atualizar. | `List<S>`: entidades resultantes da persistência. |
| `findById` | `id: Long`: identificador de `MinutesVersionAnswer` procurado. | `Optional<MinutesVersionAnswer>`: entidade encontrada, ou Optional vazio quando não existe. |
| `delete` | `entity: MinutesVersionAnswer`: entidade cujo registro será removido. | `void`: sem valor de retorno; remove o registro indicado. |
| `deleteAll` | `entities: Iterable<? extends MinutesVersionAnswer>`: entidades a remover; sem argumento, abrange todos os registros dessa entidade. | `void`: sem valor de retorno após a exclusão solicitada. |
| `deleteAllInBatch` | Nenhuma entrada: abrange todos os registros de `MinutesVersionAnswer`. | `void`: sem valor de retorno; executa a exclusão em lote. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
