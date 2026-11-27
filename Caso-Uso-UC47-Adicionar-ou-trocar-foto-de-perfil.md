# UC47 – Adicionar ou trocar foto de perfil

Este caso de uso faz parte da área Configurações de Usuário e corresponde ao requisito RF16 – Alterar Dados Pessoais.

Para maiores informações sobre o requisito, consulte o [RF16](RF16).

## Atores
Usuário

## Pré-condição
Estar autenticado com perfil global USER e e-mail verificado; escolher a imagem na Galeria ou na Câmera (esta exige a permissão de câmera do aparelho) e ver a prévia.

## Pós-condição
user_profile_photos tem um registro da conta com a imagem JPEG quadrada normalizada e uma nova version, PROFILE_PHOTO_UPDATED consta em audit_logs e a tela exibe a foto. Falha: a foto anterior permanece e a mensagem é exibida.

Voltar para [Casos de Uso](Casos-de-Uso).
