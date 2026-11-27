Regras de comissão: autorização do líder (requireOrganizationLeader), validação e unicidade do nome, estados do vínculo (convite, solicitação, ativo, recusado), contadores e auditoria.

**Camada:** API (service). **Arquivo:** [service/CommitteeService.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/service/CommitteeService.java#L38).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `committeeRepo` | `CommitteeRepository` | Dependência `CommitteeRepository`: Acesso à tabela committees, incluindo existsByNormalizedName (duplicidade sem diferenciar caixa e espaços extras). |
| `committeeMemberRepo` | `CommitteeMemberRepository` | Dependência `CommitteeMemberRepository`: Acesso à tabela committee_members: vínculo por usuário e comissão, listagens por status e contagens. |
| `organizationRepo` | `OrganizationRepository` | Dependência `OrganizationRepository`: Acesso à tabela organizations: bloqueios de tabela e de linha, consultas de unicidade por nome, chave e CNPJ e listagem com o dono. |
| `organizationMemberRepo` | `OrganizationMemberRepository` | Dependência `OrganizationMemberRepository`: Acesso à tabela organization_members, para conferir o papel e a participação do usuário na organização. |
| `userRepo` | `UserRepository` | Dependência `UserRepository`: Acesso à tabela users (findByEmail e findByEmailForUpdate, com bloqueio de linha; findInviteCandidates, que busca pessoas para o convite por parte do nome ou do e-mail). |
| `auditLogRepo` | `AuditLogRepository` | Dependência `AuditLogRepository`: Acesso à tabela audit_logs (save, count, findTop100ByOrderByCreatedAtDesc, deleteAllExceptAdminLogs). |
| `emailService` | `EmailService` | Dependência `EmailService`: Prepara os e-mails da conta, da organização, da comissão e das reuniões e agenda a entrega após o commit da transação. |

## Métodos ou funções declarados

### `findUserByEmail`
Obtém a conta que executa a operação pelo e-mail autenticado. Visibilidade: privado.

#### Entrada
- `email: String` (e-mail da conta autenticada que executa a operação na comissão)

#### Retorno
- `User`: Conta localizada pelo e-mail; lança exceção se não existir.

### `requireOrganizationLeader`
Aceita SYSADMIN, dono da organização ou vínculo de dono, vice-líder ou subdono; rejeita os demais executores. Visibilidade: público.

#### Entrada
- `executor: User` (conta que executa a operação)
- `organizationId: Long` (identificador da organização)

#### Retorno
- `void`: sem valor de retorno.

### `createCommittee`
Cria uma comissão na organização após conferir liderança, nome e ausência de duplicidade. Visibilidade: público.

#### Entrada
- `organizationId: Long` (identificador da organização)
- `leaderEmail: String` (e-mail do líder que executa a operação)
- `dto: CommitteeRequestDTO` (Entrada de criação e edição de comissão (name e description), com normalização do nome e Bean Validation)

#### Retorno
- `CommitteeResponseDTO`: DTO da comissão salva, inicialmente com zero integrantes ativos e zero pendências.

### `listCommittees`
Lista as comissões da organização para um usuário autorizado, incluindo o presidente. Visibilidade: público.

#### Entrada
- `organizationId: Long` (identificador da organização)
- `userEmail: String` (e-mail do usuário)

#### Retorno
- `List<CommitteeResponseDTO>`: DTOs das comissões da organização por nome crescente, com totais de ativos/pendentes e nome do presidente ativo quando houver.

### `updateCommittee`
Altera nome e descrição da comissão após conferir liderança e disponibilidade do nome. Visibilidade: público.

#### Entrada
- `committeeId: Long` (identificador da comissão)
- `leaderEmail: String` (e-mail do líder que executa a operação)
- `dto: CommitteeRequestDTO` (Entrada de criação e edição de comissão (name e description), com normalização do nome e Bean Validation)

#### Retorno
- `CommitteeResponseDTO`: DTO da comissão atualizada, com totais de integrantes ativos e pendentes.

### `validateName`
Normaliza o nome da comissão e rejeita tamanho ou conteúdo inválido. Visibilidade: privado.

#### Entrada
- `name: String` (nome de exibição)

#### Retorno
- `String`: Nome com espaços normalizados, validado entre 2 e 50 caracteres permitidos; lança exceção se inválido.

### `checkNameAvailability`
Verifica se outra comissão da organização já usa o nome normalizado. Visibilidade: privado.

#### Entrada
- `organizationId: Long` (identificador da organização)
- `name: String` (nome de exibição)
- `excludedId: Long` (identificador ignorado na busca de duplicidade por ser o registro em edição)

#### Retorno
- `void`: sem valor de retorno.

### `deleteCommittee`
Exclui a comissão após conferir liderança e registra a remoção na auditoria. Visibilidade: público.

#### Entrada
- `committeeId: Long` (identificador da comissão)
- `leaderEmail: String` (e-mail do líder que executa a operação)

#### Retorno
- `void`: sem valor de retorno.

### `listUserCommitteeLinks`
Lista cada comissão da organização com a situação do usuário escolhido, inclusive as sem vínculo, marcadas com linked=false. Visibilidade: público.

#### Entrada
- `organizationId: Long` (identificador da organização)
- `targetUserId: Long` (identificador do usuário afetado pela operação)
- `executorEmail: String` (e-mail de quem executa a operação)

#### Retorno
- `List<UserCommitteeLinkDTO>`: Lista das comissões da organização e da situação de vínculo do usuário consultado em cada uma, inclusive quando não há vínculo.

### `addUserToCommittee`
Convida um integrante da organização; bloqueia vínculo ativo ou convite aguardando aceite, aprova diretamente pedido aguardando liderança e permite novo convite após recusa. Visibilidade: público.

#### Entrada
- `committeeId: Long` (identificador da comissão)
- `targetUserId: Long` (identificador do usuário afetado pela operação)
- `leaderEmail: String` (e-mail do líder que executa a operação)

#### Retorno
- `CommitteeMemberResponseDTO`: DTO do vínculo salvo como convite ao integrante, com dados do usuário, comissão, papel e situação.

### `removeUserFromCommittee`
Confere a liderança da organização e remove o vínculo indicado da comissão, inclusive quando esse vínculo é o de presidente. Visibilidade: público.

#### Entrada
- `committeeId: Long` (identificador da comissão)
- `targetUserId: Long` (identificador do usuário afetado pela operação)
- `leaderEmail: String` (e-mail do líder que executa a operação)

#### Retorno
- `void`: sem valor de retorno.

### `listInviteCandidates`
Lista integrantes ativos da organização sem vínculo impeditivo na comissão, incluindo quem recusou convite anterior. Visibilidade: público.

#### Entrada
- `committeeId: Long` (identificador da comissão)
- `leaderEmail: String` (e-mail do líder que executa a operação)

#### Retorno
- `List<InviteCandidateDTO>`: Pessoas da organização sem vínculo ativo ou pendente impeditivo na comissão, ordenadas por nome, com id, nome e e-mail.

### `listActiveMembers`
Lista os integrantes ativos da comissão para uma consulta autorizada. Visibilidade: público.

#### Entrada
- `committeeId: Long` (identificador da comissão)
- `userEmail: String` (e-mail do usuário)

#### Retorno
- `List<CommitteeMemberResponseDTO>`: DTOs dos vínculos ACTIVE da comissão; lista vazia se não houver.

### `listPresidedCommittees`
Lista as comissões nas quais a conta possui vínculo ativo de presidente. Visibilidade: público.

#### Entrada
- `userEmail: String` (e-mail do usuário)

#### Retorno
- `List<CommitteeMemberResponseDTO>`: DTOs dos vínculos ativos do usuário com papel COMMITTEE_ADMIN.

### `assignPresident`
Designa o integrante ativo escolhido como presidente, substituindo o anterior e preservando um único presidente. Visibilidade: público.

#### Entrada
- `committeeId: Long` (identificador da comissão)
- `targetUserId: Long` (identificador do usuário afetado pela operação)
- `leaderEmail: String` (e-mail do líder que executa a operação)

#### Retorno
- `CommitteeMemberResponseDTO`: DTO do vínculo que passou a presidir a comissão, ou do vínculo já presidente quando não é necessária mudança.

### `listMyInvitations`
Lista convites pendentes de comissão para o usuário autenticado. Visibilidade: público.

#### Entrada
- `userEmail: String` (e-mail do usuário)

#### Retorno
- `List<CommitteeMemberResponseDTO>`: DTOs dos convites do usuário em PENDING_USER_ACCEPTANCE; lista vazia se não houver.

### `respondInvitation`
Registra aceite ou recusa do convite de comissão pelo destinatário. Visibilidade: público.

#### Entrada
- `committeeId: Long` (identificador da comissão)
- `userEmail: String` (e-mail do usuário)
- `accept: boolean` (decisão de aceitar ou recusar)

#### Retorno
- `CommitteeMemberResponseDTO`: DTO do vínculo após aceitar ou recusar o convite, com situação e data da resposta atualizadas.

### `requestToJoin`
Cria o pedido de participação de um integrante elegível; se já há convite aguardando seu aceite, aceita esse convite e ativa o vínculo diretamente. Visibilidade: público.

#### Entrada
- `committeeId: Long` (identificador da comissão)
- `userEmail: String` (e-mail do usuário)

#### Retorno
- `CommitteeMemberResponseDTO`: DTO do vínculo criado ou reaberto como solicitação; se já havia convite pendente para o usuário, corresponde ao vínculo aceito.

### `listPendingJoinRequests`
Lista os pedidos pendentes de uma comissão para a liderança autorizada. Visibilidade: público.

#### Entrada
- `committeeId: Long` (identificador da comissão)
- `leaderEmail: String` (e-mail do líder que executa a operação)

#### Retorno
- `List<CommitteeMemberResponseDTO>`: DTOs dos vínculos da comissão em PENDING_LEADER_APPROVAL.

### `respondJoinRequest`
Aprova ou recusa o pedido de entrada na comissão, registrando o vínculo e a decisão. Visibilidade: público.

#### Entrada
- `membershipId: Long` (identificador do vínculo)
- `leaderEmail: String` (e-mail do líder que executa a operação)
- `approve: boolean` (decisão de aprovar ou reprovar)

#### Retorno
- `CommitteeMemberResponseDTO`: DTO do vínculo após a aprovação ou recusa da solicitação pelo líder.

### `listPendingJoinRequestsForOrganization`
Reúne os pedidos de entrada pendentes das comissões da organização. Visibilidade: público.

#### Entrada
- `organizationId: Long` (identificador da organização)
- `executorEmail: String` (e-mail de quem executa a operação)

#### Retorno
- `List<CommitteeMemberResponseDTO>`: DTOs dos vínculos em PENDING_LEADER_APPROVAL de todas as comissões da organização.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
