# UC07 – Solicitar acesso a uma organização pela chave

Este caso de uso faz parte da área Cadastro de Usuário e corresponde ao requisito RF03 – Solicitar Acesso à Organização.

Para maiores informações sobre o requisito, consulte o [RF03](RF03).

## Atores
Usuário

## Pré-condição
Estar autenticado; existe organização aprovada com a chave informada, digitada ou preenchida ao tocar na organização da lista "ORGANIZAÇÕES NA LISTA"; o usuário não é o dono nem membro dela e não tem solicitação pendente para ela.

## Pós-condição
Existe em access_requests uma solicitação PENDING do usuário para a organização (nova ou reaberta) e ACCESS_REQUESTED foi gravada; o usuário ainda não é membro. Em caso de falha, nada é gravado e a mensagem é exibida.

Voltar para [Casos de Uso](Casos-de-Uso).
