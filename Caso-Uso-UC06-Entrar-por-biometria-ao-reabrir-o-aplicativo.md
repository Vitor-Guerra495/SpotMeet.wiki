# UC06 – Entrar por biometria ao reabrir o aplicativo

Este caso de uso faz parte da área Cadastro de Usuário e corresponde ao requisito RF02 – Autenticar Usuário.

Para maiores informações sobre o requisito, consulte o [RF02](RF02).

## Atores
Usuário; Administrador do sistema

## Pré-condição
Ter a sessão guardada no aparelho, com a biometria habilitada neste aparelho e para este servidor; o aplicativo está bloqueado; o aparelho tem biometria ou PIN configurados.

## Pós-condição
O aplicativo é desbloqueado e a sessão guardada é restaurada, depois de o servidor confirmar o token, sem emitir novo token. Se o aplicativo só estava em segundo plano, a pessoa volta à tela em que estava, com o que tinha digitado; ao reabrir o aplicativo fechado, as telas abrem do começo. Se o servidor recusar o token, a sessão guardada é apagada e o usuário volta à tela de acesso com o aviso "Sessão encerrada".

Voltar para [Casos de Uso](Casos-de-Uso).
