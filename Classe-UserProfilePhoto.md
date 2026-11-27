Entidade da tabela user_profile_photos (user_id único, image_data e version).

**Camada:** API (model). **Arquivo:** [model/UserProfilePhoto.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/model/UserProfilePhoto.java#L8).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador único da foto de perfil, gerado automaticamente. |
| `user` | `User` | Usuário dono da foto (uma por usuário). |
| `imageData` | `byte[]` | Bytes da imagem JPEG, de até 512 x 512 pixels e 1 MB, gerada pelo servidor a partir do arquivo enviado. |
| `version` | `String` | Identificador (UUID) da versão da foto, trocado a cada envio, usado para atualizar o cache do aplicativo. |

## Métodos ou funções declarados

### `getId`
Retorna o campo `id`: identificador único da foto de perfil, gerado automaticamente. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador único da foto de perfil, gerado automaticamente.

### `getUserId`
Obtém o identificador da conta associada à foto. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Id da conta associada à foto, obtido pela referência user.

### `getUser`
Retorna o campo `user`: usuário dono da foto (uma por usuário). Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `User`: Usuário dono da foto (uma por usuário).

### `setUser`
Altera o campo `user`: usuário dono da foto (uma por usuário). Visibilidade: público.

#### Entrada
- `user: User` (Usuário dono da foto (uma por usuário))

#### Retorno
- `void`: sem valor de retorno.

### `getImageData`
Retorna o campo `imageData`: bytes da imagem JPEG, de até 512 x 512 pixels e 1 MB, gerada pelo servidor a partir do arquivo enviado. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `byte[]`: Bytes da imagem JPEG, de até 512 x 512 pixels e 1 MB, gerada pelo servidor a partir do arquivo enviado.

### `setImageData`
Altera o campo `imageData`: bytes da imagem JPEG, de até 512 x 512 pixels e 1 MB, gerada pelo servidor a partir do arquivo enviado. Visibilidade: público.

#### Entrada
- `imageData: byte[]` (Bytes da imagem JPEG, de até 512 x 512 pixels e 1 MB, gerada pelo servidor a partir do arquivo enviado)

#### Retorno
- `void`: sem valor de retorno.

### `getVersion`
Retorna o campo `version`: identificador (UUID) da versão da foto, trocado a cada envio, usado para atualizar o cache do aplicativo. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Identificador (UUID) da versão da foto, trocado a cada envio, usado para atualizar o cache do aplicativo.

### `setVersion`
Altera o campo `version`: identificador (UUID) da versão da foto, trocado a cada envio, usado para atualizar o cache do aplicativo. Visibilidade: público.

#### Entrada
- `version: String` (Identificador (UUID) da versão da foto, trocado a cada envio, usado para atualizar o cache do aplicativo)

#### Retorno
- `void`: sem valor de retorno.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
