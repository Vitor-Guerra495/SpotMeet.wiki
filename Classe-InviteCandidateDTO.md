Pessoa que pode ser convidada: encontrada na busca do convite de organização ou listada em "Convidar integrantes" da comissão (RF11); identificador, nome e e-mail.

**Camada:** API (dto). **Arquivo:** [dto/InviteCandidateDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/InviteCandidateDTO.java#L3).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `userId` | `Long` | Identificador da conta da pessoa que pode ser convidada. |
| `name` | `String` | Nome da pessoa que pode ser convidada. |
| `email` | `String` | E-mail da pessoa que pode ser convidada para a organização. |

## Métodos ou funções declarados

### `userId`
Devolve identificador da conta da pessoa que pode ser convidada. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador da conta da pessoa que pode ser convidada.

### `name`
Devolve nome da pessoa que pode ser convidada. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Nome da pessoa que pode ser convidada.

### `email`
Devolve e-mail da pessoa que pode ser convidada para a organização. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: E-mail da pessoa que pode ser convidada para a organização.

O Java também fornece o construtor canônico, equals, hashCode e toString do record. A ficha enumera os acessores e as operações próprias, sem repetir os métodos padrão de Object.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
