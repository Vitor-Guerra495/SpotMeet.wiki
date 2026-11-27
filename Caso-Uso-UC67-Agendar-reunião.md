# UC67 – Agendar reunião

Este caso de uso faz parte da área Reuniões e Lista de Presença e corresponde ao requisito RF25 – Agendar Reunião.

Para maiores informações sobre o requisito, consulte o [RF25](RF25).

## Atores
Usuário

## Pré-condição
Estar autenticado; ser o presidente (integrante ativo com papel COMMITTEE_ADMIN) de uma comissão de organização aprovada; a comissão não ter uma reunião não cancelada com o mesmo título, início e término.

## Pós-condição
Reunião criada com situação "Agendada" (ou "Em andamento" no dia inteiro que começa hoje) e um convite pendente para cada convidado (o presidente já aceito); o envio dos convites por e-mail é agendado para depois do commit; a auditoria é registrada.

Voltar para [Casos de Uso](Casos-de-Uso).
