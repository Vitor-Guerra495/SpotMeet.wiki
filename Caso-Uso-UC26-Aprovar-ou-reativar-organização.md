# UC26 – Aprovar ou reativar organização

Este caso de uso faz parte da área Cadastro de Organização e corresponde ao requisito RF08 – Gerenciar Organizações.

Para maiores informações sobre o requisito, consulte o [RF08](RF08).

## Atores
Administrador do sistema

## Pré-condição
Estar autenticado com perfil global ADMIN ou SYSADMIN. A organização existe e está com approved igual a false (PENDING, REJECTED ou BLOCKED).

## Pós-condição
approved igual a true, status APPROVED e motivo apagado; a organização volta a aceitar solicitações de acesso, convites e comissões. Auditoria ADMIN_ORGANIZATION_APPROVED (fila) ou ADMIN_ORGANIZATION_STATUS_CHANGED (lista geral). Em caso de falha, nada é alterado.

Voltar para [Casos de Uso](Casos-de-Uso).
