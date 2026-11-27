Corpo de criação e de edição (name, accessKey, cnpj), com as validações e a normalização dos valores.

**Camada:** API (dto). **Arquivo:** [dto/OrganizationRequestDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/OrganizationRequestDTO.java#L14).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `name` | `String` | Nome da organização a criar ou editar. |
| `accessKey` | `String` | Chave pública de acesso à organização, com prefixo #. |
| `cnpj` | `String` | CNPJ da organização, quando informado. |
| `listed` | `Boolean` | Indicação de que a organização aparece na lista da aba Entrar. |

## Métodos ou funções declarados

### `OrganizationRequestDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `OrganizationRequestDTO`: Instância de `OrganizationRequestDTO` inicializada com as entradas indicadas nesta linha.

### `getName`
Retorna o campo `name`: nome da organização a criar ou editar. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Nome da organização a criar ou editar.

### `setName`
Altera o campo `name`: nome da organização a criar ou editar. Visibilidade: público.

#### Entrada
- `name: String` (Nome da organização a criar ou editar)

#### Retorno
- `void`: sem valor de retorno.

### `getAccessKey`
Retorna o campo `accessKey`: chave pública de acesso à organização, com prefixo #. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Chave pública de acesso à organização, com prefixo #.

### `setAccessKey`
Altera o campo `accessKey`: chave pública de acesso à organização, com prefixo #. Visibilidade: público.

#### Entrada
- `accessKey: String` (Chave pública de acesso à organização, com prefixo #)

#### Retorno
- `void`: sem valor de retorno.

### `getListed`
Retorna o campo `listed`: indicação de que a organização aparece na lista da aba Entrar. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Boolean`: Indicação de que a organização aparece na lista da aba Entrar.

### `setListed`
Altera o campo `listed`: indicação de que a organização aparece na lista da aba Entrar. Visibilidade: público.

#### Entrada
- `listed: Boolean` (Indicação de que a organização aparece na lista da aba Entrar)

#### Retorno
- `void`: sem valor de retorno.

### `getCnpj`
Retorna o campo `cnpj`: CNPJ da organização, quando informado. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: CNPJ da organização, quando informado.

### `setCnpj`
Altera o campo `cnpj`: CNPJ da organização, quando informado. Visibilidade: público.

#### Entrada
- `cnpj: String` (CNPJ da organização, quando informado)

#### Retorno
- `void`: sem valor de retorno.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
