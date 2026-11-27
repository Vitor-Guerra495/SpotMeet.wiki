# UC02 – Confirmar o e-mail com o código

Este caso de uso faz parte da área Cadastro de Usuário e corresponde ao requisito RF01 – Cadastrar Usuário.

Para maiores informações sobre o requisito, consulte o [RF01](RF01).

## Atores
Visitante

## Pré-condição
Não estar autenticado; existe conta com o e-mail informado, com email_verified = false e código ainda válido; ter o código recebido; há menos de 10 falhas de verificação do mesmo e-mail nos últimos 15 minutos.

## Pós-condição
A conta fica com email_verified = true e sem código; ACCOUNT_VERIFIED gravada; o usuário recebe a sessão e vê a área principal. Em caso de falha, a conta não muda e a mensagem é exibida.

Voltar para [Casos de Uso](Casos-de-Uso).
