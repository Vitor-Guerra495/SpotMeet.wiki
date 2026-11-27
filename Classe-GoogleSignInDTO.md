Recebe o token de identidade obtido pelo aplicativo no login com Google.

**Camada:** API (dto). **Arquivo:** [dto/GoogleSignInDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/GoogleSignInDTO.java#L7).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `idToken` | `String` | Token de identidade fornecido pelo Google. |

## Métodos ou funções declarados

### `getIdToken`
Retorna o campo `idToken`: token de identidade fornecido pelo Google. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Token de identidade fornecido pelo Google.

### `setIdToken`
Altera o campo `idToken`: token de identidade fornecido pelo Google. Visibilidade: público.

#### Entrada
- `idToken: String` (Token de identidade fornecido pelo Google)

#### Retorno
- `void`: sem valor de retorno.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
