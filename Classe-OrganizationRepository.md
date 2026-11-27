Acesso à tabela organizations: bloqueios de tabela e de linha, consultas de unicidade por nome, chave e CNPJ e listagem com o dono.

**Camada:** API (repository). **Arquivo:** [repository/OrganizationRepository.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/repository/OrganizationRepository.java#L18).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

### `findByIdForUpdate`
Consulta a organização pelo identificador com bloqueio de escrita durante a transação. Visibilidade: público.

#### Entrada
- `id: Long` (identificador do registro)

#### Retorno
- `Optional<Organization>`: Optional contendo a organização do id recebido, após reservar acesso de escrita e bloquear a linha; vazio quando não há correspondência.

### `lockForWrite`
Obtém bloqueio de escrita na tabela de organizações para serializar alterações concorrentes. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `findLockedById`
Consulta a organização pelo identificador durante a operação protegida pelo bloqueio. Visibilidade: público.

#### Entrada
- `id: Long` (identificador do registro)

#### Retorno
- `Optional<Organization>`: Optional contendo a organização do id recebido, bloqueada para escrita; vazio quando não há correspondência.

### `lockForUniquenessCheck`
Obtém bloqueio na tabela de organizações antes de conferir nome, chave ou CNPJ duplicados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `existsByNormalizedName`
Confere duplicidade do nome normalizado, no escopo definido pelos parâmetros da consulta. Visibilidade: público.

#### Entrada
- `name: String` (nome de exibição)
- `spaces: String` (expressão usada para normalizar espaços na consulta)
- `excludedId: Long` (identificador ignorado na busca de duplicidade por ser o registro em edição)

#### Retorno
- `boolean`: True quando existe organização com o mesmo nome normalizado, desconsiderando maiúsculas e o id excluído quando informado; false caso contrário.

### `existsByNormalizedAccessKey`
Confere duplicidade da chave de acesso normalizada, desconsiderando a organização em edição. Visibilidade: público.

#### Entrada
- `accessKey: String` (chave pública de acesso à organização, com prefixo #)
- `spaces: String` (expressão usada para normalizar espaços na consulta)
- `excludedId: Long` (identificador ignorado na busca de duplicidade por ser o registro em edição)

#### Retorno
- `boolean`: True quando existe organização com a mesma chave normalizada, desconsiderando maiúsculas e o id excluído quando informado; false caso contrário.

### `existsByCnpjExcludingId`
Confere se outra organização já utiliza o CNPJ informado, desconsiderando o identificador da edição. Visibilidade: público.

#### Entrada
- `cnpj: String` (CNPJ da organização, quando informado)
- `excludedId: Long` (identificador ignorado na busca de duplicidade por ser o registro em edição)

#### Retorno
- `boolean`: True quando existe organização com o CNPJ recebido, desconsiderando o id excluído quando informado; false caso contrário.

### `findIdsByAccessKeyIgnoreCase`
Obtém os identificadores das organizações com a chave informada, sem distinguir maiúsculas. Visibilidade: público.

#### Entrada
- `accessKey: String` (chave pública de acesso à organização, com prefixo #)
- `spaces: String` (expressão usada para normalizar espaços na consulta)

#### Retorno
- `List<Long>`: Lista de até dois ids de organizações cuja chave normalizada coincide, por id crescente, permitindo detectar chave ambígua; vazia quando não há correspondências.

### `findAllWithOwner`
Consulta organizações carregando também sua conta proprietária. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `List<Organization>`: Lista de organizações com o dono carregado na mesma consulta; vazia quando não há correspondências.

### `findByApprovedTrueAndListedTrueOrderByNameAsc`
Lista organizações aprovadas e visíveis na aba Entrar, ordenadas pelo nome. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `List<Organization>`: Lista de organizações aprovadas e visíveis, por nome crescente; vazia quando não há correspondências.

### `existsByOwnerId`
Diz se a pessoa é dona de alguma organização; nesse caso a conta não pode ser excluída. Visibilidade: público.

#### Entrada
- `ownerId: Long` (identificador da conta que pede a exclusão)

#### Retorno
- `boolean`: True quando existe organização cujo dono é a conta recebida; false caso contrário.

## Operações herdadas usadas nas sequências

A interface herda as operações do Spring Data JPA. T é `Organization`, ID é `Long` e S é um subtipo de T. Não são métodos reimplementados pelo serviço.

| Operação herdada | Entradas | Saída |
|---|---|---|
| `save` | `entity: S`: instância de `Organization` a inserir ou atualizar. | `S`: entidade persistida, incluindo o identificador atribuído quando aplicável. |
| `saveAll` | `entities: Iterable<S>`: conjunto de entidades a inserir ou atualizar. | `List<S>`: entidades resultantes da persistência. |
| `findById` | `id: Long`: identificador de `Organization` procurado. | `Optional<Organization>`: entidade encontrada, ou Optional vazio quando não existe. |
| `delete` | `entity: Organization`: entidade cujo registro será removido. | `void`: sem valor de retorno; remove o registro indicado. |
| `deleteAll` | `entities: Iterable<? extends Organization>`: entidades a remover; sem argumento, abrange todos os registros dessa entidade. | `void`: sem valor de retorno após a exclusão solicitada. |
| `deleteAllInBatch` | Nenhuma entrada: abrange todos os registros de `Organization`. | `void`: sem valor de retorno; executa a exclusão em lote. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
