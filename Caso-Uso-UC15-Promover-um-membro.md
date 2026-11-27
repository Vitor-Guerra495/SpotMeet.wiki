# UC15 – Promover um membro

Este caso de uso faz parte da área Cadastro de Usuário e corresponde ao requisito RF05 – Manter Membros da Organização.

Para maiores informações sobre o requisito, consulte o [RF05](RF05).

## Atores
Usuário

## Pré-condição
Estar autenticado; ser dono ou vice para promover MEMBER a ORG_SUBOWNER; ser dono para promover ORG_SUBOWNER a ORG_VICE_OWNER; o alvo é integrante e não é o dono.

## Pós-condição
O alvo tem o novo cargo em organization_members e ROLE_PROMOTED_SUBOWNER ou ROLE_PROMOTED_VICE_OWNER é gravada. Em caso de falha, nada é alterado.

Voltar para [Casos de Uso](Casos-de-Uso).
