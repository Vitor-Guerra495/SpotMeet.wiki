# UC23 – Transferir a liderança de uma organização pelo painel administrativo

Este caso de uso faz parte da área Cadastro de Organização e corresponde ao requisito RF07 – Manter Organização.

Para maiores informações sobre o requisito, consulte o [RF07](RF07).

## Atores
Administrador do sistema

## Pré-condição
Estar autenticado com perfil global SYSADMIN (a transferência feita pelo próprio dono é o caso de uso UC18). A organização está aprovada e o destino é outro integrante atual da mesma organização.

## Pós-condição
O destino passa a ORG_OWNER e a owner_id; o antigo dono passa a MEMBER, mantendo o perfil global e o estado da organização. Auditoria ORGANIZATION_LEADER_CHANGED. Em caso de falha, nada é alterado.

Voltar para [Casos de Uso](Casos-de-Uso).
