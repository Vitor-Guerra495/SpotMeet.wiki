Saída do perfil: id, name, email, bio, availabilityStatus, preferredTheme e role.

**Camada:** API (dto). **Arquivo:** [dto/UserProfileResponseDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/UserProfileResponseDTO.java#L8).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador da conta autenticada. |
| `name` | `String` | Nome da conta autenticada. |
| `email` | `String` | E-mail da conta autenticada, mostrado no perfil. |
| `bio` | `String` | Biografia do perfil. |
| `availabilityStatus` | `String` | Status de presença escolhido no perfil. |
| `preferredTheme` | `String` | Tema claro ou escuro salvo no perfil. |
| `role` | `String` | Papel da conta ou do vínculo. |

## Métodos ou funções declarados

### `UserProfileResponseDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `UserProfileResponseDTO`: Instância de `UserProfileResponseDTO` inicializada com as entradas indicadas nesta linha.

### `fromEntity`
Monta o objeto de resposta a partir da entidade recebida. Visibilidade: público, estático.

#### Entrada
- `user: User` (conta autenticada cujo perfil é devolvido)

#### Retorno
- `UserProfileResponseDTO`: Novo DTO de perfil com id, nome, e-mail, biografia, disponibilidade, tema e papel; sem senha ou códigos da conta.

### `getId`
Retorna o campo `id`: identificador da conta autenticada. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador da conta autenticada.

### `setId`
Altera o campo `id`: identificador da conta autenticada. Visibilidade: público.

#### Entrada
- `id: Long` (Identificador da conta autenticada)

#### Retorno
- `void`: sem valor de retorno.

### `getName`
Retorna o campo `name`: nome da conta autenticada. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Nome da conta autenticada.

### `setName`
Altera o campo `name`: nome da conta autenticada. Visibilidade: público.

#### Entrada
- `name: String` (Nome da conta autenticada)

#### Retorno
- `void`: sem valor de retorno.

### `getEmail`
Retorna o campo `email`: e-mail da conta autenticada, mostrado no perfil. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: E-mail da conta autenticada, mostrado no perfil.

### `setEmail`
Altera o campo `email`: e-mail da conta autenticada, mostrado no perfil. Visibilidade: público.

#### Entrada
- `email: String` (E-mail da conta autenticada, mostrado no perfil)

#### Retorno
- `void`: sem valor de retorno.

### `getBio`
Retorna o campo `bio`: biografia do perfil. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Biografia do perfil.

### `setBio`
Altera o campo `bio`: biografia do perfil. Visibilidade: público.

#### Entrada
- `bio: String` (Biografia do perfil)

#### Retorno
- `void`: sem valor de retorno.

### `getAvailabilityStatus`
Retorna o campo `availabilityStatus`: status de presença escolhido no perfil. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Status de presença escolhido no perfil.

### `setAvailabilityStatus`
Altera o campo `availabilityStatus`: status de presença escolhido no perfil. Visibilidade: público.

#### Entrada
- `availabilityStatus: String` (Status de presença escolhido no perfil)

#### Retorno
- `void`: sem valor de retorno.

### `getPreferredTheme`
Retorna o campo `preferredTheme`: tema claro ou escuro salvo no perfil. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Tema claro ou escuro salvo no perfil.

### `setPreferredTheme`
Altera o campo `preferredTheme`: tema claro ou escuro salvo no perfil. Visibilidade: público.

#### Entrada
- `preferredTheme: String` (Tema claro ou escuro salvo no perfil)

#### Retorno
- `void`: sem valor de retorno.

### `getRole`
Retorna o campo `role`: papel da conta ou do vínculo. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Papel da conta ou do vínculo.

### `setRole`
Altera o campo `role`: papel da conta ou do vínculo. Visibilidade: público.

#### Entrada
- `role: String` (Papel da conta ou do vínculo)

#### Retorno
- `void`: sem valor de retorno.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
