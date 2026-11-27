# UC05 – Autenticar com Google

Este caso de uso faz parte da área Cadastro de Usuário e corresponde ao requisito RF02 – Autenticar Usuário.

Para maiores informações sobre o requisito, consulte o [RF02](RF02).

## Atores
Visitante

## Pré-condição
Não estar autenticado; usar o APK Android com o módulo nativo e com o pacote e a assinatura SHA-1 cadastrados no Google Cloud; ter conta Google e Google Play Services; servidor com ID do cliente Web configurado; aparelho e servidor com acesso à internet. Não é necessário ter conta local anterior.

## Pós-condição
A identidade Google é conferida pelo servidor e a sessão JWT do SpotMeet é iniciada. E-mail novo cria conta USER confirmada; conta local confirmada é reutilizada sem alteração; conta pendente é confirmada com substituição da senha e invalidação dos tokens anteriores. Em caso de falha ou cancelamento, nenhuma sessão é iniciada.

Voltar para [Casos de Uso](Casos-de-Uso).
