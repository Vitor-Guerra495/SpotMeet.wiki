Tela "Organização": lista as organizações do usuário, mostra as páginas "Comissões", "Membros", "Solicitações" e "Convites", as folhas "Nova comissão" e "Editar comissão" e as janelas "Convidar para <comissão>" e "Comissões do integrante"; envia as requisições (mutate, loadDetails, loadInvitations, loadMemberLinks) e exibe os avisos.

**Camada:** Aplicativo (tela). **Arquivo:** [screens/OrganizationScreen.tsx](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/screens/OrganizationScreen.tsx#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `tab` | `Tab` | Aba interna selecionada. |
| `page` | `Page` | Página interna atualmente aberta. |
| `myOrgs` | `MyOrganization[]` | Organizações de que a conta autenticada participa, lidas de GET /organizations/mine. |
| `selectedOrg` | `MyOrganization \| null` | Organização da conta aberta na tela; null quando a conta não tem organização. |
| `selectedOrgRef` | `React.RefObject<MyOrganization \| null>` | Referência persistente entre renderizações para organização selecionada. |
| `members` | `Member[]` | Integrantes da organização aberta, mostrados na página Membros. |
| `pendingOrgRequests` | `OrganizationAccessRequest[]` | Pedidos de acesso à organização ainda pendentes. |
| `committeeJoinRequests` | `CommitteeJoinRequest[]` | Pedidos de entrada nas comissões. |
| `committees` | `Committee[]` | Comissões da organização aberta. |
| `myInvitations` | `PendingInvitation[]` | Convites de organização recebidos pelo usuário. |
| `organizationInvitations` | `OrganizationInvitation[]` | Convites para ingressar em organizações. |
| `myLinks` | `UserCommitteeLink[]` | Vínculos do usuário atual nas comissões. |
| `sheet` | `Sheet` | Folha de edição ou detalhe aberta. |
| `editingCommittee` | `Committee \| null` | Comissão cujo formulário está aberto para edição. |
| `presidentCommittee` | `Committee \| null` | Comissão escolhida para designação do presidente. |
| `selectedMember` | `Member \| null` | Integrante tocado na página Membros, cujas ações estão abertas. |
| `linksModalVisible` | `boolean` | Indicação de janela de vínculos aberta. |
| `memberLinks` | `UserCommitteeLink[]` | Vínculos do integrante escolhido nas comissões. |
| `loadingLinks` | `boolean` | Indicação de consulta dos vínculos em andamento. |
| `loadingData` | `boolean` | Indica o primeiro carregamento da lista de organizações da conta. |
| `loadingDetails` | `boolean` | Indicação de carregamento de informações detalhadas da consulta. |
| `detailsLoaded` | `boolean` | Indicação de detalhe já carregado. |
| `refreshing` | `boolean` | Indicação de atualização manual em andamento. |
| `busy` | `boolean` | Indicação de operação em andamento. |
| `pressedAction` | `string` | Rótulo da ação tocada por último, que mostra o indicador de carregamento enquanto a resposta do servidor não chega; volta a vazio quando a operação termina. |
| `confirmingAction` | `boolean` | Ação aguardando confirmação. |
| `writeLock` | `React.RefObject<object \| null>` | Controle que impede alterações simultâneas na tela. |
| `confirmLock` | `React.RefObject<object \| null>` | Controle que impede duas confirmações ao mesmo tempo. |
| `refreshLock` | `React.RefObject<Promise<void> \| null>` | Controle que impede atualizações sobrepostas. |
| `hasLoaded` | `React.RefObject<boolean>` | Indicação de primeira carga concluída. |
| `loadError` | `string` | Mensagem da falha de carregamento. |
| `invitationError` | `string` | Mensagem de falha de convite de participação. |
| `detailsError` | `string` | Mensagem de falha de informações detalhadas da consulta. |
| `formError` | `string` | Mensagem de falha de estado e métodos do formulário. |
| `joinMessage` | `string` | Resultado do pedido de acesso à organização. |
| `search` | `string` | Texto do filtro da lista. |
| `memberSearch` | `string` | Texto usado para filtrar integrantes. |
| `memberRole` | `OrganizationRole \| "ALL"` | Filtro de papel da página Membros: Todos ou um papel da organização (dono, vice-líder, subdono ou membro). |
| `preview` | `OrganizationPreview \| null` | Dados exibidos antes de confirmar a seleção ou alteração. |
| `previewError` | `string` | Mensagem de falha de dados exibidos antes de confirmar a seleção ou alteração. |
| `previewLoading` | `boolean` | Indicação de carregamento de dados exibidos antes de confirmar a seleção ou alteração. |
| `candidates` | `InviteCandidate[]` | Pessoas com conta que ainda podem ser convidadas para a organização aberta. |
| `candidatesError` | `string` | Mensagem de falha de pessoas elegíveis ao convite. |
| `candidatesLoading` | `boolean` | Indicação de carregamento de pessoas elegíveis ao convite. |
| `pickedEmail` | `React.RefObject<string>` | E-mail da pessoa escolhida para convite. |
| `inviteCommittee` | `Committee \| null` | Comissão para a qual será enviado o convite. |
| `committeeCandidates` | `InviteCandidate[] \| null` | Integrantes elegíveis ao convite para a comissão. |
| `committeeCandidatesError` | `string` | Mensagem de falha de integrantes elegíveis ao convite para a comissão. |
| `candidateSearch` | `string` | Texto de busca dos candidatos ao convite. |
| `candidateReload` | `number` | Versão usada para atualizar a busca de candidatos. |
| `createListed` | `boolean` | Opção de aparecer na lista durante a criação da organização. |
| `editListed` | `boolean` | Opção de aparecer na lista durante a edição da organização. |
| `listedOrgs` | `ListedOrganization[] \| null` | Organizações disponíveis na aba Entrar. |
| `listedError` | `string` | Mensagem de falha de indicação de que a organização aparece na lista da aba Entrar. |
| `listedSearch` | `string` | Texto de busca na lista de organizações disponíveis. |
| `syncPausedRef` | `React.RefObject<boolean>` | Referência que suspende sincronização enquanto a tela altera dados. |
| `viewRef` | `React.RefObject<string>` | Referência persistente entre renderizações para página ou recurso atualmente exibido. |
| `backRef` | `React.RefObject<() => boolean>` | Referência à ação atual do botão voltar. |

## Métodos ou funções declarados

### `canManage`
Verifica se o papel atual permite administrar a organização. Visibilidade: módulo.

#### Entrada
- `org: MyOrganization | null` (organização da conta, aberta ou tocada na tela)

#### Retorno
- `boolean`: True quando a organização existe e myRole é dono, vice-líder ou subdono; false nos demais casos.

### `record`
Confere se o valor recebido é um objeto não nulo e não é uma lista. Visibilidade: módulo.

#### Entrada
- `value: unknown` (valor recebido da API, antes da conferência de objeto ou identificador positivo)

#### Retorno
- `value is Record<string, unknown>`: True quando o valor é um objeto não nulo e não é vetor; false caso contrário.

### `id`
Confere se o identificador recebido é inteiro positivo. Visibilidade: módulo.

#### Entrada
- `value: unknown` (valor recebido da API, antes da conferência de objeto ou identificador positivo)

#### Retorno
- `boolean`: True quando o identificador recebido é inteiro positivo; false caso contrário.

### `readList`
Confere a estrutura, identificadores e textos da lista recebida antes de atualizá-la na tela. Visibilidade: módulo.

Genéricos: `T`.

#### Entrada
- `res: Response` (resposta HTTP recebida)
- `ids: string[]` (campos que devem conter identificadores válidos)
- `texts: string[]` (campos que devem conter texto válido)

#### Retorno
- `Promise<T[]>`: Vetor convertido para T após conferir todos os identificadores e textos exigidos; lança erro para estrutura inválida.

### `errorMessage`
Extrai a mensagem da falha para exibição ao usuário. Visibilidade: módulo.

#### Entrada
- `res: Response` (resposta HTTP recebida)
- `text: string` (corpo textual da resposta HTTP de falha, que pode conter JSON com message)
- `fallback: string` (valor usado quando a entrada não é válida)

#### Retorno
- `string`: Mensagem da resposta quando aproveitável, aviso de sessão encerrada em HTTP 401 ou texto alternativo em falha interna/corpo inválido.

### `expiresLabel`
Formata a validade do convite para apresentação. Visibilidade: módulo.

#### Entrada
- `value: string` (data de expiração do convite da organização recebida da API)

#### Retorno
- `string`: Texto Válido até com dia, mês e horário; Validade de 24 horas quando a data recebida é inválida.

### `OrganizationScreen`
Tela "Organização": lista as organizações do usuário, mostra as páginas "Comissões", "Membros", "Solicitações" e "Convites", as folhas "Nova comissão" e "Editar comissão" e as janelas "Convidar para <comissão>" e "Comissões do integrante"; envia as requisições (mutate, loadDetails, loadInvitations, loadMemberLinks) e exibe os avisos. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `cancelReads`
Cancela as consultas pendentes antes de trocar a organização ou executar uma alteração. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `currentView`
Obtém a organização e a página atuais para conferir respostas assíncronas. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: True quando a visualização capturada continua selecionada e o contexto da leitura de organizações está ativo.

### `clearDetails`
Limpa membros, comissões e solicitações da organização anterior. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `clearSelection`
Limpa a organização selecionada e os detalhes vinculados a ela. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `pickListed`
Preenche a chave com a da organização tocada na lista da aba Entrar. Visibilidade: privado.

#### Entrada
- `org: ListedOrganization` (organização tocada na lista da aba Entrar)

#### Retorno
- `void`: sem valor de retorno.

### `pickCandidate`
Seleciona a pessoa pesquisada como destinatária do convite. Visibilidade: privado.

#### Entrada
- `candidate: InviteCandidate` (pessoa elegível selecionada para convite)

#### Retorno
- `void`: sem valor de retorno.

### `clearDrafts`
Descarta os campos e mensagens dos formulários de organização e comissão. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `selectOrganization`
Seleciona a organização e prepara a carga de seus detalhes. Visibilidade: privado.

#### Entrada
- `org: MyOrganization` (organização da conta, aberta ou tocada na tela)

#### Retorno
- `void`: sem valor de retorno.

### `loadMyOrgs`
Consulta e valida as organizações do usuário e preserva a seleção ainda existente. Visibilidade: privado.

#### Entrada
- `silent?: boolean | undefined` (indicação de operação sem aviso visual)

#### Retorno
- `Promise<MyOrganization | null | undefined>`: Organização selecionada após carregar a lista, null quando a lista está vazia, ou undefined quando a leitura falha ou fica desatualizada.

### `loadInvitations`
Consulta os convites recebidos de organização e comissão. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void | undefined>`: Sem valor de resultado; a função realiza a ação descrita quando suas condições de execução estão atendidas.

### `loadDetails`
Consulta membros, comissões e pedidos da organização selecionada conforme a permissão atual. Visibilidade: privado.

#### Entrada
- `org: MyOrganization` (organização da conta, aberta ou tocada na tela)
- `silent?: boolean | undefined` (indicação de operação sem aviso visual)

#### Retorno
- `Promise<void | undefined>`: Sem valor de resultado; a função realiza a ação descrita quando suas condições de execução estão atendidas.

### `current`
Confere se a resposta ainda pertence à sessão, organização e operação atuais. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: True quando a resposta ainda pertence à sessão, organização e operação atuais; false caso contrário.

### `read`
Lê uma coleção da API e confere sua estrutura antes de atualizar a tela. Visibilidade: privado.

#### Entrada
- `path: string` (caminho da requisição)

#### Retorno
- `Promise<Response>`: Resposta HTTP recebida do servidor.

### `refreshCurrent`
Atualiza a lista principal e os detalhes da organização selecionada. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `handleRefresh`
Aciona a atualização manual das listas e dos convites. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void> | undefined`: Sem valor de resultado; a função realiza a ação descrita quando suas condições de execução estão atendidas.

### `loadMemberLinks`
Consulta os vínculos da pessoa selecionada nas comissões da organização. Visibilidade: privado.

#### Entrada
- `memberId: number` (identificador do integrante)

#### Retorno
- `Promise<void | undefined>`: Sem valor de resultado; a função realiza a ação descrita quando suas condições de execução estão atendidas.

### `mutate`
Envia uma alteração de organização ou comissão, evitando execução duplicada e respostas de outra sessão; no fim, libera a tela e limpa o botão tocado (pressedAction). Visibilidade: privado.

#### Entrada
- `path: string` (caminho da requisição)
- `method: string` (método HTTP)
- `body: unknown` (corpo enviado na requisição)
- `message: string | ((data: unknown) => string)` (mensagem apresentada ou enviada)
- `onSuccess?: () => void` (Atualiza a interface após a operação bem-sucedida)
- `form?: UseFormReturn<Fields>` (estado e métodos do formulário)

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `current`
Confere se a resposta ainda pertence à sessão, organização e operação atuais. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: True quando a resposta ainda pertence à sessão, organização e operação atuais; false caso contrário.

### `confirm`
Solicita confirmação antes da ação sobre organização, comissão ou integrante. Visibilidade: privado.

#### Entrada
- `title: string` (título apresentado)
- `message: string` (mensagem apresentada ou enviada)
- `label: string` (rótulo visível)
- `action: () => void | Promise<void>` (ação solicitada ou registrada na auditoria)
- `destructive?: boolean` (indicação de ação que remove dados ou vínculos)

#### Retorno
- `void`: sem valor de retorno.

### `finish`
Libera o estado de operação em andamento quando a alteração corrente termina. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `execute`
Executa a alteração confirmada enquanto o contexto da tela continua válido. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `openSheet`
Abre a folha de edição com os valores da ação selecionada. Visibilidade: privado.

#### Entrada
- `next: Sheet` (próximo valor ou estado do fluxo)
- `values?: Fields` (valores usados na seleção ou atualização)

#### Retorno
- `void`: sem valor de retorno.

### `closeSheet`
Fecha a folha e descarta os dados locais do formulário. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `openLinks`
Abre os vínculos da pessoa escolhida com as comissões. Visibilidade: privado.

#### Entrada
- `member: Member` (integrante tocado na página Membros, sobre o qual a ação é feita)

#### Retorno
- `void`: sem valor de retorno.

### `closeLinks`
Fecha a janela de vínculos e limpa a seleção do integrante. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `switchTab`
Troca a aba interna de organizações e limpa o contexto da página anterior. Visibilidade: privado.

#### Entrada
- `next: Tab` (próximo valor ou estado do fluxo)

#### Retorno
- `void`: sem valor de retorno.

### `handleJoin`
Valida a chave e envia o pedido de entrada na organização. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `respondOrganizationInvitation`
Envia o aceite ou a recusa do convite de organização e atualiza as listas. Visibilidade: privado.

#### Entrada
- `invitation: OrganizationInvitation` (convite de participação)
- `accept: boolean` (decisão de aceitar ou recusar)

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `respondCommitteeInvitation`
Envia o aceite ou a recusa do convite de comissão e atualiza os convites. Visibilidade: privado.

#### Entrada
- `committeeId: number` (Identificador da comissão)
- `accept: boolean` (decisão de aceitar ou recusar)

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `requestCommitteeJoin`
Envia o pedido de participação na comissão escolhida. Visibilidade: privado.

#### Entrada
- `committeeId: number` (Identificador da comissão)

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `changeMemberRole`
Promove ou rebaixa o integrante selecionado após confirmação. Visibilidade: privado.

#### Entrada
- `member: Member` (integrante tocado na página Membros, sobre o qual a ação é feita)
- `promote: boolean` (decisão de promover a vice-líder ou rebaixar a integrante)

#### Retorno
- `void`: sem valor de retorno.

### `transferLeadership`
Confirma e envia a transferência da propriedade da organização. Visibilidade: privado.

#### Entrada
- `member: Member` (integrante tocado na página Membros, sobre o qual a ação é feita)

#### Retorno
- `void`: sem valor de retorno.

### `removeMember`
Confirma a remoção do vínculo da pessoa com a organização. Visibilidade: privado.

#### Entrada
- `member: Member` (integrante tocado na página Membros, sobre o qual a ação é feita)

#### Retorno
- `void`: sem valor de retorno.

### `deleteOrganization`
Confirma e solicita a exclusão da organização selecionada. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `editCommittee`
Abre o formulário da comissão com nome e descrição atuais. Visibilidade: privado.

#### Entrada
- `committee: Committee` (comissão da organização aberta, sobre a qual a ação é feita)

#### Retorno
- `void`: sem valor de retorno.

### `warnIfNotApproved`
Apresenta o impedimento quando a organização ainda não foi aprovada. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: True quando mostrou o aviso que impede ações na organização não aprovada; false quando não há seleção ou a organização está aprovada.

### `newCommittee`
Abre a criação de comissão para a organização aprovada selecionada. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `openMember`
Seleciona o integrante para consultar seus dados e vínculos. Visibilidade: privado.

#### Entrada
- `member: Member` (integrante tocado na página Membros, sobre o qual a ação é feita)

#### Retorno
- `void`: sem valor de retorno.

### `openCommitteeInvite`
Abre a janela Convidar para a comissão escolhida. Visibilidade: privado.

#### Entrada
- `committee: Committee` (comissão da organização aberta, sobre a qual a ação é feita)

#### Retorno
- `void`: sem valor de retorno.

### `inviteToCommittee`
Envia o convite da pessoa escolhida em Convidar integrantes e recarrega a lista. Visibilidade: privado.

#### Entrada
- `committee: Committee` (comissão da organização aberta, sobre a qual a ação é feita)
- `candidate: InviteCandidate` (pessoa elegível selecionada para convite)

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `deleteCommittee`
Confirma e solicita a exclusão da comissão escolhida. Visibilidade: privado.

#### Entrada
- `committee: Committee` (comissão da organização aberta, sobre a qual a ação é feita)

#### Retorno
- `void`: sem valor de retorno.

### `field`
Monta um campo com rótulo, controle do formulário e mensagem de validação. Visibilidade: privado.

#### Entrada
- `form: UseFormReturn<Fields>` (estado e métodos do formulário)
- `name: keyof Fields` (nome de exibição)
- `label: string` (rótulo visível)
- `placeholder: string` (texto de orientação do campo vazio)
- `validate?: (value: string) => true | string` (função que valida o campo antes do envio)
- `multiline?: boolean` (indicação de campo com várias linhas)
- `icon?: IoniconsIconName` (nome do ícone)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `error`
Renderiza a mensagem de falha da seção. Visibilidade: privado.

#### Entrada
- `message: string` (mensagem apresentada ou enviada)

#### Retorno
- `React.JSX.Element | null`: Conteúdo visual produzido pela função; null indica que não há conteúdo a mostrar.

### `action`
Renderiza um botão de ação; enquanto a resposta não chega, o botão tocado mostra o indicador de carregamento e os outros ficam esmaecidos e desabilitados. Visibilidade: privado.

#### Entrada
- `label: string` (rótulo visível)
- `onPress: () => void | Promise<void>` (Trata o toque no componente)
- `icon: IoniconsIconName` (nome do ícone)
- `danger?: boolean` (indicação de apresentação de alerta grave)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `listedOption`
Desenha a caixa Mostrar na lista de organizações, usada na criação e na edição. Visibilidade: privado.

#### Entrada
- `value: boolean` (indica se a organização deve aparecer na lista pública da aba Entrar)
- `onChange: (next: boolean) => void` (Recebe o novo valor do campo)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `avatar`
Renderiza a foto ou as iniciais da pessoa. Visibilidade: privado.

#### Entrada
- `name: string` (Nome de exibição)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `person`
Renderiza nome, papel e informações da pessoa na listagem. Visibilidade: privado.

#### Entrada
- `name: string` (Nome de exibição)
- `userId?: number` (Identificador da conta de usuário)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `presenceOf`
Obtém o rótulo e a cor do status de presença do integrante na página Membros: Presente, Ausente ou Ocupado. Visibilidade: privado.

#### Entrada
- `member: Member` (integrante da página Membros, com o status de presença devolvido pela API)

#### Retorno
- `string[]`: Par de textos com o rótulo do status de presença e sua cor: Ausente (amarelo), Ocupado (vermelho) ou Presente (verde), este também para status nulo ou ONLINE.

### `status`
Obtém a apresentação da situação da organização ou do vínculo. Visibilidade: privado.

#### Entrada
- `org: MyOrganization` (organização da conta, aberta ou tocada na tela)

#### Retorno
- `string[]`: Par de textos com o rótulo da situação administrativa e sua cor: bloqueada, rejeitada, aprovada ou pendente.

### `badge`
Renderiza um selo de situação junto ao item. Visibilidade: privado.

#### Entrada
- `text: string` (rótulo apresentado no selo de situação ou papel)
- `color?: string` (cor aplicada ao elemento)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `empty`
Renderiza a explicação de uma lista vazia. Visibilidade: privado.

#### Entrada
- `text: string` (mensagem apresentada quando a seção não possui registros)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `openOrganization`
Abre a visão geral da organização escolhida. Visibilidade: privado.

#### Entrada
- `org: MyOrganization` (organização da conta, aberta ou tocada na tela)

#### Retorno
- `void`: sem valor de retorno.

### `back`
Retorna da página interna para a anterior na navegação da organização. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `showPage`
Seleciona a página interna de membros, comissões ou pedidos. Visibilidade: privado.

#### Entrada
- `next: Page` (próximo valor ou estado do fluxo)

#### Retorno
- `void`: sem valor de retorno.

### `renderInvitations`
Renderiza convites de organizações e comissões com as respostas permitidas. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `renderMine`
Renderiza a lista de organizações do usuário. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `renderOverview`
Renderiza o resumo da organização e os atalhos disponíveis ao papel atual. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `renderMembers`
Renderiza os integrantes e suas ações de liderança e vínculo. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `renderRequests`
Renderiza pedidos de acesso pendentes com aprovação e recusa. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `renderCommittees`
Renderiza comissões, presidentes e ações permitidas ao usuário. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `renderSheet`
Renderiza o formulário correspondente à folha de criação ou edição aberta. Visibilidade: privado.

#### Entrada
Nenhuma.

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
| `handleCreate` | `handleCreate` | `(e?: React.BaseSyntheticEvent) => Promise<void \| undefined>` |
| `handleSheetSave` | `handleSheetSave` | `(e?: React.BaseSyntheticEvent) => Promise<void \| undefined>` |
| `onChangeText` | `FormField.onChangeText` | `(value: string) => void` |
| `onBlur` | `FormField.onBlur` | `() => void` |
| `onPress` | `TouchableOpacity.onPress` | `() => void` |
| `onPress` | `FormButton.onPress` | `() => Promise<void>` |
| `onPress` | `FormButton.onPress` | `(e?: React.BaseSyntheticEvent) => Promise<void \| undefined>` |
| `onPress` | `FormButton.onPress` | `() => void` |
| `onRefresh` | `RefreshControl.onRefresh` | `() => Promise<void> \| undefined` |
| `onPress` | `TouchableOpacity.onPress` | `() => Promise<void> \| undefined` |
| `onRequestClose` | `Modal.onRequestClose` | `() => void` |
| `onClose` | `PresidentSheet.onClose` | `() => void` |
| `onChanged` | `PresidentSheet.onChanged` | `() => Promise<void> \| undefined` |

## Tipo TypeScript `OrganizationRole`

`OrganizationRole = 'ORG_OWNER' | 'ORG_VICE_OWNER' | 'ORG_SUBOWNER' | 'MEMBER'`

## Tipo TypeScript `MyOrganization`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `id` | `number` | Sim | Identificador da organização da conta. |
| `name` | `string` | Sim | Nome da organização da conta. |
| `accessKey` | `string` | Sim | Chave pública de acesso à organização, com prefixo #. |
| `ownerId` | `number` | Sim | Identificador do dono da organização. |
| `ownerName` | `string` | Sim | Nome do dono da organização. |
| `myRole` | `OrganizationRole` | Não | Papel do usuário atual na organização. |
| `approved` | `boolean` | Não | Indica se a organização foi aprovada pelo administrador. |
| `status` | `string` | Não | Situação da organização da conta. |
| `moderationReason` | `string \| null` | Não | Justificativa da decisão administrativa sobre a organização. |
| `resubmitted` | `boolean` | Não | Indicação de reenvio após uma recusa. |
| `listed` | `boolean` | Não | Indicação de que a organização aparece na lista da aba Entrar. |

## Tipo TypeScript `Member`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `userId` | `number` | Sim | Identificador da conta do integrante da organização. |
| `name` | `string` | Sim | Nome do integrante da organização. |
| `email` | `string` | Sim | E-mail do integrante da organização, mostrado na página Membros. |
| `role` | `OrganizationRole` | Sim | Papel da conta ou do vínculo. |
| `availabilityStatus` | `string` | Não | Status de presença do integrante devolvido pela API (PRESENT, AWAY, BUSY ou ONLINE), exibido abaixo do e-mail na página Membros. |

## Tipo TypeScript `OrganizationAccessRequest`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `id` | `number` | Sim | Identificador do pedido de acesso à organização. |
| `userId` | `number` | Não | Identificador da conta de quem pediu o acesso. |
| `userName` | `string` | Sim | Nome de quem pediu o acesso. |
| `userEmail` | `string` | Sim | E-mail de quem pediu o acesso. |

## Tipo TypeScript `CommitteeJoinRequest`

Herda as propriedades de `OrganizationAccessRequest`. As propriedades herdadas da biblioteca não são redefinidas aqui.

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `committeeId` | `number` | Sim | Identificador da comissão pedida. |
| `committeeName` | `string` | Sim | Nome da comissão pedida. |

## Tipo TypeScript `Committee`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `id` | `number` | Sim | Identificador da comissão da organização aberta. |
| `name` | `string` | Sim | Nome da comissão da organização aberta. |
| `description` | `string \| null` | Sim | Descrição da comissão da organização aberta. |
| `totalActiveMembers` | `number` | Sim | Quantidade de integrantes ativos da comissão. |
| `totalPending` | `number` | Sim | Quantidade de vínculos da comissão ainda aguardando aceite do convidado ou aprovação da liderança. |
| `presidentName` | `string \| null` | Não | Nome do presidente da comissão. |

## Tipo TypeScript `UserCommitteeLink`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `committeeId` | `number` | Sim | Identificador da comissão do vínculo. |
| `committeeName` | `string` | Sim | Nome da comissão do vínculo. |
| `description` | `string \| null` | Sim | Descrição da comissão. |
| `linked` | `boolean` | Sim | Indicação de vínculo existente. |
| `membershipStatus` | `string \| null` | Sim | Situação do vínculo com a comissão. |

## Tipo TypeScript `PendingInvitation`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `id` | `number` | Sim | Identificador do convite para a comissão. |
| `committeeId` | `number` | Sim | Identificador da comissão do convite. |
| `committeeName` | `string` | Sim | Nome da comissão do convite. |
| `organizationId` | `number` | Sim | Identificador da organização da comissão do convite. |
| `invitedByName` | `string` | Sim | Nome de conta que enviou o convite. |

## Tipo TypeScript `OrganizationInvitation`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `id` | `number` | Sim | Identificador do convite para a organização. |
| `organizationId` | `number` | Sim | Identificador da organização do convite. |
| `organizationName` | `string` | Sim | Nome da organização do convite. |
| `invitedByName` | `string` | Sim | Nome de conta que enviou o convite. |
| `expiresAt` | `string` | Sim | Instante de expiração do convite para a organização. |

## Tipo TypeScript `OrganizationPreview`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `name` | `string` | Sim | Nome da organização encontrada pela chave. |
| `ownerName` | `string` | Sim | Nome do dono da organização. |

## Tipo TypeScript `ListedOrganization`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `id` | `number` | Sim | Identificador da organização listada na aba Entrar. |
| `name` | `string` | Sim | Nome da organização listada na aba Entrar. |
| `accessKey` | `string` | Sim | Chave pública de acesso à organização, com prefixo #. |
| `ownerName` | `string` | Sim | Nome do dono da organização. |
| `memberCount` | `number` | Sim | Quantidade de integrantes da organização. |

## Tipo TypeScript `InviteCandidate`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `userId` | `number` | Não | Identificador da conta da pessoa que pode ser convidada. |
| `name` | `string` | Sim | Nome da pessoa que pode ser convidada. |
| `email` | `string` | Sim | E-mail da pessoa que pode ser convidada para a organização. |

## Tipo TypeScript `Tab`

`Tab = 'mine' | 'join' | 'create' | 'manage' | 'committees'`

## Tipo TypeScript `Page`

`Page = 'overview' | 'members' | 'requests' | 'committees' | 'invitations'`

## Tipo TypeScript `Sheet`

`Sheet = 'organization' | 'committee' | 'invite' | 'committeeInvite' | 'transfer' | 'member' | 'resubmit' | null`

## Tipo TypeScript `Fields`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `name` | `string` | Sim | Nome da organização ou da comissão, no formulário. |
| `accessKey` | `string` | Sim | Chave pública de acesso à organização, com prefixo #. |
| `description` | `string` | Sim | Descrição da organização ou da comissão, no formulário. |
| `email` | `string` | Sim | E-mail da pessoa a convidar para a organização aberta. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
