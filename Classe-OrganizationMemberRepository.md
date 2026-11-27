Acesso à tabela organization_members, para conferir o papel e a participação do usuário na organização.

**Camada:** API (repository). **Arquivo:** [repository/OrganizationMemberRepository.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/repository/OrganizationMemberRepository.java#L11).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

### `findByUserIdAndOrganizationId`
Consulta registros de `OrganizationMember`, filtrando por identificador da conta de usuário, `ganizationId`. Visibilidade: público.

#### Entrada
- `userId: Long` (identificador da conta de usuário)
- `organizationId: Long` (identificador da organização)

#### Retorno
- `Optional<OrganizationMember>`: Optional contendo o vínculo da pessoa na organização recebida; vazio quando não há correspondência.

### `findByOrganizationId`
Consulta registros de `OrganizationMember`, filtrando por `ganizationId`. Visibilidade: público.

#### Entrada
- `organizationId: Long` (identificador da organização)

#### Retorno
- `List<OrganizationMember>`: Lista de vínculos de membros da organização recebida; vazia quando não há correspondências.

### `findByUserId`
Consulta registros de `OrganizationMember`, filtrando por identificador da conta de usuário. Visibilidade: público.

#### Entrada
- `userId: Long` (identificador da conta de usuário)

#### Retorno
- `List<OrganizationMember>`: Lista de vínculos da pessoa nas organizações; vazia quando não há correspondências.

### `findByOrganizationIdAndRole`
Consulta registros de `OrganizationMember`, filtrando por `ganizationId`, papel da conta ou do vínculo. Visibilidade: público.

#### Entrada
- `organizationId: Long` (identificador da organização)
- `role: OrganizationRole` (papel da conta ou do vínculo)

#### Retorno
- `List<OrganizationMember>`: Lista de vínculos da organização com o papel recebido; vazia quando não há correspondências.

### `existsByUserIdAndOrganizationId`
Verifica a existência de registros de `OrganizationMember`, filtrando por identificador da conta de usuário, `ganizationId`. Visibilidade: público.

#### Entrada
- `userId: Long` (identificador da conta de usuário)
- `organizationId: Long` (identificador da organização)

#### Retorno
- `boolean`: True quando existe vínculo da pessoa na organização recebida; false caso contrário.

### `countByOrganizationId`
Conta registros de `OrganizationMember`, filtrando por `ganizationId`. Visibilidade: público.

#### Entrada
- `organizationId: Long` (identificador da organização)

#### Retorno
- `long`: Quantidade de vínculos de membros da organização recebida; zero quando não há correspondências.

## Operações herdadas usadas nas sequências

A interface herda as operações do Spring Data JPA. T é `OrganizationMember`, ID é `Long` e S é um subtipo de T. Não são métodos reimplementados pelo serviço.

| Operação herdada | Entradas | Saída |
|---|---|---|
| `save` | `entity: S`: instância de `OrganizationMember` a inserir ou atualizar. | `S`: entidade persistida, incluindo o identificador atribuído quando aplicável. |
| `saveAll` | `entities: Iterable<S>`: conjunto de entidades a inserir ou atualizar. | `List<S>`: entidades resultantes da persistência. |
| `findById` | `id: Long`: identificador de `OrganizationMember` procurado. | `Optional<OrganizationMember>`: entidade encontrada, ou Optional vazio quando não existe. |
| `delete` | `entity: OrganizationMember`: entidade cujo registro será removido. | `void`: sem valor de retorno; remove o registro indicado. |
| `deleteAll` | `entities: Iterable<? extends OrganizationMember>`: entidades a remover; sem argumento, abrange todos os registros dessa entidade. | `void`: sem valor de retorno após a exclusão solicitada. |
| `deleteAllInBatch` | Nenhuma entrada: abrange todos os registros de `OrganizationMember`. | `void`: sem valor de retorno; executa a exclusão em lote. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
