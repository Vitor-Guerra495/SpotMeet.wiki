# UC52 – Habilitar o bloqueio biométrico

Este caso de uso faz parte da área Configurações de Usuário e corresponde ao requisito RF36 – Configurar Bloqueio Biométrico.

Para maiores informações sobre o requisito, consulte o [RF36](RF36).

## Atores
Usuário; Administrador do sistema

## Pré-condição
Estar autenticado, na página "Segurança" de "Ajustes" (perfil global USER) ou no convite "Deseja habilitar a biometria?" exibido depois do login (qualquer perfil), ou automaticamente no primeiro login depois de uma troca de senha na página "Segurança" com a biometria habilitada (RF14); usar o aplicativo Android ou iOS em aparelho com armazenamento seguro e biometria forte cadastrada (o Face ID não funciona no Expo Go); o servidor confirmar a sessão.

## Pós-condição
O token da sessão, o identificador do usuário e o servidor ficam guardados no armazenamento seguro do aparelho, o prazo do bloqueio fica gravado e a chave exibe "Habilitado". Em caso de falha, nada é guardado, a chave continua "Desligado" e a mensagem é exibida.

Voltar para [Casos de Uso](Casos-de-Uso).
