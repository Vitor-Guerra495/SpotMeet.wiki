# UC43 – Recuperar conta

Este caso de uso faz parte da área Configurações de Usuário e corresponde ao requisito RF15 – Recuperar Conta.

Para maiores informações sobre o requisito, consulte o [RF15](RF15).

## Atores
Visitante

## Pré-condição
Não estar autenticado (a recuperação começa em "Esqueci minha senha", na tela de login); conhecer o e-mail de uma conta cadastrada, de qualquer perfil (inclusive ADMIN e SYSADMIN), e ter acesso à caixa desse e-mail.

## Pós-condição
Sucesso: a senha da conta é a nova, o código é apagado, email_verified é verdadeiro, users.tokens_valid_after revoga as sessões anteriores, PASSWORD_RESET consta em audit_logs e o aplicativo volta ao login. Falha: senha e código permanecem como estavam. A solicitação do código responde igual para e-mail cadastrado e não cadastrado.

Voltar para [Casos de Uso](Casos-de-Uso).
