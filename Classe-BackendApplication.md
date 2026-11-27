Ponto de entrada do servidor (main) e ApplicationRunner sysAdminBootstrap, que cria a conta do administrador do sistema.

**Camada:** API (entrada). **Arquivo:** [BackendApplication.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/BackendApplication.java#L13).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

### `main`
Inicializa o banco quando necessário e inicia o servidor Spring Boot. Visibilidade: público, estático.

#### Entrada
- `args: String[]` (argumentos recebidos na inicialização do servidor)

#### Retorno
- `void`: sem valor de retorno.

### `sysAdminBootstrap`
Cria a conta inicial de administrador somente quando ela ainda não existe. Visibilidade: público.

#### Entrada
- `repo: UserRepository` (Acesso à tabela users (findByEmail e findByEmailForUpdate, com bloqueio de linha; findInviteCandidates, que busca pessoas para o convite por parte do nome ou do e-mail))
- `encoder: PasswordEncoder` (codificador de senhas BCrypt)

#### Retorno
- `ApplicationRunner`: Callback ApplicationRunner que verifica a conta administrativa inicial e a cria somente se ainda não existir.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
