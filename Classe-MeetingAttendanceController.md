Rotas de entrada, saída, registro em massa e correção de presença.

**Camada:** API (controller). **Arquivo:** [controller/MeetingAttendanceController.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/controller/MeetingAttendanceController.java#L13).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `attendanceService` | `MeetingAttendanceService` | Dependência `MeetingAttendanceService`: Regras de entrada, saída, registro em massa e correção de presença |

## Métodos ou funções declarados

### `getEmail`
Obtém o e-mail da identidade autenticada para identificar o executor nas regras do serviço. Visibilidade: privado.

#### Entrada
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `String`: E-mail extraído de Authentication. Sem autenticação ou nome, lança SecurityException; não devolve uma resposta HTTP diretamente.

### `registerEntry`
Recebe POST no caminho `/api/meetings/{meetingId}/participants/{userId}/entry` do controller e encaminha a operação a `attendanceService.registerEntry`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `userId: Long` (identificador da conta de usuário)
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<MeetingResponseDTO>`: HTTP 200 com MeetingResponseDTO atualizado após entrada individual.

### `registerExit`
Recebe POST no caminho `/api/meetings/{meetingId}/participants/{userId}/exit` do controller e encaminha a operação a `attendanceService.registerExit`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `userId: Long` (identificador da conta de usuário)
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<MeetingResponseDTO>`: HTTP 200 com MeetingResponseDTO atualizado após saída individual.

### `registerAllEntries`
Recebe POST no caminho `/api/meetings/{meetingId}/attendance/entries` do controller e encaminha a operação a `attendanceService.registerAllEntries`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<MeetingResponseDTO>`: HTTP 200 com MeetingResponseDTO atualizado após registro coletivo de entradas.

### `registerAllExits`
Recebe POST no caminho `/api/meetings/{meetingId}/attendance/exits` do controller e encaminha a operação a `attendanceService.registerAllExits`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<MeetingResponseDTO>`: HTTP 200 com MeetingResponseDTO atualizado após registro coletivo de saídas.

### `resetAttendance`
Recebe DELETE no caminho `/api/meetings/{meetingId}/participants/{userId}/attendance` do controller e encaminha a operação a `attendanceService.resetAttendance`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `userId: Long` (identificador da conta de usuário)
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<MeetingResponseDTO>`: HTTP 200 com MeetingResponseDTO atualizado após limpeza da entrada e saída do participante.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
