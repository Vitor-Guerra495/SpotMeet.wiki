Recebe as requisições das rotas de comissão, obtém o e-mail do token e chama o CommitteeService, devolvendo 200 ou 201.

**Camada:** API (controller). **Arquivo:** [controller/CommitteeController.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/controller/CommitteeController.java#L25).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `committeeService` | `CommitteeService` | Dependência `CommitteeService`: Regras de comissão: autorização do líder (requireOrganizationLeader), validação e unicidade do nome, estados do vínculo (convite, solicitação, ativo, recusado), contadores e auditoria. |

## Métodos ou funções declarados

### `getEmail`
Obtém o e-mail da identidade autenticada para identificar o executor nas regras do serviço. Visibilidade: privado.

#### Entrada
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `String`: E-mail extraído de Authentication. Sem autenticação ou nome, lança SecurityException; não devolve uma resposta HTTP diretamente.

### `createCommittee`
Recebe POST no caminho `/api/organizations/{organizationId}/committees` do controller e encaminha a operação a `committeeService.createCommittee`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `organizationId: Long` (identificador da organização)
- `dto: CommitteeRequestDTO` (Entrada de criação e edição de comissão (name e description), com normalização do nome e Bean Validation)
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<CommitteeResponseDTO>`: HTTP 201 com CommitteeResponseDTO da comissão criada.

### `listCommittees`
Recebe GET no caminho `/api/organizations/{organizationId}/committees` do controller e encaminha a operação a `committeeService.listCommittees`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `organizationId: Long` (identificador da organização)
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<List<CommitteeResponseDTO>>`: HTTP 200 com lista de CommitteeResponseDTO da organização.

### `updateCommittee`
Recebe PUT no caminho `/api/committees/{committeeId}` do controller e encaminha a operação a `committeeService.updateCommittee`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `committeeId: Long` (identificador da comissão)
- `dto: CommitteeRequestDTO` (Entrada de criação e edição de comissão (name e description), com normalização do nome e Bean Validation)
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<CommitteeResponseDTO>`: HTTP 200 com CommitteeResponseDTO da comissão atualizada.

### `deleteCommittee`
Recebe DELETE no caminho `/api/committees/{committeeId}` do controller e encaminha a operação a `committeeService.deleteCommittee`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `committeeId: Long` (identificador da comissão)
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com mensagem de texto confirmando a exclusão da comissão.

### `listUserCommitteeLinks`
Recebe GET no caminho `/api/organizations/{organizationId}/members/{userId}/committees` do controller e encaminha a operação a `committeeService.listUserCommitteeLinks`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `organizationId: Long` (identificador da organização)
- `userId: Long` (identificador da conta de usuário)
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<List<UserCommitteeLinkDTO>>`: HTTP 200 com lista de UserCommitteeLinkDTO, uma entrada por comissão consultada e a situação do usuário nela.

### `addUserToCommittee`
Recebe POST no caminho `/api/committees/{committeeId}/members/{userId}` do controller e encaminha a operação a `committeeService.addUserToCommittee`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `committeeId: Long` (identificador da comissão)
- `userId: Long` (identificador da conta de usuário)
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<CommitteeMemberResponseDTO>`: HTTP 201 com CommitteeMemberResponseDTO do convite criado ou renovado, ou do pedido de entrada aprovado diretamente.

### `removeUserFromCommittee`
Recebe DELETE no caminho `/api/committees/{committeeId}/members/{userId}` do controller e encaminha a operação a `committeeService.removeUserFromCommittee`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `committeeId: Long` (identificador da comissão)
- `userId: Long` (identificador da conta de usuário)
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com mensagem de texto confirmando a revogação do acesso à comissão.

### `listInviteCandidates`
Recebe GET no caminho `/api/committees/{committeeId}/invitations/candidates` do controller e encaminha a operação a `committeeService.listInviteCandidates`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `committeeId: Long` (identificador da comissão)
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<List<InviteCandidateDTO>>`: HTTP 200 com lista de InviteCandidateDTO das pessoas elegíveis ao convite.

### `listActiveMembers`
Recebe GET no caminho `/api/committees/{committeeId}/members` do controller e encaminha a operação a `committeeService.listActiveMembers`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `committeeId: Long` (identificador da comissão)
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<List<CommitteeMemberResponseDTO>>`: HTTP 200 com lista de CommitteeMemberResponseDTO dos vínculos ativos.

### `listPresidedCommittees`
Recebe GET no caminho `/api/committees/presided` do controller e encaminha a operação a `committeeService.listPresidedCommittees`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<List<CommitteeMemberResponseDTO>>`: HTTP 200 com lista de CommitteeMemberResponseDTO dos vínculos em que o solicitante é presidente.

### `assignPresident`
Recebe PUT no caminho `/api/committees/{committeeId}/president/{userId}` do controller e encaminha a operação a `committeeService.assignPresident`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `committeeId: Long` (identificador da comissão)
- `userId: Long` (identificador da conta de usuário)
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<CommitteeMemberResponseDTO>`: HTTP 200 com CommitteeMemberResponseDTO do vínculo designado presidente.

### `listMyInvitations`
Recebe GET no caminho `/api/committees/invitations` do controller e encaminha a operação a `committeeService.listMyInvitations`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<List<CommitteeMemberResponseDTO>>`: HTTP 200 com lista de CommitteeMemberResponseDTO dos convites pendentes do solicitante.

### `respondInvitation`
Recebe POST no caminho `/api/committees/{committeeId}/invitations/respond` do controller e encaminha a operação a `committeeService.respondInvitation`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `committeeId: Long` (identificador da comissão)
- `accept: boolean` (decisão de aceitar ou recusar)
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<CommitteeMemberResponseDTO>`: HTTP 200 com CommitteeMemberResponseDTO após aceitar ou recusar o convite.

### `requestToJoin`
Recebe POST no caminho `/api/committees/{committeeId}/join-requests` do controller e encaminha a operação a `committeeService.requestToJoin`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `committeeId: Long` (identificador da comissão)
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<CommitteeMemberResponseDTO>`: HTTP 201 com CommitteeMemberResponseDTO do pedido de participação.

### `listPendingJoinRequests`
Recebe GET no caminho `/api/committees/{committeeId}/join-requests` do controller e encaminha a operação a `committeeService.listPendingJoinRequests`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `committeeId: Long` (identificador da comissão)
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<List<CommitteeMemberResponseDTO>>`: HTTP 200 com lista de CommitteeMemberResponseDTO dos pedidos pendentes da comissão.

### `respondJoinRequest`
Recebe POST no caminho `/api/committees/join-requests/{membershipId}/respond` do controller e encaminha a operação a `committeeService.respondJoinRequest`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `membershipId: Long` (identificador do vínculo)
- `approve: boolean` (decisão de aprovar ou reprovar)
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<CommitteeMemberResponseDTO>`: HTTP 200 com CommitteeMemberResponseDTO do pedido aprovado ou recusado.

### `listPendingJoinRequestsForOrganization`
Recebe GET no caminho `/api/organizations/{organizationId}/committees/join-requests` do controller e encaminha a operação a `committeeService.listPendingJoinRequestsForOrganization`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `organizationId: Long` (identificador da organização)
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<List<CommitteeMemberResponseDTO>>`: HTTP 200 com lista de CommitteeMemberResponseDTO dos pedidos pendentes nas comissões da organização.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
