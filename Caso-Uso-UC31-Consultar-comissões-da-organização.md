# UC31 – Consultar comissões da organização

Este caso de uso faz parte da área Cadastro de Comissão e corresponde ao requisito RF10 – Manter Comissão.

Para maiores informações sobre o requisito, consulte o [RF10](RF10).

## Atores
Usuário

## Pré-condição
Estar autenticado e ser integrante da organização (organization_members). O perfil global SYSADMIN também é aceito, apenas pela API.

## Pós-condição
Sucesso: lista das comissões em ordem alfabética, com os integrantes ativos e os vínculos pendentes de cada uma; nada é alterado. Falha (usuário fora da organização): nada é exibido e o aplicativo volta à aba "Minhas".

Voltar para [Casos de Uso](Casos-de-Uso).
