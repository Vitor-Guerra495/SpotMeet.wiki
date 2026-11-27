Corpo do reinício e do reset: confirmation, reason e subsystem.

**Camada:** API (dto). **Arquivo:** [dto/CriticalActionRequestDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/CriticalActionRequestDTO.java#L8).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `confirmation` | `String` | Texto de confirmação: no reset total do sistema precisa ser CONFIRM_FULL_RESET; no reinício de subsistema não é conferido. |
| `reason` | `String` | Justificativa da decisão. |
| `subsystem` | `String` | Subsistema administrativo selecionado. |

## Métodos ou funções declarados

### `CriticalActionRequestDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `CriticalActionRequestDTO`: Instância de `CriticalActionRequestDTO` inicializada com as entradas indicadas nesta linha.

### `CriticalActionRequestDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
- `confirmation: String` (Texto de confirmação: no reset total do sistema precisa ser CONFIRM_FULL_RESET; no reinício de subsistema não é conferido)
- `reason: String` (Justificativa da decisão)

#### Retorno
- `CriticalActionRequestDTO`: Instância de `CriticalActionRequestDTO` inicializada com as entradas indicadas nesta linha.

### `getConfirmation`
Retorna o campo `confirmation`: texto de confirmação: no reset total do sistema precisa ser CONFIRM_FULL_RESET; no reinício de subsistema não é conferido. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Texto de confirmação: no reset total do sistema precisa ser CONFIRM_FULL_RESET; no reinício de subsistema não é conferido.

### `setConfirmation`
Altera o campo `confirmation`: texto de confirmação: no reset total do sistema precisa ser CONFIRM_FULL_RESET; no reinício de subsistema não é conferido. Visibilidade: público.

#### Entrada
- `confirmation: String` (Texto de confirmação: no reset total do sistema precisa ser CONFIRM_FULL_RESET; no reinício de subsistema não é conferido)

#### Retorno
- `void`: sem valor de retorno.

### `getReason`
Retorna o campo `reason`: justificativa da decisão. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Justificativa da decisão.

### `setReason`
Altera o campo `reason`: justificativa da decisão. Visibilidade: público.

#### Entrada
- `reason: String` (Justificativa da decisão)

#### Retorno
- `void`: sem valor de retorno.

### `getSubsystem`
Retorna o campo `subsystem`: subsistema administrativo selecionado. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Subsistema administrativo selecionado.

### `setSubsystem`
Altera o campo `subsystem`: subsistema administrativo selecionado. Visibilidade: público.

#### Entrada
- `subsystem: String` (Subsistema administrativo selecionado)

#### Retorno
- `void`: sem valor de retorno.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
