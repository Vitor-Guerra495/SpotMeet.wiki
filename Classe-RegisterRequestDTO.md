Entrada do cadastro: nome, e-mail e senha, com as regras de validação.

**Camada:** API (dto). **Arquivo:** [dto/RegisterRequestDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/RegisterRequestDTO.java#L12).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `name` | `String` | Nome da conta a criar. |
| `email` | `String` | E-mail da conta a criar; recebe o código de confirmação do cadastro. |
| `password` | `String` | Senha recebida na operação; não é um campo de resposta do perfil. |

## Métodos ou funções declarados

### `RegisterRequestDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `RegisterRequestDTO`: Instância de `RegisterRequestDTO` inicializada com as entradas indicadas nesta linha.

### `getName`
Retorna o campo `name`: nome da conta a criar. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Nome da conta a criar.

### `setName`
Altera o campo `name`: nome da conta a criar. Visibilidade: público.

#### Entrada
- `name: String` (Nome da conta a criar)

#### Retorno
- `void`: sem valor de retorno.

### `getEmail`
Retorna o campo `email`: e-mail da conta a criar; recebe o código de confirmação do cadastro. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: E-mail da conta a criar; recebe o código de confirmação do cadastro.

### `setEmail`
Altera o campo `email`: e-mail da conta a criar; recebe o código de confirmação do cadastro. Visibilidade: público.

#### Entrada
- `email: String` (E-mail da conta a criar; recebe o código de confirmação do cadastro)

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
