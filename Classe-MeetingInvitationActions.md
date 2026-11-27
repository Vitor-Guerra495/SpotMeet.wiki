Cartão "Seu convite", na aba "Detalhes": aceitar ou recusar com comentário; na série, a resposta vale para a data.

**Camada:** Aplicativo (componente). **Arquivo:** [components/meetings/MeetingInvitationActions.tsx](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/components/meetings/MeetingInvitationActions.tsx#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `declining` | `boolean` | Indicação de formulário de recusa aberto. |
| `comment` | `string` | Comentário que justifica a recusa do convite. |

## Métodos ou funções declarados

### `MeetingInvitationActions`
Cartão "Seu convite", na aba "Detalhes": aceitar ou recusar com comentário; na série, a resposta vale para a data. Visibilidade: público.

#### Entrada
- `{ meeting, busy, onAccept, onDecline }: Props` (dados e callbacks de entrada de `MeetingInvitationActions`, detalhados na ficha do tipo Props desta unidade)

#### Retorno
- `React.JSX.Element | null`: Conteúdo visual produzido pela função; null indica que não há conteúdo a mostrar.

## Referências chamáveis e callbacks JSX

São funções recebidas, aliases ou funções anônimas identificadas pela propriedade JSX. Não são novos métodos de uma classe nem implementações próprias de APIs externas. O tipo explicita as entradas e a saída.

| Nome usado | Vínculo no código | Tipo da função |
|---|---|---|
| `onChangeText` | `FormField.onChangeText` | `React.Dispatch<React.SetStateAction<string>>` |
| `onPress` | `FormButton.onPress` | `() => void` |
| `onPress` | `MeetingAction.onPress` | `() => void` |

## Tipo TypeScript `Props`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `meeting` | `Meeting` | Sim | Reunião aberta no detalhe, cujo convite a pessoa aceita ou recusa. |
| `busy` | `boolean` | Sim | Indicação de operação em andamento. |
| `onAccept` | `() => void` | Sim | Confirma a aceitação do convite. |
| `onDecline` | `(comment: string) => void` | Sim | Inicia a recusa do convite. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
