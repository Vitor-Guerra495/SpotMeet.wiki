Regras de troca de senha, recuperação, perfil e tema e troca de e-mail; geração, hash e validade dos códigos.

**Camada:** API (service). **Arquivo:** [service/UserService.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/service/UserService.java#L26).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `CODE_EXPIRATION_MINUTES` | `long` | Validade dos códigos temporários, em minutos. |
| `DUMMY_CODE_HASH` | `String` | Hash de comparação usado para não encurtar o caminho de contas inexistentes. |
| `userRepo` | `UserRepository` | Dependência `UserRepository`: Acesso à tabela users (findByEmail e findByEmailForUpdate, com bloqueio de linha; findInviteCandidates, que busca pessoas para o convite por parte do nome ou do e-mail). |
| `passwordEncoder` | `PasswordEncoder` | Codificador BCrypt usado para armazenar e conferir senhas e códigos. |
| `auditLogRepo` | `AuditLogRepository` | Dependência `AuditLogRepository`: Acesso à tabela audit_logs (save, count, findTop100ByOrderByCreatedAtDesc, deleteAllExceptAdminLogs). |
| `emailService` | `EmailService` | Dependência `EmailService`: Prepara os e-mails da conta, da organização, da comissão e das reuniões e agenda a entrega após o commit da transação. |
| `attempts` | `AuthenticationAttempts` | Controle das tentativas de autenticação. |
| `secureRandom` | `SecureRandom` | Gerador de aleatoriedade criptográfica dos códigos. |

## Métodos ou funções declarados

### `registerUser`
Valida o cadastro, cria ou atualiza a conta pendente e envia um código de confirmação com validade limitada. Visibilidade: público.

#### Entrada
- `dto: RegisterRequestDTO` (Entrada do cadastro: nome, e-mail e senha, com as regras de validação)

#### Retorno
- `CodeDeliveryResultDTO`: Resultado do pedido de confirmação, contendo a conta criada ou pendente atualizada, endereço de destino e mensagem de envio; não contém uma sessão JWT.

### `getMyProfile`
Obtém a representação pública do perfil da conta autenticada. Visibilidade: público.

#### Entrada
- `email: String` (e-mail, lido do token da sessão pelo controller, da conta autenticada cujo perfil é lido)

#### Retorno
- `UserProfileResponseDTO`: Perfil da conta encontrada pelo e-mail, sem senha, códigos de confirmação ou tokens.

### `updateMyProfile`
Atualiza nome, biografia, disponibilidade e tema preferido da conta e registra auditoria. Visibilidade: público.

#### Entrada
- `email: String` (e-mail, lido do token da sessão pelo controller, da conta autenticada cujo perfil é alterado)
- `dto: UpdateUserProfileDTO` (Entrada dos RF16 e RF17: name, bio, availabilityStatus e preferredTheme (todos opcionais))

#### Retorno
- `UserProfileResponseDTO`: Perfil após salvar nome, biografia, disponibilidade e tema, sem dados secretos da conta.

### `updateAvailabilityStatus`
Localiza a conta pelo identificador e salva a disponibilidade recebida. Visibilidade: público.

#### Entrada
- `userId: Long` (identificador da conta de usuário)
- `newStatus: User.AvailabilityStatus` (novo status de presença ou situação administrativa)

#### Retorno
- `User`: Entidade User salva com a nova disponibilidade.

### `updatePreferredTheme`
Localiza a conta pelo identificador e salva o tema recebido. Visibilidade: público.

#### Entrada
- `userId: Long` (identificador da conta de usuário)
- `newTheme: User.PreferredTheme` (novo tema solicitado)

#### Retorno
- `User`: Entidade User salva com a nova preferência de tema.

### `verifyEmail`
Confere o código do cadastro, confirma o e-mail e invalida o código usado. Visibilidade: público.

#### Entrada
- `dto: VerifyEmailDTO` (Entrada da confirmação: e-mail e código de 6 dígitos)

#### Retorno
- `User`: Conta com e-mail confirmado e código de confirmação consumido; a sessão é criada no controller.

### `resendVerification`
Renova o código de confirmação para a conta pendente elegível, mantendo resposta externa genérica. Visibilidade: público.

#### Entrada
- `dto: ResendVerificationDTO` (Entrada do reenvio do código: e-mail)

#### Retorno
- `CodeDeliveryResultDTO`: Resultado do pedido de reenvio; pode conter apenas a mensagem genérica quando a conta não deve ser revelada.

### `forgotPassword`
Prepara um código de recuperação quando a conta é elegível e mantém a resposta genérica para não revelar seu cadastro. Visibilidade: público.

#### Entrada
- `dto: ForgotPasswordDTO` (Entrada da Solicitação do RF15: email)

#### Retorno
- `CodeDeliveryResultDTO`: Resultado do pedido de recuperação; pode conter apenas a mensagem genérica quando a conta não deve ser revelada.

### `resolveRecoveryToken`
Localiza e confere o código de recuperação, respeitando validade e bloqueio de tentativas. Visibilidade: privado.

#### Entrada
- `email: String` (e-mail informado na recuperação da senha)
- `token: String` (código de recuperação recebido, que será comparado ao hash salvo para a conta)

#### Retorno
- `User`: Conta cujo código de recuperação foi validado pelo controle de tentativas; lança exceção para código inválido ou expirado.

### `validateRecoveryToken`
Valida o código de recuperação sem alterar a senha. Visibilidade: privado.

#### Entrada
- `email: String` (e-mail informado na recuperação da senha)
- `token: String` (código de recuperação recebido, sujeito à validade e ao controle de tentativas)

#### Retorno
- `User`: Conta localizada cujo código de recuperação confere e ainda é válido; não retorna null para ausência.

### `verifyRecoveryCode`
Confere o código da etapa de recuperação antes da escolha da nova senha. Visibilidade: público.

#### Entrada
- `dto: VerifyRecoveryCodeDTO` (Entrada da Validação do RF15: email e token)

#### Retorno
- `String`: Mensagem de confirmação de que o código foi validado e a nova senha pode ser informada.

### `resetPassword`
Confere o código de recuperação, grava o hash da senha recebida, revoga sessões anteriores e invalida o código. Visibilidade: público.

#### Entrada
- `dto: ResetPasswordDTO` (Entrada da Redefinição do RF15: email, token e newPassword)

#### Retorno
- `String`: Mensagem de sucesso da redefinição da senha; não é uma nova senha ou token de sessão.

### `changePassword`
Confere a senha atual, grava o novo hash e atualiza o corte de sessões, avisando a conta por e-mail. Visibilidade: público.

#### Entrada
- `authenticatedEmail: String` (e-mail da conta autenticada)
- `dto: ChangePasswordDTO` (Entrada do RF14: currentPassword e newPassword)

#### Retorno
- `String`: Mensagem de sucesso da alteração da senha.

### `requestEmailChange`
Inicia a troca de e-mail, enviando o código de confirmação ao endereço atual. Visibilidade: público.

#### Entrada
- `authenticatedEmail: String` (e-mail da conta autenticada)

#### Retorno
- `CodeDeliveryResultDTO`: Resultado do pedido do código enviado ao endereço atual, com conta, destino e mensagem.

### `confirmEmailChange`
Confere o código atual e a disponibilidade do novo endereço e envia o código da segunda etapa. Visibilidade: público.

#### Entrada
- `authenticatedEmail: String` (e-mail da conta autenticada)
- `dto: ConfirmEmailChangeDTO` (Entrada da Etapa 2 do RF18: currentCode e newEmail)

#### Retorno
- `CodeDeliveryResultDTO`: Resultado do pedido do código de ativação enviado ao novo endereço autorizado, com conta, destino e mensagem.

### `resendNewEmailCode`
Renova o código de confirmação do endereço de e-mail pendente. Visibilidade: público.

#### Entrada
- `authenticatedEmail: String` (e-mail da conta autenticada)

#### Retorno
- `CodeDeliveryResultDTO`: Resultado do reenvio ao endereço novo pendente, com conta, destino e mensagem.

### `completeEmailChange`
Confere o código enviado ao novo endereço e conclui a troca de e-mail, limpando os dados temporários. Visibilidade: público.

#### Entrada
- `authenticatedEmail: String` (e-mail da conta autenticada)
- `dto: CompleteEmailChangeDTO` (Entrada da Etapa 3 do RF18: newEmailCode)

#### Retorno
- `User`: Conta salva com o novo e-mail e os campos temporários da troca limpos.

### `findCodeUser`
Localiza a conta para a operação de código, sempre com bloqueio de escrita durante a transação. Visibilidade: privado.

#### Entrada
- `email: String` (e-mail informado junto com o código de confirmação ou de recuperação)
- `invalidMessage: String` (mensagem apresentada quando o código não é aceito)

#### Retorno
- `User`: Conta localizada pelo e-mail normalizado e bloqueada para escrita; lança exceção em vez de retornar null se não existir.

### `matchesCode`
Confere o código recebido contra seu hash BCrypt, sem aceitar código ausente. Visibilidade: privado.

#### Entrada
- `code: String` (código de verificação informado)
- `hash: String` (hash usado para conferir o valor informado)

#### Retorno
- `boolean`: True quando o código tem o formato OTP exigido, o hash parece BCrypt e a comparação confere; false caso contrário.

### `isExpired`
Indica se a validade do código terminou ou não foi definida. Visibilidade: privado.

#### Entrada
- `expiresAt: LocalDateTime` (instante de expiração)

#### Retorno
- `boolean`: True quando a validade está ausente ou é anterior ou igual ao momento atual; false quando ainda está no futuro.

### `generateCode`
Gera um código numérico de seis dígitos para confirmação da conta. Visibilidade: privado.

#### Entrada
- `previousHash: String` (hash anterior usado na comparação)

#### Retorno
- `String`: Código aleatório de seis dígitos, com zeros à esquerda, diferente do valor anterior ou do código representado pelo hash anterior.

### `deliveryResult`
Monta a resposta genérica sobre o envio de código, sem devolver códigos ou hashes pela API. Visibilidade: privado.

#### Entrada
- `user: User` (conta que recebe o código, ou null quando a resposta não pode revelar se a conta existe)
- `destination: String` (destino mascarado usado na resposta sobre o envio do código)

#### Retorno
- `CodeDeliveryResultDTO`: Resultado com a conta, endereço de destino e mensagem genérica de envio; não contém o código em texto simples.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
