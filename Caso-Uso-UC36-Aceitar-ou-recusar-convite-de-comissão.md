# UC36 – Aceitar ou recusar convite de comissão

Este caso de uso faz parte da área Cadastro de Comissão e corresponde ao requisito RF11 – Convidar Membro para Comissão.

Para maiores informações sobre o requisito, consulte o [RF11](RF11).

## Atores
Usuário

## Pré-condição
Estar autenticado e ter vínculo PENDING_USER_ACCEPTANCE com a comissão.

## Pós-condição
Sucesso: vínculo ACTIVE (aceite) ou DECLINED (recusa), com responded_at; auditoria COMMITTEE_INVITATION_ACCEPTED ou COMMITTEE_INVITATION_DECLINED. Falha (sem convite ou já respondido): nada é alterado.

Voltar para [Casos de Uso](Casos-de-Uso).
