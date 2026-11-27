Acesso à tabela minutes_responses: respostas da rodada, respostas do usuário, conferência de resposta repetida e exclusão das respostas no reenvio.

**Camada:** API (repository). **Arquivo:** [repository/MinutesResponseRepository.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/repository/MinutesResponseRepository.java#L13).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

### `findByMinutesIdOrderByRespondedAtAsc`
Consulta registros de `MinutesResponse`, filtrando por identificador da ata; ordena por instante em que a resposta foi registrada em ordem crescente. Visibilidade: público.

#### Entrada
- `minutesId: Long` (identificador da ata)

#### Retorno
- `List<MinutesResponse>`: Lista de respostas à ata, por instante de resposta crescente; vazia quando não há correspondências.

### `findByMinutesIdInAndUserId`
Consulta registros de `MinutesResponse`, filtrando por identificador da ata, identificador da conta de usuário. Visibilidade: público.

#### Entrada
- `minutesIds: Collection<Long>` (identificadores das atas)
- `userId: Long` (identificador da conta de usuário)

#### Retorno
- `List<MinutesResponse>`: Lista de respostas da pessoa às atas recebidas; vazia quando não há correspondências.

### `existsByMinutesIdAndUserId`
Verifica a existência de registros de `MinutesResponse`, filtrando por identificador da ata, identificador da conta de usuário. Visibilidade: público.

#### Entrada
- `minutesId: Long` (identificador da ata)
- `userId: Long` (identificador da conta de usuário)

#### Retorno
- `boolean`: True quando existe resposta da pessoa à ata recebida; false caso contrário.

### `deleteByMinutesId`
Remove registros de `MinutesResponse`, filtrando por identificador da ata. Visibilidade: público.

#### Entrada
- `minutesId: Long` (identificador da ata)

#### Retorno
- `void`: sem valor de retorno.

## Operações herdadas usadas nas sequências

A interface herda as operações do Spring Data JPA. T é `MinutesResponse`, ID é `Long` e S é um subtipo de T. Não são métodos reimplementados pelo serviço.

| Operação herdada | Entradas | Saída |
|---|---|---|
| `save` | `entity: S`: instância de `MinutesResponse` a inserir ou atualizar. | `S`: entidade persistida, incluindo o identificador atribuído quando aplicável. |
| `saveAll` | `entities: Iterable<S>`: conjunto de entidades a inserir ou atualizar. | `List<S>`: entidades resultantes da persistência. |
| `findById` | `id: Long`: identificador de `MinutesResponse` procurado. | `Optional<MinutesResponse>`: entidade encontrada, ou Optional vazio quando não existe. |
| `delete` | `entity: MinutesResponse`: entidade cujo registro será removido. | `void`: sem valor de retorno; remove o registro indicado. |
| `deleteAll` | `entities: Iterable<? extends MinutesResponse>`: entidades a remover; sem argumento, abrange todos os registros dessa entidade. | `void`: sem valor de retorno após a exclusão solicitada. |
| `deleteAllInBatch` | Nenhuma entrada: abrange todos os registros de `MinutesResponse`. | `void`: sem valor de retorno; executa a exclusão em lote. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
