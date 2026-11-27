Envio, consulta e resposta de convites de organização, com validade de 24 horas.

**Camada:** API (service). **Arquivo:** [service/OrganizationInvitationService.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/service/OrganizationInvitationService.java#L20).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `MIN_SEARCH_LENGTH` | `int` | Quantidade mínima de caracteres para pesquisar candidatos ao convite. |
| `MAX_SEARCH_RESULTS` | `int` | Quantidade máxima de candidatos retornados em uma pesquisa. |
| `invitationRepo` | `OrganizationInvitationRepository` | Dependência `OrganizationInvitationRepository`: Acesso à tabela organization_invitations; apaga os convites da organização excluída. |
| `organizationRepo` | `OrganizationRepository` | Dependência `OrganizationRepository`: Acesso à tabela organizations: bloqueios de tabela e de linha, consultas de unicidade por nome, chave e CNPJ e listagem com o dono. |
| `memberRepo` | `OrganizationMemberRepository` | Dependência `OrganizationMemberRepository`: Acesso à tabela organization_members, para conferir o papel e a participação do usuário na organização. |
| `userRepo` | `UserRepository` | Dependência `UserRepository`: Acesso à tabela users (findByEmail e findByEmailForUpdate, com bloqueio de linha; findInviteCandidates, que busca pessoas para o convite por parte do nome ou do e-mail). |
| `accessRequestRepo` | `AccessRequestRepository` | Dependência `AccessRequestRepository`: Acesso à tabela access_requests: lista e apaga as solicitações da organização excluída. |
| `auditLogRepo` | `AuditLogRepository` | Dependência `AuditLogRepository`: Acesso à tabela audit_logs (save, count, findTop100ByOrderByCreatedAtDesc, deleteAllExceptAdminLogs). |
| `emailService` | `EmailService` | Dependência `EmailService`: Prepara os e-mails da conta, da organização, da comissão e das reuniões e agenda a entrega após o commit da transação. |

## Métodos ou funções declarados

### `authenticatedUser`
Resolve a conta do executor pelo e-mail autenticado. Visibilidade: privado.

#### Entrada
- `email: String` (e-mail, lido do token da sessão pelo controller, da conta autenticada que faz a operação)

#### Retorno
- `User`: Conta correspondente ao e-mail, com confirmação concluída; lança SecurityException se ausente ou não confirmada.

### `requireOwnerOrVice`
Exige dono ou vice-líder para convidar integrantes da organização. Visibilidade: privado.

#### Entrada
- `executor: User` (conta que executa a operação)
- `organization: Organization` (organização em que o papel de quem convida é conferido)

#### Retorno
- `void`: sem valor de retorno.

### `invite`
Cria ou renova um convite válido para a organização aprovada e agenda o e-mail ao destinatário. Visibilidade: público.

#### Entrada
- `organizationId: Long` (identificador da organização)
- `dto: OrganizationInvitationRequestDTO` (Entrada do convite: e-mail do convidado)
- `executorEmail: String` (e-mail de quem executa a operação)

#### Retorno
- `OrganizationInvitationResponseDTO`: DTO do convite salvo, com organização, destinatário, autor, situação e validade.

### `findCandidates`
Pesquisa contas elegíveis ao convite, excluindo integrantes e convites impeditivos. Visibilidade: público.

#### Entrada
- `organizationId: Long` (identificador da organização)
- `query: String` (texto usado na pesquisa)
- `executorEmail: String` (e-mail de quem executa a operação)

#### Retorno
- `List<InviteCandidateDTO>`: Até dez pessoas elegíveis, com id, nome e e-mail; lista vazia se o termo tiver menos de três caracteres ou não houver candidatas.

### `listMine`
Lista convites pendentes e ainda válidos destinados à conta autenticada. Visibilidade: público.

#### Entrada
- `email: String` (e-mail, lido do token da sessão pelo controller, da conta autenticada que faz a operação)

#### Retorno
- `List<OrganizationInvitationResponseDTO>`: Convites pendentes não expirados do destinatário, para organizações aprovadas das quais ainda não é membro, por criação decrescente.

### `respond`
Confere destinatário e validade do convite e registra aceite com vínculo ou recusa. Visibilidade: público.

#### Entrada
- `invitationId: Long` (identificador do convite)
- `accept: boolean` (decisão de aceitar ou recusar)
- `email: String` (e-mail, lido do token da sessão pelo controller, da conta autenticada que faz a operação)

#### Retorno
- `OrganizationInvitationResponseDTO`: DTO do convite salvo após aceitar ou recusar, com situação e instante da resposta.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
