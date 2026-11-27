Aba "Monitoramento": estado geral, cartões dos subsistemas, janelas de detalhes, totais e atividades recentes.

**Camada:** Aplicativo (tela). **Arquivo:** [screens/admin/AdminMonitoringReportsScreen.tsx](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/screens/admin/AdminMonitoringReportsScreen.tsx#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `status` | `SystemStatus \| null` | Último diagnóstico recebido da API, com situação geral e dos subsistemas. |
| `report` | `AdminReport \| null` | Relatório administrativo do sistema: totais de contas e organizações e as atividades recentes da auditoria. |
| `loading` | `boolean` | Indicação de carregamento em andamento. |
| `refreshing` | `boolean` | Indicação de atualização manual em andamento. |
| `error` | `string` | Mensagem ou objeto da falha. |
| `selected` | `Detail \| null` | Subsistema do monitoramento aberto no detalhe (banco, rede, recursos ou API); null com o detalhe fechado. |
| `details` | `SystemDetails \| null` | Informações detalhadas da consulta. |
| `detailsLoading` | `boolean` | Indicação de carregamento de informações detalhadas da consulta. |
| `detailsError` | `string` | Mensagem de falha de informações detalhadas da consulta. |

## Métodos ou funções declarados

### `AdminMonitoringReportsScreen`
Aba "Monitoramento": estado geral, cartões dos subsistemas, janelas de detalhes, totais e atividades recentes. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `deny`
Trata a perda de permissão administrativa e impede atualização dos dados. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `loadData`
Consulta situação, recursos e relatório administrativo e valida as respostas. Visibilidade: privado.

#### Entrada
- `silent?: boolean | undefined` (indicação de operação sem aviso visual)

#### Retorno
- `Promise<void | undefined>`: Sem valor de resultado; a função realiza a ação descrita quando suas condições de execução estão atendidas.

### `refresh`
Atualiza manualmente os dados de monitoramento. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `loadDetails`
Consulta o diagnóstico detalhado do subsistema escolhido. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void | undefined>`: Sem valor de resultado; a função realiza a ação descrita quando suas condições de execução estão atendidas.

### `open`
Abre a folha de detalhes do subsistema e inicia sua consulta. Visibilidade: privado.

#### Entrada
- `kind: Detail` (categoria da operação)

#### Retorno
- `void`: sem valor de retorno.

### `close`
Fecha a folha de detalhes do monitoramento. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `ResourceDetails`
Renderiza memória, CPU, processadores e tempo de atividade do servidor. Visibilidade: módulo.

#### Entrada
- `{ resources }: { resources: ResourceInfo }` (métricas de memória e CPU do servidor a apresentar na consulta de recursos)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `createStyles`
Monta os estilos da tela conforme a paleta de cores recebida. Visibilidade: módulo.

#### Entrada
- `colors: ThemeColors` (paleta de cores do tema)

#### Retorno
- `ReturnType<typeof createStyles>`: Objeto de estilos dos elementos visuais desta unidade, calculados com as cores e medidas recebidas ou com o tema atual.

## Referências chamáveis e callbacks JSX

São funções recebidas, aliases ou funções anônimas identificadas pela propriedade JSX. Não são novos métodos de uma classe nem implementações próprias de APIs externas. O tipo explicita as entradas e a saída.

| Nome usado | Vínculo no código | Tipo da função |
|---|---|---|
| `getSession` | `getSession` | `() => SessionSnapshot` |
| `onRefresh` | `AdminHeader.onRefresh` | `() => void` |
| `onRefresh` | `RefreshControl.onRefresh` | `() => void` |
| `onPress` | `AdminAction.onPress` | `() => void` |
| `onPress` | `TouchableOpacity.onPress` | `() => void` |
| `onClose` | `AdminSheet.onClose` | `() => void` |
| `onPress` | `AdminAction.onPress` | `() => Promise<void \| undefined>` |

## Tipo TypeScript `Detail`

`Detail = 'DATABASE' | 'NETWORK' | 'RESOURCES' | 'API'`

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
