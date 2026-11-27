Rotas públicas de autenticação: cadastro, e-mail e senha, configuração e acesso Google, confirmação e reenvio de código e recuperação de conta; emite a sessão JWT e converte falhas.

**Camada:** API (controller). **Arquivo:** [controller/AuthController.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/controller/AuthController.java#L40).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `userService` | `UserService` | Dependência `UserService`: Regras de troca de senha, recuperação, perfil e tema e troca de e-mail; geração, hash e validade dos códigos. |
| `authenticationManager` | `AuthenticationManager` | Serviço do Spring Security que autentica e-mail e senha. |
| `jwtUtil` | `JwtUtil` | Utilitário que emite e valida tokens JWT. |
| `attempts` | `AuthenticationAttempts` | Controle das tentativas de autenticação. |
| `googleSignIn` | `GoogleSignInService` | Dependência `GoogleSignInService`: Valida o token de identidade do Google e prepara a conta usada para iniciar a sessão do SpotMeet. |

## Métodos ou funções declarados

### `register`
Recebe POST no caminho `/register` do controller e encaminha a operação a `userService.registerUser`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `dto: RegisterRequestDTO` (Entrada do cadastro: nome, e-mail e senha, com as regras de validação)

#### Retorno
- `ResponseEntity<?>`: HTTP 201 com JSON success=true, message, email, name e emailVerified=false; IllegalArgumentException produz 409 com success=false e message.

### `login`
Recebe POST no caminho `/login` do controller, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `dto: LoginRequestDTO` (Entrada do login: e-mail e senha)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com AuthResponseDTO (token, role, name, email, userId, emailVerified); conta não confirmada produz 403 com error=EMAIL_NOT_VERIFIED, message e email; credenciais recusadas produzem 401 com error=BAD_CREDENTIALS e message. O limite de tentativas segue o tratador global de 429.

### `verifyEmail`
Recebe POST no caminho `/verify-email` do controller e encaminha a operação a `userService.verifyEmail`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `dto: VerifyEmailDTO` (Entrada da confirmação: e-mail e código de 6 dígitos)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com success=true, message e os campos de sessão token, role, name, email, userId e emailVerified; código recusado por IllegalArgumentException produz 400 com success=false e message. Limite de tentativas segue o tratador global de 429.

### `googleStatus`
Recebe GET no caminho `/google/status` do controller, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Map<String, Object>`: JSON HTTP 200 com enabled e clientId; clientId é null quando o login Google não está configurado.

### `googleSignIn`
Recebe POST no caminho `/google` do controller, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `dto: GoogleSignInDTO` (Recebe o token de identidade obtido pelo aplicativo no login com Google)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com AuthResponseDTO (JWT e identificação da conta); IllegalStateException produz 503 e IllegalArgumentException produz 401, ambos com success=false e message.

### `createSession`
Gera o JWT da conta autenticada e monta a resposta com identificador, nome, e-mail, papel e confirmação do e-mail. Visibilidade: privado.

#### Entrada
- `user: User` (conta que acabou de entrar, para quem o token é emitido)
- `issuedAt: Instant` (instante de emissão do token)

#### Retorno
- `AuthResponseDTO`: AuthResponseDTO com novo JWT, papel, nome, e-mail, identificador e confirmação do e-mail da conta. Ajusta a emissão para depois de tokensValidAfter quando necessário; não é uma resposta HTTP por si só.

### `resendVerification`
Recebe POST no caminho `/resend-verification` do controller e encaminha a operação a `userService.resendVerification`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `dto: ResendVerificationDTO` (Entrada do reenvio do código: e-mail)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com JSON success=true e message do pedido de reenvio; o corpo não inclui código, JWT ou confirmação da existência da conta.

### `forgotPassword`
Recebe POST no caminho `/forgot-password` do controller e encaminha a operação a `userService.forgotPassword`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `dto: ForgotPasswordDTO` (Entrada da Solicitação do RF15: email)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com JSON success=true e message genérica do pedido de recuperação, sem código ou confirmação da existência da conta.

### `verifyRecoveryCode`
Recebe POST no caminho `/verify-recovery-code` do controller e encaminha a operação a `userService.verifyRecoveryCode`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `dto: VerifyRecoveryCodeDTO` (Entrada da Validação do RF15: email e token)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com success=true e message após conferir o código; IllegalArgumentException produz 400 com success=false e message. O código não é consumido; limite de tentativas segue o tratador global de 429.

### `resetPassword`
Recebe POST no caminho `/reset-password` do controller e encaminha a operação a `userService.resetPassword`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `dto: ResetPasswordDTO` (Entrada da Redefinição do RF15: email, token e newPassword)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com success=true e message da redefinição; IllegalArgumentException produz 400 com success=false e message. Não devolve uma sessão nova; limite de tentativas segue o tratador global de 429.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
