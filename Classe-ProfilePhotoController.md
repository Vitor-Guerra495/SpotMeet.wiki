Rotas GET, PUT e DELETE /api/users/me/photo e GET /api/users/{userId}/photo (foto de outra pessoa, só leitura), com conversão dos erros da foto em HTTP.

**Camada:** API (controller). **Arquivo:** [controller/ProfilePhotoController.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/controller/ProfilePhotoController.java#L17).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `photos` | `ProfilePhotoService` | Dependência `ProfilePhotoService`: Consulta, valida, regrava (JPEG quadrado de até 512 pixels) e remove a foto da conta autenticada; getOf lê a foto de outra conta. |

## Métodos ou funções declarados

### `ProfilePhotoController`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
- `photos: ProfilePhotoService` (Dependência `ProfilePhotoService`: Consulta, valida, regrava (JPEG quadrado de até 512 pixels) e remove a foto da conta autenticada; getOf lê a foto de outra conta)

#### Retorno
- `ProfilePhotoController`: Instância de `ProfilePhotoController` inicializada com as entradas indicadas nesta linha.

### `get`
Consulta a foto do próprio usuário e devolve JPEG em Base64, versão e identificador da conta. Visibilidade: público.

#### Entrada
- `authentication: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com ProfilePhotoResponseDTO (userId, imageBase64, version); sem foto, imagem e versão são null. Cache-Control: no-store. Em respond, ausência de autenticação ou SecurityException produz 401, InvalidProfilePhotoException produz 400 e outra exceção produz 503, sempre com JSON message e Cache-Control: no-store.

### `getOf`
Recebe GET no caminho `/{userId}/photo` do controller, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `userId: Long` (identificador da conta de usuário)
- `authentication: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com ProfilePhotoResponseDTO do userId solicitado; sem foto, imagem e versão são null. Cache-Control: no-store. Em respond, ausência de autenticação ou SecurityException produz 401, InvalidProfilePhotoException produz 400 e outra exceção produz 503, sempre com JSON message e Cache-Control: no-store.

### `save`
Recebe o arquivo multipart e solicita a gravação da foto do usuário autenticado. Visibilidade: público.

#### Entrada
- `photo: MultipartFile` (foto de perfil)
- `authentication: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<?>`: HTTP 200 com ProfilePhotoResponseDTO da foto salva e sua nova versão. Cache-Control: no-store. Em respond, ausência de autenticação ou SecurityException produz 401, InvalidProfilePhotoException produz 400 e outra exceção produz 503, sempre com JSON message e Cache-Control: no-store.

### `remove`
Remove a foto do usuário autenticado e devolve HTTP 204 sem corpo. Visibilidade: público.

#### Entrada
- `authentication: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<?>`: HTTP 204 sem corpo após a remoção, inclusive quando não há foto, com Cache-Control: no-store. Em respond, ausência de autenticação ou SecurityException produz 401, InvalidProfilePhotoException produz 400 e outra exceção produz 503, sempre com JSON message e Cache-Control: no-store.

### `respond`
Executa a operação de foto, impede cache da resposta e converte foto inválida em HTTP 400, falta de autenticação em HTTP 401 e outra falha em HTTP 503. Visibilidade: privado.

#### Entrada
- `authentication: Authentication` (Identidade, credenciais e permissões da conta autenticada)
- `operation: Supplier<ResponseEntity<?>>` (operação a executar)

#### Retorno
- `ResponseEntity<?>`: Preserva o status e o corpo retornados pela operação, acrescentando Cache-Control: no-store. Pode preservar 204 com corpo nulo. Em respond, ausência de autenticação ou SecurityException produz 401, InvalidProfilePhotoException produz 400 e outra exceção produz 503, sempre com JSON message e Cache-Control: no-store.

### `missingPhoto`
Responde HTTP 400 quando o envio não contém a parte obrigatória da foto. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `ResponseEntity<?>`: HTTP 400 com JSON message informando que é preciso selecionar a foto; Cache-Control: no-store.

### `oversizedPhoto`
Responde HTTP 413 quando o envio ultrapassa o limite multipart do servidor. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `ResponseEntity<?>`: HTTP 413 com JSON message e Cache-Control: no-store quando o limite multipart do servidor é ultrapassado. A mensagem menciona 1 MB, mas o limite de 1 MB da imagem no serviço gera 400.

### `error`
Monta a resposta HTTP de erro com a mensagem exibida pelo aplicativo. Visibilidade: privado.

#### Entrada
- `status: HttpStatus` (código de situação HTTP da resposta)
- `message: String` (mensagem apresentada ou enviada)

#### Retorno
- `ResponseEntity<?>`: ResponseEntity com o status recebido, JSON contendo somente message e Cache-Control: no-store.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
