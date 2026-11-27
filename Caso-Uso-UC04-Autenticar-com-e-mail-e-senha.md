# UC04 – Autenticar com e-mail e senha

Este caso de uso faz parte da área Cadastro de Usuário e corresponde ao requisito RF02 – Autenticar Usuário.

Para maiores informações sobre o requisito, consulte o [RF02](RF02).

## Atores
Visitante

## Pré-condição
Não estar autenticado; existe conta com o e-mail informado e email_verified = true; conhecer a senha; há menos de 10 falhas de login desse e-mail nos últimos 15 minutos.

## Pós-condição
A sessão é iniciada com um token JWT (24 horas por padrão) e o usuário vê a área principal do seu perfil: Reuniões, Organização e Ajustes para USER; abas administrativas para ADMIN e SYSADMIN. Em caso de falha, nenhuma sessão é criada e a mensagem é exibida; conta pendente com a senha correta é levada à confirmação do e-mail (UC02).

Voltar para [Casos de Uso](Casos-de-Uso).
