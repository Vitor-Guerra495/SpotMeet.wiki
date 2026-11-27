Rotas de convite de organização: enviar, listar os do usuário e responder.

**Camada:** API (controller). **Arquivo:** [controller/OrganizationInvitationController.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/controller/OrganizationInvitationController.java#L15).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `invitationService` | `OrganizationInvitationService` | Dependência `OrganizationInvitationService`: Envio, consulta e resposta de convites de organização, com validade de 24 horas. |

## Métodos ou funções declarados

### `invalidRequest`
Devolve HTTP 400 para corpo ou parâmetros inválidos do convite. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `ResponseEntity<?>`: HTTP 400 com mensagem de texto sobre dados do convite inválidos, para corpo ilegível ou identificador com tipo inválido.

### `invite`
Recebe POST no caminho `/api/organizations/{organizationId}/invitations` do controller e encaminha a operação a `invitationService.invite`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `organizationId: Long` (identificador da organização)
- `dto: OrganizationInvitationRequestDTO` (Entrada do convite: e-mail do convidado)
- `authentication: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<?>`: HTTP 201 com OrganizationInvitationResponseDTO do convite. Sem autenticação retorna 401; SecurityException, 403; IllegalArgumentException, 404; IllegalStateException, 409; outra exceção, 500. Esses corpos de erro são texto.

### `candidates`
Recebe GET no caminho `/api/organizations/{organizationId}/invitations/candidates` do controller e encaminha a operação a `invitationService.findCandidates`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `organizationId: Long` (identificador da organização)
- `q: String` (termo de busca por nome ou e-mail)
- `authentication: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com lista de InviteCandidateDTO. Sem autenticação retorna 401; SecurityException, 403; IllegalArgumentException, 404; IllegalStateException, 409; outra exceção, 500. Esses corpos de erro são texto.

### `listMine`
Recebe GET no caminho `/api/organization-invitations/mine` do controller e encaminha a operação a `invitationService.listMine`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `authentication: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com lista de OrganizationInvitationResponseDTO; sem autenticação retorna 401, SecurityException retorna 403 e outra exceção retorna 500, todos em texto.

### `respond`
Recebe POST no caminho `/api/organization-invitations/{invitationId}/respond` do controller e encaminha a operação a `invitationService.respond`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `invitationId: Long` (identificador do convite)
- `dto: RespondOrganizationInvitationDTO` (Entrada da resposta ao convite: aceitar ou recusar)
- `authentication: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com OrganizationInvitationResponseDTO após aceite ou recusa. Sem autenticação retorna 401; SecurityException, 403; IllegalArgumentException, 404; IllegalStateException, 409; outra exceção, 500. Esses corpos de erro são texto.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
