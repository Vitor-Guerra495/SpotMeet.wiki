# Base de dados

O banco de dados do sistema se chama `spotmeet_db` e é executado no PostgreSQL 18. Na primeira execução, o servidor cria o banco, se ele ainda não existir, e as tabelas; as alterações de estrutura entre os incrementos são aplicadas pelo Hibernate (`ddl-auto=update`), sem apagar os dados existentes. A conexão é configurada pelas variáveis DB_URL (padrão `jdbc:postgresql://localhost:5432/spotmeet_db`), DB_USERNAME (padrão `postgres`) e DB_PASSWORD, lidas do arquivo `backend/.env` ou de variáveis de ambiente.

A figura abaixo exibe o modelo relacional implantado, com as dezessete tabelas do sistema. O Incremento 3 acrescentou as tabelas `meeting_minutes`, `minutes_responses`, `meeting_polls` e `poll_votes`, descritas a seguir.

![Modelo relacional do sistema](imagens/Diagrama_Relacional.png)

# Tabelas

Os tipos e as restrições foram lidos do banco criado pelo servidor atual (consulta ao `information_schema` e ao `pg_constraint` do PostgreSQL).

## meeting_minutes

Armazena a ata de uma reunião, escrita pelo presidente depois do término, com a situação da aprovação. Há no máximo uma ata por reunião. Os presentes e os ausentes não são guardados aqui: vêm dos registros de entrada de meeting_participants. A exclusão da reunião remove a ata no próprio banco.

|Campo|Tipo|Pode ser nulo|Chave primária|Chave estrangeira|Outros|Descrição|
|--|--|--|--|--|--|--|
|id|Inteiro longo (bigint)|Não|Sim (exclusivo)|Não|Campo identidade (início em 1, incremento em 1)|Identificador único, gerado automaticamente|
|closed_at|Data e hora (timestamp)|Sim|Não|Não|-|Data e hora em que o presidente encerrou a aprovação; nulo enquanto a ata está em rascunho ou em aprovação|
|decisions|String (varchar de 4000 caracteres)|Sim|Não|Não|-|Decisões tomadas, de até 4000 caracteres; obrigatório para enviar, opcional no rascunho|
|meeting_id|Inteiro longo (bigint)|Não|Não|Sim (meetings : id)|Único; Exclusão em cascata: ao excluir a linha de meetings, esta também é excluída|Reunião da ata; cada reunião tem no máximo uma ata|
|notes|String (varchar de 2000 caracteres)|Sim|Não|Não|-|Observações opcionais, de até 2000 caracteres|
|status|String (varchar de 20 caracteres)|Não|Não|Não|Valores permitidos: DRAFT, IN_APPROVAL, APPROVED, REJECTED|`DRAFT` (rascunho), `IN_APPROVAL` (em aprovação), `APPROVED` (aprovada) ou `REJECTED` (reprovada). Padrão `DRAFT`, definido no Java|
|submitted_at|Data e hora (timestamp)|Sim|Não|Não|-|Data e hora do último envio para aprovação; nulo enquanto a ata é só rascunho|
|topics|String (varchar de 4000 caracteres)|Sim|Não|Não|-|Assuntos tratados, de até 4000 caracteres; obrigatório para enviar, opcional no rascunho|
|updated_at|Data e hora (timestamp)|Não|Não|Não|-|Data e hora da última gravação do texto (rascunho ou envio)|
|written_by_id|Inteiro longo (bigint)|Não|Não|Sim (users : id)|-|Presidente que escreveu ou enviou a ata por último; não responde à própria ata|

## minutes_responses

Armazena a resposta de cada pessoa presente à ata em aprovação: aprovação, ou reprovação com o motivo. Uma resposta por pessoa em cada rodada; o reenvio da ata corrigida apaga as respostas da rodada anterior. A exclusão da ata remove as respostas no próprio banco.

|Campo|Tipo|Pode ser nulo|Chave primária|Chave estrangeira|Outros|Descrição|
|--|--|--|--|--|--|--|
|id|Inteiro longo (bigint)|Não|Sim (exclusivo)|Não|Campo identidade (início em 1, incremento em 1)|Identificador único, gerado automaticamente|
|approved|Booleano (boolean)|Não|Não|Não|-|Verdadeiro quando a pessoa aprovou; falso quando reprovou|
|minutes_id|Inteiro longo (bigint)|Não|Não|Sim (meeting_minutes : id)|Único em conjunto com user_id (restrição uq_minutes_response); Exclusão em cascata: ao excluir a linha de meeting_minutes, esta também é excluída|Ata respondida|
|reason|String (varchar de 300 caracteres)|Sim|Não|Não|-|Motivo da reprovação, de até 300 caracteres; obrigatório ao reprovar e nulo ao aprovar|
|responded_at|Data e hora (timestamp)|Não|Não|Não|-|Data e hora da resposta|
|user_id|Inteiro longo (bigint)|Não|Não|Sim (users : id)|Único em conjunto com minutes_id (restrição uq_minutes_response)|Pessoa presente que respondeu|

## meeting_polls

Armazena as votações abertas pelo presidente durante uma reunião. A situação (aberta ou encerrada) e o resultado não são guardados: a votação fica encerrada quando closed_at é preenchido pelo presidente ou quando a reunião termina, e o resultado é calculado a partir dos votos. A exclusão da reunião remove as votações no próprio banco.

|Campo|Tipo|Pode ser nulo|Chave primária|Chave estrangeira|Outros|Descrição|
|--|--|--|--|--|--|--|
|id|Inteiro longo (bigint)|Não|Sim (exclusivo)|Não|Campo identidade (início em 1, incremento em 1)|Identificador único, gerado automaticamente|
|closed_at|Data e hora (timestamp)|Sim|Não|Não|-|Data e hora em que o presidente encerrou a votação; nulo quando ela está aberta ou fechou sozinha no término da reunião|
|closed_by_id|Inteiro longo (bigint)|Sim|Não|Sim (users : id)|-|Presidente que encerrou a votação; nulo quando ela está aberta ou fechou sozinha no término da reunião|
|description|String (varchar de 500 caracteres)|Sim|Não|Não|-|Descrição opcional, de até 500 caracteres|
|meeting_id|Inteiro longo (bigint)|Não|Não|Sim (meetings : id)|Exclusão em cascata: ao excluir a linha de meetings, esta também é excluída|Reunião em que a votação foi aberta|
|opened_at|Data e hora (timestamp)|Não|Não|Não|-|Data e hora da abertura, com a reunião em andamento|
|opened_by_id|Inteiro longo (bigint)|Não|Não|Sim (users : id)|-|Presidente que abriu a votação|
|question|String (varchar de 150 caracteres)|Não|Não|Não|-|Pergunta da votação, de até 150 caracteres|

## poll_votes

Armazena o voto nominal de cada pessoa presente em uma votação. Um voto por pessoa, sem troca. A exclusão da votação remove os votos no próprio banco.

|Campo|Tipo|Pode ser nulo|Chave primária|Chave estrangeira|Outros|Descrição|
|--|--|--|--|--|--|--|
|id|Inteiro longo (bigint)|Não|Sim (exclusivo)|Não|Campo identidade (início em 1, incremento em 1)|Identificador único, gerado automaticamente|
|choice|String (varchar de 10 caracteres)|Não|Não|Não|Valores permitidos: YES, NO, ABSTAIN|`YES` (Sim), `NO` (Não) ou `ABSTAIN` (Abstenção)|
|justification|String (varchar de 280 caracteres)|Sim|Não|Não|-|Justificativa opcional, de até 280 caracteres; só é gravada na abstenção|
|poll_id|Inteiro longo (bigint)|Não|Não|Sim (meeting_polls : id)|Único em conjunto com user_id (restrição uq_poll_vote); Exclusão em cascata: ao excluir a linha de meeting_polls, esta também é excluída|Votação do voto|
|user_id|Inteiro longo (bigint)|Não|Não|Sim (users : id)|Único em conjunto com poll_id (restrição uq_poll_vote)|Pessoa presente que votou|
|voted_at|Data e hora (timestamp)|Não|Não|Não|-|Data e hora do voto|

Voltar para [Documentação](Documentação).
