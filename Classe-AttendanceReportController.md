Rota GET /api/users/me/report, com o usuário tirado do token.

**Camada:** API (controller). **Arquivo:** [controller/AttendanceReportController.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/controller/AttendanceReportController.java#L16).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `reportService` | `AttendanceReportService` | Dependência `AttendanceReportService`: Regras do relatório: só reuniões com entrada registrada, período pelo dia de início (datas incluídas), filtros de organização e de comissão, tempo de saída menos entrada, acesso a cada reunião, organizações e comissões de que o usuário participa e recusa da data final antes da inicial |

## Métodos ou funções declarados

### `getEmail`
Obtém o e-mail da identidade autenticada para identificar o executor nas regras do serviço. Visibilidade: privado.

#### Entrada
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `String`: E-mail extraído de Authentication. Sem autenticação ou nome, lança SecurityException; não devolve uma resposta HTTP diretamente.

### `getReport`
Recebe GET no caminho `/api/users/me/report` do controller e encaminha a operação a `reportService.report`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `from: LocalDate` (início do intervalo consultado)
- `to: LocalDate` (fim do intervalo consultado)
- `organizationId: Long` (identificador da organização)
- `committeeId: Long` (identificador da comissão)
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<AttendanceReportDTO>`: HTTP 200 com AttendanceReportDTO: filtros recebidos (período, organização e comissão), totais, aviso de saída ausente, linhas de participação, opções dos filtros e o "Onde você participa".

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
