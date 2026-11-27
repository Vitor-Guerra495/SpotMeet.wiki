# UC34 – Convidar integrante para comissão

Este caso de uso faz parte da área Cadastro de Comissão e corresponde ao requisito RF11 – Convidar Membro para Comissão.

Para maiores informações sobre o requisito, consulte o [RF11](RF11).

## Atores
Usuário

## Pré-condição
Estar autenticado e ser líder da organização da comissão. O convidado é escolhido na lista "Convidar integrantes" da comissão, que traz só os integrantes da organização sem vínculo ou com vínculo recusado; pela API, o convidado deve ser integrante da organização e não pode ter vínculo ACTIVE nem convite PENDING_USER_ACCEPTANCE com a comissão.

## Pós-condição
Sucesso: vínculo PENDING_USER_ACCEPTANCE (papel MEMBER, invited_by_id do líder) criado ou reaberto, se estava DECLINED; se havia PENDING_LEADER_APPROVAL, o vínculo passa direto para ACTIVE; auditoria COMMITTEE_INVITATION_SENT. Falha: nada é alterado.

Voltar para [Casos de Uso](Casos-de-Uso).
