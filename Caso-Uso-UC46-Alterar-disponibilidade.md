# UC46 – Alterar disponibilidade

Este caso de uso faz parte da área Configurações de Usuário e corresponde ao requisito RF16 – Alterar Dados Pessoais.

Para maiores informações sobre o requisito, consulte o [RF16](RF16).

## Atores
Usuário

## Pré-condição
Estar autenticado com perfil global USER, o perfil carregado e o menu de "Ajustes" aberto (grupo "STATUS DE PRESENÇA", abaixo do grupo "CONTA"); tocar numa opção diferente da marcada.

## Pós-condição
users.availability_status guarda Presente, Ausente ou Ocupado (PRESENT, AWAY ou BUSY), gravado no toque, sem botão de salvar (a mesma requisição reenvia o tema salvo, sem mudança); PROFILE_UPDATED consta em audit_logs e os demais integrantes passam a ver o novo status na página "Membros" da organização. Falha: nada é gravado e a mensagem aparece abaixo das opções.

Voltar para [Casos de Uso](Casos-de-Uso).
