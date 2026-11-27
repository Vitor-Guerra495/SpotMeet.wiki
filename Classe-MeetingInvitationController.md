Rota de resposta ao convite.

**Camada:** API (controller). **Arquivo:** [controller/MeetingInvitationController.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/controller/MeetingInvitationController.java#L13).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `invitationService` | `MeetingInvitationService` | Dependência `MeetingInvitationService`: Regras da resposta ao convite |

## Métodos ou funções declarados

### `respond`
Recebe POST no caminho `/api/meetings/{meetingId}/respond` do controller e encaminha a operação a `invitationService.respond`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `accept: boolean` (decisão de aceitar ou recusar)
- `answer: MeetingAnswerDTO` (decisão do participante recebida ou exibida)
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<MeetingResponseDTO>`: HTTP 200 com MeetingResponseDTO após aceitar ou recusar o convite. Sem Authentication/nome, lança SecurityException para o tratador global.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
