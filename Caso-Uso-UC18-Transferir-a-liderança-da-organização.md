# UC18 – Transferir a liderança da organização

Este caso de uso faz parte da área Cadastro de Usuário e corresponde ao requisito RF05 – Manter Membros da Organização.

Para maiores informações sobre o requisito, consulte o [RF05](RF05).

## Atores
Usuário

## Pré-condição
Estar autenticado; ser o dono atual (organizations.owner_id) de uma organização aprovada; o destino é outro integrante da mesma organização; existe um único vínculo ORG_OWNER, coerente com owner_id. A API aceita também o SYSADMIN, sem uso pelo aplicativo.

## Pós-condição
O destino passa a ser o dono (ORG_OWNER e owner_id), o antigo dono passa a MEMBER e ORGANIZATION_LEADER_CHANGED é gravada. Em caso de falha, nada é alterado.

Voltar para [Casos de Uso](Casos-de-Uso).
