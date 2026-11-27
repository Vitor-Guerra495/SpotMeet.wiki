Componentes visuais do painel (cabeçalho com o botão de Ajuda e, nas telas que atualizam, o de atualizar; cartão, janela inferior, selo de estado, métrica) e a janela "Ajuda" do administrador, só com a parte dele (RF48).

**Camada:** Aplicativo (componente). **Arquivo:** [components/admin/AdminUi.tsx](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/components/admin/AdminUi.tsx#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `open` | `boolean` | Indica que a janela "Ajuda" do administrador está aberta. |
| `topicId` | `string \| null` | Identificador do tópico aberto na Ajuda do administrador; null mostra a lista de tópicos. |
| `query` | `string` | Texto digitado na busca da Ajuda do administrador. |
| `openProfile` | `HelpProfile \| null` | Perfil expandido na Ajuda do administrador; começa no perfil do administrador. |

## Métodos ou funções declarados

### `AdminHeader`
Renderiza o cabeçalho de uma página administrativa com título e conteúdo complementar. Visibilidade: público.

#### Entrada
- `{ title, subtitle, refreshing, onRefresh, disabled }: { title: string; subtitle: string; refreshing?: boolean; onRefresh?: () => void; disabled?: boolean }` (título, subtítulo e ação/indicadores de atualização do cabeçalho administrativo)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `AdminHelp`
Botão "Ajuda" do cabeçalho das telas do administrador e a janela com o HelpCenter limitado à parte do administrador (ADMIN_ACCESS). Visibilidade: módulo.

#### Entrada
Nenhuma.

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `close`
Fecha a janela da Ajuda do administrador e volta a busca, o tópico e o perfil aberto ao estado inicial. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `AdminCard`
Renderiza um cartão de conteúdo administrativo com os estilos compartilhados. Visibilidade: público.

#### Entrada
- `{ children, style }: { children: React.ReactNode; style?: ViewStyle }` (conteúdo do cartão administrativo e estilo visual opcional)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `AdminAction`
Renderiza uma ação administrativa com ícone, texto e disponibilidade. Visibilidade: público.

#### Entrada
- `{ label, onPress, disabled, danger, filled, icon }: { label: string; onPress: () => void | Promise<void>; disabled?: boolean; danger?: boolean; filled?: boolean; icon?: IoniconsIconName }` (rótulo, ação ao tocar, bloqueio, destaque destrutivo, preenchimento e ícone do botão administrativo)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `AdminError`
Renderiza uma mensagem de falha administrativa e a ação de tentar novamente quando fornecida. Visibilidade: público.

#### Entrada
- `{ message }: { message: string }` (mensagem de erro a apresentar no painel administrativo)

#### Retorno
- `React.JSX.Element | null`: Conteúdo visual produzido pela função; null indica que não há conteúdo a mostrar.

### `StatusBadge`
Renderiza o selo visual correspondente à situação informada. Visibilidade: público.

#### Entrada
- `{ value }: { value: string | null | undefined }` (situação do registro ou subsistema, usada para escolher rótulo e cor do selo)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `AdminMetric`
Renderiza uma métrica com nome, valor e indicação complementar. Visibilidade: público.

#### Entrada
- `{ label, value }: { label: string; value: string }` (rótulo e valor já formatado de uma medida administrativa)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `AdminEmpty`
Renderiza o estado vazio de uma consulta administrativa. Visibilidade: público.

#### Entrada
- `{ text }: { text: string }` (mensagem a apresentar no estado sem registros)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `AdminSheet`
Renderiza a folha modal administrativa, com cabeçalho e fechamento. Visibilidade: público.

#### Entrada
- `{ title, visible, onClose, onBack, disabled, children, footer }: { title: string; visible: boolean; onClose: () => void; onBack?: () => void; disabled?: boolean; children: React.ReactNode; footer?: React.ReactNode }` (título, visibilidade, ações de fechar/voltar, bloqueio e conteúdo/rodapé da janela administrativa)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

## Referências chamáveis e callbacks JSX

São funções recebidas, aliases ou funções anônimas identificadas pela propriedade JSX. Não são novos métodos de uma classe nem implementações próprias de APIs externas. O tipo explicita as entradas e a saída.

| Nome usado | Vínculo no código | Tipo da função |
|---|---|---|
| `onPress` | `TouchableOpacity.onPress` | `() => void` |
| `onClose` | `AdminSheet.onClose` | `() => void` |
| `onBack` | `AdminSheet.onBack` | `() => void` |
| `onPress` | `AdminAction.onPress` | `() => void` |
| `onOpenTopic` | `HelpCenter.onOpenTopic` | `React.Dispatch<React.SetStateAction<string \| null>>` |
| `onQuery` | `HelpCenter.onQuery` | `React.Dispatch<React.SetStateAction<string>>` |
| `onOpenProfile` | `HelpCenter.onOpenProfile` | `React.Dispatch<React.SetStateAction<HelpProfile \| null>>` |
| `onPress` | `TouchableOpacity.onPress` | `() => void \| Promise<void>` |
| `onRequestClose` | `Modal.onRequestClose` | `() => void` |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
