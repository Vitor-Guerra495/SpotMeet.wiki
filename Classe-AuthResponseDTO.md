Dados da sessão devolvidos no login: token, perfil, nome, e-mail, userId e emailVerified.

**Camada:** API (dto). **Arquivo:** [dto/AuthResponseDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/AuthResponseDTO.java#L6).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `token` | `String` | Token JWT da sessão SpotMeet. |
| `role` | `String` | Papel da conta ou do vínculo. |
| `name` | `String` | Nome da conta que entrou. |
| `email` | `String` | E-mail da conta que entrou, devolvido junto com o token. |
| `userId` | `Long` | Identificador da conta da conta que entrou. |
| `emailVerified` | `boolean` | Indicação de e-mail confirmado. |

## Métodos ou funções declarados

### `AuthResponseDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
- `token: String` (Token JWT da sessão SpotMeet)
- `role: String` (Papel da conta ou do vínculo)
- `name: String` (Nome da conta que entrou)
- `email: String` (E-mail da conta que entrou, devolvido junto com o token)
- `userId: Long` (Identificador da conta da conta que entrou)
- `emailVerified: boolean` (Indicação de e-mail confirmado)

#### Retorno
- `AuthResponseDTO`: Instância de `AuthResponseDTO` inicializada com as entradas indicadas nesta linha.

### `getToken`
Retorna o campo `token`: token JWT da sessão SpotMeet. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Token JWT da sessão SpotMeet.

### `getRole`
Retorna o campo `role`: papel da conta ou do vínculo. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Papel da conta ou do vínculo.

### `getName`
Retorna o campo `name`: nome da conta que entrou. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Nome da conta que entrou.

### `getEmail`
Retorna o campo `email`: e-mail da conta que entrou, devolvido junto com o token. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: E-mail da conta que entrou, devolvido junto com o token.

### `getUserId`
Retorna o campo `userId`: identificador da conta da conta que entrou. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador da conta da conta que entrou.

### `isEmailVerified`
Retorna o indicador `emailVerified`: indicação de e-mail confirmado. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: Indicação de e-mail confirmado.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
