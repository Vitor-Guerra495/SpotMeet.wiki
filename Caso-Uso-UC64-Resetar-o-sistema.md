# UC64 – Resetar o sistema

Este caso de uso faz parte da área Informações do Sistema e corresponde ao requisito RF23 – Resetar Sistema.

Para maiores informações sobre o requisito, consulte o [RF23](RF23).

## Atores
Administrador do sistema

## Pré-condição
Estar autenticado (RF02) com perfil global ADMIN ou SYSADMIN, na aba "Controles". A conta que executa é a única que será preservada: qualquer outra conta, inclusive de outro administrador, será excluída. Conhecer e digitar o texto CONFIRM_FULL_RESET.

## Pós-condição
Organizações, comissões, integrantes, solicitações, convites e todas as outras contas foram excluídos, e permanecem só a conta do executor e os registros de auditoria dele (mais o novo ADMIN_SYSTEM_FULL_RESET). Todas as sessões foram invalidadas, o aplicativo volta ao login e exibe "Reset concluído". Em falha, nada é alterado, a sessão continua e a janela exibe a mensagem de erro.

Voltar para [Casos de Uso](Casos-de-Uso).
