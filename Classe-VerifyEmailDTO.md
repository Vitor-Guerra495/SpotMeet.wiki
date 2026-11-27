Entrada da confirmação: e-mail e código de 6 dígitos.

**Camada:** API (dto). **Arquivo:** [dto/VerifyEmailDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/VerifyEmailDTO.java#L7).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `email` | `String` | E-mail da conta que confirma o cadastro com o código. |
| `code` | `String` | Código de verificação informado. |

## Métodos ou funções declarados

### `VerifyEmailDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `VerifyEmailDTO`: Instância de `VerifyEmailDTO` inicializada com as entradas indicadas nesta linha.

### `VerifyEmailDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
- `email: String` (E-mail da conta que confirma o cadastro com o código)
- `code: String` (Código de verificação informado)

#### Retorno
- `VerifyEmailDTO`: Instância de `VerifyEmailDTO` inicializada com as entradas indicadas nesta linha.

### `getEmail`
Retorna o campo `email`: e-mail da conta que confirma o cadastro com o código. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: E-mail da conta que confirma o cadastro com o código.

### `setEmail`
Altera o campo `email`: e-mail da conta que confirma o cadastro com o código. Visibilidade: público.

#### Entrada
- `email: String` (E-mail da conta que confirma o cadastro com o código)

#### Retorno
- `void`: sem valor de retorno.

### `getCode`
Retorna o campo `code`: código de verificação informado. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Código de verificação informado.

### `setCode`
Altera o campo `code`: código de verificação informado. Visibilidade: público.

#### Entrada
- `code: String` (Código de verificação informado)

#### Retorno
- `void`: sem valor de retorno.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
