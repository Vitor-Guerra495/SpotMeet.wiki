# UC33 – Excluir comissão

Este caso de uso faz parte da área Cadastro de Comissão e corresponde ao requisito RF10 – Manter Comissão.

Para maiores informações sobre o requisito, consulte o [RF10](RF10).

## Atores
Usuário

## Pré-condição
Estar autenticado e ser líder da organização (o aplicativo oferece o botão ao dono e ao vice-líder; a API aceita também o subdono e o SYSADMIN). A comissão deve existir e o usuário deve confirmar no diálogo "Excluir comissão".

## Pós-condição
Sucesso: comissão e todos os seus vínculos (ativos, convites e solicitações pendentes, recusados) removidos; auditoria COMMITTEE_DELETED; a comissão some da lista. Falha ou desistência no diálogo: nada é removido.

Voltar para [Casos de Uso](Casos-de-Uso).
