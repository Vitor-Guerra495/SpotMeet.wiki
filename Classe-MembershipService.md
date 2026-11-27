Solicitação, aprovação e rejeição de acesso; promoção, rebaixamento, revogação e transferência de liderança; regras da hierarquia.

**Camada:** API (service). **Arquivo:** [service/MembershipService.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/service/MembershipService.java#L30).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `accessRequestRepo` | `AccessRequestRepository` | Dependência `AccessRequestRepository`: Acesso à tabela access_requests: lista e apaga as solicitações da organização excluída. |
| `organizationRepo` | `OrganizationRepository` | Dependência `OrganizationRepository`: Acesso à tabela organizations: bloqueios de tabela e de linha, consultas de unicidade por nome, chave e CNPJ e listagem com o dono. |
| `userRepo` | `UserRepository` | Dependência `UserRepository`: Acesso à tabela users (findByEmail e findByEmailForUpdate, com bloqueio de linha; findInviteCandidates, que busca pessoas para o convite por parte do nome ou do e-mail). |
| `organizationMemberRepo` | `OrganizationMemberRepository` | Dependência `OrganizationMemberRepository`: Acesso à tabela organization_members, para conferir o papel e a participação do usuário na organização. |
| `invitationRepo` | `OrganizationInvitationRepository` | Dependência `OrganizationInvitationRepository`: Acesso à tabela organization_invitations; apaga os convites da organização excluída. |
| `committeeMemberRepo` | `CommitteeMemberRepository` | Dependência `CommitteeMemberRepository`: Acesso à tabela committee_members: vínculo por usuário e comissão, listagens por status e contagens. |
| `auditLogRepo` | `AuditLogRepository` | Dependência `AuditLogRepository`: Acesso à tabela audit_logs (save, count, findTop100ByOrderByCreatedAtDesc, deleteAllExceptAdminLogs). |
| `emailService` | `EmailService` | Dependência `EmailService`: Prepara os e-mails da conta, da organização, da comissão e das reuniões e agenda a entrega após o commit da transação. |

## Métodos ou funções declarados

### `findUserByEmail`
Localiza a conta pelo e-mail autenticado. Visibilidade: privado.

#### Entrada
- `email: String` (e-mail da conta autenticada que executa a operação na organização)

#### Retorno
- `User`: Conta localizada pelo e-mail; lança exceção se não existir.

### `requireOrganizationMember`
Aceita SYSADMIN, dono associado diretamente à organização ou usuário com vínculo na organização; rejeita os demais. Visibilidade: público.

#### Entrada
- `executor: User` (conta que executa a operação)
- `organizationId: Long` (identificador da organização)

#### Retorno
- `void`: sem valor de retorno.

### `requireOwnerOrViceOwner`
Aceita SYSADMIN, dono associado diretamente à organização ou vínculo de dono/vice-líder; rejeita os demais. Visibilidade: público.

#### Entrada
- `executor: User` (conta que executa a operação)
- `organizationId: Long` (identificador da organização)

#### Retorno
- `void`: sem valor de retorno.

### `requireOwner`
Aceita SYSADMIN, dono associado diretamente à organização ou vínculo com papel de dono; rejeita os demais. Visibilidade: público.

#### Entrada
- `executor: User` (conta que executa a operação)
- `organizationId: Long` (identificador da organização)

#### Retorno
- `void`: sem valor de retorno.

### `findApprovedByKey`
Localiza pela chave uma organização aprovada, recusando chaves inexistentes ou indisponíveis. Visibilidade: privado.

#### Entrada
- `accessKey: String` (chave pública de acesso à organização, com prefixo #)
- `forUpdate: boolean` (indicação de consulta protegida por bloqueio de escrita)

#### Retorno
- `Organization`: Única organização aprovada correspondente à chave normalizada; lança exceção para ausência, ambiguidade ou falta de aprovação.

### `previewByKey`
Retorna nome, chave e responsável da organização aprovada antes do pedido de acesso. Visibilidade: público.

#### Entrada
- `accessKey: String` (chave pública de acesso à organização, com prefixo #)

#### Retorno
- `OrganizationPreviewDTO`: Prévia com nome, chave e nome do responsável da organização aprovada; responsável ausente aparece como Não informado.

### `listListed`
Lista organizações aprovadas e visíveis, excluindo as que já possuem vínculo com o usuário. Visibilidade: público.

#### Entrada
- `userEmail: String` (e-mail do usuário)

#### Retorno
- `List<ListedOrganizationDTO>`: Organizações aprovadas e visíveis às quais o usuário ainda não pertence, ordenadas por nome, com chave, responsável e total de membros.

### `requestAccess`
Cria um pedido de acesso à organização pela chave, impedindo vínculo ou pedido pendente repetido. Visibilidade: público.

#### Entrada
- `requesterEmail: String` (e-mail de quem solicita acesso)
- `accessKey: String` (chave pública de acesso à organização, com prefixo #)

#### Retorno
- `AccessRequestResponseDTO`: DTO da solicitação criada ou reaberta em PENDING, com dados da pessoa e organização.

### `approveAccess`
Aprova o pedido pela liderança, cria o vínculo de integrante e agenda aviso por e-mail. Visibilidade: público.

#### Entrada
- `requestId: Long` (identificador do pedido de acesso)
- `leaderEmail: String` (e-mail do líder que executa a operação)

#### Retorno
- `AccessRequestResponseDTO`: DTO da solicitação após aprovação e criação do vínculo na organização.

### `rejectAccess`
Recusa o pedido pela liderança e agenda aviso por e-mail ao solicitante. Visibilidade: público.

#### Entrada
- `requestId: Long` (identificador do pedido de acesso)
- `leaderEmail: String` (e-mail do líder que executa a operação)

#### Retorno
- `AccessRequestResponseDTO`: DTO da solicitação após recusa.

### `promoteMember`
Eleva membro a subdono por ação do dono, vice-líder ou SYSADMIN; eleva subdono a vice-líder por ação do dono ou SYSADMIN. Visibilidade: público.

#### Entrada
- `organizationId: Long` (identificador da organização)
- `targetUserId: Long` (identificador do usuário afetado pela operação)
- `executorEmail: String` (e-mail de quem executa a operação)

#### Retorno
- `OrganizationResponseDTO.MemberDTO`: DTO do membro com id, nome, e-mail e papel resultante da promoção.

### `demoteMember`
Rebaixa vice-líder a subdono por ação do dono ou SYSADMIN; rebaixa subdono a membro por ação do dono, vice-líder ou SYSADMIN. Visibilidade: público.

#### Entrada
- `organizationId: Long` (identificador da organização)
- `targetUserId: Long` (identificador do usuário afetado pela operação)
- `executorEmail: String` (e-mail de quem executa a operação)

#### Retorno
- `OrganizationResponseDTO.MemberDTO`: DTO do membro com id, nome, e-mail e papel resultante do rebaixamento.

### `transferLeadership`
Transfere a propriedade da organização a um integrante e ajusta os papéis dos dois envolvidos. Visibilidade: público.

#### Entrada
- `organizationId: Long` (identificador da organização)
- `targetUserId: Long` (identificador do usuário afetado pela operação)
- `executorEmail: String` (e-mail de quem executa a operação)

#### Retorno
- `OrganizationLeadershipResponseDTO`: DTO com id da organização, dono anterior, novo dono e papéis de ambos após a transferência.

### `revokeAccess`
Remove o vínculo do integrante e seus acessos associados, respeitando as restrições de liderança. Visibilidade: público.

#### Entrada
- `memberId: Long` (identificador do integrante)
- `organizationId: Long` (identificador da organização)
- `executorEmail: String` (e-mail de quem executa a operação)

#### Retorno
- `void`: sem valor de retorno.

### `listPendingRequests`
Lista pedidos de acesso pendentes para a liderança da organização. Visibilidade: público.

#### Entrada
- `organizationId: Long` (identificador da organização)
- `executorEmail: String` (e-mail de quem executa a operação)

#### Retorno
- `List<AccessRequestResponseDTO>`: DTOs das solicitações PENDING da organização; lista vazia se não houver.

### `listMembers`
Lista os integrantes da organização e seus papéis. Visibilidade: público.

#### Entrada
- `organizationId: Long` (identificador da organização)
- `executorEmail: String` (e-mail de quem executa a operação)

#### Retorno
- `List<OrganizationResponseDTO.MemberDTO>`: DTOs dos membros da organização, com id, nome, e-mail e papel.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
