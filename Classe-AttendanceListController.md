Rotas de gerar e consultar a lista de presença.

**Camada:** API (controller). **Arquivo:** [controller/AttendanceListController.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/controller/AttendanceListController.java#L11).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `attendanceListService` | `AttendanceListService` | Dependência `AttendanceListService`: Regras de geração e consulta da lista de presença |

## Métodos ou funções declarados

### `getEmail`
Obtém o e-mail da identidade autenticada para identificar o executor nas regras do serviço. Visibilidade: privado.

#### Entrada
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `String`: E-mail extraído de Authentication. Sem autenticação ou nome, lança SecurityException; não devolve uma resposta HTTP diretamente.

### `generate`
Recebe POST no caminho `/api/meetings/{meetingId}/attendance-list` do controller e encaminha a operação a `attendanceListService.generate`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<AttendanceListDTO>`: HTTP 200 com AttendanceListDTO da lista gerada, incluindo participantes, registros de presença e carimbo da geração.

### `get`
Recebe GET no caminho `/api/meetings/{meetingId}/attendance-list` do controller e encaminha a operação a `attendanceListService.get`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<AttendanceListDTO>`: HTTP 200 com AttendanceListDTO da lista consultada.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
