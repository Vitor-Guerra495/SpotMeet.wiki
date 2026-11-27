Carrega a conta pelo e-mail para a autenticação e para o filtro de token.

**Camada:** API (segurança). **Arquivo:** [security/UserDetailsServiceImpl.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/security/UserDetailsServiceImpl.java#L15).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `userRepository` | `UserRepository` | Dependência `UserRepository`: Acesso à tabela users (findByEmail e findByEmailForUpdate, com bloqueio de linha; findInviteCandidates, que busca pessoas para o convite por parte do nome ou do e-mail). |

## Métodos ou funções declarados

### `loadUserByUsername`
Localiza a conta pelo e-mail e fornece seus dados ao mecanismo de autenticação do Spring Security. Visibilidade: público.

#### Entrada
- `email: String` (e-mail da conta que está entrando ou que está no token, usado pelo Spring Security como nome de usuário)

#### Retorno
- `UserDetails`: Conta User usada como UserDetails, localizada pelo e-mail; lança UsernameNotFoundException se não existir.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
