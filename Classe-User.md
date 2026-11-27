Entidade da tabela users (senha, e-mail, nome, bio, disponibilidade, tema, códigos temporários, tokens_valid_after e deleted_at, a data da exclusão da conta, lida por isDeleted); implementa UserDetails.

**Camada:** API (model). **Arquivo:** [model/User.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/model/User.java#L16).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `DELETED_EMAIL_DOMAIN` | `String` | Domínio do endereço dado à conta excluída (@spotmeet.invalid); .invalid é reservado e nunca recebe e-mail. |
| `id` | `Long` | Identificador único da conta, gerado automaticamente. |
| `name` | `String` | Nome completo do usuário. |
| `email` | `String` | E-mail da conta: único, usado para entrar e para receber os códigos e os avisos. |
| `phone` | `String` | Telefone de contato. |
| `password` | `String` | Hash BCrypt da senha da conta. |
| `role` | `String` | `USER`, `ADMIN` ou `SYSADMIN`. Padrão `USER`. |
| `emailVerified` | `boolean` | Indica se o e-mail foi confirmado por OTP. Padrão `false`. |
| `tokensValidAfter` | `Instant` | Instante a partir do qual os tokens de acesso são aceitos; os emitidos antes dele são recusados. É atualizado quando a senha é trocada ou redefinida, quando a conta é excluída, quando uma conta ainda não verificada é cadastrada de novo e quando o administrador reseta o sistema. Nulo enquanto nunca foi atualizado. |
| `availabilityStatus` | `AvailabilityStatus` | `PRESENT`, `ONLINE`, `BUSY` ou `AWAY`. Padrão `PRESENT`. |
| `preferredTheme` | `PreferredTheme` | `LIGHT`, `DARK` ou `SYSTEM`. Padrão `DARK`. |
| `bio` | `String` | Biografia curta do usuário. |
| `verificationToken` | `String` | Hash BCrypt do código de 6 dígitos de verificação de cadastro; o código em si não é guardado. |
| `verificationTokenExpiresAt` | `LocalDateTime` | Validade do código de verificação de cadastro (5 minutos). |
| `recoveryToken` | `String` | Hash BCrypt do código de recuperação de senha. |
| `recoveryTokenExpiresAt` | `LocalDateTime` | Validade do código de recuperação (5 minutos). |
| `currentEmailChangeToken` | `String` | Hash BCrypt do código da primeira etapa da troca de e-mail. |
| `currentEmailChangeTokenExpiresAt` | `LocalDateTime` | Validade do código da etapa 1 (5 minutos). |
| `pendingNewEmail` | `String` | Novo e-mail aguardando confirmação na troca em duas etapas. |
| `newEmailToken` | `String` | Hash BCrypt do código enviado ao endereço novo. |
| `newEmailTokenExpiresAt` | `LocalDateTime` | Validade do código da etapa 2 (5 minutos). |
| `deletedAt` | `LocalDateTime` | Data e hora em que a própria pessoa excluiu a conta (RF50); nulo nas contas ativas. Com a data preenchida, o nome é "Usuário excluído", o e-mail é excluido-{id}@spotmeet.invalid (o original fica livre para um novo cadastro), telefone, biografia e códigos ficam nulos, email_verified é falso e a conta não é mais convidada para reuniões nem recebe e-mails. |

## Métodos ou funções declarados

### `User`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `User`: Instância de `User` inicializada com as entradas indicadas nesta linha.

### `getAuthorities`
Converte o papel da conta na permissão usada pelo Spring Security. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Collection<? extends GrantedAuthority>`: Coleção com uma autoridade Spring Security formada por ROLE_ e o papel global da conta.

### `getPassword`
Retorna o campo `password`: hash BCrypt da senha da conta. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Hash BCrypt da senha da conta.

### `getUsername`
Devolve o e-mail da conta como identificador de autenticação. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: E-mail da conta, usado como nome de usuário pelo Spring Security.

### `isAccountNonExpired`
Indica que a conta não possui expiração automática por data. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: Sempre true; a entidade não aplica expiração da conta por esse método.

### `isAccountNonLocked`
Indica que o modelo da conta não aplica bloqueio permanente de login por este atributo. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: Sempre true; a entidade não aplica bloqueio da conta por esse método.

### `isCredentialsNonExpired`
Indica que a senha não possui expiração automática por data. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: Sempre true; a entidade não aplica expiração de credenciais por esse método.

### `isEnabled`
Indica se o e-mail da conta foi confirmado para permitir autenticação. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: Valor de emailVerified: true quando o e-mail está confirmado e false enquanto estiver pendente.

### `getId`
Retorna o campo `id`: identificador único da conta, gerado automaticamente. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador único da conta, gerado automaticamente.

### `setId`
Altera o campo `id`: identificador único da conta, gerado automaticamente. Visibilidade: público.

#### Entrada
- `id: Long` (Identificador único da conta, gerado automaticamente)

#### Retorno
- `void`: sem valor de retorno.

### `getName`
Retorna o campo `name`: nome completo do usuário. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Nome completo do usuário.

### `setName`
Altera o campo `name`: nome completo do usuário. Visibilidade: público.

#### Entrada
- `name: String` (Nome completo do usuário)

#### Retorno
- `void`: sem valor de retorno.

### `getEmail`
Retorna o campo `email`: e-mail da conta: único, usado para entrar e para receber os códigos e os avisos. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: E-mail da conta: único, usado para entrar e para receber os códigos e os avisos.

### `setEmail`
Altera o campo `email`: e-mail da conta: único, usado para entrar e para receber os códigos e os avisos. Visibilidade: público.

#### Entrada
- `email: String` (E-mail da conta: único, usado para entrar e para receber os códigos e os avisos)

#### Retorno
- `void`: sem valor de retorno.

### `getPhone`
Retorna o campo `phone`: telefone de contato. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Telefone de contato.

### `setPhone`
Altera o campo `phone`: telefone de contato. Visibilidade: público.

#### Entrada
- `phone: String` (Telefone de contato)

#### Retorno
- `void`: sem valor de retorno.

### `setPassword`
Altera o campo `password`: hash BCrypt da senha da conta. Visibilidade: público.

#### Entrada
- `password: String` (Hash BCrypt da senha da conta)

#### Retorno
- `void`: sem valor de retorno.

### `getRole`
Retorna o campo `role`: `USER`, `ADMIN` ou `SYSADMIN`. Padrão `USER`. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: `USER`, `ADMIN` ou `SYSADMIN`. Padrão `USER`.

### `setRole`
Altera o campo `role`: `USER`, `ADMIN` ou `SYSADMIN`. Padrão `USER`. Visibilidade: público.

#### Entrada
- `role: String` (`USER`, `ADMIN` ou `SYSADMIN`. Padrão `USER`)

#### Retorno
- `void`: sem valor de retorno.

### `isEmailVerified`
Retorna o indicador `emailVerified`: indica se o e-mail foi confirmado por OTP. Padrão `false`. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: Indica se o e-mail foi confirmado por OTP. Padrão `false`.

### `setEmailVerified`
Altera o campo `emailVerified`: indica se o e-mail foi confirmado por OTP. Padrão `false`. Visibilidade: público.

#### Entrada
- `emailVerified: boolean` (Indica se o e-mail foi confirmado por OTP. Padrão `false`)

#### Retorno
- `void`: sem valor de retorno.

### `getDeletedAt`
Retorna o campo `deletedAt`: data e hora em que a própria pessoa excluiu a conta (RF50); nulo nas contas ativas. Com a data preenchida, o nome é "Usuário excluído", o e-mail é excluido-{id}@spotmeet.invalid (o original fica livre para um novo cadastro), telefone, biografia e códigos ficam nulos, email_verified é falso e a conta não é mais convidada para reuniões nem recebe e-mails. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Data e hora em que a própria pessoa excluiu a conta (RF50); nulo nas contas ativas. Com a data preenchida, o nome é "Usuário excluído", o e-mail é excluido-{id}@spotmeet.invalid (o original fica livre para um novo cadastro), telefone, biografia e códigos ficam nulos, email_verified é falso e a conta não é mais convidada para reuniões nem recebe e-mails.

### `setDeletedAt`
Altera o campo `deletedAt`: data e hora em que a própria pessoa excluiu a conta (RF50); nulo nas contas ativas. Com a data preenchida, o nome é "Usuário excluído", o e-mail é excluido-{id}@spotmeet.invalid (o original fica livre para um novo cadastro), telefone, biografia e códigos ficam nulos, email_verified é falso e a conta não é mais convidada para reuniões nem recebe e-mails. Visibilidade: público.

#### Entrada
- `deletedAt: LocalDateTime` (Data e hora em que a própria pessoa excluiu a conta (RF50); nulo nas contas ativas. Com a data preenchida, o nome é "Usuário excluído", o e-mail é excluido-{id}@spotmeet.invalid (o original fica livre para um novo cadastro), telefone, biografia e códigos ficam nulos, email_verified é falso e a conta não é mais convidada para reuniões nem recebe e-mails)

#### Retorno
- `void`: sem valor de retorno.

### `isDeleted`
Diz se a conta foi excluída pela própria pessoa (deletedAt preenchido). Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: True quando deletedAt está preenchido, isto é, a conta foi excluída; false nas contas ativas.

### `getTokensValidAfter`
Retorna o campo `tokensValidAfter`: instante a partir do qual os tokens de acesso são aceitos; os emitidos antes dele são recusados. É atualizado quando a senha é trocada ou redefinida, quando a conta é excluída, quando uma conta ainda não verificada é cadastrada de novo e quando o administrador reseta o sistema. Nulo enquanto nunca foi atualizado. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Instant`: Instante a partir do qual os tokens de acesso são aceitos; os emitidos antes dele são recusados. É atualizado quando a senha é trocada ou redefinida, quando a conta é excluída, quando uma conta ainda não verificada é cadastrada de novo e quando o administrador reseta o sistema. Nulo enquanto nunca foi atualizado.

### `setTokensValidAfter`
Altera o campo `tokensValidAfter`: instante a partir do qual os tokens de acesso são aceitos; os emitidos antes dele são recusados. É atualizado quando a senha é trocada ou redefinida, quando a conta é excluída, quando uma conta ainda não verificada é cadastrada de novo e quando o administrador reseta o sistema. Nulo enquanto nunca foi atualizado. Visibilidade: público.

#### Entrada
- `tokensValidAfter: Instant` (Instante a partir do qual os tokens de acesso são aceitos; os emitidos antes dele são recusados. É atualizado quando a senha é trocada ou redefinida, quando a conta é excluída, quando uma conta ainda não verificada é cadastrada de novo e quando o administrador reseta o sistema. Nulo enquanto nunca foi atualizado)

#### Retorno
- `void`: sem valor de retorno.

### `getAvailabilityStatus`
Retorna o campo `availabilityStatus`: `PRESENT`, `ONLINE`, `BUSY` ou `AWAY`. Padrão `PRESENT`. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `AvailabilityStatus`: `PRESENT`, `ONLINE`, `BUSY` ou `AWAY`. Padrão `PRESENT`.

### `setAvailabilityStatus`
Altera o campo `availabilityStatus`: `PRESENT`, `ONLINE`, `BUSY` ou `AWAY`. Padrão `PRESENT`. Visibilidade: público.

#### Entrada
- `availabilityStatus: AvailabilityStatus` (`PRESENT`, `ONLINE`, `BUSY` ou `AWAY`. Padrão `PRESENT`)

#### Retorno
- `void`: sem valor de retorno.

### `getPreferredTheme`
Retorna o campo `preferredTheme`: `LIGHT`, `DARK` ou `SYSTEM`. Padrão `DARK`. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `PreferredTheme`: `LIGHT`, `DARK` ou `SYSTEM`. Padrão `DARK`.

### `setPreferredTheme`
Altera o campo `preferredTheme`: `LIGHT`, `DARK` ou `SYSTEM`. Padrão `DARK`. Visibilidade: público.

#### Entrada
- `preferredTheme: PreferredTheme` (`LIGHT`, `DARK` ou `SYSTEM`. Padrão `DARK`)

#### Retorno
- `void`: sem valor de retorno.

### `getVerificationToken`
Retorna o campo `verificationToken`: hash BCrypt do código de 6 dígitos de verificação de cadastro; o código em si não é guardado. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Hash BCrypt do código de 6 dígitos de verificação de cadastro; o código em si não é guardado.

### `setVerificationToken`
Altera o campo `verificationToken`: hash BCrypt do código de 6 dígitos de verificação de cadastro; o código em si não é guardado. Visibilidade: público.

#### Entrada
- `verificationToken: String` (Hash BCrypt do código de 6 dígitos de verificação de cadastro; o código em si não é guardado)

#### Retorno
- `void`: sem valor de retorno.

### `getBio`
Retorna o campo `bio`: biografia curta do usuário. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Biografia curta do usuário.

### `setBio`
Altera o campo `bio`: biografia curta do usuário. Visibilidade: público.

#### Entrada
- `bio: String` (Biografia curta do usuário)

#### Retorno
- `void`: sem valor de retorno.

### `getVerificationTokenExpiresAt`
Retorna o campo `verificationTokenExpiresAt`: validade do código de verificação de cadastro (5 minutos). Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Validade do código de verificação de cadastro (5 minutos).

### `setVerificationTokenExpiresAt`
Altera o campo `verificationTokenExpiresAt`: validade do código de verificação de cadastro (5 minutos). Visibilidade: público.

#### Entrada
- `verificationTokenExpiresAt: LocalDateTime` (Validade do código de verificação de cadastro (5 minutos))

#### Retorno
- `void`: sem valor de retorno.

### `getRecoveryToken`
Retorna o campo `recoveryToken`: hash BCrypt do código de recuperação de senha. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Hash BCrypt do código de recuperação de senha.

### `setRecoveryToken`
Altera o campo `recoveryToken`: hash BCrypt do código de recuperação de senha. Visibilidade: público.

#### Entrada
- `recoveryToken: String` (Hash BCrypt do código de recuperação de senha)

#### Retorno
- `void`: sem valor de retorno.

### `getRecoveryTokenExpiresAt`
Retorna o campo `recoveryTokenExpiresAt`: validade do código de recuperação (5 minutos). Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Validade do código de recuperação (5 minutos).

### `setRecoveryTokenExpiresAt`
Altera o campo `recoveryTokenExpiresAt`: validade do código de recuperação (5 minutos). Visibilidade: público.

#### Entrada
- `recoveryTokenExpiresAt: LocalDateTime` (Validade do código de recuperação (5 minutos))

#### Retorno
- `void`: sem valor de retorno.

### `getCurrentEmailChangeToken`
Retorna o campo `currentEmailChangeToken`: hash BCrypt do código da primeira etapa da troca de e-mail. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Hash BCrypt do código da primeira etapa da troca de e-mail.

### `setCurrentEmailChangeToken`
Altera o campo `currentEmailChangeToken`: hash BCrypt do código da primeira etapa da troca de e-mail. Visibilidade: público.

#### Entrada
- `currentEmailChangeToken: String` (Hash BCrypt do código da primeira etapa da troca de e-mail)

#### Retorno
- `void`: sem valor de retorno.

### `getCurrentEmailChangeTokenExpiresAt`
Retorna o campo `currentEmailChangeTokenExpiresAt`: validade do código da etapa 1 (5 minutos). Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Validade do código da etapa 1 (5 minutos).

### `setCurrentEmailChangeTokenExpiresAt`
Altera o campo `currentEmailChangeTokenExpiresAt`: validade do código da etapa 1 (5 minutos). Visibilidade: público.

#### Entrada
- `currentEmailChangeTokenExpiresAt: LocalDateTime` (Validade do código da etapa 1 (5 minutos))

#### Retorno
- `void`: sem valor de retorno.

### `getPendingNewEmail`
Retorna o campo `pendingNewEmail`: novo e-mail aguardando confirmação na troca em duas etapas. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Novo e-mail aguardando confirmação na troca em duas etapas.

### `setPendingNewEmail`
Altera o campo `pendingNewEmail`: novo e-mail aguardando confirmação na troca em duas etapas. Visibilidade: público.

#### Entrada
- `pendingNewEmail: String` (Novo e-mail aguardando confirmação na troca em duas etapas)

#### Retorno
- `void`: sem valor de retorno.

### `getNewEmailToken`
Retorna o campo `newEmailToken`: hash BCrypt do código enviado ao endereço novo. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Hash BCrypt do código enviado ao endereço novo.

### `setNewEmailToken`
Altera o campo `newEmailToken`: hash BCrypt do código enviado ao endereço novo. Visibilidade: público.

#### Entrada
- `newEmailToken: String` (Hash BCrypt do código enviado ao endereço novo)

#### Retorno
- `void`: sem valor de retorno.

### `getNewEmailTokenExpiresAt`
Retorna o campo `newEmailTokenExpiresAt`: validade do código da etapa 2 (5 minutos). Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Validade do código da etapa 2 (5 minutos).

### `setNewEmailTokenExpiresAt`
Altera o campo `newEmailTokenExpiresAt`: validade do código da etapa 2 (5 minutos). Visibilidade: público.

#### Entrada
- `newEmailTokenExpiresAt: LocalDateTime` (Validade do código da etapa 2 (5 minutos))

#### Retorno
- `void`: sem valor de retorno.

## Tipo interno `User.AvailabilityStatus`

Status de presença que a conta mostra aos integrantes da organização.

**Camada:** API (model). **Arquivo:** [model/User.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/model/User.java#L113).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `PRESENT` | `AvailabilityStatus` | Presença indicada no perfil pelo usuário. |
| `ONLINE` | `AvailabilityStatus` | Disponibilidade online indicada pelo usuário. |
| `BUSY` | `AvailabilityStatus` | Usuário informa estar ocupado. |
| `AWAY` | `AvailabilityStatus` | Usuário informa estar ausente. |

### Métodos ou funções declarados

Sem operações declaradas nesta unidade.

## Tipo interno `User.PreferredTheme`

Tema do aplicativo salvo no perfil da conta.

**Camada:** API (model). **Arquivo:** [model/User.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/model/User.java#L117).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `LIGHT` | `PreferredTheme` | Preferência pelo tema claro. |
| `DARK` | `PreferredTheme` | Preferência pelo tema escuro. |
| `SYSTEM` | `PreferredTheme` | Valor aceito pela API, previsto para acompanhar o sistema; não é uma opção funcional do aplicativo atual. |

### Métodos ou funções declarados

Sem operações declaradas nesta unidade.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
