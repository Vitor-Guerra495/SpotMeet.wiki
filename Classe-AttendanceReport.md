Página "Meu Relatório" de Ajustes: cartão "Onde você participa", totais, filtros de período, de organização e de comissão, período personalizado, reuniões agrupadas por mês com o link para cada uma e mensagens de vazio e de erro.

**Camada:** Aplicativo (componente). **Arquivo:** [components/settings/AttendanceReport.tsx](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/components/settings/AttendanceReport.tsx#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `period` | `ReportPeriod` | Período selecionado para o relatório. |
| `organizationId` | `number \| null` | Organização escolhida no filtro do relatório; null para todas as organizações da conta. |
| `committeeId` | `number \| null` | Comissão escolhida no filtro do relatório; null para todas as comissões. |
| `custom` | `{ from: Date; to: Date; } \| null` | Intervalo personalizado ou regra personalizada em edição. |
| `editing` | `{ from: Date; to: Date; } \| null` | Rascunho do intervalo personalizado, com datas inicial e final, enquanto o seletor de período está aberto. |
| `customError` | `string` | Mensagem de validação da seleção personalizada. |
| `report` | `Report \| null` | Relatório individual da conta autenticada no período e nos filtros escolhidos; null enquanto carrega ou depois de uma falha. |
| `error` | `string` | Mensagem ou objeto da falha. |
| `loading` | `boolean` | Indicação de carregamento em andamento. |
| `reload` | `number` | Contador usado para solicitar nova leitura. |

## Métodos ou funções declarados

### `AttendanceReport`
Página "Meu Relatório" de Ajustes: cartão "Onde você participa", totais, filtros de período, de organização e de comissão, período personalizado, reuniões agrupadas por mês com o link para cada uma e mensagens de vazio e de erro. Visibilidade: público.

#### Entrada
- `{ token, onOpenMeeting }: { token: string | null; onOpenMeeting: (meetingId: number) => void }` (token da sessão usado para consultar o relatório individual de presença)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `chip`
Renderiza uma opção compacta de período ou comissão para filtrar o relatório. Visibilidade: privado.

#### Entrada
- `label: string` (rótulo visível)
- `selected: boolean` (indica se esta opção é a seleção atual do controle)
- `onPress: () => void` (Trata o toque no componente)
- `key?: string` (chave usada para identificar ou consultar o valor)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `tile`
Renderiza um total do relatório individual. Visibilidade: privado.

#### Entrada
- `value: string` (total já formatado que será exibido no cartão de resumo do relatório)
- `label: string` (rótulo visível)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `apply`
Valida as datas personalizadas e aplica o novo período da consulta. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `chooseOrganization`
Aplica o filtro de organização e limpa o filtro de comissão quando a comissão escolhida é de outra organização. Visibilidade: privado.

#### Entrada
- `next: number | null` (organização escolhida no filtro; null para todas)

#### Retorno
- `void`: sem valor de retorno.

## Referências chamáveis e callbacks JSX

São funções recebidas, aliases ou funções anônimas identificadas pela propriedade JSX. Não são novos métodos de uma classe nem implementações próprias de APIs externas. O tipo explicita as entradas e a saída.

| Nome usado | Vínculo no código | Tipo da função |
|---|---|---|
| `onPress` | `TouchableOpacity.onPress` | `() => void` |
| `onChange` | `DateTimeField.onChange` | `(from: Date) => void` |
| `onChange` | `DateTimeField.onChange` | `(to: Date) => void` |
| `onPress` | `FormButton.onPress` | `() => void` |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
