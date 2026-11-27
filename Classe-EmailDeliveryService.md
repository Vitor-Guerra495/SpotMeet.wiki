Envia o e-mail (HTML com texto simples alternativo) em segundo plano pelo SMTP, ou registra o código no log quando o SMTP não está configurado.

**Camada:** API (service). **Arquivo:** [service/EmailDeliveryService.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/service/EmailDeliveryService.java#L15).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `log` | `Logger` | Registrador de eventos e falhas do servidor. |
| `mailSender` | `JavaMailSender` | Cliente SMTP configurado pelo Spring Mail. |
| `sender` | `String` | Remetente do e-mail. |
| `smtpPassword` | `String` | Credencial do servidor SMTP. |

## Métodos ou funções declarados

### `sendEmail`
Entrega o e-mail com código ou registra somente o código de QA quando o SMTP está desabilitado. Visibilidade: público.

#### Entrada
- `recipient: String` (destinatário do e-mail)
- `email: EmailTemplate.Email` (Mensagem com assunto, texto simples e HTML)
- `code: String` (código de verificação informado)
- `expiresAt: LocalDateTime` (instante de expiração)

#### Retorno
- `void`: sem valor de retorno.

### `sendNotice`
Entrega um aviso sem código quando há SMTP configurado. Visibilidade: público.

#### Entrada
- `recipient: String` (destinatário do e-mail)
- `email: EmailTemplate.Email` (Mensagem com assunto, texto simples e HTML)

#### Retorno
- `void`: sem valor de retorno.

### `sendMessage`
Cria uma mensagem MIME com versões em texto e HTML e solicita sua entrega ao servidor SMTP. Visibilidade: privado.

#### Entrada
- `recipient: String` (destinatário do e-mail)
- `email: EmailTemplate.Email` (Mensagem com assunto, texto simples e HTML)

#### Retorno
- `void`: sem valor de retorno.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
