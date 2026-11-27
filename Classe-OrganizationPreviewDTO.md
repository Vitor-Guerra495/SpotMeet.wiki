Prévia da organização pela chave: nome, chave e nome do responsável.

**Camada:** API (dto). **Arquivo:** [dto/OrganizationPreviewDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/OrganizationPreviewDTO.java#L3).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `name` | `String` | Nome da organização encontrada pela chave. |
| `accessKey` | `String` | Chave pública de acesso à organização, com prefixo #. |
| `ownerName` | `String` | Nome do dono da organização. |

## Métodos ou funções declarados

### `name`
Devolve nome da organização encontrada pela chave. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Nome da organização encontrada pela chave.

### `accessKey`
Devolve chave pública de acesso à organização, com prefixo #. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Chave pública de acesso à organização, com prefixo #.

### `ownerName`
Devolve nome do dono da organização. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Nome do dono da organização.

O Java também fornece o construtor canônico, equals, hashCode e toString do record. A ficha enumera os acessores e as operações próprias, sem repetir os métodos padrão de Object.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
