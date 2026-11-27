Acesso à tabela minutes_versions: versões reprovadas de uma ata, em ordem de número, e quantas já foram guardadas.

**Camada:** API (repository). **Arquivo:** [repository/MinutesVersionRepository.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/repository/MinutesVersionRepository.java#L9).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

### `findByMinutesIdOrderByNumberAsc`
Consulta registros de `MinutesVersion`, filtrando por identificador da ata; ordena por `number` em ordem crescente. Visibilidade: público.

#### Entrada
- `minutesId: Long` (identificador da ata)

#### Retorno
- `List<MinutesVersion>`: Lista de versões reprovadas da ata, por número crescente; vazia quando não há correspondências.

### `countByMinutesId`
Conta registros de `MinutesVersion`, filtrando por identificador da ata. Visibilidade: público.

#### Entrada
- `minutesId: Long` (identificador da ata)

#### Retorno
- `long`: Quantidade de versões reprovadas já guardadas da ata; zero quando não há correspondências.

## Operações herdadas usadas nas sequências

A interface herda as operações do Spring Data JPA. T é `MinutesVersion`, ID é `Long` e S é um subtipo de T. Não são métodos reimplementados pelo serviço.

| Operação herdada | Entradas | Saída |
|---|---|---|
| `save` | `entity: S`: instância de `MinutesVersion` a inserir ou atualizar. | `S`: entidade persistida, incluindo o identificador atribuído quando aplicável. |
| `saveAll` | `entities: Iterable<S>`: conjunto de entidades a inserir ou atualizar. | `List<S>`: entidades resultantes da persistência. |
| `findById` | `id: Long`: identificador de `MinutesVersion` procurado. | `Optional<MinutesVersion>`: entidade encontrada, ou Optional vazio quando não existe. |
| `delete` | `entity: MinutesVersion`: entidade cujo registro será removido. | `void`: sem valor de retorno; remove o registro indicado. |
| `deleteAll` | `entities: Iterable<? extends MinutesVersion>`: entidades a remover; sem argumento, abrange todos os registros dessa entidade. | `void`: sem valor de retorno após a exclusão solicitada. |
| `deleteAllInBatch` | Nenhuma entrada: abrange todos os registros de `MinutesVersion`. | `void`: sem valor de retorno; executa a exclusão em lote. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
