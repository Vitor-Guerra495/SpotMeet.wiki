# UC19 – Cadastrar organização

Este caso de uso faz parte da área Cadastro de Organização e corresponde ao requisito RF06 – Cadastrar Organização.

Para maiores informações sobre o requisito, consulte o [RF06](RF06).

## Atores
Usuário

## Pré-condição
Estar autenticado (sessão válida, conta com e-mail verificado). O nome e a chave informados não coincidem, ignorando maiúsculas e espaços extras, com os de nenhuma organização existente, e o CNPJ, se informado, não pertence a outra organização.

## Pós-condição
Organização gravada com approved igual a false, status PENDING e a escolha de aparecer ou não na lista de organizações (listed), tendo o usuário como dono (ORG_OWNER), e exibida em "Minhas" com o selo "Pendente". Auditoria ORGANIZATION_CREATED. Em caso de falha, nada é gravado e a tela exibe a mensagem.

Voltar para [Casos de Uso](Casos-de-Uso).
