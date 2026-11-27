# UC25 – Consultar organizações pendentes

Este caso de uso faz parte da área Cadastro de Organização e corresponde ao requisito RF08 – Gerenciar Organizações.

Para maiores informações sobre o requisito, consulte o [RF08](RF08).

## Atores
Administrador do sistema

## Pré-condição
Estar autenticado com perfil global ADMIN ou SYSADMIN.

## Pós-condição
Fila das organizações com approved igual a false e status PENDING ou nulo, incluindo as reenviadas pelo dono, com a justificativa e o motivo da recusa anterior. Nada é alterado.

Voltar para [Casos de Uso](Casos-de-Uso).
