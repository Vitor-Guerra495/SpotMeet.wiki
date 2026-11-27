# UC29 – Pedir reavaliação de organização recusada

Este caso de uso faz parte da área Cadastro de Organização e corresponde ao requisito RF07 – Manter Organização.

Para maiores informações sobre o requisito, consulte o [RF07](RF07).

## Atores
Usuário

## Pré-condição
Estar autenticado; ser o dono (owner_id) de uma organização recusada (status REJECTED) cuja reavaliação ainda não foi usada (resubmitted_at nulo). A justificativa tem de 3 a 500 caracteres, sem caracteres de controle.

## Pós-condição
Organização volta a PENDING, com a justificativa e a data do reenvio gravadas e o motivo anterior mantido, e retorna à fila de Aprovações; não pode ser reenviada outra vez. Auditoria ORGANIZATION_RESUBMITTED. Em caso de falha, nada é alterado.

Voltar para [Casos de Uso](Casos-de-Uso).
