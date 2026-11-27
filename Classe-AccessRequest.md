Entidade da tabela access_requests, com status PENDING, APPROVED ou REJECTED.

**Camada:** API (model). **Arquivo:** [model/AccessRequest.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/model/AccessRequest.java#L15).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador único do pedido de acesso, gerado automaticamente. |
| `user` | `User` | Conta que pediu para entrar na organização. |
| `organization` | `Organization` | Organização em que a conta pediu para entrar. |
| `status` | `AccessRequestStatus` | `PENDING`, `APPROVED` ou `REJECTED`. Padrão `PENDING`. |
| `requestedAt` | `LocalDateTime` | Data da solicitação. |

## Métodos ou funções declarados

### `AccessRequest`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `AccessRequest`: Instância de `AccessRequest` inicializada com as entradas indicadas nesta linha.

### `onCreate`
Inicializa os campos do registro no callback @PrePersist, antes da inserção. Visibilidade: protegido.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `getId`
Retorna o campo `id`: identificador único do pedido de acesso, gerado automaticamente. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador único do pedido de acesso, gerado automaticamente.

### `setId`
Altera o campo `id`: identificador único do pedido de acesso, gerado automaticamente. Visibilidade: público.

#### Entrada
- `id: Long` (Identificador único do pedido de acesso, gerado automaticamente)

#### Retorno
- `void`: sem valor de retorno.

### `getUser`
Retorna o campo `user`: conta que pediu para entrar na organização. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `User`: Conta que pediu para entrar na organização.

### `setUser`
Altera o campo `user`: conta que pediu para entrar na organização. Visibilidade: público.

#### Entrada
- `user: User` (Conta que pediu para entrar na organização)

#### Retorno
- `void`: sem valor de retorno.

### `getOrganization`
Retorna o campo `organization`: organização em que a conta pediu para entrar. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Organization`: Organização em que a conta pediu para entrar.

### `setOrganization`
Altera o campo `organization`: organização em que a conta pediu para entrar. Visibilidade: público.

#### Entrada
- `organization: Organization` (Organização em que a conta pediu para entrar)

#### Retorno
- `void`: sem valor de retorno.

### `getStatus`
Retorna o campo `status`: `PENDING`, `APPROVED` ou `REJECTED`. Padrão `PENDING`. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `AccessRequestStatus`: `PENDING`, `APPROVED` ou `REJECTED`. Padrão `PENDING`.

### `setStatus`
Altera o campo `status`: `PENDING`, `APPROVED` ou `REJECTED`. Padrão `PENDING`. Visibilidade: público.

#### Entrada
- `status: AccessRequestStatus` (`PENDING`, `APPROVED` ou `REJECTED`. Padrão `PENDING`)

#### Retorno
- `void`: sem valor de retorno.

### `getRequestedAt`
Retorna o campo `requestedAt`: data da solicitação. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Data da solicitação.

### `setRequestedAt`
Altera o campo `requestedAt`: data da solicitação. Visibilidade: público.

#### Entrada
- `requestedAt: LocalDateTime` (Data da solicitação)

#### Retorno
- `void`: sem valor de retorno.

## Tipo interno `AccessRequest.AccessRequestStatus`

Situação do pedido de entrada na organização.

**Camada:** API (model). **Arquivo:** [model/AccessRequest.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/model/AccessRequest.java#L54).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `PENDING` | `AccessRequestStatus` | Pedido de acesso aguardando decisão da liderança. |
| `APPROVED` | `AccessRequestStatus` | Pedido de acesso aprovado. |
| `REJECTED` | `AccessRequestStatus` | Pedido de acesso recusado. |

### Métodos ou funções declarados

Sem operações declaradas nesta unidade.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
