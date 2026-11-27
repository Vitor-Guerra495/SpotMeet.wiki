Entrada da Validação do RF15: email e token.

**Camada:** API (dto). **Arquivo:** [dto/VerifyRecoveryCodeDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/VerifyRecoveryCodeDTO.java#L11).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `email` | `String` | E-mail da conta que confere o código de recuperação. |
| `token` | `String` | Código de recuperação de seis dígitos recebido por e-mail, conferido antes de permitir a escolha da nova senha. |

## Métodos ou funções declarados

### `VerifyRecoveryCodeDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `VerifyRecoveryCodeDTO`: Instância de `VerifyRecoveryCodeDTO` inicializada com as entradas indicadas nesta linha.

### `VerifyRecoveryCodeDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
- `email: String` (E-mail da conta que confere o código de recuperação)
- `token: String` (Código de recuperação de seis dígitos recebido por e-mail, conferido antes de permitir a escolha da nova senha)

#### Retorno
- `VerifyRecoveryCodeDTO`: Instância de `VerifyRecoveryCodeDTO` inicializada com as entradas indicadas nesta linha.

### `getEmail`
Retorna o campo `email`: e-mail da conta que confere o código de recuperação. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: E-mail da conta que confere o código de recuperação.

### `setEmail`
Altera o campo `email`: e-mail da conta que confere o código de recuperação. Visibilidade: público.

#### Entrada
- `email: String` (E-mail da conta que confere o código de recuperação)

#### Retorno
- `void`: sem valor de retorno.

### `getToken`
Retorna o campo `token`: código de recuperação de seis dígitos recebido por e-mail, conferido antes de permitir a escolha da nova senha. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Código de recuperação de seis dígitos recebido por e-mail, conferido antes de permitir a escolha da nova senha.

### `setToken`
Altera o campo `token`: código de recuperação de seis dígitos recebido por e-mail, conferido antes de permitir a escolha da nova senha. Visibilidade: público.

#### Entrada
- `token: String` (Código de recuperação de seis dígitos recebido por e-mail, conferido antes de permitir a escolha da nova senha)

#### Retorno
- `void`: sem valor de retorno.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
