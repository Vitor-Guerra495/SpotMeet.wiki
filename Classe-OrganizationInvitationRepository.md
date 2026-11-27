Acesso à tabela organization_invitations; apaga os convites da organização excluída.

**Camada:** API (repository). **Arquivo:** [repository/OrganizationInvitationRepository.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/repository/OrganizationInvitationRepository.java#L14).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

### `findByOrganizationIdAndUserId`
Consulta registros de `OrganizationInvitation`, filtrando por `ganizationId`, identificador da conta de usuário. Visibilidade: público.

#### Entrada
- `organizationId: Long` (identificador da organização)
- `userId: Long` (identificador da conta de usuário)

#### Retorno
- `Optional<OrganizationInvitation>`: Optional contendo o convite da organização para a pessoa recebida, independentemente da situação; vazio quando não há correspondência.

### `findByUserIdAndStatus`
Consulta os convites de organização da pessoa na situação recebida; a exclusão da conta apaga os pendentes. Visibilidade: público.

#### Entrada
- `userId: Long` (identificador da conta de usuário)
- `status: InvitationStatus` (situação dos convites procurados; na exclusão da conta, PENDING)

#### Retorno
- `List<OrganizationInvitation>`: Lista de convites de organização da pessoa na situação recebida; vazia quando não há correspondências.

### `findOrganizationIdForRecipient`
Obtém a organização do convite somente quando o usuário informado é seu destinatário. Visibilidade: público.

#### Entrada
- `id: Long` (identificador do registro)
- `userId: Long` (identificador da conta de usuário)

#### Retorno
- `Optional<Long>`: Optional contendo o id da organização do convite quando ele pertence ao destinatário recebido; vazio quando não há correspondência.

### `findPendingForRecipient`
Consulta os convites pendentes destinados ao usuário informado. Visibilidade: público.

#### Entrada
- `userId: Long` (identificador da conta de usuário)
- `status: InvitationStatus` (situação do registro)
- `now: Instant` (instante de referência usado no cálculo)

#### Retorno
- `List<OrganizationInvitation>`: Lista de convites do destinatário na situação recebida, ainda válidos, de organizações aprovadas às quais ele não pertence, por criação e id decrescentes; vazia quando não há correspondências.

### `deleteByOrganizationId`
Remove registros de `OrganizationInvitation`, filtrando por `ganizationId`. Visibilidade: público.

#### Entrada
- `organizationId: Long` (identificador da organização)

#### Retorno
- `void`: sem valor de retorno.

### `deleteByOrganizationIdAndUserId`
Remove registros de `OrganizationInvitation`, filtrando por `ganizationId`, identificador da conta de usuário. Visibilidade: público.

#### Entrada
- `organizationId: Long` (identificador da organização)
- `userId: Long` (identificador da conta de usuário)

#### Retorno
- `void`: sem valor de retorno.

## Operações herdadas usadas nas sequências

A interface herda as operações do Spring Data JPA. T é `OrganizationInvitation`, ID é `Long` e S é um subtipo de T. Não são métodos reimplementados pelo serviço.

| Operação herdada | Entradas | Saída |
|---|---|---|
| `save` | `entity: S`: instância de `OrganizationInvitation` a inserir ou atualizar. | `S`: entidade persistida, incluindo o identificador atribuído quando aplicável. |
| `saveAll` | `entities: Iterable<S>`: conjunto de entidades a inserir ou atualizar. | `List<S>`: entidades resultantes da persistência. |
| `findById` | `id: Long`: identificador de `OrganizationInvitation` procurado. | `Optional<OrganizationInvitation>`: entidade encontrada, ou Optional vazio quando não existe. |
| `delete` | `entity: OrganizationInvitation`: entidade cujo registro será removido. | `void`: sem valor de retorno; remove o registro indicado. |
| `deleteAll` | `entities: Iterable<? extends OrganizationInvitation>`: entidades a remover; sem argumento, abrange todos os registros dessa entidade. | `void`: sem valor de retorno após a exclusão solicitada. |
| `deleteAllInBatch` | Nenhuma entrada: abrange todos os registros de `OrganizationInvitation`. | `void`: sem valor de retorno; executa a exclusão em lote. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
