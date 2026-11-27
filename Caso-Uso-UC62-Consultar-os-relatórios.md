# UC62 – Consultar os relatórios

Este caso de uso faz parte da área Informações do Sistema e corresponde ao requisito RF21 – Consultar Relatórios.

Para maiores informações sobre o requisito, consulte o [RF21](RF21).

## Atores
Administrador do sistema

## Pré-condição
Estar autenticado (RF02) com perfil global ADMIN ou SYSADMIN e a aba "Monitoramento" aberta.

## Pós-condição
O aplicativo exibe os totais de usuários, organizações, comissões e registros de auditoria e as 15 atividades mais recentes, com e-mails mascarados e detalhes sanitizados, atualizados a cada 4 segundos. Nada é gravado, nem na auditoria. Em falha, mantém os últimos dados e exibe o aviso de erro.

Voltar para [Casos de Uso](Casos-de-Uso).
