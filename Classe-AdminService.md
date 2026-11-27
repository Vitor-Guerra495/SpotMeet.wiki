Regras administrativas das organizações: conferência do perfil, listagem com máscaras e contagens, aprovação, recusa, bloqueio, validação do motivo e auditoria.

**Camada:** API (service). **Arquivo:** [service/AdminService.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/service/AdminService.java#L55).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `log` | `Logger` | Registrador de eventos e falhas do servidor. |
| `organizationRepo` | `OrganizationRepository` | Dependência `OrganizationRepository`: Acesso à tabela organizations: bloqueios de tabela e de linha, consultas de unicidade por nome, chave e CNPJ e listagem com o dono. |
| `userRepo` | `UserRepository` | Dependência `UserRepository`: Acesso à tabela users (findByEmail e findByEmailForUpdate, com bloqueio de linha; findInviteCandidates, que busca pessoas para o convite por parte do nome ou do e-mail). |
| `organizationMemberRepo` | `OrganizationMemberRepository` | Dependência `OrganizationMemberRepository`: Acesso à tabela organization_members, para conferir o papel e a participação do usuário na organização. |
| `committeeRepo` | `CommitteeRepository` | Dependência `CommitteeRepository`: Acesso à tabela committees, incluindo existsByNormalizedName (duplicidade sem diferenciar caixa e espaços extras). |
| `auditLogRepo` | `AuditLogRepository` | Dependência `AuditLogRepository`: Acesso à tabela audit_logs (save, count, findTop100ByOrderByCreatedAtDesc, deleteAllExceptAdminLogs). |
| `committeeMemberRepo` | `CommitteeMemberRepository` | Dependência `CommitteeMemberRepository`: Acesso à tabela committee_members: vínculo por usuário e comissão, listagens por status e contagens. |
| `accessRequestRepo` | `AccessRequestRepository` | Dependência `AccessRequestRepository`: Acesso à tabela access_requests: lista e apaga as solicitações da organização excluída. |
| `invitationRepo` | `OrganizationInvitationRepository` | Dependência `OrganizationInvitationRepository`: Acesso à tabela organization_invitations; apaga os convites da organização excluída. |
| `dataSource` | `DataSource` | Fonte de conexões com o banco de dados. |
| `monitoringService` | `SystemMonitoringService` | Dependência `SystemMonitoringService`: Coleta versão, tempo em execução, recursos da JVM, estado geral e os detalhes do banco (com o número de linhas das 19 tabelas da lista TABLES) e da API. |
| `emailService` | `EmailService` | Dependência `EmailService`: Prepara os e-mails da conta, da organização, da comissão e das reuniões e agenda a entrega após o commit da transação. |
| `context` | `ApplicationContext` | Contexto do servidor ou da operação em andamento. |
| `lastNetworkRestart` | `LocalDateTime` | Instante da última tentativa de reinício da rede. |
| `serverPort` | `String` | Porta HTTP do servidor. |

## Métodos ou funções declarados

### `validateSysAdmin`
Confere se a conta executora possui permissão administrativa para a operação. Visibilidade: privado.

#### Entrada
- `executorEmail: String` (e-mail de quem executa a operação)

#### Retorno
- `User`: Conta de papel ADMIN ou SYSADMIN; lockUser controla o bloqueio da consulta para escrita. Lança exceção se a conta não existir ou não tiver um desses papéis.

### `validateSysAdmin`
Confere se a conta executora possui permissão administrativa para a operação. Visibilidade: privado.

#### Entrada
- `executorEmail: String` (e-mail de quem executa a operação)
- `lockUser: boolean` (indicação de bloqueio da conta durante a operação)

#### Retorno
- `User`: Conta de papel ADMIN ou SYSADMIN; lockUser controla o bloqueio da consulta para escrita. Lança exceção se a conta não existir ou não tiver um desses papéis.

### `toDTO`
Monta os dados administrativos da organização, incluindo contagens e dados pessoais mascarados. Visibilidade: privado.

#### Entrada
- `org: Organization` (organização cuja situação o administrador consulta ou muda)

#### Retorno
- `AdminOrganizationDTO`: DTO administrativo da organização, com totais de membros/comissões e e-mail do dono/CNPJ mascarados.

### `listOrganizations`
Lista as organizações para consulta administrativa. Visibilidade: público.

#### Entrada
- `executorEmail: String` (e-mail de quem executa a operação)

#### Retorno
- `List<AdminOrganizationDTO>`: Lista de todas as organizações em DTOs administrativos com dados pessoais mascarados.

### `listPendingOrganizations`
Lista os cadastros de organização que aguardam análise administrativa. Visibilidade: público.

#### Entrada
- `executorEmail: String` (e-mail de quem executa a operação)

#### Retorno
- `List<AdminOrganizationDTO>`: Lista das organizações pendentes de análise, em DTOs administrativos.

### `approveOrganization`
Aprova a organização após conferir o administrador e notifica o responsável. Visibilidade: público.

#### Entrada
- `orgId: Long` (identificador da organização)
- `executorEmail: String` (e-mail de quem executa a operação)

#### Retorno
- `AdminOrganizationDTO`: DTO administrativo da organização aprovada.

### `rejectOrganization`
Recusa o cadastro com justificativa obrigatória e notifica o responsável. Visibilidade: público.

#### Entrada
- `orgId: Long` (identificador da organização)
- `reason: String` (justificativa da decisão)
- `executorEmail: String` (e-mail de quem executa a operação)

#### Retorno
- `AdminOrganizationDTO`: DTO administrativo da organização recusada, com o motivo registrado.

### `updateOrganizationStatus`
Altera a situação administrativa entre aprovada e bloqueada, exigindo justificativa quando aplicável. Visibilidade: público.

#### Entrada
- `orgId: Long` (identificador da organização)
- `approved: boolean` (indicação de aprovação)
- `justification: String` (motivo administrativo informado para a mudança de situação da organização)
- `executorEmail: String` (e-mail de quem executa a operação)

#### Retorno
- `AdminOrganizationDTO`: DTO administrativo da organização após alterar sua aprovação ou bloqueio.

### `notifyStatusChange`
Seleciona e agenda o aviso correspondente à mudança da situação da organização. Visibilidade: privado.

#### Entrada
- `org: Organization` (organização cuja situação o administrador consulta ou muda)
- `previousStatus: String` (situação anterior à alteração)
- `wasApproved: boolean` (indicação de aprovação antes da alteração)
- `reason: String` (justificativa da decisão)

#### Retorno
- `void`: sem valor de retorno.

### `validateModerationReason`
Normaliza e valida a justificativa de recusa ou bloqueio. Visibilidade: privado.

#### Entrada
- `reason: String` (justificativa da decisão)

#### Retorno
- `String`: Justificativa sem espaços nas extremidades e dentro dos limites aceitos; lança exceção se inválida.

### `getSystemStatus`
Reúne a situação dos subsistemas para a tela de Monitoramento. Visibilidade: público.

#### Entrada
- `executorEmail: String` (e-mail de quem executa a operação)

#### Retorno
- `SystemStatusDTO`: Situação resumida do sistema: versão, tempo em execução, banco, rede, recursos e situação geral.

### `getSystemDetails`
Reúne diagnóstico detalhado de banco, conexões, requisições HTTP e recursos para a consulta administrativa. Visibilidade: público.

#### Entrada
- `executorEmail: String` (e-mail de quem executa a operação)

#### Retorno
- `SystemDetailsDTO`: Detalhes atuais do banco, API e recursos coletados pelo monitoramento.

### `buildNetworkInfo`
Monta o diagnóstico da rede com endereços, porta HTTP e resultado da verificação de conexão. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `SubsystemInfo`: Situação da porta HTTP e descrição dos endereços/reinício de rede; falha no teste retorna objeto com FAILURE, não null.

### `listNetworkAddresses`
Enumera os endereços das interfaces de rede ativas do servidor. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `List<String>`: Lista de endereços IPv4 das interfaces ativas elegíveis; pode ficar vazia quando não há endereços ou a leitura falha.

### `getReports`
Monta contagens de usuários, organizações, comissões e auditoria, com dados pessoais mascarados. Visibilidade: público.

#### Entrada
- `executorEmail: String` (e-mail de quem executa a operação)

#### Retorno
- `AdminReportDTO`: Totais administrativos e até cem atividades recentes, com dados pessoais mascarados e instante da geração.

### `restartSystem`
Encaminha a ação administrativa ao subsistema solicitado e registra a operação. Visibilidade: público.

#### Entrada
- `dto: CriticalActionRequestDTO` (Corpo do reinício e do reset: confirmation, reason e subsystem)
- `executorEmail: String` (e-mail de quem executa a operação)

#### Retorno
- `Map<String, Object>`: Mapa com success=true, subsystem, message, executor e timestamp do reinício solicitado.

### `restartDatabase`
Renova as conexões do pool e verifica o acesso ao banco, sem reiniciar o processo PostgreSQL. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Mensagem de sucesso após renovar conexões e testar o banco; falha é lançada como exceção.

### `restartNetwork`
Fecha e reabre os conectores HTTP do servidor e registra o instante da tentativa. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Mensagem de que o reinício do conector foi agendado; o texto não confirma que a reabertura assíncrona já terminou.

### `reopenConnectors`
Reabre os conectores do Tomcat após o intervalo usado no reinício da rede. Visibilidade: privado.

#### Entrada
- `connectors: Connector[]` (conectores HTTP do Tomcat)

#### Retorno
- `void`: sem valor de retorno.

### `startConnector`
Inicia o conector HTTP e trata eventual falha da abertura. Visibilidade: privado.

#### Entrada
- `connector: Connector` (conector HTTP do Tomcat)

#### Retorno
- `void`: sem valor de retorno.

### `restartResources`
Solicita coleta de lixo da JVM e atualiza as métricas dos recursos. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Mensagem com a diferença não negativa entre o uso de memória medido antes/depois e o uso final em MB.

### `resetSystem`
Limpa os dados do sistema preservando a conta administradora executora e registra o reset. Visibilidade: público.

#### Entrada
- `dto: CriticalActionRequestDTO` (Corpo do reinício e do reset: confirmation, reason e subsystem)
- `executorEmail: String` (e-mail de quem executa a operação)

#### Retorno
- `Map<String, Object>`: Mapa com success=true, message, adminPreserved, reason e timestamp do reset.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
