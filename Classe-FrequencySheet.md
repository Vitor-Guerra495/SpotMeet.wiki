Folhas "Frequência" e "Personalizar frequência", com o resumo da regra.

**Camada:** Aplicativo (componente). **Arquivo:** [components/meetings/FrequencySheet.tsx](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/components/meetings/FrequencySheet.tsx#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `choice` | `Recurrence \| null` | Regra de repetição escolhida na folha; null indica a opção sem repetição. |
| `page` | `"list" \| "custom"` | Página interna atualmente aberta. |
| `every` | `string` | Intervalo escolhido entre repetições. |
| `frequency` | `Frequency` | Frequência de repetição. |
| `days` | `number[]` | Dias incluídos no cálculo. |
| `byWeekday` | `boolean` | Opção de repetir pela posição do dia da semana no mês. |
| `end` | `End` | Fim do intervalo. |
| `endDate` | `Date` | Data final da repetição. |
| `count` | `string` | Texto do limite de ocorrências digitado no formulário de repetição. |
| `error` | `string` | Mensagem ou objeto da falha. |

## Métodos ou funções declarados

### `rule`
Monta a regra de repetição a partir das opções selecionadas na folha. Visibilidade: módulo.

#### Entrada
- `frequency: Frequency` (Frequência de repetição)
- `extra?: Partial<Recurrence>` (informação adicional ou ação extra da confirmação)

#### Retorno
- `Recurrence`: Regra com intervalo 1, sem dias específicos nem término, e com os valores extras recebidos substituindo os padrões.

### `sameRule`
Compara a configuração atual com a regra original para detectar mudanças. Visibilidade: módulo.

#### Entrada
- `a: Recurrence | null` (primeiro valor comparado)
- `b: Recurrence | null` (segundo valor comparado)

#### Retorno
- `boolean`: True quando as regras comparadas têm a mesma representação; false quando diferem.

### `FrequencySheet`
Folhas "Frequência" e "Personalizar frequência", com o resumo da regra. Visibilidade: público.

#### Entrada
- `{ visible, anchor, value, onDone, onClose }: Props` (dados e callbacks de entrada de `FrequencySheet`, detalhados na ficha do tipo Props desta unidade)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `finishCustom`
Valida a repetição personalizada e confirma os valores escolhidos. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `radio`
Renderiza uma opção de escolha única da repetição. Visibilidade: privado.

#### Entrada
- `selected: boolean` (indica se esta opção é a seleção atual do controle)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `option`
Renderiza a opção de frequência com seu rótulo e ação. Visibilidade: privado.

#### Entrada
- `label: string` (rótulo visível)
- `selected: boolean` (indica se esta opção é a seleção atual do controle)
- `onPress: () => void` (Trata o toque no componente)
- `trailing?: React.ReactNode` (conteúdo exibido depois do texto principal)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `header`
Renderiza o cabeçalho da página da configuração de repetição. Visibilidade: privado.

#### Entrada
- `subtitle: string` (subtítulo)
- `title: string` (título apresentado)
- `onBack: () => void` (Retorna à página anterior)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `footer`
Renderiza os botões de confirmação e cancelamento da repetição. Visibilidade: privado.

#### Entrada
- `onConfirm: () => void` (Executa a ação depois da confirmação)
- `onCancel: () => void` (Cancela a operação sem confirmar os dados)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

## Referências chamáveis e callbacks JSX

São funções recebidas, aliases ou funções anônimas identificadas pela propriedade JSX. Não são novos métodos de uma classe nem implementações próprias de APIs externas. O tipo explicita as entradas e a saída.

| Nome usado | Vínculo no código | Tipo da função |
|---|---|---|
| `onPress` | `TouchableOpacity.onPress` | `() => void` |
| `onPress` | `FormButton.onPress` | `() => void` |
| `onRequestClose` | `Modal.onRequestClose` | `() => void` |
| `onChangeText` | `TextInput.onChangeText` | `(value: string) => void` |
| `onChange` | `DateTimeField.onChange` | `(value: Date) => void` |
| `onFocus` | `TextInput.onFocus` | `() => void` |

## Tipo TypeScript `Props`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `visible` | `boolean` | Sim | Indicação de conteúdo visível. |
| `anchor` | `Date` | Sim | Elemento usado como referência de posicionamento. |
| `value` | `Recurrence \| null` | Sim | Regra de repetição recebida para edição; null representa reunião sem repetição. |
| `onDone` | `(value: Recurrence \| null) => void` | Sim | Notifica a conclusão da operação. |
| `onClose` | `() => void` | Sim | Fecha a folha ou janela atual. |

## Tipo TypeScript `End`

`End = 'never' | 'date' | 'count'`

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
