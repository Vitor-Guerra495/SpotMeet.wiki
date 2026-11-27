Rotas da conta autenticada em /api/users/me: leitura e atualização do perfil e preferências (GET e PUT /me), exclusão da própria conta (DELETE /me), troca de senha (PUT /me/password) e troca de e-mail em duas etapas (/me/email-change/**).

**Camada:** API (controller). **Arquivo:** [controller/UserController.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/controller/UserController.java#L26).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `userService` | `UserService` | Dependência `UserService`: Regras de troca de senha, recuperação, perfil e tema e troca de e-mail; geração, hash e validade dos códigos. |
| `accountDeletionService` | `AccountDeletionService` | Dependência `AccountDeletionService`: Exclusão da conta pela própria pessoa: confere a palavra EXCLUIR, recusa o administrador do sistema e o dono de organização, apaga os pedidos, convites e convites de reunião pendentes e a foto, anonimiza a conta, revoga os tokens e grava a auditoria. |
| `jwtUtil` | `JwtUtil` | Utilitário que emite e valida tokens JWT. |

## Métodos ou funções declarados

### `getMyProfile`
Recebe GET no caminho `/me` do controller e encaminha a operação a `userService.getMyProfile`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `authentication: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com UserProfileResponseDTO; sem autenticação retorna 401 em texto, conta não encontrada pelo serviço retorna 404 em texto e outra exceção retorna 500 em texto.

### `updateMyProfile`
Recebe PUT no caminho `/me` do controller e encaminha a operação a `userService.updateMyProfile`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `dto: UpdateUserProfileDTO` (Entrada dos RF16 e RF17: name, bio, availabilityStatus e preferredTheme (todos opcionais))
- `authentication: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com UserProfileResponseDTO atualizado; sem autenticação retorna 401 em texto, IllegalArgumentException retorna 400 em texto e outra exceção retorna 500 em texto. Falhas de @Valid seguem a resposta 400 com errors do tratador global.

### `deleteMyAccount`
Recebe DELETE no caminho `/me` do controller e encaminha a operação a `accountDeletionService.deleteAccount`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `dto: DeleteAccountDTO` (corpo com a palavra digitada para confirmar a exclusão; pode faltar, e então a exclusão é recusada)
- `authentication: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com success=true e message "Conta excluída."; sem autenticação retorna 401 em texto. A palavra errada ou ausente, a conta inexistente, o administrador do sistema e o dono de organização são recusados pelo tratador global com 409 e message.

### `changeMyPassword`
Recebe PUT no caminho `/me/password` do controller e encaminha a operação a `userService.changePassword`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `dto: ChangePasswordDTO` (Entrada do RF14: currentPassword e newPassword)
- `authentication: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com success=true e message; sem autenticação retorna 401 em texto. IllegalArgumentException produz 400 e outra exceção produz 500, com success=false e message. TooManyAttemptsException é relançada para a resposta global 429.

### `requestEmailChange`
Recebe POST no caminho `/me/email-change/request` do controller e encaminha a operação a `userService.requestEmailChange`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `authentication: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com success=true, message e currentEmail; sem autenticação retorna 401 em texto. IllegalArgumentException produz 400 e outra exceção produz 500, com success=false e message.

### `confirmEmailChange`
Recebe POST no caminho `/me/email-change/confirm` do controller e encaminha a operação a `userService.confirmEmailChange`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `dto: ConfirmEmailChangeDTO` (Entrada da Etapa 2 do RF18: currentCode e newEmail)
- `authentication: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com success=true, message e newEmail da segunda etapa; sem autenticação retorna 401 em texto. IllegalArgumentException produz 400 e outra exceção produz 500, com success=false e message. Limite de tentativas segue o tratador global 429.

### `resendNewEmailCode`
Recebe POST no caminho `/me/email-change/resend-new` do controller e encaminha a operação a `userService.resendNewEmailCode`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `authentication: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com success=true, message e newEmail; sem autenticação retorna 401 em texto; IllegalArgumentException retorna 400 com success=false e message. Demais exceções não são capturadas neste método.

### `completeEmailChange`
Recebe POST no caminho `/me/email-change/complete` do controller e encaminha a operação a `userService.completeEmailChange`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `dto: CompleteEmailChangeDTO` (Entrada da Etapa 3 do RF18: newEmailCode)
- `authentication: Authentication` (Identidade, credenciais e permissões da conta autenticada)
- `authorization: String` (valor do cabeçalho de autorização)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com success=true, message, newEmail e novo token, preservando a emissão da sessão anterior; autenticação/cabeçalho ausente, emissão ausente ou JWT inválido produz 401 em texto. IllegalArgumentException produz 400 e outra exceção produz 500, com success=false e message. Limite de tentativas segue o tratador global 429.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
