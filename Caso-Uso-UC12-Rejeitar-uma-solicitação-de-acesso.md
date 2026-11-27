# UC12 – Rejeitar uma solicitação de acesso

Este caso de uso faz parte da área Cadastro de Usuário e corresponde ao requisito RF04 – Avaliar Solicitação de Acesso.

Para maiores informações sobre o requisito, consulte o [RF04](RF04).

## Atores
Usuário

## Pré-condição
Estar autenticado, com o mesmo cargo de UC10; existe a solicitação PENDING.

## Pós-condição
A solicitação fica REJECTED, sem vínculo, e ACCESS_REJECTED é gravada; o solicitante pode pedir de novo (UC07). Em caso de falha, nada é alterado.

Voltar para [Casos de Uso](Casos-de-Uso).
