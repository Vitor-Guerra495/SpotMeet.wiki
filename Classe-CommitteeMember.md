Vínculo entre usuário e comissão (tabela committee_members): status (PENDING_USER_ACCEPTANCE, PENDING_LEADER_APPROVAL, ACTIVE, DECLINED), papel, quem convidou e datas; um vínculo por usuário e comissão (uq_committee_member).

**Camada:** API (model). **Arquivo:** [model/CommitteeMember.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/model/CommitteeMember.java#L19).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador único do vínculo da conta com a comissão, gerado automaticamente. |
| `user` | `User` | Conta do integrante ou do convidado deste vínculo com a comissão. |
| `committee` | `Committee` | Comissão deste vínculo. |
| `status` | `CommitteeMembershipStatus` | `PENDING_USER_ACCEPTANCE` (convite pendente), `PENDING_LEADER_APPROVAL` (solicitação pendente), `ACTIVE` ou `DECLINED`. Padrão `PENDING_USER_ACCEPTANCE`. |
| `role` | `CommitteeRole` | `COMMITTEE_ADMIN` (presidente da comissão, no máximo um por comissão) ou `MEMBER`. Padrão `MEMBER`, definido no Java. |
| `invitedBy` | `User` | Quem convidou; nulo quando o vínculo nasceu de uma solicitação do próprio membro. |
| `requestedAt` | `LocalDateTime` | Data do convite ou da solicitação. |
| `respondedAt` | `LocalDateTime` | Data em que o convite/solicitação foi respondido. |

## Métodos ou funções declarados

### `CommitteeMember`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `CommitteeMember`: Instância de `CommitteeMember` inicializada com as entradas indicadas nesta linha.

### `CommitteeMember`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
- `user: User` (Conta do integrante ou do convidado deste vínculo com a comissão)
- `committee: Committee` (Comissão deste vínculo)
- `status: CommitteeMembershipStatus` (`PENDING_USER_ACCEPTANCE` (convite pendente), `PENDING_LEADER_APPROVAL` (solicitação pendente), `ACTIVE` ou `DECLINED`. Padrão `PENDING_USER_ACCEPTANCE`)
- `role: CommitteeRole` (`COMMITTEE_ADMIN` (presidente da comissão, no máximo um por comissão) ou `MEMBER`. Padrão `MEMBER`, definido no Java)
- `invitedBy: User` (Quem convidou; nulo quando o vínculo nasceu de uma solicitação do próprio membro)

#### Retorno
- `CommitteeMember`: Instância de `CommitteeMember` inicializada com as entradas indicadas nesta linha.

### `onCreate`
Inicializa os campos do registro no callback @PrePersist, antes da inserção. Visibilidade: protegido.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `getId`
Retorna o campo `id`: identificador único do vínculo da conta com a comissão, gerado automaticamente. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador único do vínculo da conta com a comissão, gerado automaticamente.

### `setId`
Altera o campo `id`: identificador único do vínculo da conta com a comissão, gerado automaticamente. Visibilidade: público.

#### Entrada
- `id: Long` (Identificador único do vínculo da conta com a comissão, gerado automaticamente)

#### Retorno
- `void`: sem valor de retorno.

### `getUser`
Retorna o campo `user`: conta do integrante ou do convidado deste vínculo com a comissão. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `User`: Conta do integrante ou do convidado deste vínculo com a comissão.

### `setUser`
Altera o campo `user`: conta do integrante ou do convidado deste vínculo com a comissão. Visibilidade: público.

#### Entrada
- `user: User` (Conta do integrante ou do convidado deste vínculo com a comissão)

#### Retorno
- `void`: sem valor de retorno.

### `getCommittee`
Retorna o campo `committee`: comissão deste vínculo. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Committee`: Comissão deste vínculo.

### `setCommittee`
Altera o campo `committee`: comissão deste vínculo. Visibilidade: público.

#### Entrada
- `committee: Committee` (Comissão deste vínculo)

#### Retorno
- `void`: sem valor de retorno.

### `getStatus`
Retorna o campo `status`: `PENDING_USER_ACCEPTANCE` (convite pendente), `PENDING_LEADER_APPROVAL` (solicitação pendente), `ACTIVE` ou `DECLINED`. Padrão `PENDING_USER_ACCEPTANCE`. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `CommitteeMembershipStatus`: `PENDING_USER_ACCEPTANCE` (convite pendente), `PENDING_LEADER_APPROVAL` (solicitação pendente), `ACTIVE` ou `DECLINED`. Padrão `PENDING_USER_ACCEPTANCE`.

### `setStatus`
Altera o campo `status`: `PENDING_USER_ACCEPTANCE` (convite pendente), `PENDING_LEADER_APPROVAL` (solicitação pendente), `ACTIVE` ou `DECLINED`. Padrão `PENDING_USER_ACCEPTANCE`. Visibilidade: público.

#### Entrada
- `status: CommitteeMembershipStatus` (`PENDING_USER_ACCEPTANCE` (convite pendente), `PENDING_LEADER_APPROVAL` (solicitação pendente), `ACTIVE` ou `DECLINED`. Padrão `PENDING_USER_ACCEPTANCE`)

#### Retorno
- `void`: sem valor de retorno.

### `getRole`
Retorna o campo `role`: `COMMITTEE_ADMIN` (presidente da comissão, no máximo um por comissão) ou `MEMBER`. Padrão `MEMBER`, definido no Java. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `CommitteeRole`: `COMMITTEE_ADMIN` (presidente da comissão, no máximo um por comissão) ou `MEMBER`. Padrão `MEMBER`, definido no Java.

### `setRole`
Altera o campo `role`: `COMMITTEE_ADMIN` (presidente da comissão, no máximo um por comissão) ou `MEMBER`. Padrão `MEMBER`, definido no Java. Visibilidade: público.

#### Entrada
- `role: CommitteeRole` (`COMMITTEE_ADMIN` (presidente da comissão, no máximo um por comissão) ou `MEMBER`. Padrão `MEMBER`, definido no Java)

#### Retorno
- `void`: sem valor de retorno.

### `getInvitedBy`
Retorna o campo `invitedBy`: quem convidou; nulo quando o vínculo nasceu de uma solicitação do próprio membro. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `User`: Quem convidou; nulo quando o vínculo nasceu de uma solicitação do próprio membro.

### `setInvitedBy`
Altera o campo `invitedBy`: quem convidou; nulo quando o vínculo nasceu de uma solicitação do próprio membro. Visibilidade: público.

#### Entrada
- `invitedBy: User` (Quem convidou; nulo quando o vínculo nasceu de uma solicitação do próprio membro)

#### Retorno
- `void`: sem valor de retorno.

### `getRequestedAt`
Retorna o campo `requestedAt`: data do convite ou da solicitação. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Data do convite ou da solicitação.

### `setRequestedAt`
Altera o campo `requestedAt`: data do convite ou da solicitação. Visibilidade: público.

#### Entrada
- `requestedAt: LocalDateTime` (Data do convite ou da solicitação)

#### Retorno
- `void`: sem valor de retorno.

### `getRespondedAt`
Retorna o campo `respondedAt`: data em que o convite/solicitação foi respondido. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Data em que o convite/solicitação foi respondido.

### `setRespondedAt`
Altera o campo `respondedAt`: data em que o convite/solicitação foi respondido. Visibilidade: público.

#### Entrada
- `respondedAt: LocalDateTime` (Data em que o convite/solicitação foi respondido)

#### Retorno
- `void`: sem valor de retorno.

## Tipo interno `CommitteeMember.CommitteeMembershipStatus`

Situação do vínculo da conta com a comissão: convite ou pedido pendente, ativo ou recusado.

**Camada:** API (model). **Arquivo:** [model/CommitteeMember.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/model/CommitteeMember.java#L75).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `PENDING_USER_ACCEPTANCE` | `CommitteeMembershipStatus` | Convite aguardando aceite da pessoa convidada. |
| `PENDING_LEADER_APPROVAL` | `CommitteeMembershipStatus` | Entrada aguardando aprovação da liderança. |
| `ACTIVE` | `CommitteeMembershipStatus` | Vínculo ativo com a comissão. |
| `DECLINED` | `CommitteeMembershipStatus` | Convite ou solicitação recusado. |

### Métodos ou funções declarados

Sem operações declaradas nesta unidade.

## Tipo interno `CommitteeMember.CommitteeRole`

Papel da conta na comissão: presidente ou integrante.

**Camada:** API (model). **Arquivo:** [model/CommitteeMember.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/model/CommitteeMember.java#L82).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `COMMITTEE_ADMIN` | `CommitteeRole` | Presidente da comissão. |
| `MEMBER` | `CommitteeRole` | Integrante da comissão sem o papel de presidente. |

### Métodos ou funções declarados

Sem operações declaradas nesta unidade.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
