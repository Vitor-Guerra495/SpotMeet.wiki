# UC27 – Recusar organização

Este caso de uso faz parte da área Cadastro de Organização e corresponde ao requisito RF08 – Gerenciar Organizações.

Para maiores informações sobre o requisito, consulte o [RF08](RF08).

## Atores
Administrador do sistema

## Pré-condição
Estar autenticado com perfil global ADMIN ou SYSADMIN. A organização existe e está pendente (o aplicativo oferece "Recusar" na fila). O motivo tem de 3 a 500 caracteres, sem caracteres de controle.

## Pós-condição
approved igual a false, status REJECTED e motivo gravado, visível ao dono e aos administradores; se a organização já tinha sido reenviada, a recusa é definitiva. Auditoria ADMIN_ORGANIZATION_REJECTED. Em caso de falha, nada é alterado.

Voltar para [Casos de Uso](Casos-de-Uso).
