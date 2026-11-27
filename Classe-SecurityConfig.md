Define as rotas públicas, a exigência de ADMIN ou SYSADMIN em /api/admin/**, a restrição do Actuator a SYSADMIN e o PasswordEncoder BCrypt de custo 12.

**Camada:** API (configuração). **Arquivo:** [config/SecurityConfig.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/config/SecurityConfig.java#L39).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `jwtAuthFilter` | `JwtAuthFilter` | Filtro que autentica as requisições pelo token JWT. |
| `userDetailsService` | `UserDetailsService` | Dependência `UserDetailsService`: acesso aos registros de `UserDetailsService`. |

## Métodos ou funções declarados

### `securityFilterChain`
Define rotas públicas, perfis exigidos, autenticação sem sessão e o filtro JWT da API. Visibilidade: público.

#### Entrada
- `http: HttpSecurity` (configuração das regras de segurança HTTP)

#### Retorno
- `SecurityFilterChain`: Cadeia de filtros construída com autenticação JWT, regras de rotas e sessão stateless.

### `corsConfigurationSource`
Configura origens, cabeçalhos e métodos permitidos para chamadas ao servidor. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `CorsConfigurationSource`: Fonte de configuração CORS registrada para todas as rotas, com origens/métodos/cabeçalhos permitidos e sem credenciais por cookie.

### `authenticationProvider`
Configura autenticação por conta armazenada e BCrypt, com as verificações de conta habilitada. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `AuthenticationProvider`: DaoAuthenticationProvider configurado com consulta de usuários, BCrypt e checagem de confirmação após validar a senha.

### `authenticationManager`
Expõe o gerenciador que encaminha as credenciais ao provedor de autenticação configurado. Visibilidade: público.

#### Entrada
- `config: AuthenticationConfiguration` (configuração recebida)

#### Retorno
- `AuthenticationManager`: Gerenciador de autenticação fornecido pela configuração do Spring.

### `passwordEncoder`
Cria o codificador BCrypt com custo 12 utilizado para senhas e códigos. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `PasswordEncoder`: Instância BCryptPasswordEncoder com força 12.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
