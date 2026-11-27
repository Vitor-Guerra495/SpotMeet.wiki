# UC11 – Aprovar uma solicitação de acesso

Este caso de uso faz parte da área Cadastro de Usuário e corresponde ao requisito RF04 – Avaliar Solicitação de Acesso.

Para maiores informações sobre o requisito, consulte o [RF04](RF04).

## Atores
Usuário

## Pré-condição
Estar autenticado, com o mesmo cargo de UC10; existe a solicitação PENDING; a organização está aprovada.

## Pós-condição
A solicitação fica APPROVED, o solicitante passa a ser MEMBER da organização e ACCESS_APPROVED é gravada. Em caso de falha, nada é alterado.

Voltar para [Casos de Uso](Casos-de-Uso).
