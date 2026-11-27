Moldura das telas de acesso: faixa com a marca, título, subtítulo, cartão do formulário, indicador de etapa e botão de voltar; compacta o layout quando o teclado abre.

**Camada:** Aplicativo (componente). **Arquivo:** [components/auth/AuthLayout.tsx](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/components/auth/AuthLayout.tsx#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `keyboardVisible` | `boolean` | Indicação de teclado aberto. |
| `viewportHeight` | `number` | Altura visível da área rolável. |
| `contentHeight` | `number` | Altura total do conteúdo. |
| `scroll` | `React.RefObject<ScrollViewInstance \| null>` | Referência à área rolável. |
| `focusedTarget` | `React.RefObject<number \| null>` | Referência ao campo que deve permanecer visível. |
| `focusTimer` | `React.RefObject<number \| null>` | Temporizador que aguarda o teclado para posicionar o campo em foco. |

## Métodos ou funções declarados

### `AuthLayout`
Moldura das telas de acesso: faixa com a marca, título, subtítulo, cartão do formulário, indicador de etapa e botão de voltar; compacta o layout quando o teclado abre. Visibilidade: público.

#### Entrada
- `{ title, subtitle, cardTitle, cardSubtitle, children, variant = 'flow', step, onBack, }: AuthLayoutProps` (títulos, variante visual e conteúdo do formulário de acesso, com as ações e áreas opcionais declaradas em AuthLayoutProps)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `revealInput`
Rola o formulário até manter o campo em foco visível acima do teclado. Visibilidade: privado.

#### Entrada
- `target: number` (alvo da ação ou elemento que receberá foco)

#### Retorno
- `void`: sem valor de retorno.

## Referências chamáveis e callbacks JSX

São funções recebidas, aliases ou funções anônimas identificadas pela propriedade JSX. Não são novos métodos de uma classe nem implementações próprias de APIs externas. O tipo explicita as entradas e a saída.

| Nome usado | Vínculo no código | Tipo da função |
|---|---|---|
| `onLayout` | `ScrollView.onLayout` | `(event: Readonly<{ bubbles: boolean \| undefined; cancelable: boolean \| undefined; currentTarget: number \| HostInstance; defaultPrevented: boolean \| undefined; dispatchConfig: Readonly<{ registrationName: string; }>; eventPhase: number \| undefined; preventDefault: () => void; isDefaultPrevented: () => boolean; stopPropagation: () => void; isPropagationStopped: () => boolean; isTrusted: boolean \| undefined; nativeEvent: Readonly<{ layout: LayoutRectangle; }>; persist: () => void; target: (number \| undefined) \| HostInstance; timeStamp: number; type: string \| undefined; }>) => void` |
| `onContentSizeChange` | `ScrollView.onContentSizeChange` | `(_: number, size: number) => void` |
| `onPress` | `TouchableOpacity.onPress` | `() => void` |

## Tipo TypeScript `AuthLayoutProps`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `title` | `string` | Sim | Título apresentado. |
| `subtitle` | `string` | Sim | Subtítulo. |
| `cardTitle` | `string` | Não | Título do cartão de formulário. |
| `cardSubtitle` | `string` | Não | Subtítulo do cartão de formulário. |
| `children` | `React.ReactNode` | Sim | Conteúdo React inserido dentro do componente. |
| `variant` | `'login' \| 'flow'` | Não | Variante visual do aviso ou botão. |
| `step` | `number` | Não | Etapa atual do fluxo apresentada no cabeçalho. |
| `onBack` | `() => void` | Não | Retorna à página anterior. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
