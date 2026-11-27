Rotas de solicitações de acesso, listagem de membros, promoção, rebaixamento e revogação.

**Camada:** API (controller). **Arquivo:** [controller/MembershipController.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/controller/MembershipController.java#L25).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `membershipService` | `MembershipService` | Dependência `MembershipService`: Solicitação, aprovação e rejeição de acesso; promoção, rebaixamento, revogação e transferência de liderança; regras da hierarquia. |

## Métodos ou funções declarados

### `requestAccess`
Recebe POST no caminho `/api/access-requests` do controller e encaminha a operação a `membershipService.requestAccess`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `body: AccessRequestDTO` (corpo enviado na requisição)
- `accessKey: String` (chave pública de acesso à organização, com prefixo #)
- `authentication: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<?>`: HTTP 201 com AccessRequestResponseDTO; retorna JSON message em 401 sem autenticação, 400 por chave ausente, 404 por IllegalArgumentException ou 409 por IllegalStateException.

### `previewOrganization`
Recebe GET no caminho `/api/organizations/preview` do controller e encaminha a operação a `membershipService.previewByKey`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `accessKey: String` (chave pública de acesso à organização, com prefixo #)
- `authentication: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com OrganizationPreviewDTO; retorna JSON message em 401 sem autenticação, 404 por IllegalArgumentException ou 409 por IllegalStateException.

### `listedOrganizations`
Recebe GET no caminho `/api/organizations/listed` do controller e encaminha a operação a `membershipService.listListed`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `authentication: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com lista de ListedOrganizationDTO; sem autenticação retorna 401 com JSON message.

### `approveAccess`
Recebe POST no caminho `/api/access-requests/{requestId}/approve` do controller e encaminha a operação a `membershipService.approveAccess`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `requestId: Long` (identificador do pedido de acesso)
- `authentication: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com AccessRequestResponseDTO aprovado. Falhas capturadas retornam texto: 401 sem autenticação, 403 por SecurityException, 404 por IllegalArgumentException e 409 por IllegalStateException.

### `rejectAccess`
Recebe POST no caminho `/api/access-requests/{requestId}/reject` do controller e encaminha a operação a `membershipService.rejectAccess`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `requestId: Long` (identificador do pedido de acesso)
- `authentication: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com AccessRequestResponseDTO recusado. Falhas capturadas retornam texto: 401 sem autenticação, 403 por SecurityException, 404 por IllegalArgumentException e 409 por IllegalStateException.

### `revokeAccess`
Recebe DELETE no caminho `/api/organizations/{organizationId}/members/{memberId}` do controller e encaminha a operação a `membershipService.revokeAccess`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `organizationId: Long` (identificador da organização)
- `memberId: Long` (identificador do integrante)
- `authentication: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com mensagem de texto confirmando a revogação do acesso; 401 sem autenticação, 403 por SecurityException e 400 por IllegalArgumentException, todos em texto.

### `listPendingRequests`
Recebe GET no caminho `/api/organizations/{organizationId}/access-requests` do controller e encaminha a operação a `membershipService.listPendingRequests`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `organizationId: Long` (identificador da organização)
- `authentication: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com lista de AccessRequestResponseDTO; 401 sem autenticação e 403 por SecurityException, ambos em texto. Demais exceções seguem o tratador global.

### `listMembers`
Recebe GET no caminho `/api/organizations/{organizationId}/members` do controller e encaminha a operação a `membershipService.listMembers`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `organizationId: Long` (identificador da organização)
- `authentication: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com lista de OrganizationResponseDTO.MemberDTO; 401 sem autenticação e 403 por SecurityException, ambos em texto. Demais exceções seguem o tratador global.

### `promoteMember`
Recebe POST no caminho `/api/organizations/{organizationId}/members/{userId}/promote` do controller e encaminha a operação a `membershipService.promoteMember`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `organizationId: Long` (identificador da organização)
- `userId: Long` (identificador da conta de usuário)
- `authentication: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com OrganizationResponseDTO.MemberDTO do integrante promovido. Falhas capturadas retornam texto: 401 sem autenticação, 403 por SecurityException, 404 por IllegalArgumentException e 409 por IllegalStateException.

### `demoteMember`
Recebe POST no caminho `/api/organizations/{organizationId}/members/{userId}/demote` do controller e encaminha a operação a `membershipService.demoteMember`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `organizationId: Long` (identificador da organização)
- `userId: Long` (identificador da conta de usuário)
- `authentication: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com OrganizationResponseDTO.MemberDTO do integrante rebaixado. Falhas capturadas retornam texto: 401 sem autenticação, 403 por SecurityException, 404 por IllegalArgumentException e 409 por IllegalStateException.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
