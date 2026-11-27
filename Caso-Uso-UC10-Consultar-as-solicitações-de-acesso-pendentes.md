# UC10 – Consultar as solicitações de acesso pendentes

Este caso de uso faz parte da área Cadastro de Usuário e corresponde ao requisito RF04 – Avaliar Solicitação de Acesso.

Para maiores informações sobre o requisito, consulte o [RF04](RF04).

## Atores
Usuário

## Pré-condição
Estar autenticado e ser dono (ORG_OWNER) ou vice (ORG_VICE_OWNER) da organização; a API aceita também o perfil global SYSADMIN, sem uso pelo aplicativo.

## Pós-condição
Nenhuma alteração; o usuário vê os pedidos com status PENDING da organização. Sem o cargo exigido, vê a mensagem de acesso negado.

Voltar para [Casos de Uso](Casos-de-Uso).
