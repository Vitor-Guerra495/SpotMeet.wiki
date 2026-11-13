A imagem a seguir apresenta o diagrama de classes da API para a ata, a votação e o relatório individual (RF37 a RF47), as partes do servidor criadas no Incremento 3.

![Diagrama de classes da API: ata, votação e relatório individual](imagens/Diagrama_Classes_API_AtaVotacao.png)

As entidades e as suas associações aparecem no diagrama de entidades do sistema, que inclui as quatro entidades novas do Incremento 3 (`MeetingMinutes`, `MinutesResponse`, `MeetingPoll` e `PollVote`).

![Diagrama de classes da API: entidades](imagens/Diagrama_Classes_Entidades.png)

No aplicativo, o diagrama mostra as telas e as unidades específicas que elas importam. As unidades do Incremento 3 são usadas pela tela de reuniões (`MinutesSection` e `MeetingPolls`) e pela tela de Ajustes (`AttendanceReport` e `HelpCenter`).

![Diagrama de classes do aplicativo](imagens/Diagrama_Classes_App.png)

Os métodos get e set das entidades e os construtores sem regra não são listados nesta página.

# Pacotes

## controller
Recebe as requisições HTTP. É implementado com o Spring Web (Spring MVC), por meio de classes anotadas com `@RestController`. Parte do sistema: API (backend).

## service
Aplica as regras de negócio e as verificações de permissão. Parte do sistema: API (backend).

## repository
Acessa o banco de dados com Spring Data JPA e Hibernate. Parte do sistema: API (backend).

## model
Entidades JPA que representam as tabelas. Parte do sistema: API (backend).

## dto
Objetos de entrada e saída da API, validados com Bean Validation. Parte do sistema: API (backend).

## screens
Telas, uma por área do sistema. Parte do sistema: Aplicativo (SpotMeetApp).

## components
Formulários, avisos, painéis e folhas reutilizados pelas telas. Parte do sistema: Aplicativo (SpotMeetApp).

## utils
Utilitários: validações, textos e leitura das respostas da API. Parte do sistema: Aplicativo (SpotMeetApp).

# Classes

## MeetingMinutesController
Rotas de consultar a ata, salvar o rascunho, enviar ou reenviar, responder e encerrar a aprovação.

Camada: API (controller). Arquivo: `controller/MeetingMinutesController.java`.

### Atributos

|Nome|Tipo|Descrição|
|--|--|--|
|`minutesService`|`MeetingMinutesService`|Dependência `MeetingMinutesService`: Regras da ata: só o presidente escreve, depois do fim da reunião; envio com o texto completo e alguém presente; uma resposta por rodada; resultado pela maioria de quem respondeu; reenvio que apaga as respostas; e-mails e auditoria|

### Métodos

#### getEmail
Obtém o e-mail da identidade autenticada para identificar o executor nas regras do serviço. Visibilidade: privado.

##### Entrada
- `auth: Authentication`, Identidade, credenciais e permissões da conta autenticada

##### Retorno
- `String`: E-mail extraído de Authentication. Sem autenticação ou nome, lança SecurityException; não devolve uma resposta HTTP diretamente.

#### getMinutes
Recebe GET no caminho `/api/meetings/{meetingId}/minutes` do controller e encaminha a operação a `minutesService.get`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

##### Entrada
- `meetingId: Long`, identificador da reunião
- `auth: Authentication`, Identidade, credenciais e permissões da conta autenticada

##### Retorno
- `ResponseEntity<MinutesResponseDTO>`: HTTP 200 com MinutesResponseDTO contendo a representação visível da ata, inclusive quando ainda não existe, respeitando a visibilidade do solicitante.

#### saveDraft
Recebe PUT no caminho `/api/meetings/{meetingId}/minutes` do controller e encaminha a operação a `minutesService.saveDraft`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

##### Entrada
- `meetingId: Long`, identificador da reunião
- `dto: MinutesRequestDTO`, Texto da ata (assuntos, decisões e observações), com os limites de tamanho
- `auth: Authentication`, Identidade, credenciais e permissões da conta autenticada

##### Retorno
- `ResponseEntity<MinutesResponseDTO>`: HTTP 200 com MinutesResponseDTO contendo o rascunho salvo, respeitando a visibilidade do solicitante.

#### submit
Recebe POST no caminho `/api/meetings/{meetingId}/minutes/submit` do controller e encaminha a operação a `minutesService.submit`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

##### Entrada
- `meetingId: Long`, identificador da reunião
- `dto: MinutesRequestDTO`, Texto da ata (assuntos, decisões e observações), com os limites de tamanho
- `auth: Authentication`, Identidade, credenciais e permissões da conta autenticada

##### Retorno
- `ResponseEntity<MinutesResponseDTO>`: HTTP 200 com MinutesResponseDTO contendo a ata enviada ou reenviada para aprovação, respeitando a visibilidade do solicitante.

#### answer
Recebe POST no caminho `/api/meetings/{meetingId}/minutes/answer` do controller e encaminha a operação a `minutesService.answer`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

##### Entrada
- `meetingId: Long`, identificador da reunião
- `dto: MinutesAnswerDTO`, Resposta à ata: aprova ou reprova, com motivo de até 300 caracteres
- `auth: Authentication`, Identidade, credenciais e permissões da conta autenticada

##### Retorno
- `ResponseEntity<MinutesResponseDTO>`: HTTP 200 com MinutesResponseDTO contendo a ata após a resposta registrada, respeitando a visibilidade do solicitante.

#### close
Recebe POST no caminho `/api/meetings/{meetingId}/minutes/close` do controller e encaminha a operação a `minutesService.close`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

##### Entrada
- `meetingId: Long`, identificador da reunião
- `auth: Authentication`, Identidade, credenciais e permissões da conta autenticada

##### Retorno
- `ResponseEntity<MinutesResponseDTO>`: HTTP 200 com MinutesResponseDTO contendo a ata com aprovação encerrada, respeitando a visibilidade do solicitante.

## MeetingPollController
Rotas de consultar, abrir, votar e encerrar as votações da reunião; todas respondem com a lista das votações.

Camada: API (controller). Arquivo: `controller/MeetingPollController.java`.

### Atributos

|Nome|Tipo|Descrição|
|--|--|--|
|`pollService`|`MeetingPollService`|Dependência `MeetingPollService`: Regras da votação: abertura só pelo presidente com a reunião em andamento, um voto sem troca por pessoa com entrada registrada, encerramento pelo presidente e montagem da lista conforme o perfil|

### Métodos

#### getEmail
Obtém o e-mail da identidade autenticada para identificar o executor nas regras do serviço. Visibilidade: privado.

##### Entrada
- `auth: Authentication`, Identidade, credenciais e permissões da conta autenticada

##### Retorno
- `String`: E-mail extraído de Authentication. Sem autenticação ou nome, lança SecurityException; não devolve uma resposta HTTP diretamente.

#### listPolls
Recebe GET no caminho `/api/meetings/{meetingId}/polls` do controller e encaminha a operação a `pollService.list`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

##### Entrada
- `meetingId: Long`, identificador da reunião
- `auth: Authentication`, Identidade, credenciais e permissões da conta autenticada

##### Retorno
- `ResponseEntity<List<PollResponseDTO>>`: HTTP 200 com lista de PollResponseDTO da reunião, com contagem e votos conforme a visibilidade do solicitante.

#### openPoll
Recebe POST no caminho `/api/meetings/{meetingId}/polls` do controller e encaminha a operação a `pollService.open`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

##### Entrada
- `meetingId: Long`, identificador da reunião
- `dto: PollRequestDTO`, Pergunta (até 150 caracteres) e descrição opcional (até 500) de uma nova votação, com as validações
- `auth: Authentication`, Identidade, credenciais e permissões da conta autenticada

##### Retorno
- `ResponseEntity<List<PollResponseDTO>>`: HTTP 201 com a lista atualizada de PollResponseDTO da reunião, incluindo a votação aberta; o corpo não é apenas a nova votação.

#### vote
Recebe POST no caminho `/api/meetings/{meetingId}/polls/{pollId}/vote` do controller e encaminha a operação a `pollService.vote`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

##### Entrada
- `meetingId: Long`, identificador da reunião
- `pollId: Long`, identificador da votação
- `dto: PollVoteDTO`, Escolha do voto e justificativa opcional (até 280 caracteres), com as validações
- `auth: Authentication`, Identidade, credenciais e permissões da conta autenticada

##### Retorno
- `ResponseEntity<List<PollResponseDTO>>`: HTTP 200 com a lista atualizada de PollResponseDTO da reunião após o voto.

#### closePoll
Recebe POST no caminho `/api/meetings/{meetingId}/polls/{pollId}/close` do controller e encaminha a operação a `pollService.close`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

##### Entrada
- `meetingId: Long`, identificador da reunião
- `pollId: Long`, identificador da votação
- `auth: Authentication`, Identidade, credenciais e permissões da conta autenticada

##### Retorno
- `ResponseEntity<List<PollResponseDTO>>`: HTTP 200 com a lista atualizada de PollResponseDTO da reunião após o encerramento.

## AttendanceReportController
Rota GET /api/users/me/report, com o usuário tirado do token.

Camada: API (controller). Arquivo: `controller/AttendanceReportController.java`.

### Atributos

|Nome|Tipo|Descrição|
|--|--|--|
|`reportService`|`AttendanceReportService`|Dependência `AttendanceReportService`: Regras do relatório: só reuniões com entrada registrada, período pelo dia de início (datas incluídas), filtro de comissão, tempo de saída menos entrada e recusa da data final antes da inicial|

### Métodos

#### getEmail
Obtém o e-mail da identidade autenticada para identificar o executor nas regras do serviço. Visibilidade: privado.

##### Entrada
- `auth: Authentication`, Identidade, credenciais e permissões da conta autenticada

##### Retorno
- `String`: E-mail extraído de Authentication. Sem autenticação ou nome, lança SecurityException; não devolve uma resposta HTTP diretamente.

#### getReport
Recebe GET no caminho `/api/users/me/report` do controller e encaminha a operação a `reportService.report`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

##### Entrada
- `from: LocalDate`, início do intervalo consultado
- `to: LocalDate`, fim do intervalo consultado
- `committeeId: Long`, identificador da comissão
- `auth: Authentication`, Identidade, credenciais e permissões da conta autenticada

##### Retorno
- `ResponseEntity<AttendanceReportDTO>`: HTTP 200 com AttendanceReportDTO: filtros recebidos, totais, aviso de saída ausente, linhas de participação e opções de comissão.

## MeetingMinutesService
Regras da ata: só o presidente escreve, depois do fim da reunião; envio com o texto completo e alguém presente; uma resposta por rodada; resultado pela maioria de quem respondeu; reenvio que apaga as respostas; e-mails e auditoria.

Camada: API (service). Arquivo: `service/MeetingMinutesService.java`.

### Atributos

|Nome|Tipo|Descrição|
|--|--|--|
|`minutesRepo`|`MeetingMinutesRepository`|Dependência `MeetingMinutesRepository`: Acesso à tabela meeting_minutes, inclusive o bloqueio de escrita da ata (findForUpdate) e a leitura das atas de várias reuniões|
|`responseRepo`|`MinutesResponseRepository`|Dependência `MinutesResponseRepository`: Acesso à tabela minutes_responses: respostas da rodada, respostas do usuário, conferência de resposta repetida e exclusão das respostas no reenvio|
|`participantRepo`|`MeetingParticipantRepository`|Dependência `MeetingParticipantRepository`: Acesso à tabela meeting_participants, inclusive o bloqueio de escrita do participante e a contagem de convites sem resposta|
|`emailService`|`EmailService`|Dependência `EmailService`: Prepara os e-mails da conta, da organização, da comissão e das reuniões e agenda a entrega após o commit da transação.|
|`access`|`MeetingAccess`|Serviço compartilhado de acesso, autorização e representação de reuniões.|

### Métodos

#### requireEnded
Recusa a operação se a reunião ainda não terminou ou foi cancelada. Visibilidade: privado.

##### Entrada
- `meeting: Meeting`, reunião
- `now: LocalDateTime`, instante de referência usado no cálculo

##### Retorno
- `void`: sem valor de retorno.

#### applyText
Remove espaços das pontas e aplica assuntos, decisões e observações à ata, convertendo textos vazios em null. Visibilidade: privado.

##### Entrada
- `minutes: MeetingMinutes`, ata da reunião
- `dto: MinutesRequestDTO`, Texto da ata (assuntos, decisões e observações), com os limites de tamanho

##### Retorno
- `void`: sem valor de retorno.

#### view
Monta a ata visível ao solicitante com participantes, respostas e permissão de responder. Visibilidade: privado.

##### Entrada
- `meeting: Meeting`, reunião
- `viewer: User`, usuário que consulta os dados

##### Retorno
- `MinutesResponseDTO`: Representação da ata e das presenças para o observador; sem ata cadastrada, devolve o DTO com meetingId e listas de presença, não null. Rascunho e respostas individuais seguem a visibilidade do DTO.

#### presentPeople
Obtém as contas dos convidados com entrada registrada na reunião. Visibilidade: privado.

##### Entrada
- `meeting: Meeting`, reunião

##### Retorno
- `List<User>`: Lista de usuários que registraram entrada na reunião, ordenada pelo nome no resultado da consulta; pode ser vazia.

#### get
Confere o acesso à reunião e devolve a ata conforme a visibilidade do solicitante. Visibilidade: público.

##### Entrada
- `meetingId: Long`, identificador da reunião
- `email: String`, endereço de e-mail da conta

##### Retorno
- `MinutesResponseDTO`: Representação da ata para o usuário autorizado, incluindo a ausência de ata como DTO com dados de presença.

#### saveDraft
Permite ao presidente salvar uma ata ainda em rascunho após o término da reunião; rejeita os três textos vazios. Visibilidade: público.

##### Entrada
- `meetingId: Long`, identificador da reunião
- `email: String`, endereço de e-mail da conta
- `dto: MinutesRequestDTO`, Texto da ata (assuntos, decisões e observações), com os limites de tamanho

##### Retorno
- `MinutesResponseDTO`: Representação do rascunho salvo, vista pelo presidente.

#### submit
Envia ou reenvia a ata para aprovação após validar os textos e os presentes; limpa respostas anteriores, registra auditoria e avisa por e-mail. Visibilidade: público.

##### Entrada
- `meetingId: Long`, identificador da reunião
- `email: String`, endereço de e-mail da conta
- `dto: MinutesRequestDTO`, Texto da ata (assuntos, decisões e observações), com os limites de tamanho

##### Retorno
- `MinutesResponseDTO`: Representação da ata enviada ou reenviada em IN_APPROVAL, com a nova rodada de respostas.

#### answer
Registra uma única aprovação ou reprovação de um presente, exigindo motivo na reprovação e ata ainda em aprovação. Visibilidade: público.

##### Entrada
- `meetingId: Long`, identificador da reunião
- `email: String`, endereço de e-mail da conta
- `dto: MinutesAnswerDTO`, Resposta à ata: aprova ou reprova, com motivo de até 300 caracteres

##### Retorno
- `MinutesResponseDTO`: Representação da ata para o participante após salvar sua aprovação ou reprovação.

#### close
Encerra a aprovação pelo presidente; aprova quando as aprovações superam as reprovações recebidas, sem contar respostas pendentes, e envia o resultado por e-mail. Visibilidade: público.

##### Entrada
- `meetingId: Long`, identificador da reunião
- `email: String`, endereço de e-mail da conta

##### Retorno
- `MinutesResponseDTO`: Representação da ata após encerrar a rodada, com situação APPROVED ou REJECTED e data de encerramento.

#### resultText
Monta o resumo das quantidades de aprovações, reprovações e respostas pendentes. Visibilidade: pacote, estático.

##### Entrada
- `approvals: long`, quantidade de aprovações da ata
- `rejections: long`, quantidade de reprovações da ata
- `pending: long`, quantidade de participantes aptos que ainda não responderam à ata

##### Retorno
- `String`: Frase em português com as quantidades de aprovações, reprovações e pessoas sem resposta, com singular/plural ajustado.

## MeetingPollService
Regras da votação: abertura só pelo presidente com a reunião em andamento, um voto sem troca por pessoa com entrada registrada, encerramento pelo presidente e montagem da lista conforme o perfil.

Camada: API (service). Arquivo: `service/MeetingPollService.java`.

### Atributos

|Nome|Tipo|Descrição|
|--|--|--|
|`pollRepo`|`MeetingPollRepository`|Dependência `MeetingPollRepository`: Acesso à tabela meeting_polls, inclusive o bloqueio de escrita da votação que serializa os votos e o encerramento|
|`voteRepo`|`PollVoteRepository`|Dependência `PollVoteRepository`: Acesso à tabela poll_votes: votos das votações da reunião e conferência do voto já registrado|
|`participantRepo`|`MeetingParticipantRepository`|Dependência `MeetingParticipantRepository`: Acesso à tabela meeting_participants, inclusive o bloqueio de escrita do participante e a contagem de convites sem resposta|
|`access`|`MeetingAccess`|Serviço compartilhado de acesso, autorização e representação de reuniões.|

### Métodos

#### view
Monta as votações com visibilidade da contagem, resultado nominal e permissão de voto adequada ao solicitante. Visibilidade: privado.

##### Entrada
- `meeting: Meeting`, reunião
- `viewer: User`, usuário que consulta os dados
- `now: LocalDateTime`, instante de referência usado no cálculo

##### Retorno
- `List<PollResponseDTO>`: Lista das votações da reunião por abertura crescente, com voto do observador, elegibilidade e resultados conforme sua permissão; vazia se não houver votações.

#### list
Confere o acesso à reunião e lista suas votações na ordem de abertura. Visibilidade: público.

##### Entrada
- `meetingId: Long`, identificador da reunião
- `email: String`, endereço de e-mail da conta

##### Retorno
- `List<PollResponseDTO>`: Lista das votações da reunião adaptadas ao usuário autorizado, incluindo situação de encerramento calculada no momento da consulta.

#### open
Abre uma votação pelo presidente durante a reunião, validando pergunta e horários, e registra auditoria. Visibilidade: público.

##### Entrada
- `meetingId: Long`, identificador da reunião
- `email: String`, endereço de e-mail da conta
- `dto: PollRequestDTO`, Pergunta (até 150 caracteres) e descrição opcional (até 500) de uma nova votação, com as validações

##### Retorno
- `List<PollResponseDTO>`: Lista atualizada de todas as votações da reunião, incluindo a votação recém-criada.

#### vote
Registra um único voto de um participante com entrada registrada enquanto a votação está aberta; conserva a justificativa opcional somente na abstenção. Visibilidade: público.

##### Entrada
- `meetingId: Long`, identificador da reunião
- `pollId: Long`, identificador da votação
- `email: String`, endereço de e-mail da conta
- `dto: PollVoteDTO`, Escolha do voto e justificativa opcional (até 280 caracteres), com as validações

##### Retorno
- `List<PollResponseDTO>`: Lista atualizada de todas as votações da reunião, com o voto recém-registrado do usuário.

#### close
Encerra a votação pelo presidente e registra quem a encerrou e o resultado. Visibilidade: público.

##### Entrada
- `meetingId: Long`, identificador da reunião
- `pollId: Long`, identificador da votação
- `email: String`, endereço de e-mail da conta

##### Retorno
- `List<PollResponseDTO>`: Lista atualizada de todas as votações da reunião, incluindo o resultado da votação encerrada pelo presidente.

## AttendanceReportService
Regras do relatório: só reuniões com entrada registrada, período pelo dia de início (datas incluídas), filtro de comissão, tempo de saída menos entrada e recusa da data final antes da inicial.

Camada: API (service). Arquivo: `service/AttendanceReportService.java`.

### Atributos

|Nome|Tipo|Descrição|
|--|--|--|
|`participantRepo`|`MeetingParticipantRepository`|Dependência `MeetingParticipantRepository`: Acesso à tabela meeting_participants, inclusive o bloqueio de escrita do participante e a contagem de convites sem resposta|
|`access`|`MeetingAccess`|Serviço compartilhado de acesso, autorização e representação de reuniões.|

### Métodos

#### report
Seleciona participações do usuário com entrada registrada, aplica período e comissão e calcula durações e totais. Visibilidade: público.

##### Entrada
- `email: String`, endereço de e-mail da conta
- `from: LocalDate`, início do intervalo consultado
- `to: LocalDate`, fim do intervalo consultado
- `committeeId: Long`, identificador da comissão

##### Retorno
- `AttendanceReportDTO`: Relatório do próprio usuário com linhas de reuniões em que registrou entrada, filtros de período/comissão, totais e opções de comissão. Minutos e saída ficam null na linha sem saída registrada; as linhas podem estar vazias.

## MeetingMinutesRepository
Acesso à tabela meeting_minutes, inclusive o bloqueio de escrita da ata (findForUpdate) e a leitura das atas de várias reuniões.

Camada: API (repository). Arquivo: `repository/MeetingMinutesRepository.java`.

### Métodos

#### findByMeetingId
Consulta registros de `MeetingMinutes`, filtrando por identificador da reunião. Visibilidade: público.

##### Entrada
- `meetingId: Long`, identificador da reunião

##### Retorno
- `Optional<MeetingMinutes>`: Optional contendo a ata da reunião recebida; vazio quando não há correspondência.

#### findByMeetingIdIn
Consulta registros de `MeetingMinutes`, filtrando por identificador da reunião. Visibilidade: público.

##### Entrada
- `meetingIds: Collection<Long>`, identificadores das reuniões consultadas

##### Retorno
- `List<MeetingMinutes>`: Lista de atas das reuniões cujos ids foram recebidos; vazia quando não há correspondências.

#### findForUpdate
Consulta o registro pelos identificadores informados e mantém bloqueio de escrita durante a transação. Visibilidade: público.

##### Entrada
- `meetingId: Long`, identificador da reunião

##### Retorno
- `Optional<MeetingMinutes>`: Optional contendo a ata da reunião, bloqueada para escrita; vazio quando não há correspondência.

## MinutesResponseRepository
Acesso à tabela minutes_responses: respostas da rodada, respostas do usuário, conferência de resposta repetida e exclusão das respostas no reenvio.

Camada: API (repository). Arquivo: `repository/MinutesResponseRepository.java`.

### Métodos

#### findByMinutesIdOrderByRespondedAtAsc
Consulta registros de `MinutesResponse`, filtrando por identificador da ata; ordena por instante em que a resposta foi registrada em ordem crescente. Visibilidade: público.

##### Entrada
- `minutesId: Long`, identificador da ata

##### Retorno
- `List<MinutesResponse>`: Lista de respostas à ata, por instante de resposta crescente; vazia quando não há correspondências.

#### findByMinutesIdInAndUserId
Consulta registros de `MinutesResponse`, filtrando por identificador da ata, identificador da conta de usuário. Visibilidade: público.

##### Entrada
- `minutesIds: Collection<Long>`, identificadores das atas
- `userId: Long`, identificador da conta de usuário

##### Retorno
- `List<MinutesResponse>`: Lista de respostas da pessoa às atas recebidas; vazia quando não há correspondências.

#### existsByMinutesIdAndUserId
Verifica a existência de registros de `MinutesResponse`, filtrando por identificador da ata, identificador da conta de usuário. Visibilidade: público.

##### Entrada
- `minutesId: Long`, identificador da ata
- `userId: Long`, identificador da conta de usuário

##### Retorno
- `boolean`: True quando existe resposta da pessoa à ata recebida; false caso contrário.

#### deleteByMinutesId
Remove registros de `MinutesResponse`, filtrando por identificador da ata. Visibilidade: público.

##### Entrada
- `minutesId: Long`, identificador da ata

##### Retorno
- `void`: sem valor de retorno.

## MeetingPollRepository
Acesso à tabela meeting_polls, inclusive o bloqueio de escrita da votação que serializa os votos e o encerramento.

Camada: API (repository). Arquivo: `repository/MeetingPollRepository.java`.

### Métodos

#### findByMeetingIdOrderByOpenedAtAsc
Consulta registros de `MeetingPoll`, filtrando por identificador da reunião; ordena por instante de abertura da votação em ordem crescente. Visibilidade: público.

##### Entrada
- `meetingId: Long`, identificador da reunião

##### Retorno
- `List<MeetingPoll>`: Lista de votações da reunião por abertura crescente; vazia quando não há correspondências.

#### findForUpdate
Consulta o registro pelos identificadores informados e mantém bloqueio de escrita durante a transação. Visibilidade: público.

##### Entrada
- `meetingId: Long`, identificador da reunião
- `pollId: Long`, identificador da votação

##### Retorno
- `Optional<MeetingPoll>`: Optional contendo a votação cujos ids de votação e reunião correspondem aos parâmetros, bloqueada para escrita; vazio quando não há correspondência.

## PollVoteRepository
Acesso à tabela poll_votes: votos das votações da reunião e conferência do voto já registrado.

Camada: API (repository). Arquivo: `repository/PollVoteRepository.java`.

### Métodos

#### findByPollIdInOrderByVotedAtAsc
Consulta registros de `PollVote`, filtrando por identificador da votação; ordena por instante do voto em ordem crescente. Visibilidade: público.

##### Entrada
- `pollIds: Collection<Long>`, identificadores das votações

##### Retorno
- `List<PollVote>`: Lista de votos das votações recebidas, por instante de voto crescente; vazia quando não há correspondências.

#### existsByPollIdAndUserId
Verifica a existência de registros de `PollVote`, filtrando por identificador da votação, identificador da conta de usuário. Visibilidade: público.

##### Entrada
- `pollId: Long`, identificador da votação
- `userId: Long`, identificador da conta de usuário

##### Retorno
- `boolean`: True quando existe voto da pessoa na votação recebida; false caso contrário.

## MeetingMinutes
Ata de uma reunião (uma por reunião), com assuntos, decisões, observações, situação (MinutesStatus: DRAFT, IN_APPROVAL, APPROVED ou REJECTED), autor e datas de alteração, envio e encerramento.

Camada: API (model). Arquivo: `model/MeetingMinutes.java`.

### Atributos

|Nome|Tipo|Descrição|
|--|--|--|
|`id`|`Long`|Identificador único, gerado automaticamente.|
|`meeting`|`Meeting`|Reunião da ata; cada reunião tem no máximo uma ata.|
|`topics`|`String`|Assuntos tratados, de até 4000 caracteres; obrigatório para enviar, opcional no rascunho.|
|`decisions`|`String`|Decisões tomadas, de até 4000 caracteres; obrigatório para enviar, opcional no rascunho.|
|`notes`|`String`|Observações opcionais, de até 2000 caracteres.|
|`status`|`MinutesStatus`|Situação da ata: DRAFT, IN_APPROVAL, APPROVED ou REJECTED.|
|`writtenBy`|`User`|Presidente que escreveu ou enviou a ata por último; não responde à própria ata.|
|`updatedAt`|`LocalDateTime`|Data e hora da última gravação do texto (rascunho ou envio).|
|`submittedAt`|`LocalDateTime`|Data e hora do último envio para aprovação; nulo enquanto a ata é só rascunho.|
|`closedAt`|`LocalDateTime`|Data e hora em que o presidente encerrou a aprovação; nulo enquanto a ata está em rascunho ou em aprovação.|

### Tipo interno `MeetingMinutes.MinutesStatus`

|Nome|Tipo|Descrição|
|--|--|--|
|`DRAFT`|`MinutesStatus`|Ata em rascunho, editável pelo presidente.|
|`IN_APPROVAL`|`MinutesStatus`|Ata enviada para decisão dos participantes aptos.|
|`APPROVED`|`MinutesStatus`|Ata encerrada com mais aprovações que reprovações recebidas.|
|`REJECTED`|`MinutesStatus`|Ata encerrada sem superar o número de reprovações recebidas.|

## MinutesResponse
Resposta de uma pessoa presente à ata na rodada atual: aprovação, ou reprovação com motivo, e a data.

Camada: API (model). Arquivo: `model/MinutesResponse.java`.

### Atributos

|Nome|Tipo|Descrição|
|--|--|--|
|`id`|`Long`|Identificador único, gerado automaticamente.|
|`minutes`|`MeetingMinutes`|Ata respondida.|
|`user`|`User`|Pessoa presente que respondeu.|
|`approved`|`boolean`|Decisão do participante: true aprova a ata e false reprova.|
|`reason`|`String`|Motivo da reprovação, de até 300 caracteres; obrigatório ao reprovar e nulo ao aprovar.|
|`respondedAt`|`LocalDateTime`|Data e hora da resposta.|

### Métodos

#### isApproved
Retorna o indicador `approved`: decisão do participante: true aprova a ata e false reprova. Visibilidade: público.

##### Entrada
- Nenhuma.

##### Retorno
- `boolean`: Decisão do participante: true aprova a ata e false reprova.

## MeetingPoll
Votação aberta pelo presidente numa reunião, com pergunta, descrição e encerramento; fecha pelo presidente ou no fim da reunião, sem tarefa agendada (closingTime e isClosedAt).

Camada: API (model). Arquivo: `model/MeetingPoll.java`.

### Atributos

|Nome|Tipo|Descrição|
|--|--|--|
|`id`|`Long`|Identificador único, gerado automaticamente.|
|`meeting`|`Meeting`|Reunião em que a votação foi aberta.|
|`question`|`String`|Pergunta da votação, de até 150 caracteres.|
|`description`|`String`|Descrição opcional, de até 500 caracteres.|
|`openedBy`|`User`|Presidente que abriu a votação.|
|`openedAt`|`LocalDateTime`|Data e hora da abertura, com a reunião em andamento.|
|`closedAt`|`LocalDateTime`|Data e hora em que o presidente encerrou a votação; nulo quando ela está aberta ou fechou sozinha no término da reunião.|
|`closedBy`|`User`|Presidente que encerrou a votação; nulo quando ela está aberta ou fechou sozinha no término da reunião.|

### Métodos

#### closingTime
Obtém o encerramento efetivo da votação, incluindo o término da reunião. Visibilidade: público.

##### Entrada
- Nenhuma.

##### Retorno
- `LocalDateTime`: Horário do encerramento manual; na ausência, o cancelamento anterior ao fim da reunião ou o horário final da reunião.

#### isClosedAt
Confere se a votação está encerrada no instante informado. Visibilidade: público.

##### Entrada
- `now: LocalDateTime`, instante de referência usado no cálculo

##### Retorno
- `boolean`: True se houve encerramento manual ou se a reunião está ENDED/CANCELED no instante recebido; false caso contrário.

## PollVote
Voto nominal (Sim, Não ou Abstenção) de uma pessoa presente, com a justificativa opcional da abstenção; um por pessoa e votação.

Camada: API (model). Arquivo: `model/PollVote.java`.

### Atributos

|Nome|Tipo|Descrição|
|--|--|--|
|`id`|`Long`|Identificador único, gerado automaticamente.|
|`poll`|`MeetingPoll`|Votação do voto.|
|`user`|`User`|Pessoa presente que votou.|
|`choice`|`VoteChoice`|Voto registrado: YES, NO ou ABSTAIN.|
|`justification`|`String`|Justificativa opcional, de até 280 caracteres; só é gravada na abstenção.|
|`votedAt`|`LocalDateTime`|Data e hora do voto.|

### Tipo interno `PollVote.VoteChoice`

|Nome|Tipo|Descrição|
|--|--|--|
|`YES`|`VoteChoice`|Voto favorável à pergunta.|
|`NO`|`VoteChoice`|Voto contrário à pergunta.|
|`ABSTAIN`|`VoteChoice`|Abstenção, com justificativa opcional.|

## MinutesRequestDTO
Texto da ata (assuntos, decisões e observações), com os limites de tamanho.

Camada: API (dto). Arquivo: `dto/MinutesRequestDTO.java`.

### Atributos

|Nome|Tipo|Descrição|
|--|--|--|
|`topics`|`String`|Assuntos tratados na ata.|
|`decisions`|`String`|Decisões registradas na ata.|
|`notes`|`String`|Observações adicionais da ata.|

## MinutesAnswerDTO
Resposta à ata: aprova ou reprova, com motivo de até 300 caracteres.

Camada: API (dto). Arquivo: `dto/MinutesAnswerDTO.java`.

### Atributos

|Nome|Tipo|Descrição|
|--|--|--|
|`approved`|`Boolean`|Decisão informada sobre a ata: true aprova e false reprova.|
|`reason`|`String`|Justificativa da decisão.|

## MinutesResponseDTO
Ata como o aplicativo a exibe: situação, texto (o rascunho só para o presidente), presentes e ausentes, contagem, resposta do usuário e, para o presidente, a resposta de cada pessoa.

Camada: API (dto). Arquivo: `dto/MinutesResponseDTO.java`.

### Atributos

|Nome|Tipo|Descrição|
|--|--|--|
|`meetingId`|`Long`|Identificador da reunião.|
|`status`|`MinutesStatus`|Situação do registro.|
|`topics`|`String`|Assuntos tratados na ata.|
|`decisions`|`String`|Decisões registradas na ata.|
|`notes`|`String`|Observações adicionais da ata.|
|`writtenByName`|`String`|Nome de conta que redigiu a ata.|
|`updatedAt`|`LocalDateTime`|Instante da última alteração.|
|`submittedAt`|`LocalDateTime`|Instante de envio da ata para aprovação.|
|`closedAt`|`LocalDateTime`|Instante de encerramento.|
|`present`|`List<Person>`|Participantes com entrada registrada.|
|`absent`|`List<Person>`|Participantes sem entrada registrada.|
|`totalApproved`|`int`|Quantidade de respostas favoráveis à aprovação da ata.|
|`totalRejected`|`int`|Quantidade de respostas contrárias à aprovação da ata.|
|`totalPending`|`int`|Quantidade de participantes aptos a responder à ata que ainda não enviaram sua decisão.|
|`viewerPresent`|`boolean`|Indicação de entrada registrada por quem consulta a ata.|
|`canAnswer`|`boolean`|Permissão atual para responder à ata.|
|`myAnswer`|`Answer`|Resposta do usuário atual à ata.|
|`answers`|`List<Answer>`|Respostas de aprovação ou reprovação da ata.|

### Métodos

#### from
Monta o objeto de resposta a partir dos dados recebidos. Visibilidade: público, estático.

##### Entrada
- `meetingId: Long`, Identificador da reunião
- `minutes: MeetingMinutes`, ata da reunião
- `participants: List<MeetingParticipant>`, participantes da reunião
- `responses: List<MinutesResponse>`, respostas registradas para a ata
- `viewerId: Long`, identificador de quem consulta
- `president: boolean`, indica se o destinatário é o presidente

##### Retorno
- `MinutesResponseDTO`: Novo DTO com presentes/ausentes e permissões do observador. Sem ata, mantém os dados de presença e situação null; rascunho só revela texto ao presidente. Após envio, inclui totais e a resposta do observador; a lista individual de respostas é preenchida somente para o presidente.

#### isViewerPresent
Retorna o indicador `viewerPresent`: indicação de entrada registrada por quem consulta a ata. Visibilidade: público.

##### Entrada
- Nenhuma.

##### Retorno
- `boolean`: Indicação de entrada registrada por quem consulta a ata.

#### isCanAnswer
Retorna o indicador `canAnswer`: permissão atual para responder à ata. Visibilidade: público.

##### Entrada
- Nenhuma.

##### Retorno
- `boolean`: Permissão atual para responder à ata.

### Tipo interno `MinutesResponseDTO.Person`

|Nome|Tipo|Descrição|
|--|--|--|
|`userId`|`Long`|Identificador da conta de usuário.|
|`userName`|`String`|Nome do usuário.|

### Tipo interno `MinutesResponseDTO.Answer`

|Nome|Tipo|Descrição|
|--|--|--|
|`userId`|`Long`|Identificador da conta de usuário.|
|`userName`|`String`|Nome do usuário.|
|`approved`|`Boolean`|True para aprovação, false para reprovação e null quando a pessoa ainda não respondeu à ata.|
|`reason`|`String`|Justificativa da decisão.|
|`respondedAt`|`LocalDateTime`|Instante em que a resposta foi registrada.|

## PollRequestDTO
Pergunta (até 150 caracteres) e descrição opcional (até 500) de uma nova votação, com as validações.

Camada: API (dto). Arquivo: `dto/PollRequestDTO.java`.

### Atributos

|Nome|Tipo|Descrição|
|--|--|--|
|`question`|`String`|Pergunta submetida à votação.|
|`description`|`String`|Descrição textual.|

## PollVoteDTO
Escolha do voto e justificativa opcional (até 280 caracteres), com as validações.

Camada: API (dto). Arquivo: `dto/PollVoteDTO.java`.

### Atributos

|Nome|Tipo|Descrição|
|--|--|--|
|`choice`|`VoteChoice`|Escolha do voto: sim, não ou abstenção.|
|`justification`|`String`|Justificativa opcional da abstenção, desconsiderada nos votos sim e não.|

## PollResponseDTO
Votação como o aplicativo a exibe: situação, contagem e votos conforme o perfil, quem não votou e o resultado calculado (PollResult); declara os tipos internos Vote e Person.

Camada: API (dto). Arquivo: `dto/PollResponseDTO.java`.

### Atributos

|Nome|Tipo|Descrição|
|--|--|--|
|`id`|`Long`|Identificador do registro.|
|`question`|`String`|Pergunta submetida à votação.|
|`description`|`String`|Descrição textual.|
|`openedByName`|`String`|Nome de conta que abriu a votação.|
|`openedAt`|`LocalDateTime`|Instante de abertura da votação.|
|`closed`|`boolean`|Indicação de votação encerrada.|
|`closedAt`|`LocalDateTime`|Instante de encerramento.|
|`closedByName`|`String`|Nome de conta que encerrou a votação.|
|`closedAutomatically`|`boolean`|Indicação de encerramento pelo término da reunião.|
|`eligible`|`int`|Quantidade de presentes habilitados a votar.|
|`totalVotes`|`int`|Quantidade total de votos registrados.|
|`canVote`|`boolean`|Permissão atual para votar.|
|`myVote`|`Vote`|Voto do usuário atual.|
|`result`|`PollResult`|Resultado calculado.|
|`yes`|`Integer`|Quantidade de votos Sim.|
|`no`|`Integer`|Quantidade de votos Não.|
|`abstain`|`Integer`|Quantidade de abstenções.|
|`votes`|`List<Vote>`|Votos registrados.|
|`notVoted`|`List<Person>`|Presentes que ainda não votaram.|

### Métodos

#### from
Monta o objeto de resposta a partir dos dados recebidos. Visibilidade: público, estático.

##### Entrada
- `poll: MeetingPoll`, votação da reunião
- `participants: List<MeetingParticipant>`, participantes da reunião
- `pollVotes: List<PollVote>`, votos registrados na votação
- `viewerId: Long`, identificador de quem consulta
- `president: boolean`, indica se o destinatário é o presidente
- `now: LocalDateTime`, instante de referência usado no cálculo

##### Retorno
- `PollResponseDTO`: Novo DTO com pergunta, abertura/encerramento, elegibilidade, total de votos e voto do observador. Contagens por opção e votos individuais são preenchidos para o presidente ou após encerrar; o resultado só é definido após encerrar, como APPROVED, REJECTED, TIE ou NO_VOTES.

#### isClosed
Retorna o indicador `closed`: indicação de votação encerrada. Visibilidade: público.

##### Entrada
- Nenhuma.

##### Retorno
- `boolean`: Indicação de votação encerrada.

#### isClosedAutomatically
Retorna o indicador `closedAutomatically`: indicação de encerramento pelo término da reunião. Visibilidade: público.

##### Entrada
- Nenhuma.

##### Retorno
- `boolean`: Indicação de encerramento pelo término da reunião.

#### isCanVote
Retorna o indicador `canVote`: permissão atual para votar. Visibilidade: público.

##### Entrada
- Nenhuma.

##### Retorno
- `boolean`: Permissão atual para votar.

### Tipo interno `PollResponseDTO.PollResult`

|Nome|Tipo|Descrição|
|--|--|--|
|`APPROVED`|`PollResult`|Mais votos sim que não.|
|`REJECTED`|`PollResult`|Mais votos não que sim.|
|`TIE`|`PollResult`|Mesma quantidade de votos sim e não, havendo votos contabilizados.|
|`NO_VOTES`|`PollResult`|Nenhum voto registrado na votação.|

### Tipo interno `PollResponseDTO.Vote`

|Nome|Tipo|Descrição|
|--|--|--|
|`userId`|`Long`|Identificador da conta de usuário.|
|`userName`|`String`|Nome do usuário.|
|`choice`|`VoteChoice`|Escolha do voto: sim, não ou abstenção.|
|`justification`|`String`|Justificativa opcional da abstenção, desconsiderada nos votos sim e não.|
|`votedAt`|`LocalDateTime`|Instante do voto.|

### Tipo interno `PollResponseDTO.Person`

|Nome|Tipo|Descrição|
|--|--|--|
|`userId`|`Long`|Identificador da conta de usuário.|
|`userName`|`String`|Nome do usuário.|

## AttendanceReportDTO
Resposta do relatório: filtros recebidos, totais calculados (reuniões, minutos só das reuniões com saída, comissões e aviso de saída não registrada), reuniões e opções de comissão.

Camada: API (dto). Arquivo: `dto/AttendanceReportDTO.java`.

### Atributos

|Nome|Tipo|Descrição|
|--|--|--|
|`from`|`LocalDate`|Início do intervalo consultado.|
|`to`|`LocalDate`|Fim do intervalo consultado.|
|`committeeId`|`Long`|Identificador da comissão.|
|`totalMeetings`|`int`|Quantidade total de reuniões consultadas.|
|`totalMinutes`|`long`|Soma das durações de participação em minutos.|
|`totalCommittees`|`int`|Quantidade total de comissões consultadas.|
|`missingExit`|`boolean`|Indicação de participação sem saída registrada.|
|`rows`|`List<Row>`|Linhas da lista ou do relatório.|
|`committees`|`List<CommitteeOption>`|Comissões consultadas.|

### Métodos

#### isMissingExit
Retorna o indicador `missingExit`: indicação de participação sem saída registrada. Visibilidade: público.

##### Entrada
- Nenhuma.

##### Retorno
- `boolean`: Indicação de participação sem saída registrada.

### Tipo interno `AttendanceReportDTO.Row`

|Nome|Tipo|Descrição|
|--|--|--|
|`meetingId`|`Long`|Identificador da reunião.|
|`title`|`String`|Título apresentado.|
|`committeeId`|`Long`|Identificador da comissão.|
|`committeeName`|`String`|Nome da comissão.|
|`startsAt`|`LocalDateTime`|Data e hora local de início da reunião.|
|`enteredAt`|`LocalDateTime`|Instante da entrada registrada na reunião.|
|`leftAt`|`LocalDateTime`|Instante da saída registrada da reunião.|
|`durationMinutes`|`Long`|Duração em minutos.|

### Tipo interno `AttendanceReportDTO.CommitteeOption`

|Nome|Tipo|Descrição|
|--|--|--|
|`committeeId`|`Long`|Identificador da comissão.|
|`committeeName`|`String`|Nome da comissão.|

## SettingsScreen
Aba "Ajustes" do usuário com perfil USER, aberta num menu com as páginas Perfil (dados pessoais, tema e a folha de duas etapas da troca de e-mail), Segurança (troca de senha e biometria), Meu Relatório de Reuniões e Ajuda, e com o grupo Status de Presença (Presente, Ausente e Ocupado, salvos no toque)..

Camada: Aplicativo (tela). Arquivo: `screens/SettingsScreen.tsx`.

### Atributos

|Nome|Tipo|Descrição|
|--|--|--|
|`section`|`SettingsSection`|Seção de Ajustes atualmente aberta.|
|`sectionRef`|`React.RefObject<SettingsSection>`|Referência persistente entre renderizações para seção de Ajustes atualmente aberta.|
|`helpTopic`|`string \| null`|Tópico aberto na Ajuda.|
|`helpQuery`|`string`|Texto da pesquisa na Ajuda.|
|`helpProfile`|`HelpProfile \| null`|Perfil expandido na Ajuda.|
|`email`|`string`|Endereço de e-mail da conta.|
|`savedThemeRef`|`React.RefObject<ThemeType>`|Tema salvo que deve ser restaurado ao cancelar a prévia.|
|`loadedSession`|`React.RefObject<{ token: string; userId: number \| null \| undefined; } \| null>`|Sessão à qual pertence o perfil carregado.|
|`showCurrentPassword`|`boolean`|Indicação de senha atual visível.|
|`showNewPassword`|`boolean`|Indicação de nova senha visível.|
|`showConfirmPassword`|`boolean`|Indicação de confirmação de senha visível.|
|`loadingProfile`|`boolean`|Indicação de carregamento de perfil de público do manual.|
|`loadError`|`string`|Mensagem da falha de carregamento.|
|`profileError`|`string`|Mensagem de falha de perfil de público do manual.|
|`preferencesError`|`string`|Mensagem de falha ao salvar preferências.|
|`passwordError`|`string`|Mensagem de falha de senha informada.|
|`emailRequestError`|`string`|Mensagem de falha na troca de e-mail.|
|`savingSection`|`"status" \| SettingsSection \| null`|Seção de Ajustes cujo envio está em andamento.|
|`changingPassword`|`boolean`|Indicação de troca de senha em andamento.|
|`profileRequestPending`|`React.RefObject<boolean>`|Indicação de envio do perfil em andamento.|
|`passwordRequestPending`|`React.RefObject<boolean>`|Indicação de envio da senha em andamento.|
|`profileReadVersion`|`React.RefObject<number>`|Versão da leitura do perfil para ignorar respostas antigas.|
|`themePreviewTimer`|`React.RefObject<number \| null>`|Temporizador que agrupa mudanças rápidas da prévia do tema.|
|`pendingTheme`|`React.RefObject<ThemeType \| null>`|Tema cuja prévia ainda aguarda aplicação.|
|`emailModalVisible`|`boolean`|Indicação de folha de troca de e-mail aberta.|
|`emailStep`|`2 \| 1`|Etapa visível da troca de e-mail.|
|`currentCodeError`|`string`|Mensagem de falha de código enviado ao e-mail atual na primeira etapa da troca.|
|`newEmailCodeError`|`string`|Mensagem de falha de código enviado ao novo endereço na segunda etapa da troca.|
|`loadingModal`|`boolean`|Indicação de carregamento de janela modal aberta.|
|`changeCooldown`|`number`|Segundos até permitir novo código da troca de e-mail.|
|`emailFlowStep`|`React.RefObject<0 \| 2 \| 1>`|Etapa ativa da troca de e-mail usada para validar respostas.|
|`emailRequestPending`|`React.RefObject<boolean>`|Indicação de requisição da troca de e-mail em andamento.|
|`currentCodeAttempt`|`React.RefObject<string \| null>`|Controle da tentativa de código enviado ao e-mail atual na primeira etapa da troca.|
|`newEmailCodeAttempt`|`React.RefObject<string \| null>`|Controle da tentativa de código enviado ao novo endereço na segunda etapa da troca.|
|`screenActive`|`React.RefObject<boolean>`|Indicação de tela ainda ativa para aplicar resultados.|
|`unsavedRef`|`React.RefObject<{ profile: boolean; }>`|Referência à existência de alterações não salvas.|
|`askUnsavedRef`|`React.RefObject<(proceed: () => void) => boolean>`|Ação que pergunta sobre alterações não salvas.|
|`changeSectionRef`|`React.RefObject<(next: SettingsSection) => void>`|Ação atual que troca a seção de Ajustes.|
|`helpTopicRef`|`React.RefObject<string \| null>`|Referência persistente entre renderizações para tópico aberto na Ajuda.|

### Métodos

#### errorMessage
Extrai a mensagem da falha para exibição ao usuário. Visibilidade: módulo.

##### Entrada
- `error: unknown`, mensagem ou objeto da falha
- `fallback: string`, valor usado quando a entrada não é válida

##### Retorno
- `string`: Mensagem aproveitável do erro recebido, ou o texto alternativo informado quando não há mensagem válida.

#### readResponse
Lê a resposta HTTP e exige a estrutura esperada antes de atualizar o perfil. Visibilidade: módulo.

##### Entrada
- `response: Response`, Resposta HTTP recebida do servidor
- `fallback: string`, valor usado quando a entrada não é válida

##### Retorno
- `Promise<Record<string, unknown>>`: Objeto JSON da resposta bem-sucedida; lança erro quando a resposta HTTP falha ou o corpo não corresponde à estrutura exigida.

#### SettingsScreen
Aba "Ajustes" do usuário com perfil USER, aberta num menu com as páginas Perfil (dados pessoais, tema e a folha de duas etapas da troca de e-mail), Segurança (troca de senha e biometria), Meu Relatório de Reuniões e Ajuda, e com o grupo Status de Presença (Presente, Ausente e Ocupado, salvos no toque). Visibilidade: público.

##### Entrada
- `{ navigation, route }: any`, navegação e parâmetros usados para abrir as seções de Ajustes, Ajuda ou Meu Relatório

##### Retorno
- `React.JSX.Element`: conteúdo renderizado.

#### isCurrentScreen
Confere se a resposta ainda pertence à tela, sessão e seção atuais. Visibilidade: privado.

##### Entrada
- Nenhuma.

##### Retorno
- `boolean`: True quando a resposta ainda pertence à tela, sessão e seção atuais; false caso contrário.

#### cancelThemePreview
Cancela o temporizador e restaura o tema salvo quando a prévia é descartada. Visibilidade: privado.

##### Entrada
- Nenhuma.

##### Retorno
- `void`: sem valor de retorno.

#### previewTheme
Aplica a prévia do tema agrupando toques rápidos antes de renderizar. Visibilidade: privado.

##### Entrada
- `value: ThemeType`, preferência de tema escolhida para pré-visualização no aplicativo

##### Retorno
- `void`: sem valor de retorno.

#### clearPasswords
Limpa senha atual, nova senha, confirmação e suas mensagens. Visibilidade: privado.

##### Entrada
- Nenhuma.

##### Retorno
- `void`: sem valor de retorno.

#### loadProfile
Consulta o perfil e atualiza os campos apenas se a sessão ainda é a mesma. Visibilidade: privado.

##### Entrada
- Nenhuma.

##### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

#### discardSection
Descarta as alterações locais da seção, incluindo foto, tema e senhas quando aplicável. Visibilidade: privado.

##### Entrada
- `target: SettingsSection`, alvo da ação ou elemento que receberá foco

##### Retorno
- `void`: sem valor de retorno.

#### askUnsaved
Pede confirmação para sair quando há alterações ainda não salvas. Visibilidade: privado.

##### Entrada
- `proceed: () => void`, ação executada quando a saída da tela é permitida

##### Retorno
- `boolean`: True quando a saída foi interceptada por gravação ou alterações pendentes; false quando o fluxo pode continuar sem confirmação.

#### changeSection
Troca a seção após conferir o descarte das alterações pendentes. Visibilidade: privado.

##### Entrada
- `next: SettingsSection`, próximo valor ou estado do fluxo

##### Retorno
- `void`: sem valor de retorno.

#### switchSection
Aplica a troca de seção e limpa os estados que não devem persistir. Visibilidade: privado.

##### Entrada
- `next: SettingsSection`, próximo valor ou estado do fluxo

##### Retorno
- `void`: sem valor de retorno.

#### mapFieldErrors
Relaciona os erros de validação da API aos campos do perfil. Visibilidade: privado.

##### Entrada
- `data: Record<string, unknown>`, corpo do erro de validação da API, cujas mensagens serão associadas aos campos de Ajustes
- `target: 'profile' | 'password'`, alvo da ação ou elemento que receberá foco

##### Retorno
- `void`: sem valor de retorno.

#### handleSaveProfile
Valida e envia os dados do perfil, grava a foto pendente e atualiza a sessão. Visibilidade: privado.

##### Entrada
- Nenhuma.

##### Retorno
- `Promise<boolean>`: True quando o perfil e eventual foto em rascunho foram confirmados; false em bloqueio, validação, perda de contexto ou falha, inclusive falha isolada da foto.

#### handleSaveStatus
Salva na hora o status de presença tocado no menu de Ajustes, reenviando o tema salvo sem mudança, e exibe o aviso de confirmação. Visibilidade: privado.

##### Entrada
- `value: PresenceStatus`: status de presença tocado no menu de Ajustes: PRESENT, AWAY ou BUSY.

##### Retorno
- `Promise<void>`: Nenhum valor; ao concluir, o status salvo fica marcado e o aviso foi exibido, ou a mensagem de falha aparece abaixo das opções. Não envia nada se o status tocado já é o atual.

#### endSession
Encerra a sessão atual e retorna à tela de acesso. Visibilidade: privado.

##### Entrada
- Nenhuma.

##### Retorno
- `Promise<number | undefined>`: Geração da sessão após encerrar o acesso e limpar o armazenamento; undefined quando a tela já perdeu o contexto atual.

#### handleChangePassword
Confere a identidade, envia senha atual e nova senha e encerra a sessão após a alteração. Visibilidade: privado.

##### Entrada
- Nenhuma.

##### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

#### handleLogout
Solicita confirmação e encerra a sessão, considerando alterações locais não salvas. Visibilidade: privado.

##### Entrada
- Nenhuma.

##### Retorno
- `void`: sem valor de retorno.

#### openEmailChangeModal
Abre a troca de e-mail e solicita o código enviado ao endereço atual. Visibilidade: privado.

##### Entrada
- Nenhuma.

##### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

#### handleResendCurrentCode
Solicita outro código para a primeira etapa da troca de e-mail. Visibilidade: privado.

##### Entrada
- Nenhuma.

##### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

#### handleAdvanceToStep2
Confere o código atual e o novo e-mail antes de avançar à confirmação do endereço novo. Visibilidade: privado.

##### Entrada
- `enteredCode?: string`, código digitado pelo usuário

##### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

#### tryVerifyCurrentCode
Inicia a validação do código atual quando os dados necessários estão preenchidos. Visibilidade: privado.

##### Entrada
- `enteredCode: string`, código digitado pelo usuário

##### Retorno
- `Promise<void> | undefined`: Sem valor de resultado; a função realiza a ação descrita quando suas condições de execução estão atendidas.

#### handleCurrentCodeChange
Normaliza o código do e-mail atual e limpa a falha anterior. Visibilidade: privado.

##### Entrada
- `text: string`, texto digitado no código enviado ao e-mail atual

##### Retorno
- `Promise<void> | undefined`: Sem valor de resultado; a função realiza a ação descrita quando suas condições de execução estão atendidas.

#### handleResendNewEmailCode
Solicita novo código para confirmar o endereço de e-mail pendente. Visibilidade: privado.

##### Entrada
- Nenhuma.

##### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

#### handleCompleteEmailChange
Confere o código do endereço novo e conclui a troca, atualizando o perfil da sessão. Visibilidade: privado.

##### Entrada
- `enteredCode?: string`, código digitado pelo usuário

##### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

#### handleNewEmailCodeChange
Normaliza o código do endereço novo e prepara sua validação. Visibilidade: privado.

##### Entrada
- `text: string`, texto digitado no código enviado ao novo e-mail

##### Retorno
- `Promise<void> | undefined`: Sem valor de resultado; a função realiza a ação descrita quando suas condições de execução estão atendidas.

#### closeEmailChangeModal
Fecha a folha de troca de e-mail e limpa códigos e mensagens locais. Visibilidade: privado.

##### Entrada
- Nenhuma.

##### Retorno
- `void`: sem valor de retorno.

#### feedback
Renderiza o aviso de sucesso ou falha da seção de Ajustes. Visibilidade: privado.

##### Entrada
- `message: string`, mensagem apresentada ou enviada

##### Retorno
- `React.JSX.Element | null`: Conteúdo visual produzido pela função; null indica que não há conteúdo a mostrar.

#### renderPassword
Renderiza os campos de senha atual, nova senha e confirmação. Visibilidade: privado.

##### Entrada
- `field: keyof PasswordValues`, campo do formulário
- `label: string`, rótulo visível
- `placeholder: string`, texto de orientação do campo vazio

##### Retorno
- `React.JSX.Element`: conteúdo renderizado.

#### toggle
Renderiza o controle de seleção de uma preferência. Visibilidade: privado.

##### Entrada
- Nenhuma.

##### Retorno
- `void`: sem valor de retorno.

#### renderProfile
Renderiza foto, nome, telefone e biografia com seus campos de edição. Visibilidade: privado.

##### Entrada
- Nenhuma.

##### Retorno
- `React.JSX.Element`: conteúdo renderizado.

#### menuItem
Renderiza uma entrada do menu de Ajustes com ícone e descrição. Visibilidade: privado.

##### Entrada
- `target: SettingsSection`, alvo da ação ou elemento que receberá foco
- `icon: React.ComponentProps<typeof Ionicons>['name']`, nome do ícone
- `title: string`, título apresentado
- `subtitle: string`, subtítulo

##### Retorno
- `React.JSX.Element`: conteúdo renderizado.

#### renderMenu
Renderiza o menu de acesso às páginas de Ajustes, relatório e Ajuda. Visibilidade: privado.

##### Entrada
- Nenhuma.

##### Retorno
- `React.JSX.Element`: conteúdo renderizado.

#### renderSecurity
Renderiza troca de senha, troca de e-mail e bloqueio biométrico. Visibilidade: privado.

##### Entrada
- Nenhuma.

##### Retorno
- `React.JSX.Element`: conteúdo renderizado.

## MinutesSection
Cartão "Ata" do detalhe da reunião e páginas "Escrever ata" (ou "Corrigir ata"), "Ata da reunião", "Reprovar ata" e "Aprovação da ata": escrever, salvar rascunho, enviar e reenviar, aprovar, reprovar, acompanhar e encerrar a aprovação.

Camada: Aplicativo (componente). Arquivo: `components/meetings/MinutesSection.tsx`.

### Atributos

|Nome|Tipo|Descrição|
|--|--|--|
|`minutes`|`Minutes \| null`|Ata da reunião.|
|`loadFailed`|`boolean`|Indicação de falha ao carregar os dados.|
|`busy`|`boolean`|Indicação de operação em andamento.|
|`error`|`string`|Mensagem ou objeto da falha.|
|`topics`|`string`|Assuntos tratados na ata.|
|`decisions`|`string`|Decisões registradas na ata.|
|`notes`|`string`|Observações adicionais da ata.|
|`reason`|`string`|Justificativa da decisão.|
|`fieldErrors`|`{ topics?: string; decisions?: string; reason?: string; }`|Mensagens de validação por campo.|
|`filled`|`React.RefObject<boolean>`|Indica que os campos de edição já foram preenchidos com a ata carregada, evitando sobrescrever a digitação ao atualizar a consulta.|
|`busyRef`|`React.RefObject<boolean>`|Referência persistente entre renderizações para indicação de operação em andamento.|

### Métodos

#### minutesTitle
Escolhe o título da página interna da ata. Visibilidade: público.

##### Entrada
- `page: MinutesPage`, Página interna atualmente aberta
- `status: MinutesStatus | null`, situação do registro

##### Retorno
- `string`: Título em português correspondente à página interna da ata selecionada.

#### MinutesSection
Cartão "Ata" do detalhe da reunião e páginas "Escrever ata" (ou "Corrigir ata"), "Ata da reunião", "Reprovar ata" e "Aprovação da ata": escrever, salvar rascunho, enviar e reenviar, aprovar, reprovar, acompanhar e encerrar a aprovação Visibilidade: público.

##### Entrada
- `{ meeting, president, userId, token, page, onPage, onChanged }: Props`, dados e callbacks de entrada de `MinutesSection`, detalhados na ficha do tipo Props desta unidade

##### Retorno
- `React.JSX.Element | null`: Conteúdo visual produzido pela função; null indica que não há conteúdo a mostrar.

#### send
Envia uma operação da ata, valida a resposta e atualiza seu conteúdo e a reunião. Visibilidade: privado.

##### Entrada
- `path: string`, caminho da requisição
- `method: 'POST' | 'PUT'`, método HTTP
- `body: unknown`, corpo enviado na requisição
- `title: string`, título apresentado
- `message: string`, mensagem apresentada ou enviada

##### Retorno
- `Promise<Minutes | null>`: Dados da ata, seu estado de aprovação, respostas dos participantes e totais por decisão; a ausência representa recurso não encontrado ou operação sem resultado.

#### open
Seleciona a página da ata e prepara os textos para leitura ou edição. Visibilidade: privado.

##### Entrada
- `next: MinutesPage`, próximo valor ou estado do fluxo

##### Retorno
- `void`: sem valor de retorno.

#### sectionText
Renderiza uma seção textual da ata, com numeração quando solicitada. Visibilidade: privado.

##### Entrada
- `label: string`, rótulo visível
- `value: string | null`, conteúdo da seção da ata, ou null quando não foi preenchido
- `numbered?: boolean`, indicação de apresentação do texto como itens numerados

##### Retorno
- `React.JSX.Element | null`: Conteúdo visual produzido pela função; null indica que não há conteúdo a mostrar.

#### people
Renderiza a lista de presentes envolvidos na aprovação da ata. Visibilidade: privado.

##### Entrada
- `list: Minutes`, lista de dados que será apresentada

##### Retorno
- `React.JSX.Element`: conteúdo renderizado.

#### answerBadge
Escolhe o selo visual da aprovação, reprovação ou resposta pendente. Visibilidade: privado.

##### Entrada
- `answer: MinutesAnswer`, decisão do participante recebida ou exibida

##### Retorno
- `React.JSX.Element`: conteúdo renderizado.

#### answerRow
Renderiza a resposta da pessoa e seu motivo quando informado. Visibilidade: privado.

##### Entrada
- `answer: MinutesAnswer`, decisão do participante recebida ou exibida

##### Retorno
- `React.JSX.Element`: conteúdo renderizado.

#### validate
Valida assuntos e decisões exigidos para enviar a ata para aprovação. Visibilidade: privado.

##### Entrada
- Nenhuma.

##### Retorno
- `boolean`: True quando assuntos e decisões contêm texto após trim; false quando algum desses campos está vazio.

#### submit
Valida e envia ou reenvia a ata aos presentes para aprovação. Visibilidade: privado.

##### Entrada
- Nenhuma.

##### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

#### saveDraft
Recusa localmente os três campos vazios e envia o rascunho parcial preenchido ao servidor. Visibilidade: privado.

##### Entrada
- Nenhuma.

##### Retorno
- `void`: sem valor de retorno.

#### reject
Confere o motivo da reprovação e confirma o registro dessa decisão. Visibilidade: privado.

##### Entrada
- Nenhuma.

##### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

#### close
Pede confirmação e solicita o encerramento da aprovação da ata pelo presidente. Visibilidade: privado.

##### Entrada
- Nenhuma.

##### Retorno
- `void`: sem valor de retorno.

#### approve
Pede confirmação e registra a aprovação da ata pelo usuário presente. Visibilidade: privado.

##### Entrada
- Nenhuma.

##### Retorno
- `void`: sem valor de retorno.

## MeetingPolls
Cartão "Votações" do detalhe da reunião e páginas "Abrir votação" e "Votação": abrir, votar com confirmação, contagem ao vivo do presidente, encerrar e resultado nominal.

Camada: Aplicativo (componente). Arquivo: `components/meetings/MeetingPolls.tsx`.

### Atributos

|Nome|Tipo|Descrição|
|--|--|--|
|`polls`|`Poll[] \| null`|Votações da reunião.|
|`busy`|`boolean`|Indicação de operação em andamento.|
|`error`|`string`|Mensagem ou objeto da falha.|
|`question`|`string`|Pergunta submetida à votação.|
|`description`|`string`|Descrição textual.|
|`questionError`|`string`|Mensagem de falha de pergunta submetida à votação.|
|`choice`|`VoteChoice \| null`|Escolha do voto: sim, não ou abstenção.|
|`justification`|`string`|Justificativa opcional da abstenção, desconsiderada nos votos sim e não.|
|`busyRef`|`React.RefObject<boolean>`|Referência persistente entre renderizações para indicação de operação em andamento.|

### Métodos

#### pollTitle
Escolhe o título da página interna da votação. Visibilidade: público.

##### Entrada
- `page: PollPage`, Página interna atualmente aberta

##### Retorno
- `string`: Título em português correspondente à página interna da votação selecionada.

#### plural
Escolhe a forma singular ou plural conforme a quantidade. Visibilidade: módulo.

##### Entrada
- `value: number`, quantidade que determina o uso do rótulo singular ou plural
- `one: string`, texto para uma ocorrência
- `many: string`, texto para várias ocorrências

##### Retorno
- `string`: Quantidade seguida do rótulo singular quando vale 1, ou do rótulo plural nos demais casos.

#### MeetingPolls
Cartão "Votações" do detalhe da reunião e páginas "Abrir votação" e "Votação": abrir, votar com confirmação, contagem ao vivo do presidente, encerrar e resultado nominal Visibilidade: público.

##### Entrada
- `{ meeting, president, userId, token, page, onPage, onChanged }: Props`, dados e callbacks de entrada de `MeetingPolls`, detalhados na ficha do tipo Props desta unidade

##### Retorno
- `React.JSX.Element | null`: Conteúdo visual produzido pela função; null indica que não há conteúdo a mostrar.

#### send
Envia a operação de votação e valida a lista retornada, exibindo sucesso ou falha. Visibilidade: privado.

##### Entrada
- `path: string`, caminho da requisição
- `body: unknown`, corpo enviado na requisição
- `title: string`, título apresentado
- `message: string`, mensagem apresentada ou enviada

##### Retorno
- `Promise<Poll[] | null>`: Pergunta da votação, período de resposta, totais e resultado, com o voto do usuário atual; a ausência representa recurso não encontrado ou operação sem resultado.

#### choiceColor
Escolhe a cor associada à opção de voto. Visibilidade: privado.

##### Entrada
- `value: VoteChoice`, opção YES, NO ou ABSTAIN cuja cor será usada no resultado

##### Retorno
- `string`: Cor do tema correspondente a sim, não ou abstenção.

#### resultColor
Escolhe a cor do resultado da votação. Visibilidade: privado.

##### Entrada
- `poll: Poll`, votação da reunião

##### Retorno
- `string`: Cor do tema correspondente ao resultado da votação.

#### openPoll
Valida a pergunta e envia a abertura da votação, retornando à página de acompanhamento após sucesso. Visibilidade: privado.

##### Entrada
- Nenhuma.

##### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

#### bars
Renderiza as barras da contagem de votos quando o usuário pode vê-la. Visibilidade: privado.

##### Entrada
- `label: string`, rótulo visível

##### Retorno
- `React.JSX.Element`: conteúdo renderizado.

#### voteRows
Renderiza os votos nominais disponíveis no resultado da votação. Visibilidade: privado.

##### Entrada
- `label: string`, rótulo visível

##### Retorno
- `React.JSX.Element | null`: Conteúdo visual produzido pela função; null indica que não há conteúdo a mostrar.

#### missing
Renderiza os presentes que ainda não registraram voto. Visibilidade: privado.

##### Entrada
- `label: string`, rótulo visível
- `badge: string`, selo exibido junto à informação

##### Retorno
- `React.JSX.Element | null`: Conteúdo visual produzido pela função; null indica que não há conteúdo a mostrar.

#### vote
Confere a opção e a justificativa da abstenção e pede confirmação antes de registrar o voto. Visibilidade: privado.

##### Entrada
- Nenhuma.

##### Retorno
- `void`: sem valor de retorno.

#### closePoll
Pede confirmação com a contagem atual e solicita o encerramento da votação. Visibilidade: privado.

##### Entrada
- Nenhuma.

##### Retorno
- `void`: sem valor de retorno.

## AttendanceReport
Página "Meu Relatório" de Ajustes: totais, filtros de período e de comissão, período personalizado, reuniões agrupadas por mês e mensagens de vazio e de erro.

Camada: Aplicativo (componente). Arquivo: `components/settings/AttendanceReport.tsx`.

### Atributos

|Nome|Tipo|Descrição|
|--|--|--|
|`period`|`ReportPeriod`|Período selecionado para o relatório.|
|`committeeId`|`number \| null`|Identificador da comissão.|
|`custom`|`{ from: Date; to: Date; } \| null`|Intervalo personalizado ou regra personalizada em edição.|
|`editing`|`{ from: Date; to: Date; } \| null`|Rascunho do intervalo personalizado, com datas inicial e final, enquanto o seletor de período está aberto.|
|`customError`|`string`|Mensagem de validação da seleção personalizada.|
|`report`|`Report \| null`|Relatório individual de participação.|
|`error`|`string`|Mensagem ou objeto da falha.|
|`loading`|`boolean`|Indicação de carregamento em andamento.|
|`reload`|`number`|Contador usado para solicitar nova leitura.|

### Métodos

#### AttendanceReport
Página "Meu Relatório" de Ajustes: totais, filtros de período e de comissão, período personalizado, reuniões agrupadas por mês e mensagens de vazio e de erro Visibilidade: público.

##### Entrada
- `{ token }: { token: string | null }`, token da sessão usado para consultar o relatório individual de presença

##### Retorno
- `React.JSX.Element`: conteúdo renderizado.

#### chip
Renderiza uma opção compacta de período ou comissão para filtrar o relatório. Visibilidade: privado.

##### Entrada
- `label: string`, rótulo visível
- `selected: boolean`, indica se esta opção é a seleção atual do controle
- `onPress: () => void`, Trata o toque no componente

##### Retorno
- `React.JSX.Element`: conteúdo renderizado.

#### tile
Renderiza um total do relatório individual. Visibilidade: privado.

##### Entrada
- `value: string`, total já formatado que será exibido no cartão de resumo do relatório
- `label: string`, rótulo visível

##### Retorno
- `React.JSX.Element`: conteúdo renderizado.

#### apply
Valida as datas personalizadas e aplica o novo período da consulta. Visibilidade: privado.

##### Entrada
- Nenhuma.

##### Retorno
- `void`: sem valor de retorno.

## HelpCenter
Página "Ajuda" de Ajustes: campo de busca, cartões dos cinco perfis com os seus tópicos, resultados da busca e página do tópico com passo a passo, destaque e "Veja também"; só texto, sem imagens.

Camada: Aplicativo (componente). Arquivo: `components/settings/HelpCenter.tsx`.

### Métodos

#### HelpCenter
Página "Ajuda" de Ajustes: campo de busca, cartões dos cinco perfis com os seus tópicos, resultados da busca e página do tópico com passo a passo, destaque e "Veja também"; só texto, sem imagens Visibilidade: público.

##### Entrada
- `{ topicId, onOpenTopic, query, onQuery: setQuery, openProfile, onOpenProfile: setOpenProfile }: Props`, dados e callbacks de entrada de `HelpCenter`, detalhados na ficha do tipo Props desta unidade

##### Retorno
- `React.JSX.Element`: conteúdo renderizado.

#### topicRow
Renderiza um resultado ou entrada de tópico e sua ação de abertura. Visibilidade: privado.

##### Entrada
- `topic: HelpTopic`, tópico do manual
- `showProfile?: boolean`, indicação de mostrar o perfil junto ao resultado da pesquisa

##### Retorno
- `React.JSX.Element`: conteúdo renderizado.

## minutes
Tipos e rótulos da ata, limites dos campos, textos da contagem e do resultado, datas no formato da ata e leitura conferida da resposta da API.

Camada: Aplicativo (utilitário). Arquivo: `utils/minutes.ts`.

### Atributos

|Nome|Tipo|Descrição|
|--|--|--|
|`MINUTES_LABELS`|`Record<MinutesStatus, string>`|Nomes em português dos estados da ata.|
|`MAX_TOPICS`|`4000`|Limite de caracteres dos assuntos e decisões da ata.|
|`MAX_NOTES`|`2000`|Limite de caracteres das observações da ata.|
|`MAX_REASON`|`300`|Limite de caracteres do motivo de reprovação da ata.|

### Métodos

#### formatMoment
Formata o instante da ata para apresentação em português. Visibilidade: público.

##### Entrada
- `value: string | null`, data e hora locais do evento da ata, ou null quando ausentes

##### Retorno
- `string`: Dia e mês por extenso seguidos do horário local; texto vazio quando o instante está ausente.

#### countText
Monta o texto de quantidade de aprovações, reprovações ou pendências da ata. Visibilidade: público.

##### Entrada
- `minutes: Pick<Minutes, 'totalApproved' | 'totalRejected' | 'totalPending'>`, ata da reunião

##### Retorno
- `string`: Frase com quantidades de aprovações, reprovações e respostas pendentes, usando singular ou plural.

#### rejectionText
Monta a explicação da reprovação da ata, incluindo a ausência de maioria de aprovações. Visibilidade: público.

##### Entrada
- `minutes: Pick<Minutes, 'totalApproved' | 'totalRejected'>`, ata da reunião

##### Retorno
- `string`: Explicação da reprovação: ausência de respostas, empate ou maioria contrária entre quem respondeu.

#### record
Confere se o valor recebido é um objeto não nulo e não é uma lista. Visibilidade: módulo.

##### Entrada
- `value: unknown`, valor ainda sem tipo confiável, que será validado ou normalizado segundo o contrato de saída desta função

##### Retorno
- `value is Record<string, unknown>`: True quando o valor é um objeto não nulo e não é vetor; false caso contrário.

#### positive
Confere se o valor recebido é um identificador inteiro positivo. Visibilidade: módulo.

##### Entrada
- `value: unknown`, valor ainda sem tipo confiável, que será validado ou normalizado segundo o contrato de saída desta função

##### Retorno
- `boolean`: True quando o valor é um número inteiro seguro maior que zero; false caso contrário.

#### textOrNull
Confere um campo textual que também pode estar ausente. Visibilidade: módulo.

##### Entrada
- `value: unknown`, valor ainda sem tipo confiável, que será validado ou normalizado segundo o contrato de saída desta função

##### Retorno
- `string | null`: A string recebida, incluindo texto vazio, ou null para valores de outros tipos.

#### count
Confere se o valor é uma contagem numérica válida. Visibilidade: módulo.

##### Entrada
- `value: unknown`, valor ainda sem tipo confiável, que será validado ou normalizado segundo o contrato de saída desta função

##### Retorno
- `number`: O número recebido quando é inteiro seguro não negativo; zero para qualquer outro valor.

#### readPeople
Valida a lista de pessoas presentes usada na aprovação da ata. Visibilidade: módulo.

##### Entrada
- `value: unknown`, lista de presentes ou ausentes da ata recebida da API

##### Retorno
- `MinutesPerson[]`: Lista de identificador e nome das pessoas com dados válidos; lista vazia se a entrada não for um vetor.

#### readAnswer
Valida uma resposta individual à aprovação da ata. Visibilidade: módulo.

##### Entrada
- `value: unknown`, resposta individual de um participante à aprovação da ata

##### Retorno
- `MinutesAnswer | null`: Resposta com identificação da pessoa, decisão, motivo e instante, ou null quando identificador/nome são inválidos.

#### readMinutes
Valida o conteúdo da ata, estado, respostas e permissões devolvidos pela API. Visibilidade: público.

##### Entrada
- `data: unknown`, corpo da resposta com texto, situação, participantes e decisões da ata

##### Retorno
- `Minutes`: Ata com campos normalizados, listas de presentes e ausentes, contadores e permissões de resposta; lança erro se meetingId for inválido.

## polls
Tipos da votação, rótulos Sim, Não e Abstenção, limites dos campos, porcentagens pelo maior resto, textos do resultado e leitura das respostas da API.

Camada: Aplicativo (utilitário). Arquivo: `utils/polls.ts`.

### Atributos

|Nome|Tipo|Descrição|
|--|--|--|
|`CHOICE_LABELS`|`Record<VoteChoice, string>`|Rótulos Sim, Não e Abstenção das opções de voto.|
|`MAX_QUESTION`|`150`|Limite de caracteres da pergunta da votação.|
|`MAX_DESCRIPTION`|`500`|Limite de caracteres da descrição da votação.|
|`MAX_JUSTIFICATION`|`280`|Limite de caracteres da justificativa da abstenção.|

### Métodos

#### percentages
Calcula os percentuais de Sim, Não e Abstenção a partir das quantidades. Visibilidade: público.

##### Entrada
- `counts: number[]`, quantidades de votos de cada opção, na ordem em que os percentuais serão apresentados

##### Retorno
- `number[]`: Percentuais inteiros na ordem recebida, cuja soma é 100 quando há votos; vetor de zeros quando o total é zero.

#### plural
Escolhe a forma singular ou plural conforme a quantidade. Visibilidade: módulo.

##### Entrada
- `value: number`, quantidade que determina o uso do rótulo singular ou plural
- `one: string`, texto para uma ocorrência
- `many: string`, texto para várias ocorrências

##### Retorno
- `string`: Quantidade seguida do rótulo singular quando vale 1, ou do rótulo plural nos demais casos.

#### resultTitle
Escolhe o título do resultado da votação. Visibilidade: público.

##### Entrada
- `poll: Poll`, votação da reunião

##### Retorno
- `string`: Título com placar de aprovação ou rejeição e abstenções, ou Empate/Sem votos conforme o resultado.

#### resultShort
Monta o resumo curto do resultado da votação. Visibilidade: público.

##### Entrada
- `poll: Poll`, votação da reunião

##### Retorno
- `string`: Resumo do resultado; no empate inclui o placar igual das duas opções.

#### resultDetail
Monta a explicação detalhada da contagem e do resultado da votação. Visibilidade: público.

##### Entrada
- `poll: Poll`, votação da reunião

##### Retorno
- `string`: Frase com votos sim, não e abstenções; explica ausência de vencedor no empate ou ausência de votos.

#### record
Confere se o valor recebido é um objeto não nulo e não é uma lista. Visibilidade: módulo.

##### Entrada
- `value: unknown`, valor ainda sem tipo confiável, que será validado ou normalizado segundo o contrato de saída desta função

##### Retorno
- `value is Record<string, unknown>`: True quando o valor é um objeto não nulo e não é vetor; false caso contrário.

#### positive
Confere se o valor recebido é um identificador inteiro positivo. Visibilidade: módulo.

##### Entrada
- `value: unknown`, valor ainda sem tipo confiável, que será validado ou normalizado segundo o contrato de saída desta função

##### Retorno
- `boolean`: True quando o valor é um número inteiro seguro maior que zero; false caso contrário.

#### textOrNull
Confere um campo textual que também pode estar ausente. Visibilidade: módulo.

##### Entrada
- `value: unknown`, valor ainda sem tipo confiável, que será validado ou normalizado segundo o contrato de saída desta função

##### Retorno
- `string | null`: A string recebida, incluindo texto vazio, ou null para valores de outros tipos.

#### countOrNull
Confere uma contagem numérica ou a ausência permitida do valor. Visibilidade: módulo.

##### Entrada
- `value: unknown`, valor ainda sem tipo confiável, que será validado ou normalizado segundo o contrato de saída desta função

##### Retorno
- `number | null`: O número recebido quando é inteiro seguro não negativo; null para qualquer outro valor.

#### isChoice
Confere se o voto recebido é Sim, Não ou Abstenção. Visibilidade: módulo.

##### Entrada
- `value: unknown`, valor da escolha de voto recebido da API, a conferir como YES, NO ou ABSTAIN

##### Retorno
- `value is VoteChoice`: True somente para YES, NO ou ABSTAIN; false para qualquer outra entrada.

#### readVote
Valida a representação de um voto recebido da API. Visibilidade: módulo.

##### Entrada
- `value: unknown`, voto individual recebido na consulta da votação

##### Retorno
- `PollVote | null`: Voto normalizado com pessoa, escolha, justificativa e instante, ou null quando os campos essenciais são inválidos.

#### readPoll
Valida uma votação, seus contadores, resultado e permissões. Visibilidade: módulo.

##### Entrada
- `value: unknown`, item de votação recebido da API

##### Retorno
- `Poll`: Votação normalizada com pergunta, encerramento, permissões, voto do usuário e resultados visíveis; lança erro para id/pergunta inválidos.

#### readPolls
Valida a lista de votações recebida da API. Visibilidade: público.

##### Entrada
- `data: unknown`, corpo da resposta com as votações da reunião

##### Retorno
- `Poll[]`: Vetor de votações convertido por readPoll; lança erro se a resposta não for um vetor ou alguma votação for inválida.

## helpTopics
Texto do manual: os 23 tópicos (HELP_TOPICS), os nomes e as descrições dos cinco perfis (PROFILE_LABELS e PROFILE_HINTS) e a busca por início de palavra, sem acentos (searchTopics); a mesma fonte gera o Doc/06.

Camada: Aplicativo (utilitário). Arquivo: `utils/helpTopics.ts`.

### Atributos

|Nome|Tipo|Descrição|
|--|--|--|
|`PROFILE_LABELS`|`Record<HelpProfile, string>`|Nomes dos perfis usados no manual de utilização.|
|`PROFILE_HINTS`|`Record<HelpProfile, string>`|Explicações de quem pertence a cada perfil do manual.|
|`HELP_TOPICS`|`HelpTopic[]`|Conteúdo dos tópicos da Ajuda, com passos, avisos e referências relacionadas.|

### Métodos

#### fold
Normaliza o texto da Ajuda para busca sem diferenciar acentos e maiúsculas. Visibilidade: módulo.

##### Entrada
- `text: string`, trecho do manual ou consulta digitada a preparar para busca

##### Retorno
- `string`: Texto preparado para busca, sem acentos nem distinção de maiúsculas e minúsculas.

#### searchTopics
Pesquisa título, resumo, passos e destaque dos tópicos do manual. Visibilidade: público.

##### Entrada
- `query: string`, texto usado na pesquisa

##### Retorno
- `HelpTopic[]`: Tópicos do manual que atendem à consulta de busca na ordem definida pela fonte da ajuda.

Voltar para [Documentação](Documentação).
