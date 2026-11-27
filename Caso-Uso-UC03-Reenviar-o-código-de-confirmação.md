# UC03 – Reenviar o código de confirmação

Este caso de uso faz parte da área Cadastro de Usuário e corresponde ao requisito RF01 – Cadastrar Usuário.

Para maiores informações sobre o requisito, consulte o [RF01](RF01).

## Atores
Visitante

## Pré-condição
Não estar autenticado; informar um e-mail em formato válido. Só há novo envio se existir conta com esse e-mail e email_verified = false.

## Pós-condição
A conta pendente passa a ter um novo código com validade de 5 minutos (o anterior deixa de valer), o e-mail é enviado e VERIFICATION_RESENT é gravada; o botão fica bloqueado por 60 segundos. Para outro e-mail, nada é alterado e a resposta é a mesma.

Voltar para [Casos de Uso](Casos-de-Uso).
