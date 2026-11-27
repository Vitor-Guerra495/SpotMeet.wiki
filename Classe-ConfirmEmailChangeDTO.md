Entrada da Etapa 2 do RF18: currentCode e newEmail.

**Camada:** API (dto). **Arquivo:** [dto/ConfirmEmailChangeDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/ConfirmEmailChangeDTO.java#L11).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `currentCode` | `String` | Código enviado ao e-mail atual na primeira etapa da troca. |
| `newEmail` | `String` | Novo endereço de e-mail solicitado. |

## Métodos ou funções declarados

### `ConfirmEmailChangeDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `ConfirmEmailChangeDTO`: Instância de `ConfirmEmailChangeDTO` inicializada com as entradas indicadas nesta linha.

### `ConfirmEmailChangeDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
- `currentCode: String` (Código enviado ao e-mail atual na primeira etapa da troca)
- `newEmail: String` (Novo endereço de e-mail solicitado)

#### Retorno
- `ConfirmEmailChangeDTO`: Instância de `ConfirmEmailChangeDTO` inicializada com as entradas indicadas nesta linha.

### `getCurrentCode`
Retorna o campo `currentCode`: código enviado ao e-mail atual na primeira etapa da troca. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Código enviado ao e-mail atual na primeira etapa da troca.

### `setCurrentCode`
Altera o campo `currentCode`: código enviado ao e-mail atual na primeira etapa da troca. Visibilidade: público.

#### Entrada
- `currentCode: String` (Código enviado ao e-mail atual na primeira etapa da troca)

#### Retorno
- `void`: sem valor de retorno.

### `getNewEmail`
Retorna o campo `newEmail`: novo endereço de e-mail solicitado. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Novo endereço de e-mail solicitado.

### `setNewEmail`
Altera o campo `newEmail`: novo endereço de e-mail solicitado. Visibilidade: público.

#### Entrada
- `newEmail: String` (Novo endereço de e-mail solicitado)

#### Retorno
- `void`: sem valor de retorno.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
