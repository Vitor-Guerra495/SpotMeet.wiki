# UC37 – Solicitar entrada em comissão

Este caso de uso faz parte da área Cadastro de Comissão e corresponde ao requisito RF12 – Solicitar Entrada em Comissão.

Para maiores informações sobre o requisito, consulte o [RF12](RF12).

## Atores
Usuário

## Pré-condição
Estar autenticado e ser integrante da organização da comissão, sem vínculo ACTIVE nem solicitação PENDING_LEADER_APPROVAL com ela.

## Pós-condição
Sucesso: vínculo PENDING_LEADER_APPROVAL (papel MEMBER) criado ou reaberto, se estava DECLINED; se havia convite PENDING_USER_ACCEPTANCE, o vínculo passa direto para ACTIVE; auditoria COMMITTEE_JOIN_REQUESTED apenas quando o vínculo é novo. Falha: nada é alterado.

Voltar para [Casos de Uso](Casos-de-Uso).
