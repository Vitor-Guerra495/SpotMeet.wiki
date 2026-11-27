Entidade da tabela organization_members: vínculo entre usuário e organização, com o papel ORG_OWNER, ORG_VICE_OWNER, ORG_SUBOWNER ou MEMBER.

**Camada:** API (model). **Arquivo:** [model/OrganizationMember.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/model/OrganizationMember.java#L14).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador único do vínculo da conta com a organização, gerado automaticamente. |
| `user` | `User` | Conta do integrante da organização. |
| `organization` | `Organization` | Organização de que a conta faz parte. |
| `role` | `OrganizationRole` | `ORG_OWNER`, `ORG_VICE_OWNER`, `ORG_SUBOWNER` ou `MEMBER`. Padrão `MEMBER`. |

## Métodos ou funções declarados

### `OrganizationMember`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `OrganizationMember`: Instância de `OrganizationMember` inicializada com as entradas indicadas nesta linha.

### `getId`
Retorna o campo `id`: identificador único do vínculo da conta com a organização, gerado automaticamente. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador único do vínculo da conta com a organização, gerado automaticamente.

### `setId`
Altera o campo `id`: identificador único do vínculo da conta com a organização, gerado automaticamente. Visibilidade: público.

#### Entrada
- `id: Long` (Identificador único do vínculo da conta com a organização, gerado automaticamente)

#### Retorno
- `void`: sem valor de retorno.

### `getUser`
Retorna o campo `user`: conta do integrante da organização. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `User`: Conta do integrante da organização.

### `setUser`
Altera o campo `user`: conta do integrante da organização. Visibilidade: público.

#### Entrada
- `user: User` (Conta do integrante da organização)

#### Retorno
- `void`: sem valor de retorno.

### `getOrganization`
Retorna o campo `organization`: organização de que a conta faz parte. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Organization`: Organização de que a conta faz parte.

### `setOrganization`
Altera o campo `organization`: organização de que a conta faz parte. Visibilidade: público.

#### Entrada
- `organization: Organization` (Organização de que a conta faz parte)

#### Retorno
- `void`: sem valor de retorno.

### `getRole`
Retorna o campo `role`: `ORG_OWNER`, `ORG_VICE_OWNER`, `ORG_SUBOWNER` ou `MEMBER`. Padrão `MEMBER`. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `OrganizationRole`: `ORG_OWNER`, `ORG_VICE_OWNER`, `ORG_SUBOWNER` ou `MEMBER`. Padrão `MEMBER`.

### `setRole`
Altera o campo `role`: `ORG_OWNER`, `ORG_VICE_OWNER`, `ORG_SUBOWNER` ou `MEMBER`. Padrão `MEMBER`. Visibilidade: público.

#### Entrada
- `role: OrganizationRole` (`ORG_OWNER`, `ORG_VICE_OWNER`, `ORG_SUBOWNER` ou `MEMBER`. Padrão `MEMBER`)

#### Retorno
- `void`: sem valor de retorno.

## Tipo interno `OrganizationMember.OrganizationRole`

Papel da conta na organização: dono, vice-líder, subdono ou integrante.

**Camada:** API (model). **Arquivo:** [model/OrganizationMember.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/model/OrganizationMember.java#L39).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `ORG_OWNER` | `OrganizationRole` | Dono da organização. |
| `ORG_VICE_OWNER` | `OrganizationRole` | Vice-líder da organização. |
| `ORG_SUBOWNER` | `OrganizationRole` | Subdono da organização. |
| `MEMBER` | `OrganizationRole` | Integrante da organização sem papel de liderança. |

### Métodos ou funções declarados

Sem operações declaradas nesta unidade.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
