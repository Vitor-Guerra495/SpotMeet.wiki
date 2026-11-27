Texto da ata (assuntos, decisões e observações), com os limites de tamanho, e a regra do empate escolhida pelo presidente (tieApproves).

**Camada:** API (dto). **Arquivo:** [dto/MinutesRequestDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/MinutesRequestDTO.java#L9).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `topics` | `String` | Assuntos tratados na ata. |
| `decisions` | `String` | Decisões registradas na ata. |
| `notes` | `String` | Observações adicionais da ata. |
| `tieApproves` | `Boolean` | Regra do empate escolhida pelo presidente: true aprova a ata no empate; false ou ausente reprova. É gravada no rascunho, no envio e no reenvio. |

## Métodos ou funções declarados

### `MinutesRequestDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `MinutesRequestDTO`: Instância de `MinutesRequestDTO` inicializada com as entradas indicadas nesta linha.

### `getTopics`
Retorna o campo `topics`: assuntos tratados na ata. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Assuntos tratados na ata.

### `setTopics`
Altera o campo `topics`: assuntos tratados na ata. Visibilidade: público.

#### Entrada
- `topics: String` (Assuntos tratados na ata)

#### Retorno
- `void`: sem valor de retorno.

### `getDecisions`
Retorna o campo `decisions`: decisões registradas na ata. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Decisões registradas na ata.

### `setDecisions`
Altera o campo `decisions`: decisões registradas na ata. Visibilidade: público.

#### Entrada
- `decisions: String` (Decisões registradas na ata)

#### Retorno
- `void`: sem valor de retorno.

### `getNotes`
Retorna o campo `notes`: observações adicionais da ata. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Observações adicionais da ata.

### `setNotes`
Altera o campo `notes`: observações adicionais da ata. Visibilidade: público.

#### Entrada
- `notes: String` (Observações adicionais da ata)

#### Retorno
- `void`: sem valor de retorno.

### `getTieApproves`
Retorna o campo `tieApproves`: regra do empate escolhida pelo presidente: true aprova a ata no empate; false ou ausente reprova. É gravada no rascunho, no envio e no reenvio. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Boolean`: Regra do empate escolhida pelo presidente: true aprova a ata no empate; false ou ausente reprova. É gravada no rascunho, no envio e no reenvio.

### `setTieApproves`
Altera o campo `tieApproves`: regra do empate escolhida pelo presidente: true aprova a ata no empate; false ou ausente reprova. É gravada no rascunho, no envio e no reenvio. Visibilidade: público.

#### Entrada
- `tieApproves: Boolean` (Regra do empate escolhida pelo presidente: true aprova a ata no empate; false ou ausente reprova. É gravada no rascunho, no envio e no reenvio)

#### Retorno
- `void`: sem valor de retorno.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
