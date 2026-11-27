Corpo da alteração de estado (approved e justification).

**Camada:** API (dto). **Arquivo:** [dto/UpdateOrganizationStatusDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/UpdateOrganizationStatusDTO.java#L8).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `approved` | `Boolean` | Decisão do administrador sobre a organização: true aprova e false recusa, com a justificativa. |
| `justification` | `String` | Justificativa administrativa da mudança de situação da organização. |

## Métodos ou funções declarados

### `UpdateOrganizationStatusDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `UpdateOrganizationStatusDTO`: Instância de `UpdateOrganizationStatusDTO` inicializada com as entradas indicadas nesta linha.

### `UpdateOrganizationStatusDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
- `approved: Boolean` (Decisão do administrador sobre a organização: true aprova e false recusa, com a justificativa)
- `justification: String` (Justificativa administrativa da mudança de situação da organização)

#### Retorno
- `UpdateOrganizationStatusDTO`: Instância de `UpdateOrganizationStatusDTO` inicializada com as entradas indicadas nesta linha.

### `getApproved`
Retorna o campo `approved`: decisão do administrador sobre a organização: true aprova e false recusa, com a justificativa. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Boolean`: Decisão do administrador sobre a organização: true aprova e false recusa, com a justificativa.

### `setApproved`
Altera o campo `approved`: decisão do administrador sobre a organização: true aprova e false recusa, com a justificativa. Visibilidade: público.

#### Entrada
- `approved: Boolean` (Decisão do administrador sobre a organização: true aprova e false recusa, com a justificativa)

#### Retorno
- `void`: sem valor de retorno.

### `getJustification`
Retorna o campo `justification`: justificativa administrativa da mudança de situação da organização. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Justificativa administrativa da mudança de situação da organização.

### `setJustification`
Altera o campo `justification`: justificativa administrativa da mudança de situação da organização. Visibilidade: público.

#### Entrada
- `justification: String` (Justificativa administrativa da mudança de situação da organização)

#### Retorno
- `void`: sem valor de retorno.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
