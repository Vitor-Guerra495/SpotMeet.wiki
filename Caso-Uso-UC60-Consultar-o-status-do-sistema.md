# UC60 – Consultar o status do sistema

Este caso de uso faz parte da área Informações do Sistema e corresponde ao requisito RF20 – Consultar Status do Sistema.

Para maiores informações sobre o requisito, consulte o [RF20](RF20).

## Atores
Administrador do sistema

## Pré-condição
Estar autenticado (caso de uso Autenticar, RF02) com conta de e-mail verificado e perfil global ADMIN ou SYSADMIN, com a aba "Monitoramento" aberta. Servidor em execução com o PostgreSQL acessível.

## Pós-condição
O aplicativo exibe o estado geral (Operacional ou Degradado), o estado de Banco de dados, Rede e Recursos, a versão e o tempo em execução, atualizados a cada 4 segundos. Nada é gravado. Em falha, mantém os últimos dados e exibe o aviso de erro; sem permissão (403), limpa os dados e exibe "Acesso negado pelo servidor. Esta área exige permissão administrativa."

Voltar para [Casos de Uso](Casos-de-Uso).
