# UC16 – Rebaixar um membro

Este caso de uso faz parte da área Cadastro de Usuário e corresponde ao requisito RF05 – Manter Membros da Organização.

Para maiores informações sobre o requisito, consulte o [RF05](RF05).

## Atores
Usuário

## Pré-condição
Estar autenticado; ser dono para rebaixar ORG_VICE_OWNER a ORG_SUBOWNER; ser dono ou vice para rebaixar ORG_SUBOWNER a MEMBER; o alvo é integrante e não é o dono.

## Pós-condição
O alvo tem o novo cargo e ROLE_DEMOTED_SUBOWNER ou ROLE_DEMOTED_MEMBER é gravada. Em caso de falha, nada é alterado.

Voltar para [Casos de Uso](Casos-de-Uso).
