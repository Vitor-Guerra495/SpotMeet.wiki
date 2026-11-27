Converte exceções em respostas HTTP: 400 (Bean Validation e parâmetro inválido), 403 (SecurityException) e 409 (IllegalArgumentException e IllegalStateException).

**Camada:** API (exceção). **Arquivo:** [exception/GlobalExceptionHandler.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/exception/GlobalExceptionHandler.java#L32).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `log` | `Logger` | Registrador de eventos e falhas do servidor. |

## Métodos ou funções declarados

### `handleMediaType`
Devolve HTTP 415 quando o tipo de conteúdo enviado não é aceito pela rota. Visibilidade: público.

#### Entrada
- `exception: Exception` (exceção capturada)

#### Retorno
- `ResponseEntity<Map<String, String>>`: HTTP 406 para resposta não aceitável ou 415 para formato de envio não suportado; JSON somente com message, Content-Type: application/json e Cache-Control: no-store.

### `handleUploadSize`
Devolve HTTP 413 para arquivo maior que o limite multipart. Visibilidade: público.

#### Entrada
- `exception: MaxUploadSizeExceededException` (exceção capturada)

#### Retorno
- `ResponseEntity<Map<String, String>>`: HTTP 413 com JSON message sobre tamanho não permitido e Cache-Control: no-store.

### `handleMultipart`
Devolve HTTP 400 quando o corpo multipart não pode ser interpretado. Visibilidade: público.

#### Entrada
- `exception: MultipartException` (exceção capturada)

#### Retorno
- `ResponseEntity<Map<String, String>>`: HTTP 400 com JSON message sobre falha de leitura do arquivo e Cache-Control: no-store.

### `handleTooManyAttempts`
Devolve HTTP 429 com Retry-After quando a conta está na pausa por tentativas incorretas. Visibilidade: público.

#### Entrada
- `exception: TooManyAttemptsException` (exceção capturada)

#### Retorno
- `ResponseEntity<Map<String, Object>>`: HTTP 429 com success=false, error=TOO_MANY_ATTEMPTS, message e retryAfterSeconds; o cabeçalho Retry-After repete o prazo em segundos.

### `handleValidationErrors`
Devolve HTTP 400 com as mensagens dos campos rejeitados pela validação do DTO. Visibilidade: público.

#### Entrada
- `ex: MethodArgumentNotValidException` (exceção capturada)

#### Retorno
- `ResponseEntity<Map<String, Object>>`: HTTP 400 com status=400, error=Bad Request, message e errors, um mapa de campo para mensagem de validação. message recebe uma das mensagens disponíveis ou Dados inválidos.

### `handleIllegalArgument`
Devolve HTTP 409 para argumento recusado pelas regras de negócio. Visibilidade: público.

#### Entrada
- `ex: IllegalArgumentException` (exceção capturada)

#### Retorno
- `ResponseEntity<Map<String, Object>>`: HTTP 409 com status=409, error=Conflict e message da exceção, quando não há tratamento específico no controller.

### `handleIllegalState`
Devolve HTTP 409 quando o estado atual impede a operação. Visibilidade: público.

#### Entrada
- `ex: IllegalStateException` (exceção capturada)

#### Retorno
- `ResponseEntity<Map<String, Object>>`: HTTP 409 com status=409, error=Conflict e message da exceção, quando não há tratamento específico no controller.

### `handleSecurity`
Devolve HTTP 403 quando a conta não possui autorização para a operação. Visibilidade: público.

#### Entrada
- `ex: SecurityException` (exceção capturada)

#### Retorno
- `ResponseEntity<Map<String, Object>>`: HTTP 403 com status=403, error=Forbidden e message da SecurityException, quando não há tratamento específico no controller.

### `handleNotFound`
Devolve HTTP 404 quando a rota ou o recurso HTTP não é encontrado. Visibilidade: público.

#### Entrada
- `ex: NoResourceFoundException` (exceção capturada)

#### Retorno
- `ResponseEntity<Map<String, Object>>`: HTTP 404 com status=404, error=Not Found e message=Recurso não encontrado.

### `handleMethodNotAllowed`
Devolve HTTP 405 quando o método HTTP não é aceito pela rota. Visibilidade: público.

#### Entrada
- `ex: HttpRequestMethodNotSupportedException` (exceção capturada)

#### Retorno
- `ResponseEntity<Map<String, Object>>`: HTTP 405 com status=405, error=Method Not Allowed e message informando que o método não é permitido para a rota.

### `handleUnreadableBody`
Devolve HTTP 400 para corpo JSON ausente ou inválido. Visibilidade: público.

#### Entrada
- `ex: HttpMessageNotReadableException` (exceção capturada)

#### Retorno
- `ResponseEntity<Map<String, Object>>`: HTTP 400 com status=400, error=Bad Request e message=Corpo da requisição inválido.

### `handleBadParameter`
Devolve HTTP 400 para parâmetro obrigatório ausente ou com tipo inválido. Visibilidade: público.

#### Entrada
- `ex: Exception` (exceção capturada)

#### Retorno
- `ResponseEntity<Map<String, Object>>`: HTTP 400 com status=400, error=Bad Request e message=Parâmetro ausente ou inválido.

### `handleGeneral`
Registra a falha inesperada no servidor e devolve HTTP 500 com mensagem genérica. Visibilidade: público.

#### Entrada
- `ex: Exception` (exceção capturada)

#### Retorno
- `ResponseEntity<Map<String, Object>>`: HTTP 500 com status=500, error=Internal Server Error e message=Erro interno no servidor. Detalhes da exceção ficam no log.

### `error`
Monta o corpo padronizado de erro com código, identificação e mensagem em português. Visibilidade: privado.

#### Entrada
- `status: HttpStatus` (código de situação HTTP da resposta)
- `message: String` (mensagem apresentada ou enviada)

#### Retorno
- `ResponseEntity<Map<String, Object>>`: ResponseEntity com o status HTTP recebido e JSON status (código numérico), error (descrição HTTP do código) e message recebida.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
