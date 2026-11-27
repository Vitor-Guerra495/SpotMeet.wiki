# UC115 – Consultar os tópicos por perfil

Este caso de uso faz parte da área Manual de Utilização e corresponde ao requisito RF48 – Consultar a Ajuda.

Para maiores informações sobre o requisito, consulte o [RF48](RF48).

## Atores
Usuário; Administrador do sistema

## Pré-condição
Usuário: estar autenticado com perfil global USER e abrir "Ajustes" > "Ajuda"; Ajustes ter carregado o perfil. Administrador do sistema: estar autenticado com perfil ADMIN ou SYSADMIN e tocar no botão "Ajuda" (ícone de interrogação) do cabeçalho de uma das telas de administração.

## Pós-condição
São exibidos os perfis que a pessoa pode ver, com a quantidade de tópicos. Para o usuário, "Primeiros Passos" (aberto) e "Membro", mais "Presidente da comissão" se ele preside alguma comissão e "Líderes da organização" se é dono, vice-líder ou subdono de alguma organização, e por último "Problemas e soluções"; sem conexão com o servidor, só "Primeiros Passos", "Membro" e "Problemas e soluções", com o aviso "Sem conexão com o servidor." e o botão "Tentar Novamente". Para o administrador, só "Administrador do sistema", aberto, numa janela "Ajuda". Tocar num perfil abre a lista dos seus tópicos e fecha a anterior. Nada é gravado.

Voltar para [Casos de Uso](Casos-de-Uso).
