Filtro que valida o JWT e carrega a conta (assinatura, validade, e-mail verificado e corte tokens_valid_after) em cada requisição protegida.

**Camada:** API (segurança). **Arquivo:** [security/JwtAuthFilter.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/security/JwtAuthFilter.java#L25).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `jwtUtil` | `JwtUtil` | Utilitário que emite e valida tokens JWT. |
| `userDetailsService` | `UserDetailsService` | Dependência `UserDetailsService`: acesso aos registros de `UserDetailsService`. |

## Métodos ou funções declarados

### `doFilterInternal`
Lê o JWT do cabeçalho, confere conta e validade, registra a autenticação e continua a cadeia de filtros. Visibilidade: protegido.

#### Entrada
- `request: HttpServletRequest` (Requisição HTTP recebida pelo servidor)
- `response: HttpServletResponse` (Resposta HTTP enviada ao cliente)
- `filterChain: FilterChain` (cadeia que continua o processamento HTTP após a autenticação)

#### Retorno
- `void`: sem valor de retorno.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
