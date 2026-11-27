Entrada do RF14: currentPassword e newPassword.

**Camada:** API (dto). **Arquivo:** [dto/ChangePasswordDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/ChangePasswordDTO.java#L9).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `currentPassword` | `String` | Senha atual usada para confirmar a alteração. |
| `newPassword` | `String` | Nova senha escolhida. |

## Métodos ou funções declarados

### `ChangePasswordDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `ChangePasswordDTO`: Instância de `ChangePasswordDTO` inicializada com as entradas indicadas nesta linha.

### `ChangePasswordDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
- `currentPassword: String` (Senha atual usada para confirmar a alteração)
- `newPassword: String` (Nova senha escolhida)

#### Retorno
- `ChangePasswordDTO`: Instância de `ChangePasswordDTO` inicializada com as entradas indicadas nesta linha.

### `getCurrentPassword`
Retorna o campo `currentPassword`: senha atual usada para confirmar a alteração. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Senha atual usada para confirmar a alteração.

### `setCurrentPassword`
Altera o campo `currentPassword`: senha atual usada para confirmar a alteração. Visibilidade: público.

#### Entrada
- `currentPassword: String` (Senha atual usada para confirmar a alteração)

#### Retorno
- `void`: sem valor de retorno.

### `getNewPassword`
Retorna o campo `newPassword`: nova senha escolhida. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Nova senha escolhida.

### `setNewPassword`
Altera o campo `newPassword`: nova senha escolhida. Visibilidade: público.

#### Entrada
- `newPassword: String` (Nova senha escolhida)

#### Retorno
- `void`: sem valor de retorno.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
