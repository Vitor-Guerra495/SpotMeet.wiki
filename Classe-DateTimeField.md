Campo de data ou hora que abre o seletor do celular; também exporta o PickerField, campo que abre uma escolha.

**Camada:** Aplicativo (componente). **Arquivo:** [components/meetings/DateTimeField.tsx](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/components/meetings/DateTimeField.tsx#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `draft` | `Date \| null` | Foto ou formulário ainda não confirmado. |

## Métodos ou funções declarados

### `PickerField`
Renderiza o campo que abre o seletor nativo de data ou hora. Visibilidade: público.

#### Entrada
- `{ label, value, icon, onPress, disabled, error, chevron = 'down', accessibilityLabel }: FieldProps` (rótulo, texto do valor, ação para abrir o seletor e estado de bloqueio do campo de data/horário)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `DateTimeField`
Campo de data ou hora que abre o seletor do celular; também exporta o PickerField, campo que abre uma escolha. Visibilidade: público.

#### Entrada
- `{ label, mode, value, onChange, minimumDate, disabled, error }: Props` (dados e callbacks de entrada de `DateTimeField`, detalhados na ficha do tipo Props desta unidade)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `open`
Abre o seletor apropriado da plataforma e aplica a data ou hora escolhida. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

## Referências chamáveis e callbacks JSX

São funções recebidas, aliases ou funções anônimas identificadas pela propriedade JSX. Não são novos métodos de uma classe nem implementações próprias de APIs externas. O tipo explicita as entradas e a saída.

| Nome usado | Vínculo no código | Tipo da função |
|---|---|---|
| `onPress` | `TouchableOpacity.onPress` | `() => void` |
| `onPress` | `PickerField.onPress` | `() => void` |
| `onRequestClose` | `Modal.onRequestClose` | `() => void` |
| `onChange` | `DateTimePicker.onChange` | `(_: DateTimePickerEvent, date: Date \| undefined) => void` |
| `onPress` | `FormButton.onPress` | `() => void` |

## Tipo TypeScript `FieldProps`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `label` | `string` | Não | Rótulo visível. |
| `value` | `string` | Sim | Data e hora selecionadas, ou seu texto editável, de acordo com o tipo declarado. |
| `icon` | `IoniconsIconName` | Não | Nome do ícone. |
| `onPress` | `() => void` | Sim | Trata o toque no componente. |
| `disabled` | `boolean` | Não | Indicação de ação desabilitada. |
| `error` | `string` | Não | Mensagem ou objeto da falha. |
| `chevron` | `'down' \| 'forward' \| null` | Não | Indicação de ícone de abertura à direita do campo. |
| `accessibilityLabel` | `string` | Não | Descrição lida pelo recurso de acessibilidade. |

## Tipo TypeScript `Props`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `label` | `string` | Sim | Rótulo visível. |
| `mode` | `'date' \| 'time'` | Sim | Modo selecionado no fluxo. |
| `value` | `Date` | Sim | Data e hora selecionadas, ou seu texto editável, de acordo com o tipo declarado. |
| `onChange` | `(value: Date) => void` | Sim | Recebe o novo valor do campo. |
| `minimumDate` | `Date` | Não | Menor data permitida no seletor. |
| `disabled` | `boolean` | Não | Indicação de ação desabilitada. |
| `error` | `string` | Não | Mensagem ou objeto da falha. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
