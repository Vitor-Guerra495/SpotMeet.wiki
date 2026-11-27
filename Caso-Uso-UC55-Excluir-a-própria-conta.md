# UC55 – Excluir a própria conta

Este caso de uso faz parte da área Configurações de Usuário e corresponde ao requisito RF50 – Excluir Conta.

Para maiores informações sobre o requisito, consulte o [RF50](RF50).

## Atores
Usuário

## Pré-condição
Estar autenticado com perfil global USER e a página "Segurança" de "Ajustes" aberta; digitar EXCLUIR no campo "Digite EXCLUIR para confirmar"; não ser dono de nenhuma organização; com o bloqueio biométrico habilitado, confirmar a biometria do aparelho.

## Pós-condição
Sucesso: a linha da conta em users está anonimizada (nome "Usuário excluído", e-mail excluido-{id}@spotmeet.invalid, deleted_at preenchido, email_verified falso e tokens_valid_after no instante da exclusão, de modo que nenhum JWT anterior vale), os pedidos e convites pendentes, os convites de reuniões que ainda não começaram e a foto foram apagados, ACCOUNT_DELETED consta em audit_logs e o aplicativo volta ao login. Falha: nada é alterado, a sessão continua e a mensagem aparece abaixo do campo de confirmação.

Voltar para [Casos de Uso](Casos-de-Uso).
