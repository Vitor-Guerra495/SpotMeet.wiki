Acesso à tabela users (findByEmail e findByEmailForUpdate, com bloqueio de linha; findInviteCandidates, que busca pessoas para o convite por parte do nome ou do e-mail).

**Camada:** API (repository). **Arquivo:** [repository/UserRepository.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/repository/UserRepository.java#L17).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

### `findByEmail`
Consulta registros de `User`, filtrando por endereço de e-mail da conta. Visibilidade: público.

#### Entrada
- `email: String` (e-mail da conta procurada)

#### Retorno
- `Optional<User>`: Optional contendo a conta do e-mail recebido; vazio quando não há correspondência.

### `existsByEmail`
Verifica a existência de registros de `User`, filtrando por endereço de e-mail da conta. Visibilidade: público.

#### Entrada
- `email: String` (e-mail da conta procurada)

#### Retorno
- `boolean`: True quando existe conta com o e-mail recebido; false caso contrário.

### `findByEmailForUpdate`
Consulta a conta pelo e-mail com bloqueio de escrita durante a transação. Visibilidade: público.

#### Entrada
- `email: String` (e-mail da conta procurada)

#### Retorno
- `Optional<User>`: Optional contendo a conta do e-mail recebido, bloqueada para escrita; vazio quando não há correspondência.

### `findInviteCandidates`
Pesquisa contas elegíveis ao convite para a organização, usando nome ou e-mail. Visibilidade: público.

#### Entrada
- `term: String` (texto de pesquisa por nome ou e-mail)
- `organizationId: Long` (identificador da organização)
- `ownerId: Long` (identificador do dono da organização)
- `now: Instant` (instante de referência usado no cálculo)
- `pageable: Pageable` (limite e ordenação dos resultados da pesquisa)

#### Retorno
- `List<User>`: Lista de contas USER confirmadas cujo nome/e-mail contém o termo, excluindo dono, membros e convidados com convite pendente válido; ordenadas por nome/e-mail e limitadas pela paginação; vazia quando não há correspondências.

### `deleteAllExceptAdmin`
Exclui todas as contas exceto a do administrador preservado no reset. Visibilidade: público.

#### Entrada
- `adminId: Long` (identificador do administrador preservado pelo reset)

#### Retorno
- `void`: sem valor de retorno.

## Operações herdadas usadas nas sequências

A interface herda as operações do Spring Data JPA. T é `User`, ID é `Long` e S é um subtipo de T. Não são métodos reimplementados pelo serviço.

| Operação herdada | Entradas | Saída |
|---|---|---|
| `save` | `entity: S`: instância de `User` a inserir ou atualizar. | `S`: entidade persistida, incluindo o identificador atribuído quando aplicável. |
| `saveAll` | `entities: Iterable<S>`: conjunto de entidades a inserir ou atualizar. | `List<S>`: entidades resultantes da persistência. |
| `findById` | `id: Long`: identificador de `User` procurado. | `Optional<User>`: entidade encontrada, ou Optional vazio quando não existe. |
| `delete` | `entity: User`: entidade cujo registro será removido. | `void`: sem valor de retorno; remove o registro indicado. |
| `deleteAll` | `entities: Iterable<? extends User>`: entidades a remover; sem argumento, abrange todos os registros dessa entidade. | `void`: sem valor de retorno após a exclusão solicitada. |
| `deleteAllInBatch` | Nenhuma entrada: abrange todos os registros de `User`. | `void`: sem valor de retorno; executa a exclusão em lote. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
