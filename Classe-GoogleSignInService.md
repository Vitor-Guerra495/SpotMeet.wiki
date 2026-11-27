Valida o token de identidade do Google e prepara a conta usada para iniciar a sessão do SpotMeet.

**Camada:** API (service). **Arquivo:** [service/GoogleSignInService.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/service/GoogleSignInService.java#L36).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `KEY_LIFETIME` | `Duration` | Prazo de validade do cache de chaves públicas do Google. |
| `KEY_RETRY` | `Duration` | Intervalo mínimo entre renovações das chaves do Google. |
| `FAILURE` | `String` | Mensagem genérica de falha da autenticação Google. |
| `clientId` | `String` | Identificador público do cliente Google autorizado. |
| `keysClient` | `GoogleKeysClient` | Dependência `GoogleKeysClient`: Obtém as chaves públicas usadas para conferir a assinatura do token de identidade do Google. |
| `userRepo` | `UserRepository` | Dependência `UserRepository`: Acesso à tabela users (findByEmail e findByEmailForUpdate, com bloqueio de linha; findInviteCandidates, que busca pessoas para o convite por parte do nome ou do e-mail). |
| `auditLogRepo` | `AuditLogRepository` | Dependência `AuditLogRepository`: Acesso à tabela audit_logs (save, count, findTop100ByOrderByCreatedAtDesc, deleteAllExceptAdminLogs). |
| `passwordEncoder` | `PasswordEncoder` | Codificador BCrypt usado para armazenar e conferir senhas e códigos. |
| `mapper` | `ObjectMapper` | Conversor entre JSON e estruturas Java. |
| `random` | `SecureRandom` | Gerador de aleatoriedade criptográfica. |
| `keys` | `Map<String, PublicKey>` | Chaves públicas do Google em cache. |
| `keysLoadedAt` | `Instant` | Instante da última carga das chaves públicas. |

## Métodos ou funções declarados

### `isEnabled`
Indica se há um identificador de cliente Google configurado. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: True quando o clientId configurado não está em branco; false caso contrário.

### `getClientId`
Retorna o campo `clientId`: identificador público do cliente Google autorizado. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Identificador do cliente Google configurado; texto vazio indica recurso desabilitado.

### `signIn`
Valida a identidade Google e retorna a conta local; a sessão JWT é emitida pelo AuthController. Visibilidade: público.

#### Entrada
- `idToken: String` (token de identidade fornecido pelo Google)

#### Retorno
- `User`: Conta local correspondente à identidade Google validada, existente ou criada/confirmada durante o acesso; não é o JWT da sessão.

### `verify`
Confere assinatura, emissor, público, validade e e-mail confirmado do token de identidade Google. Visibilidade: privado.

#### Entrada
- `idToken: String` (token de identidade fornecido pelo Google)

#### Retorno
- `Claims`: Claims do token Google após validar assinatura, emissor, público e e-mail confirmado; lança exceção se a validação falhar.

### `keyFor`
Obtém a chave pública indicada pelo token, renovando o cache quando necessário. Visibilidade: privado.

#### Entrada
- `kid: String` (identificador da chave pública de assinatura do Google)

#### Retorno
- `PublicKey`: Chave pública correspondente ao kid, usando o cache renovável; null quando o identificador não estiver no conjunto de chaves.

### `findOrCreateUser`
Localiza a conta, criando-a ou confirmando a pendente quando necessário; neste caso redefine a senha local, atualiza o corte de tokens e registra auditoria. Visibilidade: privado.

#### Entrada
- `email: String` (e-mail da conta Google, confirmado no token de identidade)
- `googleName: String` (nome informado pela conta Google)

#### Retorno
- `User`: Conta local existente ou recém-criada; uma conta pendente é confirmada e salva antes de retornar.

### `displayName`
Escolhe e normaliza o nome da conta Google para o cadastro local. Visibilidade: privado.

#### Entrada
- `googleName: String` (nome informado pela conta Google)
- `email: String` (e-mail da conta Google, confirmado no token de identidade)

#### Retorno
- `String`: Nome normalizado e limitado a cem caracteres; se faltar nome, utiliza a parte do e-mail anterior ao @.

### `randomSecret`
Gera um segredo aleatório para a senha local de uma conta criada pelo Google. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Texto Base64 URL sem preenchimento que representa 32 bytes aleatórios.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
