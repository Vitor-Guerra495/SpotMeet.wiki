Páginas em HTML dos PDFs do aplicativo: as votações da reunião (pollsPdf) e o manual de utilização (manualPdf), com o mesmo conteúdo que a pessoa vê na tela.

**Camada:** Aplicativo (utilitário). **Arquivo:** [utils/pdfPages.ts](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/utils/pdfPages.ts#L1).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

### `pad`
Completa números de data e hora com zero à esquerda. Visibilidade: módulo.

#### Entrada
- `value: number` (valor recebido para leitura ou alteração)

#### Retorno
- `string`: Texto obtido na operação: Completa números de data e hora com zero à esquerda.

### `plural`
Escolhe a forma singular ou plural conforme a quantidade. Visibilidade: módulo.

#### Entrada
- `value: number` (valor recebido para leitura ou alteração)
- `one: string` (texto para uma ocorrência)
- `many: string` (texto para várias ocorrências)

#### Retorno
- `string`: Texto obtido na operação: Escolhe a forma singular ou plural conforme a quantidade.

### `escapeHtml`
Troca os caracteres especiais do HTML (&, <, >, aspas e apóstrofo) para que nomes, perguntas e justificativas apareçam como texto no PDF. Visibilidade: público.

#### Entrada
- `value: string` (texto que vai dentro do HTML do PDF)

#### Retorno
- `string`: Texto com &, <, >, aspas e apóstrofo trocados pelas entidades do HTML.

### `generatedAt`
Escreve a data e a hora da geração no formato dd/mm/aaaa às hh:mm. Visibilidade: público.

#### Entrada
- `date: Date` (momento da geração do PDF)

#### Retorno
- `string`: Data e hora no formato dd/mm/aaaa às hh:mm.

### `pdfPage`
Monta a página HTML completa do PDF, com o nome SpotMeet, o título, o subtítulo, o corpo, o estilo de impressão e a data da geração. Visibilidade: público.

#### Entrada
- `title: string` (título do PDF)
- `subtitle: string` (linha abaixo do título, com a reunião ou as partes do manual)
- `body: string` (conteúdo da página já em HTML)
- `date: Date` (momento da geração, escrito no fim do PDF)

#### Retorno
- `string`: Documento HTML completo da página do PDF.

### `pollSection`
Monta a seção de uma votação: pergunta, situação, quem abriu e encerrou, resultado, contagem, votos com nome e quem não votou, conforme o que a pessoa pode ver. Visibilidade: módulo.

#### Entrada
- `poll: Poll` (votação da reunião)
- `index: number` (posição da votação na lista, a partir de zero, usada na numeração)
- `president: boolean` (indica se o destinatário é o presidente)

#### Retorno
- `string`: Trecho HTML da seção da votação.

### `pollsPdf`
Monta a página das votações da reunião, com o título, a comissão, a data e uma seção por votação, sem o próprio voto da pessoa. Visibilidade: público.

#### Entrada
- `meeting: Meeting` (reunião)
- `polls: Poll[]` (votações da reunião)
- `president: boolean` (indica se o destinatário é o presidente)
- `date: Date` (momento da geração, escrito no fim do PDF)

#### Retorno
- `string`: Documento HTML completo do PDF das votações da reunião.

### `manualPdf`
Monta a página do manual com as mesmas partes e tópicos que a Ajuda mostra à pessoa, com o passo a passo, o destaque e os relacionados. Visibilidade: público.

#### Entrada
- `access: HelpAccess` (papéis da pessoa que definem as partes do manual, os mesmos da Ajuda)
- `date: Date` (momento da geração, escrito no fim do PDF)

#### Retorno
- `string`: Documento HTML completo do PDF do manual.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
