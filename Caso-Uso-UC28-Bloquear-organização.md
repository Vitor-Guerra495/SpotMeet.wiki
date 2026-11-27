# UC28 – Bloquear organização

Este caso de uso faz parte da área Cadastro de Organização e corresponde ao requisito RF08 – Gerenciar Organizações.

Para maiores informações sobre o requisito, consulte o [RF08](RF08).

## Atores
Administrador do sistema

## Pré-condição
Estar autenticado com perfil global ADMIN ou SYSADMIN. A organização existe e está aprovada (o aplicativo oferece "Bloquear Organização" nesse estado). O motivo tem de 3 a 500 caracteres, sem caracteres de controle.

## Pós-condição
approved igual a false, status BLOCKED e motivo gravado, visível ao dono e aos administradores; integrantes e comissões existentes são mantidos. Auditoria ADMIN_ORGANIZATION_STATUS_CHANGED. Em caso de falha, nada é alterado.

Voltar para [Casos de Uso](Casos-de-Uso).
