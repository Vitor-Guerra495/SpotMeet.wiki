Conferência do tipo e do tamanho do anexo, gravação, download e limpeza dos arquivos sem uso.

**Camada:** API (service). **Arquivo:** [service/MeetingFileService.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/service/MeetingFileService.java#L29).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `MAX_BYTES` | `int` | Limite de bytes aceitos pelo serviço de arquivo ou foto. |
| `INVALID` | `String` | Mensagem de arquivo inválido. |
| `fileRepo` | `MeetingFileRepository` | Dependência `MeetingFileRepository`: Acesso à tabela meeting_files e exclusão dos arquivos sem uso |
| `meetingRepo` | `MeetingRepository` | Dependência `MeetingRepository`: Acesso à tabela meetings |
| `seriesRepo` | `MeetingSeriesRepository` | Dependência `MeetingSeriesRepository`: Acesso à tabela meeting_series |
| `access` | `MeetingAccess` | Serviço compartilhado de acesso, autorização e representação de reuniões. |

## Métodos ou funções declarados

### `upload`
Confere o presidente da comissão, tamanho e conteúdo do anexo; remove órfãos antigos e grava o arquivo no banco. Visibilidade: público.

#### Entrada
- `committeeId: Long` (identificador da comissão)
- `email: String` (e-mail, lido do token da sessão pelo controller, da conta autenticada que faz a operação)
- `upload: MultipartFile` (arquivo escolhido para envio)

#### Retorno
- `AttachmentDTO`: Metadados do anexo salvo: id, nome, tipo de conteúdo e tamanho em bytes; não contém os bytes do arquivo.

### `download`
Confere a autorização de leitura e devolve o arquivo anexado à reunião. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)
- `email: String` (e-mail, lido do token da sessão pelo controller, da conta autenticada que faz a operação)

#### Retorno
- `Download`: Registro Download com nome, tipo de conteúdo e bytes do anexo da reunião; lança exceção se a reunião não tiver anexo.

### `resolve`
Obtém o anexo escolhido e confere se pertence à comissão da reunião. Visibilidade: pacote.

#### Entrada
- `fileId: Long` (identificador do arquivo)
- `committee: Committee` (comissão em que o anexo da pauta foi enviado)
- `president: User` (conta do presidente da comissão)
- `current: MeetingFile` (operação ou valor corrente)

#### Retorno
- `MeetingFile`: Anexo validado para a comissão e o presidente; preserva a referência atual quando o id coincide. Retorna null quando fileId é null.

### `deleteIfUnused`
Remove o anexo apenas quando nenhuma reunião nem série o referencia. Visibilidade: pacote.

#### Entrada
- `file: MeetingFile` (arquivo da operação)

#### Retorno
- `void`: sem valor de retorno.

### `read`
Lê os bytes do envio multipart e transforma falhas de leitura em erro de validação. Visibilidade: privado.

#### Entrada
- `upload: MultipartFile` (arquivo escolhido para envio)

#### Retorno
- `byte[]`: Bytes não vazios do arquivo recebido, dentro do limite permitido; lança exceção para ausência, excesso de tamanho ou falha de leitura.

### `detect`
Identifica o formato permitido pelo conteúdo real do arquivo. Visibilidade: privado, estático.

#### Entrada
- `data: byte[]` (bytes reais do arquivo enviado, usados para conferir assinatura e formato do anexo)

#### Retorno
- `Kind`: Par MIME/extensão reconhecido pela assinatura do arquivo (PDF, JPEG, PNG, DOC ou DOCX); lança exceção se não reconhecer um tipo permitido.

### `startsWith`
Compara a assinatura inicial dos bytes com a sequência esperada. Visibilidade: privado, estático.

#### Entrada
- `data: byte[]` (bytes reais do arquivo enviado, usados para conferir assinatura e formato do anexo)
- `prefix: int...` (prefixo acrescentado ao texto)

#### Retorno
- `boolean`: True quando os bytes iniciais coincidem com todo o prefixo recebido; false para arquivo curto ou qualquer byte diferente.

### `isWordDocument`
Confere a estrutura ZIP esperada de um documento Word. Visibilidade: privado, estático.

#### Entrada
- `data: byte[]` (bytes reais do arquivo enviado, usados para conferir assinatura e formato do anexo)

#### Retorno
- `boolean`: True se o ZIP contém word/document.xml; false se não contiver ou não puder ser lido como ZIP.

### `cleanName`
Remove caminhos e caracteres inadequados do nome do anexo. Visibilidade: privado, estático.

#### Entrada
- `original: String` (valor original antes da normalização)
- `extension: String` (extensão inferida para o arquivo)

#### Retorno
- `String`: Nome de arquivo sanitizado com extensão coerente e no máximo 150 caracteres, preservando .jpeg quando aplicável.

## Tipo interno `MeetingFileService.Download`

Arquivo de pauta liberado para download: nome, tipo de conteúdo e bytes.

**Camada:** API (service). **Arquivo:** [service/MeetingFileService.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/service/MeetingFileService.java#L35).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `fileName` | `String` | Nome do arquivo. |
| `contentType` | `String` | Tipo MIME do conteúdo. |
| `data` | `byte[]` | Bytes do arquivo de pauta autorizado para download. |

### Métodos ou funções declarados

#### `fileName`
Devolve nome do arquivo. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Nome do arquivo.

#### `contentType`
Devolve tipo MIME do conteúdo. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Tipo MIME do conteúdo.

#### `data`
Devolve bytes do arquivo de pauta autorizado para download. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `byte[]`: Bytes do arquivo de pauta autorizado para download.

O Java também fornece o construtor canônico, equals, hashCode e toString do record. A ficha enumera os acessores e as operações próprias, sem repetir os métodos padrão de Object.

## Tipo interno `MeetingFileService.Kind`

Tipo de arquivo aceito como anexo: tipo de conteúdo e extensão conferidos pelos primeiros bytes.

**Camada:** API (service). **Arquivo:** [service/MeetingFileService.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/service/MeetingFileService.java#L37).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `contentType` | `String` | Tipo MIME do conteúdo. |
| `extension` | `String` | Extensão inferida para o arquivo. |

### Métodos ou funções declarados

#### `contentType`
Devolve tipo MIME do conteúdo. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Tipo MIME do conteúdo.

#### `extension`
Devolve extensão inferida para o arquivo. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Extensão inferida para o arquivo.

O Java também fornece o construtor canônico, equals, hashCode e toString do record. A ficha enumera os acessores e as operações próprias, sem repetir os métodos padrão de Object.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
