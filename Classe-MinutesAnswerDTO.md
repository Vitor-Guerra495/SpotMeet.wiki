Resposta à ata: aprova ou reprova, com motivo de até 300 caracteres.

**Camada:** API (dto). **Arquivo:** [dto/MinutesAnswerDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/MinutesAnswerDTO.java#L7).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `approved` | `Boolean` | Decisão informada sobre a ata: true aprova e false reprova. |
| `reason` | `String` | Motivo da reprovação da ata, informado por quem responde. |

## Métodos ou funções declarados

### `MinutesAnswerDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `MinutesAnswerDTO`: Instância de `MinutesAnswerDTO` inicializada com as entradas indicadas nesta linha.

### `getApproved`
Retorna o campo `approved`: decisão informada sobre a ata: true aprova e false reprova. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Boolean`: Decisão informada sobre a ata: true aprova e false reprova.

### `setApproved`
Altera o campo `approved`: decisão informada sobre a ata: true aprova e false reprova. Visibilidade: público.

#### Entrada
- `approved: Boolean` (Decisão informada sobre a ata: true aprova e false reprova)

#### Retorno
- `void`: sem valor de retorno.

### `getReason`
Retorna o campo `reason`: motivo da reprovação da ata, informado por quem responde. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Motivo da reprovação da ata, informado por quem responde.

### `setReason`
Altera o campo `reason`: motivo da reprovação da ata, informado por quem responde. Visibilidade: público.

#### Entrada
- `reason: String` (Motivo da reprovação da ata, informado por quem responde)

#### Retorno
- `void`: sem valor de retorno.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
