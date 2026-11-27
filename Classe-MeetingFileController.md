Rotas de enviar e baixar o anexo da pauta.

**Camada:** API (controller). **Arquivo:** [controller/MeetingFileController.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/controller/MeetingFileController.java#L24).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `fileService` | `MeetingFileService` | Dependência `MeetingFileService`: Conferência do tipo e do tamanho do anexo, gravação, download e limpeza dos arquivos sem uso |

## Métodos ou funções declarados

### `getEmail`
Obtém o e-mail da identidade autenticada para identificar o executor nas regras do serviço. Visibilidade: privado.

#### Entrada
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `String`: E-mail extraído de Authentication. Sem autenticação ou nome, lança SecurityException; não devolve uma resposta HTTP diretamente.

### `upload`
Recebe POST no caminho `/api/committees/{committeeId}/meeting-files` do controller e encaminha a operação a `fileService.upload`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `committeeId: Long` (identificador da comissão)
- `file: MultipartFile` (arquivo da operação)
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<AttachmentDTO>`: HTTP 201 com MeetingResponseDTO.AttachmentDTO (metadados do anexo armazenado); não devolve os bytes do arquivo.

### `download`
Recebe GET no caminho `/api/meetings/{meetingId}/attachment` do controller e encaminha a operação a `fileService.download`, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `auth: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `ResponseEntity<byte[]>`: HTTP 200 com bytes do anexo, Content-Type do arquivo, Content-Disposition: attachment com nome UTF-8, Cache-Control: no-store e X-Content-Type-Options: nosniff.

### `missingFile`
Devolve HTTP 400 quando a requisição não contém o arquivo obrigatório. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `ResponseEntity<?>`: HTTP 400 com JSON message solicitando a seleção de um arquivo.

### `oversizedFile`
Devolve HTTP 413 quando o envio excede o limite multipart. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `ResponseEntity<?>`: HTTP 413 com JSON message informando o limite de 10 MB do anexo.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
