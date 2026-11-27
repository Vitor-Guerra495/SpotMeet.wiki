Dados da solicitação de acesso devolvidos ao solicitante e ao líder.

**Camada:** API (dto). **Arquivo:** [dto/AccessRequestResponseDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/AccessRequestResponseDTO.java#L14).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador do pedido de acesso. |
| `userId` | `Long` | Identificador da conta de quem pediu o acesso. |
| `userName` | `String` | Nome de quem pediu o acesso. |
| `userEmail` | `String` | E-mail de quem pediu o acesso. |
| `organizationId` | `Long` | Identificador da organização em que o acesso foi pedido. |
| `organizationName` | `String` | Nome da organização em que o acesso foi pedido. |
| `organizationAccessKey` | `String` | Chave de acesso da organização. |
| `status` | `AccessRequestStatus` | Situação do pedido de acesso. |
| `requestedAt` | `LocalDateTime` | Instante do pedido de acesso. |

## Métodos ou funções declarados

### `AccessRequestResponseDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `AccessRequestResponseDTO`: Instância de `AccessRequestResponseDTO` inicializada com as entradas indicadas nesta linha.

### `fromEntity`
Monta o objeto de resposta a partir da entidade recebida. Visibilidade: público, estático.

#### Entrada
- `r: AccessRequest` (Entidade da tabela access_requests, com status PENDING, APPROVED ou REJECTED)

#### Retorno
- `AccessRequestResponseDTO`: Novo DTO com id/situação/data da solicitação, id/nome/e-mail da pessoa e id/nome/chave da organização.

### `getId`
Retorna o campo `id`: identificador do pedido de acesso. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador do pedido de acesso.

### `getUserId`
Retorna o campo `userId`: identificador da conta de quem pediu o acesso. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador da conta de quem pediu o acesso.

### `getUserName`
Retorna o campo `userName`: nome de quem pediu o acesso. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Nome de quem pediu o acesso.

### `getUserEmail`
Retorna o campo `userEmail`: e-mail de quem pediu o acesso. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: E-mail de quem pediu o acesso.

### `getOrganizationId`
Retorna o campo `organizationId`: identificador da organização em que o acesso foi pedido. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador da organização em que o acesso foi pedido.

### `getOrganizationName`
Retorna o campo `organizationName`: nome da organização em que o acesso foi pedido. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Nome da organização em que o acesso foi pedido.

### `getOrganizationAccessKey`
Retorna o campo `organizationAccessKey`: chave de acesso da organização. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Chave de acesso da organização.

### `getStatus`
Retorna o campo `status`: situação do pedido de acesso. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `AccessRequestStatus`: Situação do pedido de acesso.

### `getRequestedAt`
Retorna o campo `requestedAt`: instante do pedido de acesso. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Instante do pedido de acesso.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
