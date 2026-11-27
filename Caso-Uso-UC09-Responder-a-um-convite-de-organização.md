# UC09 – Responder a um convite de organização

Este caso de uso faz parte da área Cadastro de Usuário e corresponde ao requisito RF03 – Solicitar Acesso à Organização.

Para maiores informações sobre o requisito, consulte o [RF03](RF03).

## Atores
Usuário

## Pré-condição
Estar autenticado; o convite é do usuário, está PENDING e dentro do prazo de 24 horas; para aceitar, a organização está aprovada e o usuário ainda não é membro.

## Pós-condição
Ao aceitar, o usuário passa a ser MEMBER da organização, o convite fica ACCEPTED, eventual solicitação pendente dele fica APPROVED e ORGANIZATION_INVITATION_ACCEPTED é gravada. Ao recusar, o convite fica REJECTED, sem vínculo, e ORGANIZATION_INVITATION_REJECTED é gravada. Em caso de falha, nada é alterado.

Voltar para [Casos de Uso](Casos-de-Uso).
