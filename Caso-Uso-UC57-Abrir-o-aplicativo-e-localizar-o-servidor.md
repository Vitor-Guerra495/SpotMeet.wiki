# UC57 – Abrir o aplicativo e localizar o servidor

Este caso de uso faz parte da área Informações do Sistema e corresponde ao requisito RF19 – Inicializar Sistema.

Para maiores informações sobre o requisito, consulte o [RF19](RF19).

## Atores
Visitante

## Pré-condição
Aplicativo instalado e servidor em execução, alcançável pelo aparelho (mesma rede Wi-Fi para a busca automática, ou endereço informado no rodapé "Servidor"). Não exige sessão: vale com ou sem sessão guardada no aparelho.

## Pós-condição
O endereço do servidor está definido (host salvo, variável de ambiente, servidor do Expo, host encontrado na rede ou padrão da plataforma). Sem sessão guardada no aparelho para esse endereço, a tela de login é exibida com o rodapé "Servidor: host:porta (origem)"; com sessão guardada pela biometria para esse endereço, é exibido o bloqueio por biometria (UC06), e a área principal abre depois do desbloqueio. Se nenhum servidor for encontrado, o login é exibido com "(não encontrado)" e as chamadas ao servidor falham com mensagem de conexão.

Voltar para [Casos de Uso](Casos-de-Uso).
