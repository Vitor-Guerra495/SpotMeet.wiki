# UC45 – Alterar nome e biografia

Este caso de uso faz parte da área Configurações de Usuário e corresponde ao requisito RF16 – Alterar Dados Pessoais.

Para maiores informações sobre o requisito, consulte o [RF16](RF16).

## Atores
Usuário

## Pré-condição
Estar autenticado com perfil global USER e o perfil carregado; nome de 2 a 100 caracteres (sem espaços nas pontas) e biografia de até 500 caracteres.

## Pós-condição
users.name e users.bio estão atualizados, o nome da sessão do aplicativo é o confirmado pela API e PROFILE_UPDATED consta em audit_logs. Falha: nada é gravado e a mensagem aparece sob o campo.

Voltar para [Casos de Uso](Casos-de-Uso).
