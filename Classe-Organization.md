Cadastro da organização: nome, chave, CNPJ, dono, situação de análise, justificativas e opção listed que controla a exibição na lista da aba Entrar.

**Camada:** API (model). **Arquivo:** [model/Organization.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/model/Organization.java#L16).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `moderationReason` | `String` | Motivo informado pelo administrador do sistema ao rejeitar ou bloquear a organização (3 a 500 caracteres); é apagado quando a organização é aprovada ou reativada. |
| `resubmissionNote` | `String` | Justificativa escrita pelo dono ao reenviar para avaliação uma organização recusada (3 a 500 caracteres). Nula enquanto a reavaliação não foi pedida; é mantida depois da nova decisão do administrador. |
| `resubmittedAt` | `LocalDateTime` | Data e hora em que o dono pediu a reavaliação. Nula enquanto não foi pedida; preenchida, impede um novo reenvio, pois a reavaliação só pode ser usada uma vez. |
| `id` | `Long` | Identificador único da organização, gerado automaticamente. |
| `name` | `String` | Nome da organização. |
| `accessKey` | `String` | Chave de acesso, formato `#Nome`, usada para solicitar entrada. |
| `owner` | `User` | Dono atual da organização (quem a criou ou quem recebeu a liderança por transferência). |
| `cnpj` | `String` | CNPJ, opcional; se informado, não pode repetir. |
| `approved` | `boolean` | Aprovada pelo SysAdmin. Padrão `false`. |
| `listed` | `boolean` | Indica se a organização aparece na lista da aba Entrar depois de aprovada. Verdadeiro por padrão; o dono ou o vice-líder pode desligar para uma organização privada, que só é encontrada pela chave. |
| `status` | `String` | `PENDING`, `APPROVED`, `REJECTED` ou `BLOCKED`. Padrão `PENDING`, definido no Java (a coluna não tem `NOT NULL`). |
| `createdAt` | `LocalDateTime` | Data de criação. |

## Métodos ou funções declarados

### `getModerationReason`
Retorna o campo `moderationReason`: motivo informado pelo administrador do sistema ao rejeitar ou bloquear a organização (3 a 500 caracteres); é apagado quando a organização é aprovada ou reativada. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Motivo informado pelo administrador do sistema ao rejeitar ou bloquear a organização (3 a 500 caracteres); é apagado quando a organização é aprovada ou reativada.

### `setModerationReason`
Altera o campo `moderationReason`: motivo informado pelo administrador do sistema ao rejeitar ou bloquear a organização (3 a 500 caracteres); é apagado quando a organização é aprovada ou reativada. Visibilidade: público.

#### Entrada
- `moderationReason: String` (Motivo informado pelo administrador do sistema ao rejeitar ou bloquear a organização (3 a 500 caracteres); é apagado quando a organização é aprovada ou reativada)

#### Retorno
- `void`: sem valor de retorno.

### `getResubmissionNote`
Retorna o campo `resubmissionNote`: justificativa escrita pelo dono ao reenviar para avaliação uma organização recusada (3 a 500 caracteres). Nula enquanto a reavaliação não foi pedida; é mantida depois da nova decisão do administrador. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Justificativa escrita pelo dono ao reenviar para avaliação uma organização recusada (3 a 500 caracteres). Nula enquanto a reavaliação não foi pedida; é mantida depois da nova decisão do administrador.

### `setResubmissionNote`
Altera o campo `resubmissionNote`: justificativa escrita pelo dono ao reenviar para avaliação uma organização recusada (3 a 500 caracteres). Nula enquanto a reavaliação não foi pedida; é mantida depois da nova decisão do administrador. Visibilidade: público.

#### Entrada
- `resubmissionNote: String` (Justificativa escrita pelo dono ao reenviar para avaliação uma organização recusada (3 a 500 caracteres). Nula enquanto a reavaliação não foi pedida; é mantida depois da nova decisão do administrador)

#### Retorno
- `void`: sem valor de retorno.

### `getResubmittedAt`
Retorna o campo `resubmittedAt`: data e hora em que o dono pediu a reavaliação. Nula enquanto não foi pedida; preenchida, impede um novo reenvio, pois a reavaliação só pode ser usada uma vez. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Data e hora em que o dono pediu a reavaliação. Nula enquanto não foi pedida; preenchida, impede um novo reenvio, pois a reavaliação só pode ser usada uma vez.

### `setResubmittedAt`
Altera o campo `resubmittedAt`: data e hora em que o dono pediu a reavaliação. Nula enquanto não foi pedida; preenchida, impede um novo reenvio, pois a reavaliação só pode ser usada uma vez. Visibilidade: público.

#### Entrada
- `resubmittedAt: LocalDateTime` (Data e hora em que o dono pediu a reavaliação. Nula enquanto não foi pedida; preenchida, impede um novo reenvio, pois a reavaliação só pode ser usada uma vez)

#### Retorno
- `void`: sem valor de retorno.

### `Organization`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Organization`: Instância de `Organization` inicializada com as entradas indicadas nesta linha.

### `onCreate`
Inicializa os campos do registro no callback @PrePersist, antes da inserção. Visibilidade: protegido.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `getId`
Retorna o campo `id`: identificador único da organização, gerado automaticamente. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador único da organização, gerado automaticamente.

### `setId`
Altera o campo `id`: identificador único da organização, gerado automaticamente. Visibilidade: público.

#### Entrada
- `id: Long` (Identificador único da organização, gerado automaticamente)

#### Retorno
- `void`: sem valor de retorno.

### `getName`
Retorna o campo `name`: nome da organização. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Nome da organização.

### `setName`
Altera o campo `name`: nome da organização. Visibilidade: público.

#### Entrada
- `name: String` (Nome da organização)

#### Retorno
- `void`: sem valor de retorno.

### `getAccessKey`
Retorna o campo `accessKey`: chave de acesso, formato `#Nome`, usada para solicitar entrada. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Chave de acesso, formato `#Nome`, usada para solicitar entrada.

### `setAccessKey`
Altera o campo `accessKey`: chave de acesso, formato `#Nome`, usada para solicitar entrada. Visibilidade: público.

#### Entrada
- `accessKey: String` (Chave de acesso, formato `#Nome`, usada para solicitar entrada)

#### Retorno
- `void`: sem valor de retorno.

### `getOwner`
Retorna o campo `owner`: dono atual da organização (quem a criou ou quem recebeu a liderança por transferência). Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `User`: Dono atual da organização (quem a criou ou quem recebeu a liderança por transferência).

### `setOwner`
Altera o campo `owner`: dono atual da organização (quem a criou ou quem recebeu a liderança por transferência). Visibilidade: público.

#### Entrada
- `owner: User` (Dono atual da organização (quem a criou ou quem recebeu a liderança por transferência))

#### Retorno
- `void`: sem valor de retorno.

### `getCnpj`
Retorna o campo `cnpj`: CNPJ, opcional; se informado, não pode repetir. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: CNPJ, opcional; se informado, não pode repetir.

### `setCnpj`
Altera o campo `cnpj`: CNPJ, opcional; se informado, não pode repetir. Visibilidade: público.

#### Entrada
- `cnpj: String` (CNPJ, opcional; se informado, não pode repetir)

#### Retorno
- `void`: sem valor de retorno.

### `isApproved`
Retorna o indicador `approved`: aprovada pelo SysAdmin. Padrão `false`. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: Aprovada pelo SysAdmin. Padrão `false`.

### `setApproved`
Altera o campo `approved`: aprovada pelo SysAdmin. Padrão `false`. Visibilidade: público.

#### Entrada
- `approved: boolean` (Aprovada pelo SysAdmin. Padrão `false`)

#### Retorno
- `void`: sem valor de retorno.

### `isListed`
Retorna o indicador `listed`: indica se a organização aparece na lista da aba Entrar depois de aprovada. Verdadeiro por padrão; o dono ou o vice-líder pode desligar para uma organização privada, que só é encontrada pela chave. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: Indica se a organização aparece na lista da aba Entrar depois de aprovada. Verdadeiro por padrão; o dono ou o vice-líder pode desligar para uma organização privada, que só é encontrada pela chave.

### `setListed`
Altera o campo `listed`: indica se a organização aparece na lista da aba Entrar depois de aprovada. Verdadeiro por padrão; o dono ou o vice-líder pode desligar para uma organização privada, que só é encontrada pela chave. Visibilidade: público.

#### Entrada
- `listed: boolean` (Indica se a organização aparece na lista da aba Entrar depois de aprovada. Verdadeiro por padrão; o dono ou o vice-líder pode desligar para uma organização privada, que só é encontrada pela chave)

#### Retorno
- `void`: sem valor de retorno.

### `getStatus`
Retorna o campo `status`: `PENDING`, `APPROVED`, `REJECTED` ou `BLOCKED`. Padrão `PENDING`, definido no Java (a coluna não tem `NOT NULL`). Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: `PENDING`, `APPROVED`, `REJECTED` ou `BLOCKED`. Padrão `PENDING`, definido no Java (a coluna não tem `NOT NULL`).

### `setStatus`
Altera o campo `status`: `PENDING`, `APPROVED`, `REJECTED` ou `BLOCKED`. Padrão `PENDING`, definido no Java (a coluna não tem `NOT NULL`). Visibilidade: público.

#### Entrada
- `status: String` (`PENDING`, `APPROVED`, `REJECTED` ou `BLOCKED`. Padrão `PENDING`, definido no Java (a coluna não tem `NOT NULL`))

#### Retorno
- `void`: sem valor de retorno.

### `getCreatedAt`
Retorna o campo `createdAt`: data de criação. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Data de criação.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
