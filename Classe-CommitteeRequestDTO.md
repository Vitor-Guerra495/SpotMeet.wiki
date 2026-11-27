Entrada de criação e edição de comissão (name e description), com normalização do nome e Bean Validation.

**Camada:** API (dto). **Arquivo:** [dto/CommitteeRequestDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/CommitteeRequestDTO.java#L8).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `name` | `String` | Nome da comissão a criar ou editar. |
| `description` | `String` | Descrição da comissão a criar ou editar. |

## Métodos ou funções declarados

### `CommitteeRequestDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `CommitteeRequestDTO`: Instância de `CommitteeRequestDTO` inicializada com as entradas indicadas nesta linha.

### `CommitteeRequestDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
- `name: String` (Nome da comissão a criar ou editar)
- `description: String` (Descrição da comissão a criar ou editar)

#### Retorno
- `CommitteeRequestDTO`: Instância de `CommitteeRequestDTO` inicializada com as entradas indicadas nesta linha.

### `getName`
Retorna o campo `name`: nome da comissão a criar ou editar. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Nome da comissão a criar ou editar.

### `setName`
Altera o campo `name`: nome da comissão a criar ou editar. Visibilidade: público.

#### Entrada
- `name: String` (Nome da comissão a criar ou editar)

#### Retorno
- `void`: sem valor de retorno.

### `getDescription`
Retorna o campo `description`: descrição da comissão a criar ou editar. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Descrição da comissão a criar ou editar.

### `setDescription`
Altera o campo `description`: descrição da comissão a criar ou editar. Visibilidade: público.

#### Entrada
- `description: String` (Descrição da comissão a criar ou editar)

#### Retorno
- `void`: sem valor de retorno.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
