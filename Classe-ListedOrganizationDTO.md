Organização disponível na aba Entrar: identificador, nome, chave de acesso, nome do responsável e quantidade de integrantes.

**Camada:** API (dto). **Arquivo:** [dto/ListedOrganizationDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/ListedOrganizationDTO.java#L4).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador da organização listada na aba Entrar. |
| `name` | `String` | Nome da organização listada na aba Entrar. |
| `accessKey` | `String` | Chave pública de acesso à organização, com prefixo #. |
| `ownerName` | `String` | Nome do dono da organização. |
| `memberCount` | `long` | Quantidade de integrantes da organização. |

## Métodos ou funções declarados

### `id`
Devolve identificador da organização listada na aba Entrar. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador da organização listada na aba Entrar.

### `name`
Devolve nome da organização listada na aba Entrar. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Nome da organização listada na aba Entrar.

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

### `memberCount`
Devolve quantidade de integrantes da organização. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `long`: Quantidade de integrantes da organização.

O Java também fornece o construtor canônico, equals, hashCode e toString do record. A ficha enumera os acessores e as operações próprias, sem repetir os métodos padrão de Object.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
