# UC56 – Iniciar o servidor

Este caso de uso faz parte da área Informações do Sistema e corresponde ao requisito RF19 – Inicializar Sistema.

Para maiores informações sobre o requisito, consulte o [RF19](RF19).

## Atores
Administrador do sistema

## Pré-condição
Ter acesso ao computador do servidor; não exige sessão no aplicativo. Servidor PostgreSQL em execução e acessível pela URL de DB_URL, com usuário e senha que permitam conectar ao banco "postgres" e, se o banco ainda não existir, criar bancos. Arquivo backend/.env (ou variáveis de ambiente) com DB_PASSWORD e JWT_SECRET válidos e porta SERVER_PORT livre.

## Pós-condição
O banco e as tabelas existem e estão atualizados, sem perda de dados. A conta sysadmin@spotmeet.com existe (criada agora com perfil SYSADMIN, ou já existente e inalterada) e o servidor atende na porta SERVER_PORT. Se o banco não puder ser acessado, o servidor não conclui a inicialização e o erro fica no console.

Voltar para [Casos de Uso](Casos-de-Uso).
