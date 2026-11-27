Motivo opcional do cancelamento.

**Camada:** API (dto). **Arquivo:** [dto/MeetingCancelDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/MeetingCancelDTO.java#L6).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `reason` | `String` | Motivo opcional do cancelamento da reunião, mostrado no e-mail enviado aos convidados. |

## Métodos ou funções declarados

### `MeetingCancelDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `MeetingCancelDTO`: Instância de `MeetingCancelDTO` inicializada com as entradas indicadas nesta linha.

### `getReason`
Retorna o campo `reason`: motivo opcional do cancelamento da reunião, mostrado no e-mail enviado aos convidados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Motivo opcional do cancelamento da reunião, mostrado no e-mail enviado aos convidados.

### `setReason`
Altera o campo `reason`: motivo opcional do cancelamento da reunião, mostrado no e-mail enviado aos convidados. Visibilidade: público.

#### Entrada
- `reason: String` (Motivo opcional do cancelamento da reunião, mostrado no e-mail enviado aos convidados)

#### Retorno
- `void`: sem valor de retorno.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
