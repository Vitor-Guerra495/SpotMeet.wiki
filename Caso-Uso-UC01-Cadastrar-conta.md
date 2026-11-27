# UC01 – Cadastrar conta

Este caso de uso faz parte da área Cadastro de Usuário e corresponde ao requisito RF01 – Cadastrar Usuário.

Para maiores informações sobre o requisito, consulte o [RF01](RF01).

## Atores
Visitante

## Pré-condição
Não estar autenticado; não existe conta verificada (email_verified = true) com o e-mail informado.

## Pós-condição
Existe em users uma conta com email_verified = false, senha em hash e código de 6 dígitos válido por 5 minutos, enviado ao e-mail; USER_REGISTERED gravada. Se a conta já era pendente, nome, senha e código foram substituídos. Em caso de falha, nada é gravado e a mensagem é exibida.

Voltar para [Casos de Uso](Casos-de-Uso).
