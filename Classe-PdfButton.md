Botão que gera um PDF a partir de uma página em HTML e abre a janela do aparelho para salvar ou enviar o arquivo, com o indicador de carregamento e a mensagem de erro.

**Camada:** Aplicativo (componente). **Arquivo:** [components/ui/PdfButton.tsx](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/components/ui/PdfButton.tsx#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `busy` | `boolean` | Indicação de operação em andamento. |
| `error` | `string` | Mensagem ou objeto da falha. |
| `busyRef` | `React.RefObject<boolean>` | Referência persistente entre renderizações para indicação de operação em andamento. |

## Métodos ou funções declarados

### `PdfButton`
Botão que gera um PDF a partir de uma página em HTML e abre a janela do aparelho para salvar ou enviar o arquivo, com o indicador de carregamento e a mensagem de erro. Visibilidade: público.

#### Entrada
- `{ label, fileName, html }: Props` (dados e callbacks de entrada de `PdfButton`, detalhados na ficha do tipo Props desta unidade)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `run`
Gera o PDF com a página montada na hora e abre a janela de compartilhamento, mostrando o indicador durante a geração e a mensagem de erro quando a janela não abre ou o arquivo não é gerado. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

## Referências chamáveis e callbacks JSX

São funções recebidas, aliases ou funções anônimas identificadas pela propriedade JSX. Não são novos métodos de uma classe nem implementações próprias de APIs externas. O tipo explicita as entradas e a saída.

| Nome usado | Vínculo no código | Tipo da função |
|---|---|---|
| `onPress` | `FormButton.onPress` | `() => Promise<void>` |

## Tipo TypeScript `Props`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `label` | `string` | Sim | Texto do botão, por exemplo "Exportar Votações em PDF". |
| `fileName` | `string` | Sim | Nome do arquivo PDF que a pessoa vê ao salvar ou enviar. |
| `html` | `() => string` | Sim | Função que monta a página em HTML do PDF na hora do toque, com os dados da tela. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
