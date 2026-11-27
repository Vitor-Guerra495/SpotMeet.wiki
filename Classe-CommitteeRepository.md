Acesso à tabela committees, incluindo existsByNormalizedName (duplicidade sem diferenciar caixa e espaços extras).

**Camada:** API (repository). **Arquivo:** [repository/CommitteeRepository.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/repository/CommitteeRepository.java#L13).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

### `existsByNormalizedName`
Confere duplicidade do nome normalizado, no escopo definido pelos parâmetros da consulta. Visibilidade: público.

#### Entrada
- `organizationId: Long` (identificador da organização)
- `name: String` (nome de exibição)
- `spaces: String` (expressão usada para normalizar espaços na consulta)
- `excludedId: Long` (identificador ignorado na busca de duplicidade por ser o registro em edição)

#### Retorno
- `boolean`: True quando existe outra comissão da organização com o mesmo nome normalizado, desconsiderando maiúsculas e o id excluído quando informado; false caso contrário.

### `findByOrganization`
Consulta registros de `Committee`, filtrando por `ganization`. Visibilidade: público.

#### Entrada
- `organization: Organization` (organização cujas comissões são procuradas)

#### Retorno
- `List<Committee>`: Lista de comissões associadas à entidade de organização recebida; vazia quando não há correspondências.

### `findByOrganizationId`
Consulta registros de `Committee`, filtrando por `ganizationId`. Visibilidade: público.

#### Entrada
- `organizationId: Long` (identificador da organização)

#### Retorno
- `List<Committee>`: Lista de comissões da organização recebida; vazia quando não há correspondências.

### `findByOrganizationIdOrderByNameAsc`
Consulta registros de `Committee`, filtrando por `ganizationId`; ordena por nome de exibição em ordem crescente. Visibilidade: público.

#### Entrada
- `organizationId: Long` (identificador da organização)

#### Retorno
- `List<Committee>`: Lista de comissões da organização em ordem crescente de nome; vazia quando não há correspondências.

### `findByIdAndOrganizationId`
Consulta registros de `Committee`, filtrando por identificador do registro, `ganizationId`. Visibilidade: público.

#### Entrada
- `id: Long` (identificador do registro)
- `organizationId: Long` (identificador da organização)

#### Retorno
- `Optional<Committee>`: Optional contendo a comissão cujo id e organização correspondem aos parâmetros; vazio quando não há correspondência.

### `existsByOrganizationIdAndName`
Verifica a existência de registros de `Committee`, filtrando por `ganizationId`, nome de exibição. Visibilidade: público.

#### Entrada
- `organizationId: Long` (identificador da organização)
- `name: String` (nome de exibição)

#### Retorno
- `boolean`: True quando existe comissão com nome e organização correspondentes aos parâmetros; false caso contrário.

### `findByOrganizationIdAndName`
Consulta registros de `Committee`, filtrando por `ganizationId`, nome de exibição. Visibilidade: público.

#### Entrada
- `organizationId: Long` (identificador da organização)
- `name: String` (nome de exibição)

#### Retorno
- `Optional<Committee>`: Optional contendo a comissão com nome e organização correspondentes aos parâmetros; vazio quando não há correspondência.

## Operações herdadas usadas nas sequências

A interface herda as operações do Spring Data JPA. T é `Committee`, ID é `Long` e S é um subtipo de T. Não são métodos reimplementados pelo serviço.

| Operação herdada | Entradas | Saída |
|---|---|---|
| `save` | `entity: S`: instância de `Committee` a inserir ou atualizar. | `S`: entidade persistida, incluindo o identificador atribuído quando aplicável. |
| `saveAll` | `entities: Iterable<S>`: conjunto de entidades a inserir ou atualizar. | `List<S>`: entidades resultantes da persistência. |
| `findById` | `id: Long`: identificador de `Committee` procurado. | `Optional<Committee>`: entidade encontrada, ou Optional vazio quando não existe. |
| `delete` | `entity: Committee`: entidade cujo registro será removido. | `void`: sem valor de retorno; remove o registro indicado. |
| `deleteAll` | `entities: Iterable<? extends Committee>`: entidades a remover; sem argumento, abrange todos os registros dessa entidade. | `void`: sem valor de retorno após a exclusão solicitada. |
| `deleteAllInBatch` | Nenhuma entrada: abrange todos os registros de `Committee`. | `void`: sem valor de retorno; executa a exclusão em lote. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
