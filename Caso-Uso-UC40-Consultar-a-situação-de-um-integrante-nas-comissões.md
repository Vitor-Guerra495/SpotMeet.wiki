# UC40 – Consultar a situação de um integrante nas comissões

Este caso de uso faz parte da área Cadastro de Comissão e corresponde ao requisito RF13 – Manter Integrantes da Comissão.

Para maiores informações sobre o requisito, consulte o [RF13](RF13).

## Atores
Usuário

## Pré-condição
Estar autenticado e ser integrante da organização (ou SYSADMIN pela API). O integrante consultado deve pertencer à mesma organização.

## Pós-condição
Lista de todas as comissões da organização, em ordem alfabética, com a situação do integrante em cada uma (sem vínculo, convite aguardando aceite, solicitação pendente, ativo ou recusado); nada é alterado. Falha: a janela exibe a mensagem de erro e o botão "Tentar novamente".

Voltar para [Casos de Uso](Casos-de-Uso).
