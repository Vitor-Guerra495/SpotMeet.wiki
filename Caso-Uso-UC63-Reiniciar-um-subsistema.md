# UC63 – Reiniciar um subsistema

Este caso de uso faz parte da área Informações do Sistema e corresponde ao requisito RF22 – Reiniciar Subsistemas.

Para maiores informações sobre o requisito, consulte o [RF22](RF22).

## Atores
Administrador do sistema

## Pré-condição
Estar autenticado (RF02) com perfil global ADMIN ou SYSADMIN, na aba "Controles", com um subsistema selecionado ("Banco de dados" ou "Recursos"). Servidor em execução com o PostgreSQL acessível.

## Pós-condição
O subsistema escolhido foi reiniciado (conexões do pool renovadas e testadas, ou coleta de memória solicitada) e o registro ADMIN_SYSTEM_RESTART foi gravado com o motivo. O aplicativo fecha a janela, exibe "Solicitação aceita" e atualiza o Monitoramento. Em falha, nada é gravado em audit_logs e a janela permanece aberta com a mensagem de erro.

Voltar para [Casos de Uso](Casos-de-Uso).
