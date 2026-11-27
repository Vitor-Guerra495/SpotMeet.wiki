Estilos compartilhados das telas de reunião conforme o tema (useMeetingStyles) e os componentes MeetingBadge (selo colorido) e MeetingAction (botão de ação).

**Camada:** Aplicativo (componente). **Arquivo:** [components/meetings/meetingStyles.tsx](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/components/meetings/meetingStyles.tsx#L1).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

### `createMeetingStyles`
Monta os estilos compartilhados dos componentes de reunião conforme o tema. Visibilidade: público.

#### Entrada
- `colors: ThemeColors` (paleta de cores do tema)

#### Retorno
- `ReturnType<typeof createMeetingStyles>`: Objeto de estilos dos elementos visuais desta unidade, calculados com as cores e medidas recebidas ou com o tema atual.

### `useMeetingStyles`
Obtém a paleta atual e fornece os estilos compartilhados de reuniões. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `ReturnType<typeof useMeetingStyles>`: Objeto de estilos dos elementos visuais desta unidade, calculados com as cores e medidas recebidas ou com o tema atual.

### `MeetingBadge`
Renderiza um selo de situação com a cor e o texto informados. Visibilidade: público.

#### Entrada
- `{ text, color, icon }: BadgeProps` (texto e cor opcionais do selo exibido nas informações da reunião)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `MeetingAction`
Renderiza uma ação da reunião com ícone, rótulo e variante visual. Visibilidade: público.

#### Entrada
- `{ label, icon, onPress, danger, filled, muted, disabled }: ActionProps` (rótulo, ação e estado visual do botão das operações de reunião)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

## Referências chamáveis e callbacks JSX

São funções recebidas, aliases ou funções anônimas identificadas pela propriedade JSX. Não são novos métodos de uma classe nem implementações próprias de APIs externas. O tipo explicita as entradas e a saída.

| Nome usado | Vínculo no código | Tipo da função |
|---|---|---|
| `onPress` | `TouchableOpacity.onPress` | `() => void` |

## Tipo TypeScript `MeetingStyles`

`MeetingStyles = ReturnType<typeof createMeetingStyles>`

## Tipo TypeScript `BadgeProps`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `text` | `string` | Sim | Rótulo do selo apresentado junto das informações da reunião. |
| `color` | `string` | Não | Cor aplicada ao elemento. |
| `icon` | `IoniconsIconName` | Não | Nome do ícone. |

## Tipo TypeScript `ActionProps`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `label` | `string` | Sim | Rótulo visível. |
| `icon` | `IoniconsIconName` | Sim | Nome do ícone. |
| `onPress` | `() => void` | Sim | Trata o toque no componente. |
| `danger` | `boolean` | Não | Indicação de apresentação de alerta grave. |
| `filled` | `boolean` | Não | Indicação de campos da ata preenchidos ou variante visual de botão preenchido. |
| `muted` | `boolean` | Não | Cor ou variante visual de conteúdo secundário. |
| `disabled` | `boolean` | Não | Indicação de ação desabilitada. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
