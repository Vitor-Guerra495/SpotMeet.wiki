Acesso à tabela committee_members: vínculo por usuário e comissão, listagens por status e contagens.

**Camada:** API (repository). **Arquivo:** [repository/CommitteeMemberRepository.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/repository/CommitteeMemberRepository.java#L12).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

### `findByUserIdAndCommitteeId`
Consulta registros de `CommitteeMember`, filtrando por identificador da conta de usuário, identificador da comissão. Visibilidade: público.

#### Entrada
- `userId: Long` (identificador da conta de usuário)
- `committeeId: Long` (identificador da comissão)

#### Retorno
- `Optional<CommitteeMember>`: Optional contendo o vínculo da pessoa na comissão recebida; vazio quando não há correspondência.

### `existsByUserIdAndCommitteeId`
Verifica a existência de registros de `CommitteeMember`, filtrando por identificador da conta de usuário, identificador da comissão. Visibilidade: público.

#### Entrada
- `userId: Long` (identificador da conta de usuário)
- `committeeId: Long` (identificador da comissão)

#### Retorno
- `boolean`: True quando existe vínculo da pessoa na comissão, em qualquer situação; false caso contrário.

### `existsByUserIdAndCommitteeIdAndStatus`
Verifica a existência de registros de `CommitteeMember`, filtrando por identificador da conta de usuário, identificador da comissão, situação do registro. Visibilidade: público.

#### Entrada
- `userId: Long` (identificador da conta de usuário)
- `committeeId: Long` (identificador da comissão)
- `status: CommitteeMembershipStatus` (situação do registro)

#### Retorno
- `boolean`: True quando existe vínculo da pessoa na comissão e situação recebidas; false caso contrário.

### `findByCommitteeId`
Consulta registros de `CommitteeMember`, filtrando por identificador da comissão. Visibilidade: público.

#### Entrada
- `committeeId: Long` (identificador da comissão)

#### Retorno
- `List<CommitteeMember>`: Lista de vínculos da comissão, em qualquer situação; vazia quando não há correspondências.

### `findByCommitteeIdAndStatus`
Consulta registros de `CommitteeMember`, filtrando por identificador da comissão, situação do registro. Visibilidade: público.

#### Entrada
- `committeeId: Long` (identificador da comissão)
- `status: CommitteeMembershipStatus` (situação do registro)

#### Retorno
- `List<CommitteeMember>`: Lista de vínculos da comissão na situação recebida; vazia quando não há correspondências.

### `findByCommitteeIdAndRole`
Consulta registros de `CommitteeMember`, filtrando por identificador da comissão, papel da conta ou do vínculo. Visibilidade: público.

#### Entrada
- `committeeId: Long` (identificador da comissão)
- `role: CommitteeRole` (papel da conta ou do vínculo)

#### Retorno
- `List<CommitteeMember>`: Lista de vínculos da comissão com o papel recebido, sem filtro adicional de situação; vazia quando não há correspondências.

### `findByUserId`
Consulta registros de `CommitteeMember`, filtrando por identificador da conta de usuário. Visibilidade: público.

#### Entrada
- `userId: Long` (identificador da conta de usuário)

#### Retorno
- `List<CommitteeMember>`: Lista de vínculos da pessoa em comissões; vazia quando não há correspondências.

### `findByUserIdAndStatus`
Consulta registros de `CommitteeMember`, filtrando por identificador da conta de usuário, situação do registro. Visibilidade: público.

#### Entrada
- `userId: Long` (identificador da conta de usuário)
- `status: CommitteeMembershipStatus` (situação do registro)

#### Retorno
- `List<CommitteeMember>`: Lista de vínculos da pessoa na situação recebida; vazia quando não há correspondências.

### `findByUserIdAndCommitteeOrganizationId`
Consulta registros de `CommitteeMember`, filtrando por identificador da conta de usuário, comissão, `ganizationId`. Visibilidade: público.

#### Entrada
- `userId: Long` (identificador da conta de usuário)
- `organizationId: Long` (identificador da organização)

#### Retorno
- `List<CommitteeMember>`: Lista de vínculos da pessoa em comissões da organização recebida; vazia quando não há correspondências.

### `findByUserIdAndCommitteeOrganizationIdAndStatus`
Consulta registros de `CommitteeMember`, filtrando por identificador da conta de usuário, comissão, `ganizationId`, situação do registro. Visibilidade: público.

#### Entrada
- `userId: Long` (identificador da conta de usuário)
- `organizationId: Long` (identificador da organização)
- `status: CommitteeMembershipStatus` (situação do registro)

#### Retorno
- `List<CommitteeMember>`: Lista de vínculos da pessoa na situação recebida, em comissões da organização; vazia quando não há correspondências.

### `findByCommitteeOrganizationIdAndStatus`
Consulta registros de `CommitteeMember`, filtrando por comissão, `ganizationId`, situação do registro. Visibilidade: público.

#### Entrada
- `organizationId: Long` (identificador da organização)
- `status: CommitteeMembershipStatus` (situação do registro)

#### Retorno
- `List<CommitteeMember>`: Lista de vínculos na situação recebida em comissões da organização; vazia quando não há correspondências.

### `countByCommitteeIdAndStatus`
Conta registros de `CommitteeMember`, filtrando por identificador da comissão, situação do registro. Visibilidade: público.

#### Entrada
- `committeeId: Long` (identificador da comissão)
- `status: CommitteeMembershipStatus` (situação do registro)

#### Retorno
- `long`: Quantidade de vínculos da comissão na situação recebida; zero quando não há correspondências.

## Operações herdadas usadas nas sequências

A interface herda as operações do Spring Data JPA. T é `CommitteeMember`, ID é `Long` e S é um subtipo de T. Não são métodos reimplementados pelo serviço.

| Operação herdada | Entradas | Saída |
|---|---|---|
| `save` | `entity: S`: instância de `CommitteeMember` a inserir ou atualizar. | `S`: entidade persistida, incluindo o identificador atribuído quando aplicável. |
| `saveAll` | `entities: Iterable<S>`: conjunto de entidades a inserir ou atualizar. | `List<S>`: entidades resultantes da persistência. |
| `findById` | `id: Long`: identificador de `CommitteeMember` procurado. | `Optional<CommitteeMember>`: entidade encontrada, ou Optional vazio quando não existe. |
| `delete` | `entity: CommitteeMember`: entidade cujo registro será removido. | `void`: sem valor de retorno; remove o registro indicado. |
| `deleteAll` | `entities: Iterable<? extends CommitteeMember>`: entidades a remover; sem argumento, abrange todos os registros dessa entidade. | `void`: sem valor de retorno após a exclusão solicitada. |
| `deleteAllInBatch` | Nenhuma entrada: abrange todos os registros de `CommitteeMember`. | `void`: sem valor de retorno; executa a exclusão em lote. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
