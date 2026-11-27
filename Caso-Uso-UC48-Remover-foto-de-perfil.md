# UC48 – Remover foto de perfil

Este caso de uso faz parte da área Configurações de Usuário e corresponde ao requisito RF16 – Alterar Dados Pessoais.

Para maiores informações sobre o requisito, consulte o [RF16](RF16).

## Atores
Usuário

## Pré-condição
Estar autenticado com perfil global USER, ter foto salva (só então o botão "Remover foto" é exibido) e confirmar a remoção.

## Pós-condição
O registro da foto deixou de existir em user_profile_photos, PROFILE_PHOTO_REMOVED consta em audit_logs e a tela exibe o avatar com as iniciais do nome. Falha: a foto permanece.

Voltar para [Casos de Uso](Casos-de-Uso).
