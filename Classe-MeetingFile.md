Arquivo anexado à pauta.

**Camada:** API (model). **Arquivo:** [model/MeetingFile.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/model/MeetingFile.java#L15).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador único do anexo da pauta, gerado automaticamente. |
| `committee` | `Committee` | Comissão em que o arquivo foi enviado. |
| `uploadedBy` | `User` | Presidente que enviou o arquivo; nulo se a conta for excluída. |
| `fileName` | `String` | Nome do arquivo, sem pastas, com a extensão do tipo real, de até 150 caracteres. |
| `contentType` | `String` | Tipo do conteúdo conferido pelo começo do arquivo: application/pdf, application/msword, o tipo do DOCX, image/jpeg ou image/png. |
| `sizeBytes` | `long` | Tamanho do arquivo em bytes, até 10 MB. |
| `data` | `byte[]` | Conteúdo do arquivo. |
| `createdAt` | `LocalDateTime` | Data e hora do envio; arquivos que nenhuma reunião usa são apagados depois de um dia. |

## Métodos ou funções declarados

### `MeetingFile`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `MeetingFile`: Instância de `MeetingFile` inicializada com as entradas indicadas nesta linha.

### `onCreate`
Inicializa os campos do registro no callback @PrePersist, antes da inserção. Visibilidade: protegido.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `getId`
Retorna o campo `id`: identificador único do anexo da pauta, gerado automaticamente. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador único do anexo da pauta, gerado automaticamente.

### `setId`
Altera o campo `id`: identificador único do anexo da pauta, gerado automaticamente. Visibilidade: público.

#### Entrada
- `id: Long` (Identificador único do anexo da pauta, gerado automaticamente)

#### Retorno
- `void`: sem valor de retorno.

### `getCommittee`
Retorna o campo `committee`: comissão em que o arquivo foi enviado. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Committee`: Comissão em que o arquivo foi enviado.

### `setCommittee`
Altera o campo `committee`: comissão em que o arquivo foi enviado. Visibilidade: público.

#### Entrada
- `committee: Committee` (Comissão em que o arquivo foi enviado)

#### Retorno
- `void`: sem valor de retorno.

### `getUploadedBy`
Retorna o campo `uploadedBy`: presidente que enviou o arquivo; nulo se a conta for excluída. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `User`: Presidente que enviou o arquivo; nulo se a conta for excluída.

### `setUploadedBy`
Altera o campo `uploadedBy`: presidente que enviou o arquivo; nulo se a conta for excluída. Visibilidade: público.

#### Entrada
- `uploadedBy: User` (Presidente que enviou o arquivo; nulo se a conta for excluída)

#### Retorno
- `void`: sem valor de retorno.

### `getFileName`
Retorna o campo `fileName`: nome do arquivo, sem pastas, com a extensão do tipo real, de até 150 caracteres. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Nome do arquivo, sem pastas, com a extensão do tipo real, de até 150 caracteres.

### `setFileName`
Altera o campo `fileName`: nome do arquivo, sem pastas, com a extensão do tipo real, de até 150 caracteres. Visibilidade: público.

#### Entrada
- `fileName: String` (Nome do arquivo, sem pastas, com a extensão do tipo real, de até 150 caracteres)

#### Retorno
- `void`: sem valor de retorno.

### `getContentType`
Retorna o campo `contentType`: tipo do conteúdo conferido pelo começo do arquivo: application/pdf, application/msword, o tipo do DOCX, image/jpeg ou image/png. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Tipo do conteúdo conferido pelo começo do arquivo: application/pdf, application/msword, o tipo do DOCX, image/jpeg ou image/png.

### `setContentType`
Altera o campo `contentType`: tipo do conteúdo conferido pelo começo do arquivo: application/pdf, application/msword, o tipo do DOCX, image/jpeg ou image/png. Visibilidade: público.

#### Entrada
- `contentType: String` (Tipo do conteúdo conferido pelo começo do arquivo: application/pdf, application/msword, o tipo do DOCX, image/jpeg ou image/png)

#### Retorno
- `void`: sem valor de retorno.

### `getSizeBytes`
Retorna o campo `sizeBytes`: tamanho do arquivo em bytes, até 10 MB. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `long`: Tamanho do arquivo em bytes, até 10 MB.

### `setSizeBytes`
Altera o campo `sizeBytes`: tamanho do arquivo em bytes, até 10 MB. Visibilidade: público.

#### Entrada
- `sizeBytes: long` (Tamanho do arquivo em bytes, até 10 MB)

#### Retorno
- `void`: sem valor de retorno.

### `getData`
Retorna o campo `data`: conteúdo do arquivo. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `byte[]`: Conteúdo do arquivo.

### `setData`
Altera o campo `data`: conteúdo do arquivo. Visibilidade: público.

#### Entrada
- `data: byte[]` (Conteúdo do arquivo)

#### Retorno
- `void`: sem valor de retorno.

### `getCreatedAt`
Retorna o campo `createdAt`: data e hora do envio; arquivos que nenhuma reunião usa são apagados depois de um dia. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Data e hora do envio; arquivos que nenhuma reunião usa são apagados depois de um dia.

### `setCreatedAt`
Altera o campo `createdAt`: data e hora do envio; arquivos que nenhuma reunião usa são apagados depois de um dia. Visibilidade: público.

#### Entrada
- `createdAt: LocalDateTime` (Data e hora do envio; arquivos que nenhuma reunião usa são apagados depois de um dia)

#### Retorno
- `void`: sem valor de retorno.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
