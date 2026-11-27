# UC32 – Editar comissão

Este caso de uso faz parte da área Cadastro de Comissão e corresponde ao requisito RF10 – Manter Comissão.

Para maiores informações sobre o requisito, consulte o [RF10](RF10).

## Atores
Usuário

## Pré-condição
Estar autenticado e ser líder da organização (dono, ORG_VICE_OWNER ou ORG_SUBOWNER, ou SYSADMIN pela API). A comissão deve existir e o novo nome não pode pertencer a outra comissão da mesma organização.

## Pós-condição
Sucesso: nome e descrição atualizados em committees; organização e vínculos mantidos; auditoria COMMITTEE_UPDATED. Falha: nada é alterado e o aplicativo exibe a mensagem do servidor.

Voltar para [Casos de Uso](Casos-de-Uso).
