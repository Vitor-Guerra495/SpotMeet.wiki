Folha "Convidados": busca, "Selecionar todos", foto ou iniciais e caixa de seleção.

**Camada:** Aplicativo (componente). **Arquivo:** [components/meetings/InviteesSheet.tsx](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/components/meetings/InviteesSheet.tsx#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `draft` | `Set<number>` | Foto ou formulário ainda não confirmado. |
| `search` | `string` | Texto do filtro da lista. |

## Métodos ou funções declarados

### `plain`
Normaliza o texto para comparação sem diferenciar acentos e maiúsculas. Visibilidade: módulo.

#### Entrada
- `text: string` (nome ou termo de busca a normalizar para comparação de convidados)

#### Retorno
- `string`: Texto normalizado para comparação sem acentos e sem diferença entre maiúsculas e minúsculas.

### `InviteesSheet`
Folha "Convidados": busca, "Selecionar todos", foto ou iniciais e caixa de seleção. Visibilidade: público.

#### Entrada
- `{ visible, committeeName, members, selected, onDone, onClose }: Props` (dados e callbacks de entrada de `InviteesSheet`, detalhados na ficha do tipo Props desta unidade)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `isPresident`
Indica se o integrante exibido é o presidente que deve permanecer entre os convidados. Visibilidade: privado.

#### Entrada
- `row: CommitteeMemberRow` (registro da linha apresentada)

#### Retorno
- `boolean`: True quando o integrante exibido é o presidente que deve permanecer entre os convidados; false caso contrário.

### `checked`
Indica se a pessoa está incluída nos convidados selecionados. Visibilidade: privado.

#### Entrada
- `row: CommitteeMemberRow` (registro da linha apresentada)

#### Retorno
- `boolean`: True quando a pessoa está incluída nos convidados selecionados; false caso contrário.

### `toggle`
Inclui ou retira a pessoa da seleção, preservando as restrições do presidente. Visibilidade: privado.

#### Entrada
- `row: CommitteeMemberRow` (registro da linha apresentada)

#### Retorno
- `void`: sem valor de retorno.

## Referências chamáveis e callbacks JSX

São funções recebidas, aliases ou funções anônimas identificadas pela propriedade JSX. Não são novos métodos de uma classe nem implementações próprias de APIs externas. O tipo explicita as entradas e a saída.

| Nome usado | Vínculo no código | Tipo da função |
|---|---|---|
| `onPress` | `FormButton.onPress` | `() => void` |
| `onRequestClose` | `Modal.onRequestClose` | `() => void` |
| `onPress` | `TouchableOpacity.onPress` | `() => void` |
| `onChangeText` | `FormField.onChangeText` | `React.Dispatch<React.SetStateAction<string>>` |

## Tipo TypeScript `Props`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `visible` | `boolean` | Sim | Indicação de conteúdo visível. |
| `committeeName` | `string` | Sim | Nome da comissão da reunião, mostrado no título da janela de convidados. |
| `members` | `CommitteeMemberRow[]` | Sim | Integrantes ativos da comissão que podem ser marcados como convidados. |
| `selected` | `Set<number>` | Sim | Identificadores dos integrantes marcados como convidados ao abrir a janela. |
| `onDone` | `(selected: Set<number>) => void` | Sim | Notifica a conclusão da operação. |
| `onClose` | `() => void` | Sim | Fecha a folha ou janela atual. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
