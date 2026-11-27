Consulta, valida, regrava (JPEG quadrado de até 512 pixels) e remove a foto da conta autenticada; getOf lê a foto de outra conta.

**Camada:** API (service). **Arquivo:** [service/ProfilePhotoService.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/service/ProfilePhotoService.java#L29).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `MAX_BYTES` | `int` | Limite de bytes aceitos pelo serviço de arquivo ou foto. |
| `users` | `UserRepository` | Dependência `UserRepository`: Acesso à tabela users (findByEmail e findByEmailForUpdate, com bloqueio de linha; findInviteCandidates, que busca pessoas para o convite por parte do nome ou do e-mail). |
| `photos` | `UserProfilePhotoRepository` | Dependência `UserProfilePhotoRepository`: findByUserId, save e delete da tabela user_profile_photos. |
| `audit` | `AuditLogRepository` | Dependência `AuditLogRepository`: Acesso à tabela audit_logs (save, count, findTop100ByOrderByCreatedAtDesc, deleteAllExceptAdminLogs). |

## Métodos ou funções declarados

### `ProfilePhotoService`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
- `users: UserRepository` (Dependência `UserRepository`: Acesso à tabela users (findByEmail e findByEmailForUpdate, com bloqueio de linha; findInviteCandidates, que busca pessoas para o convite por parte do nome ou do e-mail))
- `photos: UserProfilePhotoRepository` (Dependência `UserProfilePhotoRepository`: findByUserId, save e delete da tabela user_profile_photos)
- `audit: AuditLogRepository` (Dependência `AuditLogRepository`: Acesso à tabela audit_logs (save, count, findTop100ByOrderByCreatedAtDesc, deleteAllExceptAdminLogs))

#### Retorno
- `ProfilePhotoService`: Instância de `ProfilePhotoService` inicializada com as entradas indicadas nesta linha.

### `get`
Consulta a foto da conta autorizada, devolvendo versão e imagem quando existente. Visibilidade: público.

#### Entrada
- `email: String` (e-mail, lido do token da sessão pelo controller, da conta autenticada que faz a operação)

#### Retorno
- `ProfilePhotoResponseDTO`: DTO da foto do próprio usuário, com id da conta, JPEG em Base64 e versão; foto e versão são null quando não há foto.

### `getOf`
Exige uma conta autenticada com e-mail confirmado e consulta a foto do identificador solicitado. Visibilidade: público.

#### Entrada
- `viewerEmail: String` (e-mail de quem consulta)
- `userId: Long` (identificador da conta de usuário)

#### Retorno
- `ProfilePhotoResponseDTO`: DTO da foto do id consultado, com JPEG em Base64 e versão; foto e versão são null se não houver registro de foto.

### `save`
Valida tamanho e conteúdo da imagem, normaliza para JPEG e grava uma nova versão da foto. Visibilidade: público.

#### Entrada
- `email: String` (e-mail, lido do token da sessão pelo controller, da conta autenticada dona da foto enviada)
- `file: MultipartFile` (arquivo da operação)

#### Retorno
- `ProfilePhotoResponseDTO`: DTO da foto salva, com id da conta, JPEG normalizado em Base64 e nova versão.

### `remove`
Remove a foto da conta autenticada e registra auditoria. Visibilidade: público.

#### Entrada
- `email: String` (e-mail, lido do token da sessão pelo controller, da conta autenticada que faz a operação)

#### Retorno
- `void`: sem valor de retorno.

### `currentUser`
Localiza a conta autenticada com e-mail confirmado; usa bloqueio de escrita somente quando solicitado. Visibilidade: privado.

#### Entrada
- `email: String` (e-mail, lido do token da sessão pelo controller, da conta autenticada que faz a operação)
- `write: boolean` (operação de escrita em andamento ou indicação de bloqueio para escrita)

#### Retorno
- `User`: Conta autenticada e confirmada; a consulta é bloqueada para escrita quando write é true. Lança exceção se não encontrar a conta elegível.

### `response`
Monta a resposta da foto com identificação da conta, versão e imagem em Base64, quando houver. Visibilidade: privado.

#### Entrada
- `userId: Long` (identificador da conta de usuário)
- `photo: UserProfilePhoto` (foto de perfil)

#### Retorno
- `ProfilePhotoResponseDTO`: DTO com userId e imagem JPEG em Base64/versão; ambos os dados da foto ficam null quando photo é null.

### `normalizeImage`
Rejeita arquivo acima do limite, formato inválido, imagem não quadrada ou acima de 512 pixels; decodifica e regrava a imagem aceita em JPEG. Visibilidade: privado.

#### Entrada
- `file: MultipartFile` (arquivo da operação)

#### Retorno
- `byte[]`: Bytes de um novo JPEG sem os metadados e conteúdo anexado do arquivo original; lança exceção se a imagem não puder ser validada ou ultrapassar o limite.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
