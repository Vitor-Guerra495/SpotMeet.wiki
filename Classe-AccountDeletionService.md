Exclusão da conta pela própria pessoa: confere a palavra EXCLUIR, recusa o administrador do sistema e o dono de organização, apaga os pedidos, convites e convites de reunião pendentes e a foto, anonimiza a conta, revoga os tokens e grava a auditoria.

**Camada:** API (service). **Arquivo:** [service/AccountDeletionService.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/service/AccountDeletionService.java#L31).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `CONFIRMATION` | `String` | Palavra EXCLUIR, que a pessoa digita para confirmar a exclusão da conta; o servidor a compara sem os espaços das pontas. |
| `DELETED_NAME` | `String` | Nome gravado na conta excluída: "Usuário excluído". |
| `userRepo` | `UserRepository` | Dependência `UserRepository`: Acesso à tabela users (findByEmail e findByEmailForUpdate, com bloqueio de linha; findInviteCandidates, que busca pessoas para o convite por parte do nome ou do e-mail). |
| `organizationRepo` | `OrganizationRepository` | Dependência `OrganizationRepository`: Acesso à tabela organizations: bloqueios de tabela e de linha, consultas de unicidade por nome, chave e CNPJ e listagem com o dono. |
| `accessRequestRepo` | `AccessRequestRepository` | Dependência `AccessRequestRepository`: Acesso à tabela access_requests: lista e apaga as solicitações da organização excluída. |
| `invitationRepo` | `OrganizationInvitationRepository` | Dependência `OrganizationInvitationRepository`: Acesso à tabela organization_invitations; apaga os convites da organização excluída. |
| `committeeMemberRepo` | `CommitteeMemberRepository` | Dependência `CommitteeMemberRepository`: Acesso à tabela committee_members: vínculo por usuário e comissão, listagens por status e contagens. |
| `participantRepo` | `MeetingParticipantRepository` | Dependência `MeetingParticipantRepository`: Acesso à tabela meeting_participants, inclusive o bloqueio de escrita do participante e a contagem de convites sem resposta |
| `photoRepo` | `UserProfilePhotoRepository` | Dependência `UserProfilePhotoRepository`: findByUserId, save e delete da tabela user_profile_photos. |
| `auditLogRepo` | `AuditLogRepository` | Dependência `AuditLogRepository`: Acesso à tabela audit_logs (save, count, findTop100ByOrderByCreatedAtDesc, deleteAllExceptAdminLogs). |
| `passwordEncoder` | `PasswordEncoder` | Codificador BCrypt usado para armazenar e conferir senhas e códigos. |

## Métodos ou funções declarados

### `deleteAccount`
Exclui a conta autenticada numa transação: confere a palavra EXCLUIR, recusa o administrador do sistema e o dono de alguma organização, apaga os pedidos de acesso, os convites de organização e de comissão pendentes, os convites de reuniões que ainda não começaram e a foto, anonimiza a linha (nome "Usuário excluído", e-mail excluido-{id}@spotmeet.invalid, dados pessoais e códigos nulos, senha aleatória e e-mail não verificado), revoga os tokens e grava ACCOUNT_DELETED. Visibilidade: público.

#### Entrada
- `email: String` (e-mail da conta autenticada, lido do token)
- `confirmation: String` (palavra digitada pela pessoa; precisa ser EXCLUIR)

#### Retorno
- `void`: sem valor de retorno.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
