Regras do relatório: só reuniões com entrada registrada, período pelo dia de início (datas incluídas), filtros de organização e de comissão, tempo de saída menos entrada, acesso a cada reunião, organizações e comissões de que o usuário participa e recusa da data final antes da inicial.

**Camada:** API (service). **Arquivo:** [service/AttendanceReportService.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/service/AttendanceReportService.java#L41).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `participantRepo` | `MeetingParticipantRepository` | Dependência `MeetingParticipantRepository`: Acesso à tabela meeting_participants, inclusive o bloqueio de escrita do participante e a contagem de convites sem resposta |
| `organizationMemberRepo` | `OrganizationMemberRepository` | Dependência `OrganizationMemberRepository`: Acesso à tabela organization_members, para conferir o papel e a participação do usuário na organização. |
| `committeeMemberRepo` | `CommitteeMemberRepository` | Dependência `CommitteeMemberRepository`: Acesso à tabela committee_members: vínculo por usuário e comissão, listagens por status e contagens. |
| `access` | `MeetingAccess` | Serviço compartilhado de acesso, autorização e representação de reuniões. |

## Métodos ou funções declarados

### `report`
Seleciona participações do usuário com entrada registrada, aplica período e comissão e calcula durações e totais. Visibilidade: público.

#### Entrada
- `email: String` (e-mail, lido do token da sessão pelo controller, da conta autenticada dona do relatório)
- `from: LocalDate` (início do intervalo consultado)
- `to: LocalDate` (fim do intervalo consultado)
- `organizationId: Long` (identificador da organização)
- `committeeId: Long` (identificador da comissão)

#### Retorno
- `AttendanceReportDTO`: Relatório do próprio usuário: linhas das reuniões em que registrou entrada, nos filtros de período, organização e comissão, totais, opções dos filtros e o "Onde você participa". Minutos e saída ficam null na linha sem saída registrada; as linhas podem estar vazias.

### `memberships`
Monta o "Onde você participa" do relatório: as organizações aprovadas da conta, com o papel nela, e dentro de cada uma as comissões em que a conta está ativa, com o papel, em ordem de nome. Visibilidade: privado.

#### Entrada
- `user: User` (conta autenticada dona do relatório)

#### Retorno
- `List<OrganizationMembership>`: Organizações aprovadas da conta, em ordem de nome, cada uma com o papel e as comissões ativas da conta nela, também em ordem de nome.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
