# UC54 – Desabilitar o bloqueio biométrico

Este caso de uso faz parte da área Configurações de Usuário e corresponde ao requisito RF36 – Configurar Bloqueio Biométrico.

Para maiores informações sobre o requisito, consulte o [RF36](RF36).

## Atores
Usuário

## Pré-condição
Estar autenticado com perfil global USER (a página "Segurança" fica no menu de "Ajustes"), o bloqueio biométrico habilitado e o aplicativo desbloqueado.

## Pós-condição
Depois da confirmação da biometria, a sessão guardada e a configuração do bloqueio são removidas do aparelho e a chave exibe "Desligado"; o login continua ativo. Sem a confirmação ou em caso de falha, a mensagem é exibida e o bloqueio continua habilitado.

Voltar para [Casos de Uso](Casos-de-Uso).
