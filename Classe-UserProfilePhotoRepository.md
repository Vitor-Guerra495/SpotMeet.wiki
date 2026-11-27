FindByUserId, save e delete da tabela user_profile_photos.

**Camada:** API (repository). **Arquivo:** [repository/UserProfilePhotoRepository.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/repository/UserProfilePhotoRepository.java#L9).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

### `findByUserId`
Consulta registros de `UserProfilePhoto`, filtrando por identificador da conta de usuário. Visibilidade: público.

#### Entrada
- `userId: Long` (identificador da conta de usuário)

#### Retorno
- `Optional<UserProfilePhoto>`: Optional contendo a foto associada ao id da pessoa recebida; vazio quando não há correspondência.

## Operações herdadas usadas nas sequências

A interface herda as operações do Spring Data JPA. T é `UserProfilePhoto`, ID é `Long` e S é um subtipo de T. Não são métodos reimplementados pelo serviço.

| Operação herdada | Entradas | Saída |
|---|---|---|
| `save` | `entity: S`: instância de `UserProfilePhoto` a inserir ou atualizar. | `S`: entidade persistida, incluindo o identificador atribuído quando aplicável. |
| `saveAll` | `entities: Iterable<S>`: conjunto de entidades a inserir ou atualizar. | `List<S>`: entidades resultantes da persistência. |
| `findById` | `id: Long`: identificador de `UserProfilePhoto` procurado. | `Optional<UserProfilePhoto>`: entidade encontrada, ou Optional vazio quando não existe. |
| `delete` | `entity: UserProfilePhoto`: entidade cujo registro será removido. | `void`: sem valor de retorno; remove o registro indicado. |
| `deleteAll` | `entities: Iterable<? extends UserProfilePhoto>`: entidades a remover; sem argumento, abrange todos os registros dessa entidade. | `void`: sem valor de retorno após a exclusão solicitada. |
| `deleteAllInBatch` | Nenhuma entrada: abrange todos os registros de `UserProfilePhoto`. | `void`: sem valor de retorno; executa a exclusão em lote. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
