# UC30 – Cadastrar comissão

Este caso de uso faz parte da área Cadastro de Comissão e corresponde ao requisito RF09 – Cadastrar Comissão.

Para maiores informações sobre o requisito, consulte o [RF09](RF09).

## Atores
Usuário

## Pré-condição
Estar autenticado e ser dono da organização (organizations.owner_id) ou ter papel ORG_OWNER, ORG_VICE_OWNER ou ORG_SUBOWNER nela. A organização deve estar aprovada (approved = true, status APPROVED) e não pode haver outra comissão com o mesmo nome nela, sem diferenciar maiúsculas, minúsculas e espaços extras. O perfil global SYSADMIN também é aceito, apenas pela API.

## Pós-condição
Sucesso: comissão gravada em committees, sem integrantes, com o nome normalizado; auditoria COMMITTEE_CREATED; a comissão aparece na lista da organização com "0 ativos" e "0 pendentes". Falha: nada é gravado e o aplicativo exibe a mensagem do servidor.

Voltar para [Casos de Uso](Casos-de-Uso).
