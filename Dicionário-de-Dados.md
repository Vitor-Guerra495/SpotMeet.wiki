# Base de dados

Nesta seção descreve-se a forma de armazenamento dos dados pelo sistema. O banco de dados utilizado é o PostgreSQL 18, e as tabelas são criadas e atualizadas pelo Hibernate a partir das entidades, sem apagar os dados existentes. A Figura 75 exibe o modelo relacional implantado, com as dezenove tabelas do sistema.

**Figura 75 – Modelo relacional do sistema**

![Modelo relacional do sistema](imagens/Diagrama_Relacional.png)

Fonte: próprio autor

O dicionário de dados descreve cada campo de cada tabela utilizada no sistema. Os tipos e as restrições foram lidos do banco criado pelo servidor atual (consulta ao `information_schema` e ao `pg_constraint` do PostgreSQL).

# Tabelas

## users

Armazena as contas de usuário, incluindo o administrador do sistema criado na inicialização, os hashes dos códigos temporários de verificação, recuperação de senha e troca de e-mail e o instante de revogação dos tokens de acesso. Uma conta excluída pela própria pessoa (RF50) continua na tabela, com os dados pessoais apagados, o nome "Usuário excluído" e a data da exclusão, porque reuniões, presenças, atas, votos e a auditoria apontam para ela.

|Campo|Tipo|Pode ser nulo|Chave primária|Chave estrangeira|Outros|Descrição|
|--|--|--|--|--|--|--|
|id|Inteiro longo (bigint)|Não|Sim (exclusivo)|Não|Campo identidade (início em 1, incremento em 1)|Identificador único, gerado automaticamente|
|availability_status|String (varchar de 255 caracteres)|Não|Não|Não|Valores permitidos: PRESENT, ONLINE, BUSY, AWAY|`PRESENT`, `ONLINE`, `BUSY` ou `AWAY`. Padrão `PRESENT`|
|bio|String (varchar de 500 caracteres)|Sim|Não|Não|-|Biografia curta do usuário|
|current_email_change_token|String (varchar de 255 caracteres)|Sim|Não|Não|-|Hash BCrypt do código da etapa 1 da troca de e-mail (enviado ao e-mail atual)|
|current_email_change_token_expires_at|Data e hora (timestamp)|Sim|Não|Não|-|Validade do código da etapa 1 (5 minutos)|
|deleted_at|Data e hora (timestamp)|Sim|Não|Não|-|Data e hora em que a própria pessoa excluiu a conta (RF50); nulo nas contas ativas. Com a data preenchida, o nome é "Usuário excluído", o e-mail é excluido-{id}@spotmeet.invalid (o original fica livre para um novo cadastro), telefone, biografia e códigos ficam nulos, email_verified é falso e a conta não é mais convidada para reuniões nem recebe e-mails|
|email|String (varchar de 255 caracteres)|Não|Não|Não|Único|E-mail, usado como identificador de login|
|email_verified|Booleano (boolean)|Não|Não|Não|-|Indica se o e-mail foi confirmado por OTP. Padrão `false`|
|name|String (varchar de 255 caracteres)|Não|Não|Não|-|Nome completo do usuário|
|new_email_token|String (varchar de 255 caracteres)|Sim|Não|Não|-|Hash BCrypt do código da etapa 2 da troca de e-mail (enviado ao novo e-mail)|
|new_email_token_expires_at|Data e hora (timestamp)|Sim|Não|Não|-|Validade do código da etapa 2 (5 minutos)|
|password|String (varchar de 255 caracteres)|Não|Não|Não|-|Hash BCrypt da senha; nunca é devolvido pela API|
|pending_new_email|String (varchar de 255 caracteres)|Sim|Não|Não|-|Novo e-mail aguardando confirmação na troca em duas etapas|
|phone|String (varchar de 255 caracteres)|Sim|Não|Não|-|Telefone de contato|
|preferred_theme|String (varchar de 255 caracteres)|Não|Não|Não|Valores permitidos: LIGHT, DARK, SYSTEM|`LIGHT`, `DARK` ou `SYSTEM`. Padrão `DARK`|
|recovery_token|String (varchar de 255 caracteres)|Sim|Não|Não|-|Hash BCrypt do código de 6 dígitos de recuperação de senha; o código em si não é guardado|
|recovery_token_expires_at|Data e hora (timestamp)|Sim|Não|Não|-|Validade do código de recuperação (5 minutos)|
|role|String (varchar de 255 caracteres)|Não|Não|Não|-|`USER`, `ADMIN` ou `SYSADMIN`. Padrão `USER`|
|tokens_valid_after|Data e hora com fuso (timestamptz)|Sim|Não|Não|-|Instante a partir do qual os tokens de acesso são aceitos; os emitidos antes dele são recusados. É atualizado quando a senha é trocada ou redefinida, quando a conta é excluída, quando uma conta ainda não verificada é cadastrada de novo e quando o administrador reseta o sistema. Nulo enquanto nunca foi atualizado|
|verification_token|String (varchar de 255 caracteres)|Sim|Não|Não|-|Hash BCrypt do código de 6 dígitos de verificação de cadastro; o código em si não é guardado|
|verification_token_expires_at|Data e hora (timestamp)|Sim|Não|Não|-|Validade do código de verificação de cadastro (5 minutos)|

## organizations

Armazena as organizações, com a chave de acesso, o dono, a situação de aprovação e o motivo da última decisão do administrador do sistema.

|Campo|Tipo|Pode ser nulo|Chave primária|Chave estrangeira|Outros|Descrição|
|--|--|--|--|--|--|--|
|id|Inteiro longo (bigint)|Não|Sim (exclusivo)|Não|Campo identidade (início em 1, incremento em 1)|Identificador único|
|access_key|String (varchar de 100 caracteres)|Não|Não|Não|Único|Chave de acesso, formato `#Nome`, usada para solicitar entrada|
|approved|Booleano (boolean)|Não|Não|Não|-|Aprovada pelo SysAdmin. Padrão `false`|
|cnpj|String (varchar de 255 caracteres)|Sim|Não|Não|Único|CNPJ, opcional; se informado, não pode repetir|
|created_at|Data e hora (timestamp)|Não|Não|Não|-|Data de criação|
|listed|Booleano (boolean)|Não|Não|Não|-|Indica se a organização aparece na lista da aba Entrar depois de aprovada. Verdadeiro por padrão; o dono ou o vice-líder pode desligar para uma organização privada, que só é encontrada pela chave|
|moderation_reason|String (varchar de 500 caracteres)|Sim|Não|Não|-|Motivo informado pelo administrador do sistema ao rejeitar ou bloquear a organização (3 a 500 caracteres); é apagado quando a organização é aprovada ou reativada|
|name|String (varchar de 255 caracteres)|Não|Não|Não|-|Nome da organização|
|owner_id|Inteiro longo (bigint)|Não|Não|Sim (users : id)|-|Dono atual da organização (quem a criou ou quem recebeu a liderança por transferência)|
|resubmission_note|String (varchar de 500 caracteres)|Sim|Não|Não|-|Justificativa escrita pelo dono ao reenviar para avaliação uma organização recusada (3 a 500 caracteres). Nula enquanto a reavaliação não foi pedida; é mantida depois da nova decisão do administrador|
|resubmitted_at|Data e hora (timestamp)|Sim|Não|Não|-|Data e hora em que o dono pediu a reavaliação. Nula enquanto não foi pedida; preenchida, impede um novo reenvio, pois a reavaliação só pode ser usada uma vez|
|status|String (varchar de 255 caracteres)|Sim|Não|Não|-|`PENDING`, `APPROVED`, `REJECTED` ou `BLOCKED`. Padrão `PENDING`, definido no Java (a coluna não tem `NOT NULL`)|

## organization_members

Armazena o vínculo de cada usuário com uma organização e o seu papel de liderança.

|Campo|Tipo|Pode ser nulo|Chave primária|Chave estrangeira|Outros|Descrição|
|--|--|--|--|--|--|--|
|id|Inteiro longo (bigint)|Não|Sim (exclusivo)|Não|Campo identidade (início em 1, incremento em 1)|Identificador único|
|organization_id|Inteiro longo (bigint)|Não|Não|Sim (organizations : id)|Único em conjunto com user_id|Organização|
|role|String (varchar de 255 caracteres)|Não|Não|Não|Valores permitidos: ORG_OWNER, ORG_VICE_OWNER, ORG_SUBOWNER, MEMBER|`ORG_OWNER`, `ORG_VICE_OWNER`, `ORG_SUBOWNER` ou `MEMBER`. Padrão `MEMBER`|
|user_id|Inteiro longo (bigint)|Não|Não|Sim (users : id)|Único em conjunto com organization_id|Membro|

## access_requests

Armazena as solicitações de acesso feitas por usuários a organizações, a partir da chave de acesso.

|Campo|Tipo|Pode ser nulo|Chave primária|Chave estrangeira|Outros|Descrição|
|--|--|--|--|--|--|--|
|id|Inteiro longo (bigint)|Não|Sim (exclusivo)|Não|Campo identidade (início em 1, incremento em 1)|Identificador único|
|organization_id|Inteiro longo (bigint)|Não|Não|Sim (organizations : id)|Único em conjunto com user_id|Organização alvo|
|requested_at|Data e hora (timestamp)|Não|Não|Não|-|Data da solicitação|
|status|String (varchar de 20 caracteres)|Não|Não|Não|Valores permitidos: PENDING, APPROVED, REJECTED|`PENDING`, `APPROVED` ou `REJECTED`. Padrão `PENDING`|
|user_id|Inteiro longo (bigint)|Não|Não|Sim (users : id)|Único em conjunto com organization_id|Quem solicitou o acesso|

## organization_invitations

Armazena os convites enviados por líderes para que um usuário entre em uma organização, com prazo de 24 horas para a resposta.

|Campo|Tipo|Pode ser nulo|Chave primária|Chave estrangeira|Outros|Descrição|
|--|--|--|--|--|--|--|
|id|Inteiro longo (bigint)|Não|Sim (exclusivo)|Não|Campo identidade (início em 1, incremento em 1)|Identificador único, gerado automaticamente|
|created_at|Data e hora com fuso (timestamptz)|Não|Não|Não|-|Data e hora (com fuso) do convite|
|expires_at|Data e hora com fuso (timestamptz)|Não|Não|Não|-|Data e hora (com fuso) em que o convite expira, 24 horas depois de criado|
|invited_by_id|Inteiro longo (bigint)|Não|Não|Sim (users : id)|-|Líder que enviou o convite|
|organization_id|Inteiro longo (bigint)|Não|Não|Sim (organizations : id)|Único em conjunto com user_id|Organização para a qual o usuário foi convidado|
|responded_at|Data e hora com fuso (timestamptz)|Sim|Não|Não|-|Data e hora (com fuso) da resposta; nulo enquanto o convite está pendente|
|status|String (varchar de 20 caracteres)|Não|Não|Não|Valores permitidos: PENDING, ACCEPTED, REJECTED|`PENDING`, `ACCEPTED` ou `REJECTED`. Padrão `PENDING`, definido no Java|
|user_id|Inteiro longo (bigint)|Não|Não|Sim (users : id)|Único em conjunto com organization_id|Usuário convidado|

## committees

Armazena as comissões de cada organização.

|Campo|Tipo|Pode ser nulo|Chave primária|Chave estrangeira|Outros|Descrição|
|--|--|--|--|--|--|--|
|id|Inteiro longo (bigint)|Não|Sim (exclusivo)|Não|Campo identidade (início em 1, incremento em 1)|Identificador único|
|created_at|Data e hora (timestamp)|Sim|Não|Não|-|Data de criação, preenchida pelo Java ao salvar|
|description|String (varchar de 500 caracteres)|Sim|Não|Não|-|Descrição opcional|
|name|String (varchar de 50 caracteres)|Não|Não|Não|Único em conjunto com organization_id (restrição uq_committee_org_name)|Nome da comissão, único dentro da organização|
|organization_id|Inteiro longo (bigint)|Não|Não|Sim (organizations : id)|Único em conjunto com name (restrição uq_committee_org_name)|Organização à qual pertence|

## committee_members

Armazena o vínculo de cada usuário com uma comissão: convite, solicitação de entrada, vínculo ativo, recusa e o papel de presidente.

|Campo|Tipo|Pode ser nulo|Chave primária|Chave estrangeira|Outros|Descrição|
|--|--|--|--|--|--|--|
|id|Inteiro longo (bigint)|Não|Sim (exclusivo)|Não|Campo identidade (início em 1, incremento em 1)|Identificador único|
|committee_id|Inteiro longo (bigint)|Não|Não|Sim (committees : id)|Único em conjunto com user_id (restrição uq_committee_member)|Comissão|
|invited_by_id|Inteiro longo (bigint)|Sim|Não|Sim (users : id)|-|Quem convidou; nulo quando o vínculo nasceu de uma solicitação do próprio membro|
|requested_at|Data e hora (timestamp)|Sim|Não|Não|-|Data do convite ou da solicitação|
|responded_at|Data e hora (timestamp)|Sim|Não|Não|-|Data em que o convite/solicitação foi respondido|
|role|String (varchar de 20 caracteres)|Não|Não|Não|Valores permitidos: COMMITTEE_ADMIN, MEMBER|`COMMITTEE_ADMIN` (presidente da comissão, no máximo um por comissão) ou `MEMBER`. Padrão `MEMBER`, definido no Java|
|status|String (varchar de 30 caracteres)|Não|Não|Não|Valores permitidos: PENDING_USER_ACCEPTANCE, PENDING_LEADER_APPROVAL, ACTIVE, DECLINED|`PENDING_USER_ACCEPTANCE` (convite pendente), `PENDING_LEADER_APPROVAL` (solicitação pendente), `ACTIVE` ou `DECLINED`. Padrão `PENDING_USER_ACCEPTANCE`|
|user_id|Inteiro longo (bigint)|Não|Não|Sim (users : id)|Único em conjunto com committee_id (restrição uq_committee_member)|Integrante|

## meetings

Armazena as reuniões agendadas pelo presidente de uma comissão. A situação da reunião (agendada, em andamento, encerrada ou cancelada) não é guardada: é calculada a partir do horário atual, dos horários de início e término e da data de cancelamento. A exclusão de uma comissão remove as suas reuniões no próprio banco. Cada data de uma reunião que se repete é uma linha desta tabela, ligada à série.

|Campo|Tipo|Pode ser nulo|Chave primária|Chave estrangeira|Outros|Descrição|
|--|--|--|--|--|--|--|
|id|Inteiro longo (bigint)|Não|Sim (exclusivo)|Não|Campo identidade (início em 1, incremento em 1)|Identificador único, gerado automaticamente|
|agenda|String (varchar de 2000 caracteres)|Sim|Não|Não|-|Pauta da reunião, opcional|
|all_day|Booleano (boolean)|Não|Não|Não|-|Verdadeiro quando a reunião ocupa os dias inteiros, das 00:00 da data inicial às 23:59 da data final. Padrão falso, definido no banco|
|attachment_id|Inteiro longo (bigint)|Sim|Não|Sim (meeting_files : id)|-|Arquivo anexado à pauta; nulo quando não há anexo|
|attendance_list_generated_at|Data e hora (timestamp)|Sim|Não|Não|-|Data e hora em que o presidente gerou a lista de presença; nulo quando a lista não foi gerada ou foi invalidada por uma alteração de presença|
|attendance_list_generated_by_id|Inteiro longo (bigint)|Sim|Não|Sim (users : id)|-|Presidente que gerou a lista de presença; nulo quando não há lista gerada|
|cancel_reason|String (varchar de 300 caracteres)|Sim|Não|Não|-|Motivo opcional do cancelamento, de até 300 caracteres, enviado no e-mail aos convidados|
|canceled_at|Data e hora (timestamp)|Sim|Não|Não|-|Data e hora do cancelamento; nulo enquanto a reunião não foi cancelada|
|committee_id|Inteiro longo (bigint)|Não|Não|Sim (committees : id)|Exclusão em cascata: ao excluir a linha de committees, esta também é excluída|Comissão da reunião|
|created_at|Data e hora (timestamp)|Sim|Não|Não|-|Data e hora de criação, preenchida pelo Java ao salvar|
|created_by_id|Inteiro longo (bigint)|Não|Não|Sim (users : id)|-|Presidente que agendou a reunião|
|ends_at|Data e hora (timestamp)|Não|Não|Não|-|Data e hora de término, sem fuso (horário do servidor); deve ser depois do início. Em dia inteiro, 23:59:59 da data final, também nas datas de uma série|
|link|String (varchar de 300 caracteres)|Sim|Não|Não|-|Link da reunião online, opcional; o servidor acrescenta https:// quando o endereço vem sem ele. Vazio na reunião presencial|
|location|String (varchar de 100 caracteres)|Sim|Não|Não|-|Local da reunião, opcional. Vazio na reunião online|
|modality|String (varchar de 10 caracteres)|Sim|Não|Não|Valores permitidos: IN_PERSON, ONLINE, HYBRID|Modalidade: `IN_PERSON` (presencial), `ONLINE` ou `HYBRID` (híbrida). Nulo nas reuniões criadas antes da modalidade existir|
|priority|String (varchar de 10 caracteres)|Não|Não|Não|Valores permitidos: LOW, MEDIUM, HIGH|`LOW`, `MEDIUM` ou `HIGH`. Padrão `MEDIUM`, definido no Java|
|series_id|Inteiro longo (bigint)|Sim|Não|Sim (meeting_series : id)|-|Série de repetição que criou a reunião; nulo na reunião que não se repete|
|starts_at|Data e hora (timestamp)|Não|Não|Não|-|Data e hora de início, sem fuso (horário do servidor); no agendamento deve ser futura. Em reunião de dia inteiro, 00:00 da data inicial, que pode ser hoje|
|title|String (varchar de 100 caracteres)|Não|Não|Não|-|Título da reunião, de 2 a 100 caracteres|

## meeting_participants

Armazena cada convidado de uma reunião, com a resposta ao convite e os registros de entrada e saída. A exclusão de uma reunião remove os seus participantes no próprio banco.

|Campo|Tipo|Pode ser nulo|Chave primária|Chave estrangeira|Outros|Descrição|
|--|--|--|--|--|--|--|
|id|Inteiro longo (bigint)|Não|Sim (exclusivo)|Não|Campo identidade (início em 1, incremento em 1)|Identificador único, gerado automaticamente|
|entered_at|Data e hora (timestamp)|Sim|Não|Não|-|Data e hora da entrada na reunião; nulo enquanto não registrada|
|entered_by_id|Inteiro longo (bigint)|Sim|Não|Sim (users : id)|-|Quem registrou a entrada (a própria pessoa ou o presidente)|
|left_at|Data e hora (timestamp)|Sim|Não|Não|-|Data e hora da saída da reunião; nulo enquanto não registrada|
|left_by_id|Inteiro longo (bigint)|Sim|Não|Sim (users : id)|-|Quem registrou a saída (a própria pessoa ou o presidente)|
|meeting_id|Inteiro longo (bigint)|Não|Não|Sim (meetings : id)|Único em conjunto com user_id (restrição uq_meeting_participant); Exclusão em cascata: ao excluir a linha de meetings, esta também é excluída|Reunião do convite|
|responded_at|Data e hora (timestamp)|Sim|Não|Não|-|Data e hora da resposta ao convite; nulo enquanto o convite está sem resposta|
|response|String (varchar de 20 caracteres)|Não|Não|Não|Valores permitidos: PENDING, ACCEPTED, DECLINED|`PENDING` (sem resposta), `ACCEPTED` ou `DECLINED`. Padrão `PENDING`, definido no Java; o presidente entra como `ACCEPTED` ao agendar|
|response_comment|String (varchar de 200 caracteres)|Sim|Não|Não|-|Comentário opcional da recusa, de até 200 caracteres; apagado quando o convite é aceito|
|user_id|Inteiro longo (bigint)|Não|Não|Sim (users : id)|Único em conjunto com meeting_id (restrição uq_meeting_participant)|Usuário convidado|

## meeting_series

Armazena a regra de repetição de uma reunião (frequência, intervalo, dias da semana e fim) e os dados copiados para cada nova data. O servidor cria as reuniões dos próximos três meses e acrescenta as seguintes com o tempo. A exclusão de uma comissão remove as suas séries no próprio banco.

|Campo|Tipo|Pode ser nulo|Chave primária|Chave estrangeira|Outros|Descrição|
|--|--|--|--|--|--|--|
|id|Inteiro longo (bigint)|Não|Sim (exclusivo)|Não|Campo identidade (início em 1, incremento em 1)|Identificador único, gerado automaticamente|
|agenda|String (varchar de 2000 caracteres)|Sim|Não|Não|-|Pauta copiada para cada nova data, opcional|
|all_day|Booleano (boolean)|Não|Não|Não|-|Verdadeiro quando cada reunião da série ocupa os dias inteiros. Padrão falso|
|attachment_id|Inteiro longo (bigint)|Sim|Não|Sim (meeting_files : id)|-|Arquivo anexado à pauta, compartilhado pelas datas da série; nulo quando não há anexo|
|committee_id|Inteiro longo (bigint)|Não|Não|Sim (committees : id)|Exclusão em cascata: ao excluir a linha de committees, esta também é excluída|Comissão da série|
|created_at|Data e hora (timestamp)|Sim|Não|Não|-|Data e hora de criação, preenchida pelo Java ao salvar|
|created_by_id|Inteiro longo (bigint)|Não|Não|Sim (users : id)|-|Presidente que agendou a série|
|created_count|Inteiro (integer)|Não|Não|Não|-|Quantas reuniões da série já foram criadas|
|duration_minutes|Inteiro longo (bigint)|Não|Não|Não|-|Duração de cada reunião da série, em minutos|
|end_date|Data (date)|Sim|Não|Não|-|Último dia em que a reunião se repete; nulo quando termina após um número de vezes ou nunca|
|finished|Booleano (boolean)|Não|Não|Não|-|Verdadeiro quando a regra não tem mais datas a criar. Padrão falso|
|first_starts_at|Data e hora (timestamp)|Não|Não|Não|-|Data e hora escolhidas no agendamento; as datas da regra são contadas a partir delas|
|frequency|String (varchar de 10 caracteres)|Não|Não|Não|Valores permitidos: DAILY, WEEKLY, MONTHLY, YEARLY|`DAILY` (dias), `WEEKLY` (semanas), `MONTHLY` (meses) ou `YEARLY` (anos)|
|invited_user_ids|String (varchar de 4000 caracteres)|Sim|Não|Não|-|Identificadores dos convidados escolhidos, separados por vírgula; cada nova data convida os que continuam integrantes ativos, mais o presidente atual|
|last_starts_at|Data e hora (timestamp)|Sim|Não|Não|-|Início da última reunião já criada; o servidor continua a partir dela|
|link|String (varchar de 300 caracteres)|Sim|Não|Não|-|Link copiado para cada nova data, opcional|
|location|String (varchar de 100 caracteres)|Sim|Não|Não|-|Local copiado para cada nova data, opcional|
|max_occurrences|Inteiro (integer)|Sim|Não|Não|-|Quantas vezes a reunião acontece, de 1 a 365; nulo quando termina em uma data ou nunca|
|modality|String (varchar de 10 caracteres)|Sim|Não|Não|Valores permitidos: IN_PERSON, ONLINE, HYBRID|Modalidade copiada para cada nova data: `IN_PERSON`, `ONLINE` ou `HYBRID`|
|monthly_by_weekday|Booleano (boolean)|Não|Não|Não|-|Na regra mensal, verdadeiro repete no mesmo dia da semana do mês (toda primeira segunda) e falso no mesmo dia do mês (todo dia 2). Padrão falso|
|priority|String (varchar de 10 caracteres)|Não|Não|Não|Valores permitidos: LOW, MEDIUM, HIGH|Prioridade copiada para cada nova data: `LOW`, `MEDIUM` ou `HIGH`|
|repeat_interval|Inteiro (integer)|Não|Não|Não|-|Repetir a cada quantas unidades da frequência, de 1 a 99|
|title|String (varchar de 100 caracteres)|Não|Não|Não|-|Título copiado para cada nova data, de 2 a 100 caracteres|
|week_days|String (varchar de 20 caracteres)|Sim|Não|Não|-|Dias da semana da regra semanal, de 1 (segunda) a 7 (domingo), separados por vírgula; nulo nas outras frequências|

## meeting_files

Armazena o arquivo anexado à pauta de uma reunião (PDF, documento do Word ou imagem, até 10 MB). As datas de uma série apontam para o mesmo arquivo. A exclusão de uma comissão remove os seus arquivos no próprio banco.

|Campo|Tipo|Pode ser nulo|Chave primária|Chave estrangeira|Outros|Descrição|
|--|--|--|--|--|--|--|
|id|Inteiro longo (bigint)|Não|Sim (exclusivo)|Não|Campo identidade (início em 1, incremento em 1)|Identificador único, gerado automaticamente|
|committee_id|Inteiro longo (bigint)|Não|Não|Sim (committees : id)|Exclusão em cascata: ao excluir a linha de committees, esta também é excluída|Comissão em que o arquivo foi enviado|
|content_type|String (varchar de 100 caracteres)|Não|Não|Não|-|Tipo do conteúdo conferido pelo começo do arquivo: application/pdf, application/msword, o tipo do DOCX, image/jpeg ou image/png|
|created_at|Data e hora (timestamp)|Não|Não|Não|-|Data e hora do envio; arquivos que nenhuma reunião usa são apagados depois de um dia|
|data|Binário (bytea)|Não|Não|Não|-|Conteúdo do arquivo|
|file_name|String (varchar de 150 caracteres)|Não|Não|Não|-|Nome do arquivo, sem pastas, com a extensão do tipo real, de até 150 caracteres|
|size_bytes|Inteiro longo (bigint)|Não|Não|Não|-|Tamanho do arquivo em bytes, até 10 MB|
|uploaded_by_id|Inteiro longo (bigint)|Sim|Não|Sim (users : id)|-|Presidente que enviou o arquivo; nulo se a conta for excluída|

## meeting_minutes

Armazena a ata de uma reunião, escrita pelo presidente depois do término, com a situação da aprovação e a regra do empate escolhida pelo presidente. Há no máximo uma ata por reunião. Os presentes e os ausentes não são guardados aqui: vêm dos registros de entrada de meeting_participants. A exclusão da reunião remove a ata no próprio banco.

|Campo|Tipo|Pode ser nulo|Chave primária|Chave estrangeira|Outros|Descrição|
|--|--|--|--|--|--|--|
|id|Inteiro longo (bigint)|Não|Sim (exclusivo)|Não|Campo identidade (início em 1, incremento em 1)|Identificador único, gerado automaticamente|
|closed_at|Data e hora (timestamp)|Sim|Não|Não|-|Data e hora em que o presidente encerrou a aprovação; nulo enquanto a ata está em rascunho ou em aprovação|
|decisions|String (varchar de 4000 caracteres)|Sim|Não|Não|-|Decisões tomadas, de até 4000 caracteres; obrigatório para enviar, opcional no rascunho|
|meeting_id|Inteiro longo (bigint)|Não|Não|Sim (meetings : id)|Único; Exclusão em cascata: ao excluir a linha de meetings, esta também é excluída|Reunião da ata; cada reunião tem no máximo uma ata|
|notes|String (varchar de 2000 caracteres)|Sim|Não|Não|-|Observações opcionais, de até 2000 caracteres|
|status|String (varchar de 20 caracteres)|Não|Não|Não|Valores permitidos: DRAFT, IN_APPROVAL, APPROVED, REJECTED|`DRAFT` (rascunho), `IN_APPROVAL` (em aprovação), `APPROVED` (aprovada) ou `REJECTED` (reprovada). Padrão `DRAFT`, definido no Java|
|submitted_at|Data e hora (timestamp)|Sim|Não|Não|-|Data e hora do último envio para aprovação; nulo enquanto a ata é só rascunho|
|tie_approves|Booleano (boolean)|Sim|Não|Não|-|Regra do empate escolhida pelo presidente ao salvar o rascunho, enviar ou reenviar a ata: verdadeiro aprova a ata quando as aprovações e as reprovações empatam; falso reprova. Nulo nas atas gravadas antes de 27/11/2026, tratado como falso. Sem nenhuma resposta, a ata é reprovada em qualquer caso|
|topics|String (varchar de 4000 caracteres)|Sim|Não|Não|-|Assuntos tratados, de até 4000 caracteres; obrigatório para enviar, opcional no rascunho|
|updated_at|Data e hora (timestamp)|Não|Não|Não|-|Data e hora da última gravação do texto (rascunho ou envio)|
|written_by_id|Inteiro longo (bigint)|Não|Não|Sim (users : id)|-|Presidente que escreveu ou enviou a ata por último; também responde à ata quando registrou entrada na reunião|

## minutes_responses

Armazena a resposta de cada pessoa presente à ata em aprovação, o presidente incluído: aprovação, ou reprovação com o motivo. Uma resposta por pessoa em cada rodada; o reenvio da ata corrigida copia as respostas da rodada reprovada para minutes_version_answers e depois as apaga. A exclusão da ata remove as respostas no próprio banco.

|Campo|Tipo|Pode ser nulo|Chave primária|Chave estrangeira|Outros|Descrição|
|--|--|--|--|--|--|--|
|id|Inteiro longo (bigint)|Não|Sim (exclusivo)|Não|Campo identidade (início em 1, incremento em 1)|Identificador único, gerado automaticamente|
|approved|Booleano (boolean)|Não|Não|Não|-|Verdadeiro quando a pessoa aprovou; falso quando reprovou|
|minutes_id|Inteiro longo (bigint)|Não|Não|Sim (meeting_minutes : id)|Único em conjunto com user_id (restrição uq_minutes_response); Exclusão em cascata: ao excluir a linha de meeting_minutes, esta também é excluída|Ata respondida|
|reason|String (varchar de 300 caracteres)|Sim|Não|Não|-|Motivo da reprovação, de até 300 caracteres; obrigatório ao reprovar e nulo ao aprovar|
|responded_at|Data e hora (timestamp)|Não|Não|Não|-|Data e hora da resposta|
|user_id|Inteiro longo (bigint)|Não|Não|Sim (users : id)|Único em conjunto com minutes_id (restrição uq_minutes_response)|Pessoa presente que respondeu, inclusive o presidente|

## minutes_versions

Armazena cada versão reprovada de uma ata, guardada no momento em que o presidente reenvia o texto corrigido: o texto daquela rodada, as datas de envio, de encerramento e da substituição, a regra do empate e os totais de aprovações, reprovações e pessoas sem resposta. A exclusão da ata remove as versões no próprio banco.

|Campo|Tipo|Pode ser nulo|Chave primária|Chave estrangeira|Outros|Descrição|
|--|--|--|--|--|--|--|
|id|Inteiro longo (bigint)|Não|Sim (exclusivo)|Não|Campo identidade (início em 1, incremento em 1)|Identificador único, gerado automaticamente|
|approvals|Inteiro (integer)|Não|Não|Não|-|Quantidade de aprovações que a versão recebeu|
|closed_at|Data e hora (timestamp)|Sim|Não|Não|-|Data e hora em que o presidente encerrou a aprovação da versão, que ficou reprovada|
|decisions|String (varchar de 4000 caracteres)|Sim|Não|Não|-|Decisões tomadas da versão reprovada, de até 4000 caracteres|
|minutes_id|Inteiro longo (bigint)|Não|Não|Sim (meeting_minutes : id)|Exclusão em cascata: ao excluir a linha de meeting_minutes, esta também é excluída|Ata a que a versão reprovada pertence|
|notes|String (varchar de 2000 caracteres)|Sim|Não|Não|-|Observações da versão reprovada, de até 2000 caracteres; nulo quando não havia observações|
|pending|Inteiro (integer)|Não|Não|Não|-|Quantidade de pessoas presentes, o presidente incluído, que não responderam à versão|
|rejections|Inteiro (integer)|Não|Não|Não|-|Quantidade de reprovações que a versão recebeu|
|replaced_at|Data e hora (timestamp)|Não|Não|Não|-|Data e hora em que o presidente reenviou o texto corrigido e a versão foi guardada|
|submitted_at|Data e hora (timestamp)|Sim|Não|Não|-|Data e hora em que a versão foi enviada para aprovação|
|tie_approves|Booleano (boolean)|Não|Não|Não|-|Regra do empate que valia para a versão: verdadeiro aprovava no empate; falso reprovava|
|topics|String (varchar de 4000 caracteres)|Sim|Não|Não|-|Assuntos tratados da versão reprovada, de até 4000 caracteres|
|version_number|Inteiro (integer)|Não|Não|Não|-|Número da versão na ata, a partir de 1, na ordem em que as versões foram reprovadas e substituídas|

## minutes_version_answers

Armazena as respostas dadas a uma versão reprovada da ata, copiadas de minutes_responses antes do reenvio: quem respondeu, a decisão, o motivo e a data. A exclusão da versão remove as respostas no próprio banco.

|Campo|Tipo|Pode ser nulo|Chave primária|Chave estrangeira|Outros|Descrição|
|--|--|--|--|--|--|--|
|id|Inteiro longo (bigint)|Não|Sim (exclusivo)|Não|Campo identidade (início em 1, incremento em 1)|Identificador único, gerado automaticamente|
|approved|Booleano (boolean)|Não|Não|Não|-|Verdadeiro quando a pessoa aprovou a versão; falso quando reprovou|
|reason|String (varchar de 300 caracteres)|Sim|Não|Não|-|Motivo da reprovação, de até 300 caracteres; nulo na aprovação|
|responded_at|Data e hora (timestamp)|Não|Não|Não|-|Data e hora da resposta, copiada de minutes_responses|
|user_id|Inteiro longo (bigint)|Não|Não|Sim (users : id)|-|Pessoa presente que respondeu à versão, inclusive o presidente|
|version_id|Inteiro longo (bigint)|Não|Não|Sim (minutes_versions : id)|Exclusão em cascata: ao excluir a linha de minutes_versions, esta também é excluída|Versão reprovada a que a resposta foi dada|

## meeting_polls

Armazena as votações abertas pelo presidente durante uma reunião. A situação (aberta ou encerrada) e o resultado não são guardados: a votação fica encerrada quando closed_at é preenchido pelo presidente ou quando a reunião termina, e o resultado é calculado a partir dos votos. A exclusão da reunião remove as votações no próprio banco.

|Campo|Tipo|Pode ser nulo|Chave primária|Chave estrangeira|Outros|Descrição|
|--|--|--|--|--|--|--|
|id|Inteiro longo (bigint)|Não|Sim (exclusivo)|Não|Campo identidade (início em 1, incremento em 1)|Identificador único, gerado automaticamente|
|allow_vote_change|Booleano (boolean)|Não|Não|Não|-|Permite trocar o voto enquanto a votação está aberta, escolhido na abertura: o mesmo registro de poll_votes é atualizado e a troca é auditada sem a escolha. Padrão falso|
|closed_at|Data e hora (timestamp)|Sim|Não|Não|-|Data e hora em que o presidente encerrou a votação; nulo quando ela está aberta ou fechou sozinha no término da reunião|
|closed_by_id|Inteiro longo (bigint)|Sim|Não|Sim (users : id)|-|Presidente que encerrou a votação; nulo quando ela está aberta ou fechou sozinha no término da reunião|
|description|String (varchar de 500 caracteres)|Sim|Não|Não|-|Descrição opcional, de até 500 caracteres|
|meeting_id|Inteiro longo (bigint)|Não|Não|Sim (meetings : id)|Exclusão em cascata: ao excluir a linha de meetings, esta também é excluída|Reunião em que a votação foi aberta|
|opened_at|Data e hora (timestamp)|Não|Não|Não|-|Data e hora da abertura, com a reunião em andamento|
|opened_by_id|Inteiro longo (bigint)|Não|Não|Sim (users : id)|-|Presidente que abriu a votação|
|question|String (varchar de 150 caracteres)|Não|Não|Não|-|Pergunta da votação, de até 150 caracteres|
|secret|Booleano (boolean)|Não|Não|Não|-|Votação secreta, escolhida na abertura: ninguém vê quem votou em quê nem a contagem antes do encerramento, a abstenção não leva justificativa e não há resultado parcial. Padrão falso|
|show_partial_result|Booleano (boolean)|Não|Não|Não|-|Mostra a contagem a todos enquanto a votação está aberta, escolhido na abertura; não vale para a votação secreta. Padrão falso|

## poll_votes

Armazena o voto de cada pessoa presente em uma votação, com quem votou, também na votação secreta (para impedir o segundo voto; o nome não é mostrado a ninguém). Um voto por pessoa: quando a votação permite a troca, o mesmo registro é atualizado. A exclusão da votação remove os votos no próprio banco.

|Campo|Tipo|Pode ser nulo|Chave primária|Chave estrangeira|Outros|Descrição|
|--|--|--|--|--|--|--|
|id|Inteiro longo (bigint)|Não|Sim (exclusivo)|Não|Campo identidade (início em 1, incremento em 1)|Identificador único, gerado automaticamente|
|choice|String (varchar de 10 caracteres)|Não|Não|Não|Valores permitidos: YES, NO, ABSTAIN|`YES` (Sim), `NO` (Não) ou `ABSTAIN` (Abstenção)|
|justification|String (varchar de 280 caracteres)|Sim|Não|Não|-|Justificativa opcional, de até 280 caracteres; só é gravada na abstenção e nunca na votação secreta|
|poll_id|Inteiro longo (bigint)|Não|Não|Sim (meeting_polls : id)|Único em conjunto com user_id (restrição uq_poll_vote); Exclusão em cascata: ao excluir a linha de meeting_polls, esta também é excluída|Votação do voto|
|user_id|Inteiro longo (bigint)|Não|Não|Sim (users : id)|Único em conjunto com poll_id (restrição uq_poll_vote)|Pessoa presente que votou|
|voted_at|Data e hora (timestamp)|Não|Não|Não|-|Data e hora do voto; na troca, a da última troca|

## user_profile_photos

Armazena a foto de perfil de cada usuário, validada e regravada pelo servidor como JPEG sem os metadados originais. O aplicativo reduz a imagem antes do envio; o servidor recusa dimensões fora do limite, sem redimensioná-la. A exclusão do usuário remove a foto no próprio banco.

|Campo|Tipo|Pode ser nulo|Chave primária|Chave estrangeira|Outros|Descrição|
|--|--|--|--|--|--|--|
|id|Inteiro longo (bigint)|Não|Sim (exclusivo)|Não|Campo identidade (início em 1, incremento em 1)|Identificador único, gerado automaticamente|
|image_data|Binário (bytea)|Não|Não|Não|-|Bytes da imagem JPEG, de até 512 x 512 pixels e 1 MB, gerada pelo servidor a partir do arquivo enviado|
|user_id|Inteiro longo (bigint)|Não|Não|Sim (users : id)|Único; Exclusão em cascata: ao excluir a linha de users, esta também é excluída|Usuário dono da foto (uma por usuário)|
|version|String (varchar de 36 caracteres)|Não|Não|Não|-|Identificador (UUID) da versão da foto, trocado a cada envio, usado para atualizar o cache do aplicativo|

## audit_logs

Armazena o registro das ações relevantes executadas no sistema, para fins de auditoria.

|Campo|Tipo|Pode ser nulo|Chave primária|Chave estrangeira|Outros|Descrição|
|--|--|--|--|--|--|--|
|id|Inteiro longo (bigint)|Não|Sim (exclusivo)|Não|Campo identidade (início em 1, incremento em 1)|Identificador único|
|action|String (varchar de 255 caracteres)|Não|Não|Não|-|Código da ação (ex.: `USER_REGISTERED`, `ORGANIZATION_CREATED`, `ADMIN_SYSTEM_FULL_RESET`)|
|created_at|Data e hora (timestamp)|Não|Não|Não|-|Data e hora da ação|
|details|String (varchar de 1000 caracteres)|Sim|Não|Não|-|Texto livre com o detalhe da ação, sem dados sensíveis|
|user_id|Inteiro longo (bigint)|Sim|Não|Sim (users : id)|-|Quem executou a ação|

Voltar para [Documentação](Documentação).
