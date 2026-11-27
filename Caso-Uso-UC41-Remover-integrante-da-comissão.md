# UC41 – Remover integrante da comissão

Este caso de uso faz parte da área Cadastro de Comissão e corresponde ao requisito RF13 – Manter Integrantes da Comissão.

Para maiores informações sobre o requisito, consulte o [RF13](RF13).

## Atores
Usuário

## Pré-condição
Estar autenticado e ser líder da organização da comissão. O vínculo do integrante com a comissão deve existir, em qualquer situação, e o usuário deve confirmar o diálogo "Remover vínculo".

## Pós-condição
Sucesso: vínculo removido de committee_members; auditoria COMMITTEE_MEMBER_REMOVED; o integrante deixa de constar na comissão e pode ser convidado de novo (UC34) ou pedir entrada (UC37). Falha ou desistência: nada é removido.

Voltar para [Casos de Uso](Casos-de-Uso).
