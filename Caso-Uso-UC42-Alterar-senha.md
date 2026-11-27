# UC42 – Alterar senha

Este caso de uso faz parte da área Configurações de Usuário e corresponde ao requisito RF14 – Alterar Senha.

Para maiores informações sobre o requisito, consulte o [RF14](RF14).

## Atores
Usuário; Administrador do sistema

## Pré-condição
Estar autenticado com JWT válido e e-mail verificado (o usuário comum troca na aba "Ajustes"; o administrador, que não tem essa aba, troca no cartão "Senha de acesso" da aba "Controles"); conhecer a senha atual, sem pausa por dez falhas de senha atual nos últimos 15 minutos, ou, só o usuário comum, ter acesso à caixa do e-mail da conta para receber o código ("Receber código por e-mail"), sem pausa por dez falhas de código em 15 minutos.

## Pós-condição
Sucesso: users.password guarda o hash da nova senha e users.tokens_valid_after o instante da troca (nenhum JWT anterior vale), PASSWORD_CHANGED (com a senha atual) ou PASSWORD_RESET (com o código) consta em audit_logs, o aviso por e-mail está agendado e o aplicativo volta ao login. Falha: nada é alterado, a sessão continua e a mensagem é exibida.

Voltar para [Casos de Uso](Casos-de-Uso).
