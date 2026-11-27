Gera e valida o JWT; extractIssuedAt e generateToken são usados na troca de e-mail.

**Camada:** API (segurança). **Arquivo:** [security/JwtUtil.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/security/JwtUtil.java#L22).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `secret` | `String` | Chave usada para assinar e conferir tokens. |
| `expirationMs` | `long` | Validade do JWT em milissegundos. |

## Métodos ou funções declarados

### `getSigningKey`
Decodifica a chave configurada e obtém a chave criptográfica usada para assinar e conferir JWTs. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `SecretKey`: Chave HMAC construída a partir do segredo configurado em Base64.

### `generateToken`
Emite um JWT para a conta, incluindo e-mail, papel, instante de emissão e expiração. Visibilidade: público.

#### Entrada
- `email: String` (e-mail da conta dona do token)
- `role: String` (papel da conta ou do vínculo)

#### Retorno
- `String`: JWT assinado contendo e-mail como subject, papel, instante de emissão e expiração.

### `generateToken`
Emite um JWT para a conta, incluindo e-mail, papel, instante de emissão e expiração. Visibilidade: público.

#### Entrada
- `email: String` (e-mail da conta dona do token)
- `role: String` (papel da conta ou do vínculo)
- `issuedAt: Instant` (instante de emissão do token)

#### Retorno
- `String`: JWT assinado contendo e-mail como subject, papel, instante de emissão e expiração.

### `buildToken`
Constrói e assina o JWT com os campos e instantes recebidos. Visibilidade: privado.

#### Entrada
- `claims: Map<String, Object>` (campos assinados do token JWT)
- `subject: String` (e-mail da conta usado como subject (sub) do JWT)
- `issuedAt: Instant` (instante de emissão do token)

#### Retorno
- `String`: JWT assinado serializado com os claims recebidos, subject, emissão e expiração configurada.

### `extractEmail`
Lê o e-mail que identifica o titular do token. Visibilidade: público.

#### Entrada
- `token: String` (token JWT da sessão SpotMeet)

#### Retorno
- `String`: Claim subject do JWT validado, usado como e-mail; pode ser null se o claim não existir.

### `extractRole`
Lê o papel declarado no token assinado. Visibilidade: público.

#### Entrada
- `token: String` (token JWT da sessão SpotMeet)

#### Retorno
- `String`: Claim role como texto; pode ser null se ausente.

### `extractExpiration`
Lê a data de expiração do token. Visibilidade: público.

#### Entrada
- `token: String` (token JWT da sessão SpotMeet)

#### Retorno
- `Date`: Data do claim de expiração; pode ser null se ausente.

### `extractIssuedAt`
Lê a data de emissão do token. Visibilidade: público.

#### Entrada
- `token: String` (token JWT da sessão SpotMeet)

#### Retorno
- `Instant`: Instante de emissão validado, com precisão em milissegundos quando disponível; null se ausente ou incoerente.

### `issuedAt`
Obtém o instante de emissão usado na comparação com a revogação da conta. Visibilidade: privado.

#### Entrada
- `claims: Claims` (campos assinados do token JWT)

#### Retorno
- `Instant`: Instante de emissão dos claims; null se não houver iat ou se issuedAtMillis não corresponder ao mesmo segundo.

### `extractClaim`
Extrai o campo selecionado dos dados do JWT após conferir a assinatura. Visibilidade: público.

Genéricos: `T`.

#### Entrada
- `token: String` (token JWT da sessão SpotMeet)
- `claimsResolver: Function<Claims, T>` (função que seleciona um campo dos dados do token)

#### Retorno
- `T`: Resultado T produzido pelo resolvedor sobre os claims validados; a nulidade depende do resolvedor.

### `extractAllClaims`
Confere a assinatura e decodifica os campos do token JWT. Visibilidade: privado.

#### Entrada
- `token: String` (token JWT da sessão SpotMeet)

#### Retorno
- `Claims`: Claims do JWT após conferir a assinatura e a validade pelo parser; falhas de token são lançadas como exceção.

### `isTokenValid`
Confere titular, validade e, quando informado, instante mínimo de emissão permitido para a conta. Visibilidade: público.

#### Entrada
- `token: String` (token JWT da sessão SpotMeet)
- `email: String` (e-mail da conta dona do token)

#### Retorno
- `boolean`: True se o subject corresponde ao e-mail, emissão/expiração existem, o token não expirou e foi emitido depois do corte quando informado; false para essas falhas ou erro de validação.

### `isTokenValid`
Confere titular, validade e, quando informado, instante mínimo de emissão permitido para a conta. Visibilidade: público.

#### Entrada
- `token: String` (token JWT da sessão SpotMeet)
- `email: String` (e-mail da conta dona do token)
- `tokensValidAfter: Instant` (instante mínimo de emissão aceito para os tokens da conta)

#### Retorno
- `boolean`: True se o subject corresponde ao e-mail, emissão/expiração existem, o token não expirou e foi emitido depois do corte quando informado; false para essas falhas ou erro de validação.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
