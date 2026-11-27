# UC61 – Consultar os detalhes de banco, API e recursos

Este caso de uso faz parte da área Informações do Sistema e corresponde ao requisito RF20 – Consultar Status do Sistema.

Para maiores informações sobre o requisito, consulte o [RF20](RF20).

## Atores
Administrador do sistema

## Pré-condição
Estar autenticado com conta de e-mail verificado e perfil global ADMIN ou SYSADMIN, com a aba "Monitoramento" aberta e o servidor em execução com o PostgreSQL acessível (as mesmas condições de UC60); ter tocado no cartão "Banco de dados" ou "Recursos" ou no botão "Detalhes da API".

## Pós-condição
A janela "Detalhes: Banco de dados" exibe nome, versão, tamanho, latência, pool de conexões e, no cartão "Linhas por tabela", o número de linhas de cada uma das 19 tabelas do banco; "Detalhes: API" exibe as métricas da API, e "Detalhes: Recursos", os recursos da JVM, lidos no momento. Campos sem medição aparecem como "Indisponível". Nada é gravado. Em falha, a janela exibe "Não foi possível consultar os detalhes. Tente novamente.". O cartão "Rede" mostra o status já recebido, sem nova consulta.

Voltar para [Casos de Uso](Casos-de-Uso).
