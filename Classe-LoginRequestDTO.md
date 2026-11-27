Entrada do login: e-mail e senha.

**Camada:** API (dto). **Arquivo:** [dto/LoginRequestDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/LoginRequestDTO.java#L10).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `email` | `String` | E-mail da conta que está entrando. |
| `password` | `String` | Senha recebida na operação; não é um campo de resposta do perfil. |

## Métodos ou funções declarados

### `LoginRequestDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LoginRequestDTO`: Instância de `LoginRequestDTO` inicializada com as entradas indicadas nesta linha.

### `getEmail`
Retorna o campo `email`: e-mail da conta que está entrando. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: E-mail da conta que está entrando.

### `setEmail`
Altera o campo `email`: e-mail da conta que está entrando. Visibilidade: público.

#### Entrada
- `email: String` (E-mail da conta que está entrando)

#### Retorno
- `void`: sem valor de retorno.

### `getPassword`
Retorna o campo `password`: senha recebida na operação; não é um campo de resposta do perfil. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Senha recebida na operação; não é um campo de resposta do perfil.

### `setPassword`
Altera o campo `password`: senha recebida na operação; não é um campo de resposta do perfil. Visibilidade: público.

#### Entrada
- `password: String` (Senha recebida na operação; não é um campo de resposta do perfil)

#### Retorno
- `void`: sem valor de retorno.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
