Entrada dos RF16 e RF17: name, bio, availabilityStatus e preferredTheme (todos opcionais).

**Camada:** API (dto). **Arquivo:** [dto/UpdateUserProfileDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/UpdateUserProfileDTO.java#L8).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `name` | `String` | Nome da conta autenticada, a gravar no perfil. |
| `bio` | `String` | Biografia do perfil. |
| `availabilityStatus` | `String` | Status de presença escolhido no perfil. |
| `preferredTheme` | `String` | Tema claro ou escuro salvo no perfil. |

## Métodos ou funções declarados

### `UpdateUserProfileDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `UpdateUserProfileDTO`: Instância de `UpdateUserProfileDTO` inicializada com as entradas indicadas nesta linha.

### `getName`
Retorna o campo `name`: nome da conta autenticada, a gravar no perfil. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Nome da conta autenticada, a gravar no perfil.

### `setName`
Altera o campo `name`: nome da conta autenticada, a gravar no perfil. Visibilidade: público.

#### Entrada
- `name: String` (Nome da conta autenticada, a gravar no perfil)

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

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
