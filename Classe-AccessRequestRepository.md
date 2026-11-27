Acesso à tabela access_requests: lista e apaga as solicitações da organização excluída.

**Camada:** API (repository). **Arquivo:** [repository/AccessRequestRepository.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/repository/AccessRequestRepository.java#L16).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

### `findOrganizationIdById`
Obtém o identificador da organização à qual pertence o pedido de acesso. Visibilidade: público.

#### Entrada
- `id: Long` (identificador do registro)

#### Retorno
- `Optional<Long>`: Optional contendo o id da organização à qual pertence a solicitação informada; vazio quando não há correspondência.

### `findByOrganizationIdAndStatus`
Consulta registros de `AccessRequest`, filtrando por `ganizationId`, situação do registro. Visibilidade: público.

#### Entrada
- `organizationId: Long` (identificador da organização)
- `status: AccessRequestStatus` (situação do registro)

#### Retorno
- `List<AccessRequest>`: Lista de solicitações da organização na situação recebida; vazia quando não há correspondências.

### `existsByUserIdAndOrganizationIdAndStatus`
Verifica a existência de registros de `AccessRequest`, filtrando por identificador da conta de usuário, `ganizationId`, situação do registro. Visibilidade: público.

#### Entrada
- `userId: Long` (identificador da conta de usuário)
- `organizationId: Long` (identificador da organização)
- `status: AccessRequestStatus` (situação do registro)

#### Retorno
- `boolean`: True quando existe solicitação dessa pessoa para a organização na situação recebida; false caso contrário.

### `findByUserIdAndOrganizationId`
Consulta registros de `AccessRequest`, filtrando por identificador da conta de usuário, `ganizationId`. Visibilidade: público.

#### Entrada
- `userId: Long` (identificador da conta de usuário)
- `organizationId: Long` (identificador da organização)

#### Retorno
- `List<AccessRequest>`: Lista de solicitações da pessoa para a organização recebida; vazia quando não há correspondências.

### `findByUserId`
Consulta registros de `AccessRequest`, filtrando por identificador da conta de usuário. Visibilidade: público.

#### Entrada
- `userId: Long` (identificador da conta de usuário)

#### Retorno
- `List<AccessRequest>`: Lista de solicitações da pessoa recebida; vazia quando não há correspondências.

### `findByOrganizationId`
Consulta registros de `AccessRequest`, filtrando por `ganizationId`. Visibilidade: público.

#### Entrada
- `organizationId: Long` (identificador da organização)

#### Retorno
- `List<AccessRequest>`: Lista de solicitações da organização recebida; vazia quando não há correspondências.

## Operações herdadas usadas nas sequências

A interface herda as operações do Spring Data JPA. T é `AccessRequest`, ID é `Long` e S é um subtipo de T. Não são métodos reimplementados pelo serviço.

| Operação herdada | Entradas | Saída |
|---|---|---|
| `save` | `entity: S`: instância de `AccessRequest` a inserir ou atualizar. | `S`: entidade persistida, incluindo o identificador atribuído quando aplicável. |
| `saveAll` | `entities: Iterable<S>`: conjunto de entidades a inserir ou atualizar. | `List<S>`: entidades resultantes da persistência. |
| `findById` | `id: Long`: identificador de `AccessRequest` procurado. | `Optional<AccessRequest>`: entidade encontrada, ou Optional vazio quando não existe. |
| `delete` | `entity: AccessRequest`: entidade cujo registro será removido. | `void`: sem valor de retorno; remove o registro indicado. |
| `deleteAll` | `entities: Iterable<? extends AccessRequest>`: entidades a remover; sem argumento, abrange todos os registros dessa entidade. | `void`: sem valor de retorno após a exclusão solicitada. |
| `deleteAllInBatch` | Nenhuma entrada: abrange todos os registros de `AccessRequest`. | `void`: sem valor de retorno; executa a exclusão em lote. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
