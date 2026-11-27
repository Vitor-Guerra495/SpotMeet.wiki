Resposta dada a uma versão reprovada, copiada da rodada: pessoa, decisão, motivo e data.

**Camada:** API (model). **Arquivo:** [model/MinutesVersionAnswer.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/model/MinutesVersionAnswer.java#L10).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador único da resposta à versão reprovada, gerado automaticamente. |
| `version` | `MinutesVersion` | Versão reprovada a que a resposta foi dada. |
| `user` | `User` | Pessoa presente que respondeu à versão, inclusive o presidente. |
| `approved` | `boolean` | Verdadeiro quando a pessoa aprovou a versão; falso quando reprovou. |
| `reason` | `String` | Motivo da reprovação, de até 300 caracteres; nulo na aprovação. |
| `respondedAt` | `LocalDateTime` | Data e hora da resposta, copiada de minutes_responses. |

## Métodos ou funções declarados

### `MinutesVersionAnswer`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `MinutesVersionAnswer`: Instância de `MinutesVersionAnswer` inicializada com as entradas indicadas nesta linha.

### `MinutesVersionAnswer`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
- `version: MinutesVersion` (versão reprovada a que a resposta copiada pertence)
- `response: MinutesResponse` (resposta da rodada reprovada a copiar)

#### Retorno
- `MinutesVersionAnswer`: Instância de `MinutesVersionAnswer` inicializada com as entradas indicadas nesta linha.

### `getId`
Retorna o campo `id`: identificador único da resposta à versão reprovada, gerado automaticamente. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador único da resposta à versão reprovada, gerado automaticamente.

### `getVersion`
Retorna o campo `version`: versão reprovada a que a resposta foi dada. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `MinutesVersion`: Versão reprovada a que a resposta foi dada.

### `getUser`
Retorna o campo `user`: pessoa presente que respondeu à versão, inclusive o presidente. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `User`: Pessoa presente que respondeu à versão, inclusive o presidente.

### `isApproved`
Retorna o indicador `approved`: verdadeiro quando a pessoa aprovou a versão; falso quando reprovou. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: Verdadeiro quando a pessoa aprovou a versão; falso quando reprovou.

### `getReason`
Retorna o campo `reason`: motivo da reprovação, de até 300 caracteres; nulo na aprovação. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Motivo da reprovação, de até 300 caracteres; nulo na aprovação.

### `getRespondedAt`
Retorna o campo `respondedAt`: data e hora da resposta, copiada de minutes_responses. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Data e hora da resposta, copiada de minutes_responses.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
