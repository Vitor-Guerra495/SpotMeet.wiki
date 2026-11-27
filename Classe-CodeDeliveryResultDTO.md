Resultado interno de um pedido de código (mensagem, destino e usuário), sem o código.

**Camada:** API (dto). **Arquivo:** [dto/CodeDeliveryResultDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/CodeDeliveryResultDTO.java#L8).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `user` | `User` | Conta que recebe o código: a criada ou reaproveitada no cadastro, ou null nos pedidos que não revelam se a conta existe. |
| `destination` | `String` | Destino mascarado usado na resposta sobre o envio do código. |
| `message` | `String` | Mensagem apresentada ou enviada. |

## Métodos ou funções declarados

### `CodeDeliveryResultDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `CodeDeliveryResultDTO`: Instância de `CodeDeliveryResultDTO` inicializada com as entradas indicadas nesta linha.

### `getUser`
Retorna o campo `user`: conta que recebe o código: a criada ou reaproveitada no cadastro, ou null nos pedidos que não revelam se a conta existe. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `User`: Conta que recebe o código: a criada ou reaproveitada no cadastro, ou null nos pedidos que não revelam se a conta existe.

### `setUser`
Altera o campo `user`: conta que recebe o código: a criada ou reaproveitada no cadastro, ou null nos pedidos que não revelam se a conta existe. Visibilidade: público.

#### Entrada
- `user: User` (Conta que recebe o código: a criada ou reaproveitada no cadastro, ou null nos pedidos que não revelam se a conta existe)

#### Retorno
- `void`: sem valor de retorno.

### `CodeDeliveryResultDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
- `message: String` (Mensagem apresentada ou enviada)

#### Retorno
- `CodeDeliveryResultDTO`: Instância de `CodeDeliveryResultDTO` inicializada com as entradas indicadas nesta linha.

### `getDestination`
Retorna o campo `destination`: destino mascarado usado na resposta sobre o envio do código. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Destino mascarado usado na resposta sobre o envio do código.

### `setDestination`
Altera o campo `destination`: destino mascarado usado na resposta sobre o envio do código. Visibilidade: público.

#### Entrada
- `destination: String` (Destino mascarado usado na resposta sobre o envio do código)

#### Retorno
- `void`: sem valor de retorno.

### `getMessage`
Retorna o campo `message`: mensagem apresentada ou enviada. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Mensagem apresentada ou enviada.

### `setMessage`
Altera o campo `message`: mensagem apresentada ou enviada. Visibilidade: público.

#### Entrada
- `message: String` (Mensagem apresentada ou enviada)

#### Retorno
- `void`: sem valor de retorno.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
