Entrada da Redefinição do RF15: email, token e newPassword.

**Camada:** API (dto). **Arquivo:** [dto/ResetPasswordDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/ResetPasswordDTO.java#L7).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `email` | `String` | E-mail da conta que redefine a senha com o código de recuperação. |
| `token` | `String` | Código de recuperação de seis dígitos recebido por e-mail, conferido antes de redefinir a senha. |
| `newPassword` | `String` | Nova senha escolhida. |

## Métodos ou funções declarados

### `ResetPasswordDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `ResetPasswordDTO`: Instância de `ResetPasswordDTO` inicializada com as entradas indicadas nesta linha.

### `ResetPasswordDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
- `email: String` (E-mail da conta que redefine a senha com o código de recuperação)
- `token: String` (Código de recuperação de seis dígitos recebido por e-mail, conferido antes de redefinir a senha)
- `newPassword: String` (Nova senha escolhida)

#### Retorno
- `ResetPasswordDTO`: Instância de `ResetPasswordDTO` inicializada com as entradas indicadas nesta linha.

### `getEmail`
Retorna o campo `email`: e-mail da conta que redefine a senha com o código de recuperação. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: E-mail da conta que redefine a senha com o código de recuperação.

### `setEmail`
Altera o campo `email`: e-mail da conta que redefine a senha com o código de recuperação. Visibilidade: público.

#### Entrada
- `email: String` (E-mail da conta que redefine a senha com o código de recuperação)

#### Retorno
- `void`: sem valor de retorno.

### `getToken`
Retorna o campo `token`: código de recuperação de seis dígitos recebido por e-mail, conferido antes de redefinir a senha. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Código de recuperação de seis dígitos recebido por e-mail, conferido antes de redefinir a senha.

### `setToken`
Altera o campo `token`: código de recuperação de seis dígitos recebido por e-mail, conferido antes de redefinir a senha. Visibilidade: público.

#### Entrada
- `token: String` (Código de recuperação de seis dígitos recebido por e-mail, conferido antes de redefinir a senha)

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
