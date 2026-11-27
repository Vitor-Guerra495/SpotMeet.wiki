Área rolável dos formulários que acompanha o teclado, rola até o campo em foco e mantém o rodapé com os botões.

**Camada:** Aplicativo (componente). **Arquivo:** [components/forms/FormScrollView.tsx](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/components/forms/FormScrollView.tsx#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `scroll` | `React.RefObject<ScrollViewInstance \| null>` | Referência à área rolável. |
| `footerScroll` | `React.RefObject<ScrollViewInstance \| null>` | Referência à rolagem do rodapé. |
| `inputScroll` | `React.RefObject<React.RefObject<ScrollViewInstance \| null>>` | Referência à rolagem dos campos. |
| `target` | `React.RefObject<number \| null>` | Alvo da ação ou elemento que receberá foco. |
| `timer` | `React.RefObject<number \| null>` | Identificador do temporizador. |

## Métodos ou funções declarados

### `FormScrollView`
Área rolável dos formulários que acompanha o teclado, rola até o campo em foco e mantém o rodapé com os botões. Visibilidade: público.

#### Entrada
- `{ children, footer, scrollableFooter = false, style, ...props }: FormScrollViewProps` (conteúdo e propriedades de rolagem do formulário, incluindo adaptação ao teclado)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `revealInput`
Rola o formulário até manter o campo em foco visível acima do teclado. Visibilidade: privado.

#### Entrada
- `input: number` (valor de entrada a interpretar)

#### Retorno
- `void`: sem valor de retorno.

## Tipo TypeScript `FormScrollViewProps`

Herda as propriedades de `ScrollViewProps`. As propriedades herdadas da biblioteca não são redefinidas aqui.

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `footer` | `React.ReactNode` | Não | Conteúdo do rodapé. |
| `scrollableFooter` | `boolean` | Não | Indicação de rodapé incluído na rolagem. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
