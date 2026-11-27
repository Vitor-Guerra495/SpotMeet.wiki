Tela do administrador (abas "Aprovações" e "Organizações"): lista, busca, filtros, detalhes, aprovação, recusa, bloqueio e transferência de liderança.

**Camada:** Aplicativo (tela). **Arquivo:** [screens/admin/AdminOrganizationsScreen.tsx](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/screens/admin/AdminOrganizationsScreen.tsx#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `organizations` | `AdminOrganization[]` | Organizações cadastradas no sistema, lidas pelo administrador. |
| `pendingOrgs` | `AdminOrganization[]` | Organizações que aguardam análise. |
| `search` | `string` | Texto do filtro da lista. |
| `filter` | `StatusFilter` | Filtro aplicado à listagem. |
| `loading` | `boolean` | Indicação de carregamento em andamento. |
| `refreshing` | `boolean` | Indicação de atualização manual em andamento. |
| `loaded` | `boolean` | Indicação de dados já carregados. |
| `loadError` | `string` | Mensagem da falha de carregamento. |
| `selected` | `AdminOrganization \| null` | Organização aberta no detalhe do administrador; null com o detalhe fechado. |
| `transfer` | `boolean` | Dados da transferência de liderança em andamento. |
| `moderation` | `{ org: AdminOrganization; action: "reject" \| "block"; } \| null` | Dados da decisão administrativa em edição. |
| `members` | `AdminMember[]` | Integrantes da organização aberta no detalhe do administrador. |
| `memberSearch` | `string` | Texto usado para filtrar integrantes. |
| `memberError` | `string` | Mensagem de falha de integrante da organização ou da comissão. |
| `loadingMembers` | `boolean` | Indicação de carregamento de integrantes consultados. |
| `pausedRef` | `React.RefObject<boolean>` | Referência persistente entre renderizações para indicação de sincronização temporariamente suspensa. |
| `loadedRef` | `React.RefObject<boolean>` | Referência persistente entre renderizações para indicação de dados já carregados. |

## Métodos ou funções declarados

### `AdminOrganizationsScreen`
Tela do administrador (abas "Aprovações" e "Organizações"): lista, busca, filtros, detalhes, aprovação, recusa, bloqueio e transferência de liderança. Visibilidade: público.

#### Entrada
- `{ route }: Props` (dados e callbacks de entrada de `AdminOrganizationsScreen`, detalhados na ficha do tipo Props desta unidade)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `cancelReads`
Cancela as consultas administrativas pendentes. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `loadData`
Consulta e valida organizações e cadastros pendentes de análise. Visibilidade: privado.

#### Entrada
- `silent?: boolean | undefined` (indicação de operação sem aviso visual)

#### Retorno
- `Promise<void | undefined>`: Sem valor de resultado; a função realiza a ação descrita quando suas condições de execução estão atendidas.

### `refresh`
Atualiza manualmente a listagem administrativa. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `notify`
Comunica a mudança de organizações às outras telas que precisam atualizar os dados. Visibilidade: privado.

#### Entrada
- `orgId: number` (identificador da organização)

#### Retorno
- `void`: sem valor de retorno.

### `deny`
Trata a perda de permissão da conta administradora. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `confirmState`
Pede confirmação para aprovar, recusar, bloquear ou reativar a organização. Visibilidade: privado.

#### Entrada
- `org: AdminOrganization` (organização aberta ou tocada na lista do administrador)
- `action: 'approve' | 'reject' | 'block'` (ação solicitada ou registrada na auditoria)
- `reason?: string` (justificativa da decisão)

#### Retorno
- `void`: sem valor de retorno.

### `changeState`
Envia a decisão administrativa com a justificativa exigida e atualiza a listagem. Visibilidade: privado.

#### Entrada
- `org: AdminOrganization` (organização aberta ou tocada na lista do administrador)
- `action: 'approve' | 'reject' | 'block'` (ação solicitada ou registrada na auditoria)

#### Retorno
- `void`: sem valor de retorno.

### `closeModeration`
Fecha o formulário de justificativa da decisão. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `open`
Seleciona a organização e abre sua folha de detalhes. Visibilidade: privado.

#### Entrada
- `org: AdminOrganization` (organização aberta ou tocada na lista do administrador)

#### Retorno
- `void`: sem valor de retorno.

### `close`
Fecha os detalhes da organização selecionada. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `loadMembers`
Consulta os integrantes da organização para leitura ou transferência de liderança. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void | undefined>`: Sem valor de resultado; a função realiza a ação descrita quando suas condições de execução estão atendidas.

### `leaveTransfer`
Volta da lista de transferência para os detalhes da organização quando o botão voltar é tocado. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `startTransfer`
Abre a escolha do novo dono da organização. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `transferTo`
Confirma e envia a transferência de liderança ao integrante escolhido. Visibilidade: privado.

#### Entrada
- `member: AdminMember` (integrante que passa a ser o dono da organização)

#### Retorno
- `void`: sem valor de retorno.

### `actions`
Renderiza as ações administrativas disponíveis para a situação da organização. Visibilidade: privado.

#### Entrada
- `org: AdminOrganization` (organização aberta ou tocada na lista do administrador)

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
| `submitModeration` | `submitModeration` | `(e?: React.BaseSyntheticEvent) => Promise<void \| undefined>` |
| `onPress` | `AdminAction.onPress` | `() => void` |
| `onRefresh` | `AdminHeader.onRefresh` | `() => void` |
| `onChangeText` | `FormField.onChangeText` | `(value: string) => void` |
| `onPress` | `TouchableOpacity.onPress` | `() => void` |
| `onRefresh` | `RefreshControl.onRefresh` | `() => void` |
| `onClose` | `AdminSheet.onClose` | `() => void` |
| `onBack` | `AdminSheet.onBack` | `() => void` |
| `onChangeText` | `FormField.onChangeText` | `(text: string) => void` |
| `onBlur` | `FormField.onBlur` | `Noop` |
| `onPress` | `AdminAction.onPress` | `() => undefined` |
| `onPress` | `AdminAction.onPress` | `() => Promise<void \| undefined>` |

## Tipo TypeScript `OrganizationItem`

`OrganizationItem = AdminOrganization`

## Tipo TypeScript `Props`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `route` | `{ params?: { initialTab?: 'all' \| 'pending' } }` | Sim | Rota e parâmetros da tela. |

## Tipo TypeScript `StatusFilter`

`StatusFilter = 'ALL' | 'APPROVED' | 'PENDING' | 'REJECTED' | 'BLOCKED'`

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
