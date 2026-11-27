Comissão da organização (tabela committees): nome, descrição, organização e data de criação; nome único por organização (uq_committee_org_name).

**Camada:** API (model). **Arquivo:** [model/Committee.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/model/Committee.java#L19).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador único da comissão, gerado automaticamente. |
| `name` | `String` | Nome da comissão, único dentro da organização. |
| `description` | `String` | Descrição opcional. |
| `organization` | `Organization` | Organização a que a comissão pertence. |
| `createdAt` | `LocalDateTime` | Data de criação, preenchida pelo Java ao salvar. |

## Métodos ou funções declarados

### `Committee`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Committee`: Instância de `Committee` inicializada com as entradas indicadas nesta linha.

### `Committee`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
- `name: String` (Nome da comissão, único dentro da organização)
- `description: String` (Descrição opcional)
- `organization: Organization` (Organização a que a comissão pertence)

#### Retorno
- `Committee`: Instância de `Committee` inicializada com as entradas indicadas nesta linha.

### `onCreate`
Inicializa os campos do registro no callback @PrePersist, antes da inserção. Visibilidade: protegido.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `getId`
Retorna o campo `id`: identificador único da comissão, gerado automaticamente. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador único da comissão, gerado automaticamente.

### `setId`
Altera o campo `id`: identificador único da comissão, gerado automaticamente. Visibilidade: público.

#### Entrada
- `id: Long` (Identificador único da comissão, gerado automaticamente)

#### Retorno
- `void`: sem valor de retorno.

### `getName`
Retorna o campo `name`: nome da comissão, único dentro da organização. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Nome da comissão, único dentro da organização.

### `setName`
Altera o campo `name`: nome da comissão, único dentro da organização. Visibilidade: público.

#### Entrada
- `name: String` (Nome da comissão, único dentro da organização)

#### Retorno
- `void`: sem valor de retorno.

### `getDescription`
Retorna o campo `description`: descrição opcional. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Descrição opcional.

### `setDescription`
Altera o campo `description`: descrição opcional. Visibilidade: público.

#### Entrada
- `description: String` (Descrição opcional)

#### Retorno
- `void`: sem valor de retorno.

### `getOrganization`
Retorna o campo `organization`: organização a que a comissão pertence. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Organization`: Organização a que a comissão pertence.

### `setOrganization`
Altera o campo `organization`: organização a que a comissão pertence. Visibilidade: público.

#### Entrada
- `organization: Organization` (Organização a que a comissão pertence)

#### Retorno
- `void`: sem valor de retorno.

### `getCreatedAt`
Retorna o campo `createdAt`: data de criação, preenchida pelo Java ao salvar. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Data de criação, preenchida pelo Java ao salvar.

### `setCreatedAt`
Altera o campo `createdAt`: data de criação, preenchida pelo Java ao salvar. Visibilidade: público.

#### Entrada
- `createdAt: LocalDateTime` (Data de criação, preenchida pelo Java ao salvar)

#### Retorno
- `void`: sem valor de retorno.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
