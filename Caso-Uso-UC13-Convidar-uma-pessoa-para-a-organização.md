# UC13 – Convidar uma pessoa para a organização

Este caso de uso faz parte da área Cadastro de Usuário e corresponde ao requisito RF04 – Avaliar Solicitação de Acesso.

Para maiores informações sobre o requisito, consulte o [RF04](RF04).

## Atores
Usuário

## Pré-condição
Estar autenticado e ter a conta verificada; ser dono ou vice de organização aprovada; o convidado tem conta verificada, não pertence à organização e não tem convite pendente dentro do prazo.

## Pós-condição
Existe em organization_invitations um convite PENDING do convidado, com validade de 24 horas, e ORGANIZATION_INVITATION_SENT foi gravada; o aviso por e-mail é agendado para envio assíncrono após o commit, sem esperar o SMTP. O convidado responde pelo aplicativo. Em caso de falha, nada é gravado.

Voltar para [Casos de Uso](Casos-de-Uso).
