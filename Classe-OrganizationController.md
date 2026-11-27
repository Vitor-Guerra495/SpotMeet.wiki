Rotas /api/organizations: criar, listar as minhas, editar, excluir e reenviar para avaliação; obtém o e-mail do usuário do token e converte parte das exceções em HTTP 409.

**Camada:** API (controller). **Arquivo:** [controller/OrganizationController.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/controller/OrganizationController.java#L20).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `organizationService` | `OrganizationService` | Dependência `OrganizationService`: Regras de criação, listagem, edição, exclusão e reenvio de organizações: normalização, unicidade, permissão do dono ou vice, reavaliação única, exclusão em cascata e auditoria. |

## Métodos ou funções declarados

### `createOrganization`
Recebe POST no caminho base do controller e encaminha a operação a `organizationService.createOrganization`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `dto: OrganizationRequestDTO` (Corpo de criação e de edição (name, accessKey, cnpj), com as validações e a normalização dos valores)
- `authentication: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<?>`: HTTP 201 com OrganizationResponseDTO; sem autenticação retorna 401 em texto; IllegalArgumentException capturada retorna 409 em texto.

### `listMyOrganizations`
Recebe GET no caminho `/mine` do controller e encaminha a operação a `organizationService.listMyOrganizations`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `authentication: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com lista de OrganizationResponseDTO; sem autenticação retorna 401 em texto.

### `updateOrganization`
Recebe PUT no caminho `/{organizationId}` do controller e encaminha a operação a `organizationService.updateOrganization`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `organizationId: Long` (identificador da organização)
- `dto: OrganizationRequestDTO` (Corpo de criação e de edição (name, accessKey, cnpj), com as validações e a normalização dos valores)
- `authentication: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com OrganizationResponseDTO atualizado; sem autenticação retorna 401 em texto; IllegalArgumentException capturada retorna 409 em texto.

### `resubmitOrganization`
Recebe POST no caminho `/{organizationId}/resubmit` do controller e encaminha a operação a `organizationService.resubmitOrganization`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `organizationId: Long` (identificador da organização)
- `body: OrganizationResubmitDTO` (corpo enviado na requisição)
- `authentication: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com OrganizationResponseDTO reenviado para análise; sem autenticação retorna 401 em texto. Exceções do serviço seguem o tratador global.

### `deleteOrganization`
Recebe DELETE no caminho `/{organizationId}` do controller e encaminha a operação a `organizationService.deleteOrganization`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `organizationId: Long` (identificador da organização)
- `authentication: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com mensagem de texto confirmando a exclusão da organização; sem autenticação retorna 401 em texto.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
