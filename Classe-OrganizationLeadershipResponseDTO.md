Resposta da transferência de liderança (organização, dono anterior, novo dono e os dois papéis).

**Camada:** API (dto). **Arquivo:** [dto/OrganizationLeadershipResponseDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/OrganizationLeadershipResponseDTO.java#L3).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `organizationId` | `Long` | Identificador da organização cuja liderança foi transferida. |
| `previousOwnerId` | `Long` | Identificador do dono anterior. |
| `ownerId` | `Long` | Identificador do dono da organização. |
| `previousOwnerRole` | `String` | Papel atribuído ao dono anterior. |
| `ownerRole` | `String` | Papel do dono após a transferência. |

## Métodos ou funções declarados

### `OrganizationLeadershipResponseDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
- `organizationId: Long` (Identificador da organização cuja liderança foi transferida)
- `previousOwnerId: Long` (Identificador do dono anterior)
- `ownerId: Long` (Identificador do dono da organização)
- `previousOwnerRole: String` (Papel atribuído ao dono anterior)
- `ownerRole: String` (Papel do dono após a transferência)

#### Retorno
- `OrganizationLeadershipResponseDTO`: Instância de `OrganizationLeadershipResponseDTO` inicializada com as entradas indicadas nesta linha.

### `getOrganizationId`
Retorna o campo `organizationId`: identificador da organização cuja liderança foi transferida. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador da organização cuja liderança foi transferida.

### `getPreviousOwnerId`
Retorna o campo `previousOwnerId`: identificador do dono anterior. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador do dono anterior.

### `getOwnerId`
Retorna o campo `ownerId`: identificador do dono da organização. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador do dono da organização.

### `getPreviousOwnerRole`
Retorna o campo `previousOwnerRole`: papel atribuído ao dono anterior. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Papel atribuído ao dono anterior.

### `getOwnerRole`
Retorna o campo `ownerRole`: papel do dono após a transferência. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Papel do dono após a transferência.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
