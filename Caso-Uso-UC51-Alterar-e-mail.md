# UC51 – Alterar e-mail

Este caso de uso faz parte da área Configurações de Usuário e corresponde ao requisito RF18 – Alterar E-mail.

Para maiores informações sobre o requisito, consulte o [RF18](RF18).

## Atores
Usuário

## Pré-condição
Estar autenticado com perfil global USER e e-mail verificado; ter acesso à caixa do e-mail atual e à do novo e-mail; o novo e-mail ser diferente do atual e não pertencer a outra conta; a conta não estar em pausa por dez falhas de código em 15 minutos.

## Pós-condição
Sucesso: users.email é o novo endereço, email_verified é verdadeiro, as colunas temporárias ficam nulas, a sessão do aplicativo usa o novo e-mail e o novo JWT (o anterior deixa de valer) e LGPD_EMAIL_CHANGED consta em audit_logs. Falha: o e-mail da conta permanece o mesmo.

Voltar para [Casos de Uso](Casos-de-Uso).
