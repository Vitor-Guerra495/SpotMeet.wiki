Gera o arquivo PDF em tamanho A4 com a biblioteca expo-print, dá a ele o nome que a pessoa vê e o entrega à janela de compartilhamento do expo-sharing; no navegador, abre a janela de impressão.

**Camada:** Aplicativo (utilitário). **Arquivo:** [utils/pdfExport.ts](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/utils/pdfExport.ts#L1).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

### `pdfFileName`
Monta o nome do arquivo PDF sem os caracteres que o sistema de arquivos recusa. Visibilidade: público.

#### Entrada
- `name: string` (nome do arquivo antes de tirar os caracteres recusados)

#### Retorno
- `string`: Nome do arquivo terminado em .pdf, com até 120 caracteres antes da extensão; SpotMeet.pdf quando o nome fica vazio.

### `sharePdf`
Gera o PDF em A4 com o expo-print, dá ao arquivo o nome recebido e abre a janela de compartilhamento do expo-sharing; no navegador, abre a página com a impressão. Visibilidade: público.

#### Entrada
- `html: string` (página em HTML que vira o PDF)
- `fileName: string` (nome do arquivo que a pessoa vê ao salvar ou enviar)

#### Retorno
- `Promise<boolean>`: True quando a janela de compartilhamento ou de impressão abriu; false quando não há aplicativo para receber o arquivo ou o navegador bloqueou a janela.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
