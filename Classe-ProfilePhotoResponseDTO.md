Saída da foto: userId, imageBase64 e version.

**Camada:** API (dto). **Arquivo:** [dto/ProfilePhotoResponseDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/ProfilePhotoResponseDTO.java#L3).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `userId` | `Long` | Identificador da conta de usuário. |
| `imageBase64` | `String` | Imagem JPEG codificada em Base64. |
| `version` | `String` | Identificador de versão do recurso. |

## Métodos ou funções declarados

### `userId`
Devolve identificador da conta de usuário. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador da conta de usuário.

### `imageBase64`
Devolve imagem JPEG codificada em Base64. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Imagem JPEG codificada em Base64.

### `version`
Devolve identificador de versão do recurso. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Identificador de versão do recurso.

O Java também fornece o construtor canônico, equals, hashCode e toString do record. A ficha enumera os acessores e as operações próprias, sem repetir os métodos padrão de Object.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
