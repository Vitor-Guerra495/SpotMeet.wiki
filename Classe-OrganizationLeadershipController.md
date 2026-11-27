Rota POST /api/organizations/{organizationId}/members/{userId}/make-owner; converte as exceções da transferência em 400, 403, 404, 409 e 500.

**Camada:** API (controller). **Arquivo:** [controller/OrganizationLeadershipController.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/controller/OrganizationLeadershipController.java#L11).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `membershipService` | `MembershipService` | Dependência `MembershipService`: Solicitação, aprovação e rejeição de acesso; promoção, rebaixamento, revogação e transferência de liderança; regras da hierarquia. |

## Métodos ou funções declarados

### `invalidIdentifier`
Devolve HTTP 400 quando o identificador recebido na transferência é inválido. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `ResponseEntity<?>`: HTTP 400 com mensagem de texto sobre identificadores da transferência inválidos, para parâmetro com tipo incompatível.

### `transfer`
Recebe POST no caminho `/api/organizations/{organizationId}/members/{userId}/make-owner` do controller e encaminha a operação a `membershipService.transferLeadership`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `organizationId: Long` (identificador da organização)
- `userId: Long` (identificador da conta de usuário)
- `authentication: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com OrganizationLeadershipResponseDTO; identificador não positivo retorna 400 em texto. Sem autenticação retorna 401; SecurityException, 403; IllegalArgumentException, 404; IllegalStateException, 409; outra exceção, 500. Esses corpos de erro são texto.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
