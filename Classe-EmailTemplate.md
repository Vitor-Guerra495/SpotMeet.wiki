Monta a versão em HTML e a versão em texto simples de cada e-mail a partir dos mesmos blocos, com cabeçalho só com o nome SpotMeet e os valores escapados.

**Camada:** API (service). **Arquivo:** [service/EmailTemplate.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/service/EmailTemplate.java#L12).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `ACCOUNT_FOOTER` | `String` | Rodapé dos e-mails referentes à conta. |
| `MEMBER_FOOTER` | `String` | Rodapé dos e-mails enviados a integrantes. |
| `FONT` | `String` | Família de fonte utilizada no HTML dos e-mails. |
| `TEXT` | `String` | Cor principal do texto do e-mail. |
| `MUTED` | `String` | Cor dos textos secundários do e-mail. |
| `LINE` | `String` | Cor das divisórias do e-mail. |
| `PANEL` | `String` | Cor de fundo dos quadros de informação do e-mail. |
| `WARNING` | `String` | Cor do quadro de alerta do e-mail. |
| `WARNING_TEXT` | `String` | Cor do texto dos alertas do e-mail. |
| `subject` | `String` | Assunto do e-mail. |
| `preheader` | `String` | Resumo exibido pelo cliente de e-mail. |
| `html` | `StringBuilder` | Blocos HTML do corpo do e-mail em construção, antes de receber a página e o rodapé. |
| `text` | `StringBuilder` | Corpo em texto simples do e-mail em construção, acumulado no StringBuilder. |

## Métodos ou funções declarados

### `EmailTemplate`
Inicializa a instância com os argumentos declarados. Visibilidade: pacote.

#### Entrada
- `subject: String` (Assunto do e-mail)
- `preheader: String` (Resumo exibido pelo cliente de e-mail)
- `name: String` (nome do destinatário usado na saudação do e-mail)
- `intro: String` (texto inicial da mensagem de e-mail)

#### Retorno
- `EmailTemplate`: Instância de `EmailTemplate` inicializada com as entradas indicadas nesta linha.

### `badge`
Acrescenta ao HTML um selo de sucesso ou alerta com o rótulo informado. Visibilidade: pacote.

#### Entrada
- `label: String` (rótulo visível)
- `tone: Tone` (tom visual do elemento)

#### Retorno
- `EmailTemplate`: A mesma instância do construtor, após acrescentar o selo ao HTML; a versão em texto não recebe esse selo.

### `heading`
Acrescenta o título principal às versões HTML e texto do e-mail. Visibilidade: pacote.

#### Entrada
- `title: String` (título apresentado)

#### Retorno
- `EmailTemplate`: A mesma instância do construtor, após acrescentar o título às versões HTML e texto.

### `code`
Acrescenta o código de seis dígitos e a orientação de validade às versões HTML e texto. Visibilidade: pacote.

#### Entrada
- `label: String` (rótulo visível)
- `code: String` (código de verificação informado)

#### Retorno
- `EmailTemplate`: A mesma instância do construtor, após acrescentar o código, seu rótulo e o aviso de validade às versões HTML e texto.

### `details`
Acrescenta os pares de rótulo e valor à tabela de detalhes e à versão em texto. Visibilidade: pacote.

#### Entrada
- `labelsAndValues: String...` (sequência com quantidade par de textos: rótulo seguido de valor de cada detalhe do e-mail)

#### Retorno
- `EmailTemplate`: A mesma instância do construtor, após acrescentar os pares de rótulo/valor às versões HTML e texto.

### `reason`
Destaca a justificativa da decisão antes dos demais detalhes da mensagem. Visibilidade: pacote.

#### Entrada
- `reason: String` (justificativa da decisão)

#### Retorno
- `EmailTemplate`: A mesma instância do construtor, após acrescentar o motivo às versões HTML e texto.

### `emailChange`
Acrescenta a comparação entre o endereço de e-mail anterior e o novo. Visibilidade: pacote.

#### Entrada
- `oldEmail: String` (endereço de e-mail substituído)
- `newEmail: String` (novo endereço de e-mail solicitado)

#### Retorno
- `EmailTemplate`: A mesma instância do construtor, após acrescentar a comparação do e-mail anterior com o novo.

### `changes`
Acrescenta rótulo, valor anterior e valor novo de cada alteração, destacando a substituição no HTML. Visibilidade: pacote.

#### Entrada
- `rows: List<String[]>` (triplas com rótulo, valor anterior e valor novo de cada alteração a mostrar no e-mail)

#### Retorno
- `EmailTemplate`: A mesma instância do construtor, após acrescentar as comparações de valores anteriores e novos às versões HTML e texto.

### `section`
Acrescenta o título de uma seção às versões HTML e texto. Visibilidade: pacote.

#### Entrada
- `label: String` (rótulo visível)

#### Retorno
- `EmailTemplate`: A mesma instância do construtor, após acrescentar o rótulo da seção às versões HTML e texto.

### `button`
Acrescenta um botão e seu endereço ao e-mail somente quando a URL HTTP ou HTTPS é válida. Visibilidade: pacote.

#### Entrada
- `label: String` (rótulo visível)
- `url: String` (endereço a consultar ou abrir)

#### Retorno
- `EmailTemplate`: A mesma instância do construtor; acrescenta o botão/link apenas para uma URL HTTP(S) válida e permanece inalterada para URL ausente ou inválida.

### `note`
Acrescenta um quadro informativo com título e texto. Visibilidade: pacote.

#### Entrada
- `title: String` (título apresentado)
- `body: String` (texto que compõe o parágrafo ou quadro do e-mail, acrescentado ao HTML com escape e à versão em texto simples)

#### Retorno
- `EmailTemplate`: A mesma instância do construtor, após acrescentar um quadro de nota e seu equivalente em texto.

### `warning`
Acrescenta um quadro de alerta com título e texto. Visibilidade: pacote.

#### Entrada
- `title: String` (título apresentado)
- `body: String` (texto que compõe o parágrafo ou quadro do e-mail, acrescentado ao HTML com escape e à versão em texto simples)

#### Retorno
- `EmailTemplate`: A mesma instância do construtor, após acrescentar um quadro de aviso e seu equivalente em texto.

### `paragraph`
Acrescenta um parágrafo escapado ao HTML e seu equivalente em texto simples. Visibilidade: pacote.

#### Entrada
- `body: String` (texto que compõe o parágrafo ou quadro do e-mail, acrescentado ao HTML com escape e à versão em texto simples)

#### Retorno
- `EmailTemplate`: A mesma instância do construtor, após acrescentar o parágrafo às versões HTML e texto.

### `build`
Finaliza a página HTML e o texto simples com rodapé e assinatura e devolve a mensagem montada. Visibilidade: pacote.

#### Entrada
- `footer: String` (motivo do recebimento do e-mail, acrescentado ao rodapé)
- `signature: String` (assinatura acrescentada ao rodapé das duas versões do e-mail)

#### Retorno
- `Email`: Novo registro Email com assunto, corpo em texto simples e página HTML completa, incluindo rodapé e assinatura; não envia o e-mail.

### `box`
Monta o quadro de informação ou alerta nas cores informadas e acrescenta seu texto à versão simples. Visibilidade: privado.

#### Entrada
- `background: String` (cor de fundo)
- `titleColor: String` (cor do título)
- `title: String` (título apresentado)
- `body: String` (texto que compõe o parágrafo ou quadro do e-mail, acrescentado ao HTML com escape e à versão em texto simples)

#### Retorno
- `EmailTemplate`: A mesma instância do construtor, após acrescentar o quadro com título/corpo e seu equivalente em texto.

### `table`
Produz a abertura de uma tabela de apresentação do HTML com os estilos recebidos. Visibilidade: privado, estático.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Trecho HTML que abre uma tabela de apresentação com largura de 100%; a sobrecarga recebe os atributos extras a incluir.

### `table`
Produz a abertura de uma tabela de apresentação do HTML com os estilos recebidos. Visibilidade: privado, estático.

#### Entrada
- `style: String` (atributo de estilo acrescentado à abertura da tabela HTML)

#### Retorno
- `String`: Trecho HTML que abre uma tabela de apresentação com largura de 100%; a sobrecarga recebe os atributos extras a incluir.

### `space`
Produz um espaçamento vertical da altura informada no HTML. Visibilidade: privado, estático.

#### Entrada
- `height: int` (altura em pixels do espaço vertical entre os blocos HTML)

#### Retorno
- `String`: Trecho HTML de espaçamento vertical com a altura recebida em pixels.

### `font`
Monta a declaração CSS de peso, tamanho, altura da linha e cor da fonte. Visibilidade: privado, estático.

#### Entrada
- `weight: int` (peso numérico da fonte na declaração CSS)
- `size: int` (tamanho da fonte em pixels)
- `lineHeight: int` (altura da linha em pixels)
- `color: String` (cor aplicada ao elemento)

#### Retorno
- `String`: Declarações CSS de fonte, tamanho, altura de linha e cor com os valores recebidos.

### `e`
Escapa caracteres HTML do valor recebido, convertendo null em texto vazio. Visibilidade: privado, estático.

#### Entrada
- `value: String` (texto inserido no HTML do e-mail, que precisa ter caracteres especiais escapados)

#### Retorno
- `String`: Texto escapado para HTML em UTF-8; texto vazio para entrada null.

### `oneLine`
Remove quebras de linha e tabulações do assunto, mantendo-o em uma única linha. Visibilidade: pacote, estático.

#### Entrada
- `value: String` (assunto do e-mail antes de remover quebras de linha e tabulações)

#### Retorno
- `String`: Texto com quebras de linha/tabulações substituídas por espaços e extremidades aparadas; texto vazio para entrada null.

## Tipo interno `EmailTemplate.Email`

Mensagem pronta com assunto, corpo em texto simples e corpo HTML.

**Camada:** API (service). **Arquivo:** [service/EmailTemplate.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/service/EmailTemplate.java#L14).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `subject` | `String` | Assunto do e-mail, normalizado para uma única linha. |
| `text` | `String` | Versão final do e-mail em texto simples, sem marcação HTML. |
| `html` | `String` | Página HTML final do e-mail, com cabeçalho, blocos, assinatura e rodapé. |

### Métodos ou funções declarados

#### `subject`
Devolve assunto do e-mail, normalizado para uma única linha. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Assunto do e-mail, normalizado para uma única linha.

#### `text`
Devolve versão final do e-mail em texto simples, sem marcação HTML. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Versão final do e-mail em texto simples, sem marcação HTML.

#### `html`
Devolve página HTML final do e-mail, com cabeçalho, blocos, assinatura e rodapé. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Página HTML final do e-mail, com cabeçalho, blocos, assinatura e rodapé.

O Java também fornece o construtor canônico, equals, hashCode e toString do record. A ficha enumera os acessores e as operações próprias, sem repetir os métodos padrão de Object.

## Tipo interno `EmailTemplate.Tone`

Cores do selo de destaque do e-mail: sucesso ou alerta.

**Camada:** API (service). **Arquivo:** [service/EmailTemplate.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/service/EmailTemplate.java#L16).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `SUCCESS` | `Tone` | Cores de selo de sucesso no e-mail. |
| `DANGER` | `Tone` | Cores de selo de alerta ou recusa no e-mail. |
| `background` | `String` | Cor de fundo. |
| `color` | `String` | Cor aplicada ao elemento. |

### Métodos ou funções declarados

#### `Tone`
Inicializa a instância com os argumentos declarados. Visibilidade: pacote.

##### Entrada
- `background: String` (Cor de fundo)
- `color: String` (Cor aplicada ao elemento)

##### Retorno
- `Tone`: Instância de `Tone` inicializada com as entradas indicadas nesta linha.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
