Registro de auditoria (tabela audit_logs) com autor, ação, detalhes (até 1000 caracteres) e data.

**Camada:** API (model). **Arquivo:** [model/AuditLog.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/model/AuditLog.java#L10).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador único do evento de auditoria, gerado automaticamente. |
| `user` | `User` | Conta que executou a ação registrada; null quando a ação não tem uma conta autenticada. |
| `action` | `String` | Código da ação (ex.: `USER_REGISTERED`, `ORGANIZATION_CREATED`, `ADMIN_SYSTEM_FULL_RESET`). |
| `details` | `String` | Texto livre com o detalhe da ação, sem dados sensíveis. |
| `createdAt` | `LocalDateTime` | Data e hora da ação. |

## Métodos ou funções declarados

### `AuditLog`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `AuditLog`: Instância de `AuditLog` inicializada com as entradas indicadas nesta linha.

### `AuditLog`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
- `user: User` (Conta que executou a ação registrada; null quando a ação não tem uma conta autenticada)
- `action: String` (Código da ação (ex.: `USER_REGISTERED`, `ORGANIZATION_CREATED`, `ADMIN_SYSTEM_FULL_RESET`))

#### Retorno
- `AuditLog`: Instância de `AuditLog` inicializada com as entradas indicadas nesta linha.

### `AuditLog`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
- `user: User` (Conta que executou a ação registrada; null quando a ação não tem uma conta autenticada)
- `action: String` (Código da ação (ex.: `USER_REGISTERED`, `ORGANIZATION_CREATED`, `ADMIN_SYSTEM_FULL_RESET`))
- `details: String` (Texto livre com o detalhe da ação, sem dados sensíveis)

#### Retorno
- `AuditLog`: Instância de `AuditLog` inicializada com as entradas indicadas nesta linha.

### `onCreate`
Inicializa os campos do registro no callback @PrePersist, antes da inserção. Visibilidade: protegido.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `getId`
Retorna o campo `id`: identificador único do evento de auditoria, gerado automaticamente. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador único do evento de auditoria, gerado automaticamente.

### `getUser`
Retorna o campo `user`: conta que executou a ação registrada; null quando a ação não tem uma conta autenticada. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `User`: Conta que executou a ação registrada; null quando a ação não tem uma conta autenticada.

### `setUser`
Altera o campo `user`: conta que executou a ação registrada; null quando a ação não tem uma conta autenticada. Visibilidade: público.

#### Entrada
- `user: User` (Conta que executou a ação registrada; null quando a ação não tem uma conta autenticada)

#### Retorno
- `void`: sem valor de retorno.

### `getAction`
Retorna o campo `action`: código da ação (ex.: `USER_REGISTERED`, `ORGANIZATION_CREATED`, `ADMIN_SYSTEM_FULL_RESET`). Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Código da ação (ex.: `USER_REGISTERED`, `ORGANIZATION_CREATED`, `ADMIN_SYSTEM_FULL_RESET`).

### `setAction`
Altera o campo `action`: código da ação (ex.: `USER_REGISTERED`, `ORGANIZATION_CREATED`, `ADMIN_SYSTEM_FULL_RESET`). Visibilidade: público.

#### Entrada
- `action: String` (Código da ação (ex.: `USER_REGISTERED`, `ORGANIZATION_CREATED`, `ADMIN_SYSTEM_FULL_RESET`))

#### Retorno
- `void`: sem valor de retorno.

### `getDetails`
Retorna o campo `details`: texto livre com o detalhe da ação, sem dados sensíveis. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Texto livre com o detalhe da ação, sem dados sensíveis.

### `setDetails`
Altera o campo `details`: texto livre com o detalhe da ação, sem dados sensíveis. Visibilidade: público.

#### Entrada
- `details: String` (Texto livre com o detalhe da ação, sem dados sensíveis)

#### Retorno
- `void`: sem valor de retorno.

### `getCreatedAt`
Retorna o campo `createdAt`: data e hora da ação. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Data e hora da ação.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
