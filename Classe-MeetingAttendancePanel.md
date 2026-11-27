Cartão "Presença", na aba "Presença" (também no cartão de "Acontecendo agora"): registrar entrada e saída, em massa, e gerar ou abrir a lista.

**Camada:** Aplicativo (componente). **Arquivo:** [components/meetings/MeetingAttendancePanel.tsx](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/components/meetings/MeetingAttendancePanel.tsx#L1).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

### `MeetingAttendancePanel`
Cartão "Presença", na aba "Presença" (também no cartão de "Acontecendo agora"): registrar entrada e saída, em massa, e gerar ou abrir a lista. Visibilidade: público.

#### Entrada
- `{ meeting, userId, isPresident, busy, compact, onEntry, onExit, onEntryAll, onExitAll, onShowList, onGenerateList }: Props` (dados e callbacks de entrada de `MeetingAttendancePanel`, detalhados na ficha do tipo Props desta unidade)

#### Retorno
- `React.JSX.Element | null`: Conteúdo visual produzido pela função; null indica que não há conteúdo a mostrar.

### `openList`
Solicita a abertura da lista de presença quando ela está disponível. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

## Referências chamáveis e callbacks JSX

São funções recebidas, aliases ou funções anônimas identificadas pela propriedade JSX. Não são novos métodos de uma classe nem implementações próprias de APIs externas. O tipo explicita as entradas e a saída.

| Nome usado | Vínculo no código | Tipo da função |
|---|---|---|
| `onPress` | `MeetingAction.onPress` | `() => void` |
| `onPress` | `TouchableOpacity.onPress` | `() => void` |

## Tipo TypeScript `Props`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `meeting` | `Meeting` | Sim | Reunião aberta no detalhe, cujos registros de entrada e saída o painel mostra. |
| `userId` | `number \| null` | Sim | Identificador da conta de usuário. |
| `isPresident` | `boolean` | Sim | Indicação de que o usuário preside a comissão. |
| `busy` | `boolean` | Sim | Indicação de operação em andamento. |
| `compact` | `boolean` | Não | Indicação de layout com menos espaçamento. |
| `onEntry` | `(userId: number) => void` | Sim | Registra a entrada do usuário na reunião. |
| `onExit` | `(userId: number) => void` | Sim | Registra a saída do usuário da reunião. |
| `onEntryAll` | `() => void` | Sim | Registra a entrada dos convidados elegíveis. |
| `onExitAll` | `() => void` | Sim | Registra a saída dos convidados elegíveis. |
| `onShowList` | `() => void` | Sim | Abre a lista de presença existente. |
| `onGenerateList` | `() => void` | Sim | Solicita a geração da lista de presença. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
