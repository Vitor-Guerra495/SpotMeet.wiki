# UC38 – Consultar solicitações de entrada em comissão

Este caso de uso faz parte da área Cadastro de Comissão e corresponde ao requisito RF12 – Solicitar Entrada em Comissão.

Para maiores informações sobre o requisito, consulte o [RF12](RF12).

## Atores
Usuário

## Pré-condição
Estar autenticado e ser líder da organização (dono, ORG_VICE_OWNER ou ORG_SUBOWNER, ou SYSADMIN pela API).

## Pós-condição
Lista dos vínculos PENDING_LEADER_APPROVAL de todas as comissões da organização, com solicitante e comissão; nada é alterado. Falha (não é líder): nada é exibido.

Voltar para [Casos de Uso](Casos-de-Uso).
