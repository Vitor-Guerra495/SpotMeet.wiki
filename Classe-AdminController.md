Rotas administrativas (/api/admin/organizations/**, /api/admin/reports e /api/admin/system/**): consulta, aprovação, recusa e bloqueio de organizações, status e detalhes dos subsistemas, relatórios com máscara LGPD, reinício de subsistema e reset total; exige ADMIN ou SYSADMIN e converte exceções em códigos HTTP.

**Camada:** API (controller). **Arquivo:** [controller/AdminController.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/controller/AdminController.java#L17).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `adminService` | `AdminService` | Dependência `AdminService`: Regras administrativas das organizações: conferência do perfil, listagem com máscaras e contagens, aprovação, recusa, bloqueio, validação do motivo e auditoria. |

## Métodos ou funções declarados

### `listOrganizations`
Recebe GET no caminho `/organizations` do controller e encaminha a operação a `adminService.listOrganizations`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `authentication: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com lista de AdminOrganizationDTO de todas as organizações. Sem autenticação retorna 401 em texto; SecurityException retorna 403 em texto; outra exceção capturada retorna 500 em texto.

### `listPendingOrganizations`
Recebe GET no caminho `/organizations/pending` do controller e encaminha a operação a `adminService.listPendingOrganizations`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `authentication: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com lista de AdminOrganizationDTO pendentes de análise. Sem autenticação retorna 401 em texto; SecurityException retorna 403 em texto; outra exceção capturada retorna 500 em texto.

### `invalidModerationBody`
Converte corpo ausente ou inválido da decisão administrativa em resposta HTTP 400. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `ResponseEntity<?>`: HTTP 400 com JSON contendo message sobre dados de moderação inválidos.

### `approveOrganization`
Recebe POST no caminho `/organizations/{id}/approve` do controller e encaminha a operação a `adminService.approveOrganization`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `id: Long` (identificador do registro)
- `authentication: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com AdminOrganizationDTO da organização aprovada. IllegalArgumentException retorna 404 em texto. Sem autenticação retorna 401 em texto; SecurityException retorna 403 em texto; outra exceção capturada retorna 500 em texto.

### `rejectOrganization`
Recebe POST no caminho `/organizations/{id}/reject` do controller e encaminha a operação a `adminService.rejectOrganization`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `id: Long` (identificador do registro)
- `body: OrganizationRejectionDTO` (corpo enviado na requisição)
- `authentication: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com AdminOrganizationDTO da organização recusada; InvalidModerationReasonException retorna 400 com JSON message; IllegalArgumentException retorna 404 em texto. Sem autenticação retorna 401 em texto; SecurityException retorna 403 em texto; outra exceção capturada retorna 500 em texto.

### `updateOrganizationStatus`
Recebe PATCH no caminho `/organizations/{id}/status` do controller e encaminha a operação a `adminService.updateOrganizationStatus`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `id: Long` (identificador do registro)
- `dto: UpdateOrganizationStatusDTO` (Corpo da alteração de estado (approved e justification))
- `authentication: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com AdminOrganizationDTO atualizado; InvalidModerationReasonException retorna 400 com JSON message; IllegalArgumentException retorna 404 em texto. Sem autenticação retorna 401 em texto; SecurityException retorna 403 em texto; outra exceção capturada retorna 500 em texto.

### `getSystemStatus`
Recebe GET no caminho `/system/status` do controller e encaminha a operação a `adminService.getSystemStatus`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `authentication: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com SystemStatusDTO, com subsistemas, memória, versão e tempo de atividade. Sem autenticação retorna 401 em texto; SecurityException retorna 403 em texto; outra exceção capturada retorna 500 em texto.

### `getSystemDetails`
Recebe GET no caminho `/system/details` do controller e encaminha a operação a `adminService.getSystemDetails`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `authentication: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com SystemDetailsDTO, com dados coletados do banco, da API e da JVM. Sem autenticação retorna 401 em texto; SecurityException retorna 403 em texto; outra exceção capturada retorna 500 em texto.

### `getReports`
Recebe GET no caminho `/reports` do controller e encaminha a operação a `adminService.getReports`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `authentication: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com AdminReportDTO, com totais e atividades recentes. Sem autenticação retorna 401 em texto; SecurityException retorna 403 em texto; outra exceção capturada retorna 500 em texto.

### `restartSystem`
Recebe POST no caminho `/system/restart` do controller e encaminha a operação a `adminService.restartSystem`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `dto: CriticalActionRequestDTO` (Corpo do reinício e do reset: confirmation, reason e subsystem)
- `authentication: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com success, subsystem, message, executor e timestamp. IllegalArgumentException retorna 400 em texto. Sem autenticação retorna 401 em texto; SecurityException retorna 403 em texto; outra exceção capturada retorna 500 em texto.

### `resetSystem`
Recebe POST no caminho `/system/reset` do controller e encaminha a operação a `adminService.resetSystem`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `dto: CriticalActionRequestDTO` (Corpo do reinício e do reset: confirmation, reason e subsystem)
- `authentication: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com success, message, adminPreserved, reason e timestamp. IllegalArgumentException retorna 400 em texto. Sem autenticação retorna 401 em texto; SecurityException retorna 403 em texto; outra exceção capturada retorna 500 em texto.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
