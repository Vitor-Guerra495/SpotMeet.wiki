Regras de criação, listagem, edição, exclusão e reenvio de organizações: normalização, unicidade, permissão do dono ou vice, reavaliação única, exclusão em cascata e auditoria.

**Camada:** API (service). **Arquivo:** [service/OrganizationService.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/service/OrganizationService.java#L40).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `organizationRepo` | `OrganizationRepository` | Dependência `OrganizationRepository`: Acesso à tabela organizations: bloqueios de tabela e de linha, consultas de unicidade por nome, chave e CNPJ e listagem com o dono. |
| `userRepo` | `UserRepository` | Dependência `UserRepository`: Acesso à tabela users (findByEmail e findByEmailForUpdate, com bloqueio de linha; findInviteCandidates, que busca pessoas para o convite por parte do nome ou do e-mail). |
| `organizationMemberRepo` | `OrganizationMemberRepository` | Dependência `OrganizationMemberRepository`: Acesso à tabela organization_members, para conferir o papel e a participação do usuário na organização. |
| `committeeRepo` | `CommitteeRepository` | Dependência `CommitteeRepository`: Acesso à tabela committees, incluindo existsByNormalizedName (duplicidade sem diferenciar caixa e espaços extras). |
| `committeeMemberRepo` | `CommitteeMemberRepository` | Dependência `CommitteeMemberRepository`: Acesso à tabela committee_members: vínculo por usuário e comissão, listagens por status e contagens. |
| `accessRequestRepo` | `AccessRequestRepository` | Dependência `AccessRequestRepository`: Acesso à tabela access_requests: lista e apaga as solicitações da organização excluída. |
| `invitationRepo` | `OrganizationInvitationRepository` | Dependência `OrganizationInvitationRepository`: Acesso à tabela organization_invitations; apaga os convites da organização excluída. |
| `auditLogRepo` | `AuditLogRepository` | Dependência `AuditLogRepository`: Acesso à tabela audit_logs (save, count, findTop100ByOrderByCreatedAtDesc, deleteAllExceptAdminLogs). |

## Métodos ou funções declarados

### `createOrganization`
Cria a organização e o vínculo de dono, após validar nome, chave e CNPJ, com situação inicial de análise. Visibilidade: público.

#### Entrada
- `ownerEmail: String` (e-mail do dono da organização)
- `dto: OrganizationRequestDTO` (Corpo de criação e de edição (name, accessKey, cnpj), com as validações e a normalização dos valores)

#### Retorno
- `OrganizationResponseDTO`: DTO da organização criada, preparado para o dono que a cadastrou.

### `listMyOrganizations`
Lista as organizações às quais o usuário está vinculado, com seu papel e informações visíveis. Visibilidade: público.

#### Entrada
- `userEmail: String` (e-mail do usuário)

#### Retorno
- `List<OrganizationResponseDTO>`: DTOs das organizações às quais a conta pertence, com seu papel em cada vínculo e informações permitidas ao observador.

### `updateOrganization`
Altera nome, chave, CNPJ e visibilidade da organização após conferir liderança e unicidade. Visibilidade: público.

#### Entrada
- `organizationId: Long` (identificador da organização)
- `executorEmail: String` (e-mail de quem executa a operação)
- `dto: OrganizationRequestDTO` (Corpo de criação e de edição (name, accessKey, cnpj), com as validações e a normalização dos valores)

#### Retorno
- `OrganizationResponseDTO`: DTO da organização salva com os dados atualizados e a visibilidade permitida ao executor.

### `resubmitOrganization`
Reenvia a organização recusada para análise com a justificativa do responsável. Visibilidade: público.

#### Entrada
- `organizationId: Long` (identificador da organização)
- `executorEmail: String` (e-mail de quem executa a operação)
- `justification: String` (justificativa opcional da abstenção, desconsiderada nos votos sim e não)

#### Retorno
- `OrganizationResponseDTO`: DTO da organização reenviada à análise, com situação e indicação de reenvio atualizadas.

### `checkAvailability`
Confere se nome, chave e CNPJ já pertencem a outra organização, sob o bloqueio de escrita. Visibilidade: privado.

#### Entrada
- `name: String` (nome de exibição)
- `accessKey: String` (chave pública de acesso à organização, com prefixo #)
- `cnpj: String` (CNPJ da organização, quando informado)
- `excludedId: Long` (identificador ignorado na busca de duplicidade por ser o registro em edição)

#### Retorno
- `void`: sem valor de retorno.

### `normalizeCnpj`
Remove espaços das extremidades do CNPJ e converte valor vazio em null. Visibilidade: privado.

#### Entrada
- `value: String` (CNPJ informado no cadastro ou edição, que será normalizado para conferência de duplicidade)

#### Retorno
- `String`: CNPJ com os caracteres de espaço das extremidades normalizados; null para valor ausente ou vazio.

### `requireOwnerOrViceOwner`
Confere se o executor pode administrar a organização como dono, vice-líder ou administrador autorizado. Visibilidade: privado.

#### Entrada
- `executor: User` (conta que executa a operação)
- `org: Organization` (organização em que o papel da conta é conferido)

#### Retorno
- `void`: sem valor de retorno.

### `deleteOrganization`
Confere a autoridade do executor, remove os vínculos e registros associados, exclui a organização e registra a ação. Visibilidade: público.

#### Entrada
- `organizationId: Long` (identificador da organização)
- `executorEmail: String` (e-mail de quem executa a operação)

#### Retorno
- `void`: sem valor de retorno.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
