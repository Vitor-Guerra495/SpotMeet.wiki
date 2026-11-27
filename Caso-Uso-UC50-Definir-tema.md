# UC50 – Definir tema

Este caso de uso faz parte da área Configurações de Usuário e corresponde ao requisito RF17 – Definir Tema.

Para maiores informações sobre o requisito, consulte o [RF17](RF17).

## Atores
Usuário

## Pré-condição
Estar autenticado com perfil global USER e a página "Perfil" de "Ajustes" aberta (a prévia só muda as cores do aplicativo; a gravação é feita por "Salvar Alterações").

## Pós-condição
Prévia: o aplicativo exibe o tema escolhido sem gravar nada. Gravação: users.preferred_theme guarda LIGHT ou DARK, PROFILE_UPDATED consta em audit_logs e o tema volta nos próximos acessos. Sair do Perfil sem salvar restaura o último tema gravado.

Voltar para [Casos de Uso](Casos-de-Uso).
