Aba "Ajustes" do usuário com perfil USER, aberta num menu com as páginas Perfil (dados pessoais, tema e a folha de duas etapas da troca de e-mail), Segurança (troca de senha, com a senha atual ou com o código enviado ao e-mail da conta, biometria e exclusão da própria conta com a palavra EXCLUIR), Meu Relatório de Reuniões e Ajuda (só os tópicos dos papéis da pessoa: presidente de comissão e líder da organização), e com o grupo Status de Presença (Presente, Ausente e Ocupado, salvos no toque).

**Camada:** Aplicativo (tela). **Arquivo:** [screens/SettingsScreen.tsx](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/screens/SettingsScreen.tsx#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `section` | `SettingsSection` | Seção de Ajustes atualmente aberta. |
| `sectionRef` | `React.RefObject<SettingsSection>` | Referência persistente entre renderizações para seção de Ajustes atualmente aberta. |
| `helpTopic` | `string \| null` | Identificador do tópico da Ajuda aberto; null mostra a lista de perfis e tópicos. |
| `helpQuery` | `string` | Texto da pesquisa na Ajuda. |
| `helpProfile` | `HelpProfile \| null` | Perfil da Ajuda com os tópicos expandidos; null quando todos estão fechados. |
| `helpAccess` | `HelpAccess \| null` | Papéis da conta autenticada usados para filtrar a Ajuda (presidente, líder, dono ou vice-líder); null enquanto as rotas são lidas. |
| `helpOffline` | `boolean` | Indica que a Ajuda não conseguiu ler os papéis da conta e mostra só Primeiros Passos, Membro e Problemas e soluções, com o aviso de sem conexão. |
| `helpAttempt` | `number` | Contador de tentativas da leitura dos papéis da Ajuda; o botão "Tentar Novamente" o aumenta para ler de novo. |
| `email` | `string` | E-mail atual da conta autenticada, lido do perfil; mostrado nos dados da conta e usado para enviar o código da senha. |
| `savedThemeRef` | `React.RefObject<ThemeType>` | Tema salvo que deve ser restaurado ao cancelar a prévia. |
| `loadedSession` | `React.RefObject<{ token: string; userId: number \| null \| undefined; } \| null>` | Sessão à qual pertence o perfil carregado. |
| `showCurrentPassword` | `boolean` | Indicação de senha atual visível. |
| `showNewPassword` | `boolean` | Indicação de nova senha visível. |
| `showConfirmPassword` | `boolean` | Indicação de confirmação de senha visível. |
| `passwordByCode` | `boolean` | Indica que a página Segurança está no modo de definir a senha com o código enviado ao e-mail da conta, em vez de usar a senha atual. |
| `passwordCode` | `string` | Código de seis dígitos que a conta autenticada recebeu por e-mail para definir a senha. |
| `passwordCodeError` | `string` | Mensagem de falha do código da senha, mostrada abaixo do campo do código. |
| `passwordCodeSent` | `boolean` | Indica que o código da senha já foi enviado ao e-mail da conta nesta visita à página Segurança. |
| `sendingPasswordCode` | `boolean` | Indica que o pedido do código da senha está em envio. |
| `passwordCodeCooldown` | `number` | Segundos que faltam para a conta poder pedir outro código da senha. |
| `loadingProfile` | `boolean` | Indicação de carregamento de perfil de público do manual. |
| `loadError` | `string` | Mensagem da falha de carregamento. |
| `profileError` | `string` | Mensagem de falha de perfil de público do manual. |
| `preferencesError` | `string` | Mensagem de falha ao salvar preferências. |
| `passwordError` | `string` | Mensagem de falha de senha informada. |
| `emailRequestError` | `string` | Mensagem de falha na troca de e-mail. |
| `savingSection` | `"status" \| SettingsSection \| null` | Seção de Ajustes cujo envio está em andamento. |
| `changingPassword` | `boolean` | Indicação de troca de senha em andamento. |
| `profileRequestPending` | `React.RefObject<boolean>` | Indicação de envio do perfil em andamento. |
| `passwordRequestPending` | `React.RefObject<boolean>` | Indicação de envio da senha em andamento. |
| `profileReadVersion` | `React.RefObject<number>` | Versão da leitura do perfil para ignorar respostas antigas. |
| `themePreviewTimer` | `React.RefObject<number \| null>` | Temporizador que agrupa mudanças rápidas da prévia do tema. |
| `pendingTheme` | `React.RefObject<ThemeType \| null>` | Tema cuja prévia ainda aguarda aplicação. |
| `deleteWord` | `string` | Palavra digitada no campo "Digite EXCLUIR para confirmar"; o botão "Excluir minha conta" só fica habilitado com EXCLUIR. |
| `deleteError` | `string` | Mensagem da exclusão da conta mostrada abaixo do campo de confirmação: a do servidor, a da biometria ou a de falta de resposta. |
| `deletingAccount` | `boolean` | Indica a exclusão da conta em andamento: o botão mostra o indicador de carregamento e o campo fica bloqueado. |
| `deleteRequestPending` | `React.RefObject<boolean>` | Impede um segundo pedido de exclusão enquanto o primeiro não termina. |
| `emailModalVisible` | `boolean` | Indicação de folha de troca de e-mail aberta. |
| `emailStep` | `2 \| 1` | Etapa visível da troca de e-mail. |
| `currentCodeError` | `string` | Mensagem de falha de código enviado ao e-mail atual na primeira etapa da troca. |
| `newEmailCodeError` | `string` | Mensagem de falha de código enviado ao novo endereço na segunda etapa da troca. |
| `loadingModal` | `boolean` | Indicação de carregamento de janela modal aberta. |
| `changeCooldown` | `number` | Segundos até permitir novo código da troca de e-mail. |
| `emailFlowStep` | `React.RefObject<0 \| 2 \| 1>` | Etapa ativa da troca de e-mail usada para validar respostas. |
| `emailRequestPending` | `React.RefObject<boolean>` | Indicação de requisição da troca de e-mail em andamento. |
| `currentCodeAttempt` | `React.RefObject<string \| null>` | Controle da tentativa de código enviado ao e-mail atual na primeira etapa da troca. |
| `newEmailCodeAttempt` | `React.RefObject<string \| null>` | Controle da tentativa de código enviado ao novo endereço na segunda etapa da troca. |
| `screenActive` | `React.RefObject<boolean>` | Indicação de tela ainda ativa para aplicar resultados. |
| `unsavedRef` | `React.RefObject<{ profile: boolean; }>` | Referência à existência de alterações não salvas. |
| `askUnsavedRef` | `React.RefObject<(proceed: () => void) => boolean>` | Ação que pergunta sobre alterações não salvas. |
| `changeSectionRef` | `React.RefObject<(next: SettingsSection) => void>` | Ação atual que troca a seção de Ajustes. |
| `helpTopicRef` | `React.RefObject<string \| null>` | Referência persistente entre renderizações para tópico aberto na Ajuda. |

## Métodos ou funções declarados

### `errorMessage`
Extrai a mensagem da falha para exibição ao usuário. Visibilidade: módulo.

#### Entrada
- `error: unknown` (mensagem ou objeto da falha)
- `fallback: string` (valor usado quando a entrada não é válida)

#### Retorno
- `string`: Mensagem aproveitável do erro recebido, ou o texto alternativo informado quando não há mensagem válida.

### `readResponse`
Lê a resposta HTTP e exige a estrutura esperada antes de atualizar o perfil. Visibilidade: módulo.

#### Entrada
- `response: Response` (Resposta HTTP recebida do servidor)
- `fallback: string` (valor usado quando a entrada não é válida)

#### Retorno
- `Promise<Record<string, unknown>>`: Objeto JSON da resposta bem-sucedida; lança erro quando a resposta HTTP falha ou o corpo não corresponde à estrutura exigida.

### `SettingsScreen`
Aba "Ajustes" do usuário com perfil USER, aberta num menu com as páginas Perfil (dados pessoais, tema e a folha de duas etapas da troca de e-mail), Segurança (troca de senha, com a senha atual ou com o código enviado ao e-mail da conta, biometria e exclusão da própria conta com a palavra EXCLUIR), Meu Relatório de Reuniões e Ajuda (só os tópicos dos papéis da pessoa: presidente de comissão e líder da organização), e com o grupo Status de Presença (Presente, Ausente e Ocupado, salvos no toque). Visibilidade: público.

#### Entrada
- `{ navigation, route }: any` (navegação e parâmetros usados para abrir as seções de Ajustes, Ajuda ou Meu Relatório)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `setCurrentCode`
Altera o campo `currentCode`: código enviado ao e-mail atual na primeira etapa da troca. Visibilidade: privado.

#### Entrada
- `value: string` (Código enviado ao e-mail atual na primeira etapa da troca)

#### Retorno
- `void`: sem valor de retorno.

### `setNewEmail`
Altera o campo `newEmail`: novo endereço de e-mail solicitado. Visibilidade: privado.

#### Entrada
- `value: string` (Novo endereço de e-mail solicitado)

#### Retorno
- `void`: sem valor de retorno.

### `setNewEmailCode`
Altera o campo `newEmailCode`: código enviado ao novo endereço na segunda etapa da troca. Visibilidade: privado.

#### Entrada
- `value: string` (Código enviado ao novo endereço na segunda etapa da troca)

#### Retorno
- `void`: sem valor de retorno.

### `isCurrentScreen`
Confere se a resposta ainda pertence à tela, sessão e seção atuais. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: True quando a resposta ainda pertence à tela, sessão e seção atuais; false caso contrário.

### `cancelThemePreview`
Cancela o temporizador e restaura o tema salvo quando a prévia é descartada. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `previewTheme`
Aplica a prévia do tema agrupando toques rápidos antes de renderizar. Visibilidade: privado.

#### Entrada
- `value: ThemeType` (preferência de tema escolhida para pré-visualização no aplicativo)

#### Retorno
- `void`: sem valor de retorno.

### `clearPasswords`
Limpa senha atual, nova senha, confirmação e suas mensagens. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `loadProfile`
Consulta o perfil e atualiza os campos apenas se a sessão ainda é a mesma. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `discardSection`
Descarta as alterações locais da seção, incluindo foto, tema e senhas quando aplicável. Visibilidade: privado.

#### Entrada
- `target: SettingsSection` (alvo da ação ou elemento que receberá foco)

#### Retorno
- `void`: sem valor de retorno.

### `askUnsaved`
Pede confirmação para sair quando há alterações ainda não salvas. Visibilidade: privado.

#### Entrada
- `proceed: () => void` (ação executada quando a saída da tela é permitida)

#### Retorno
- `boolean`: True quando a saída foi interceptada por gravação ou alterações pendentes; false quando o fluxo pode continuar sem confirmação.

### `openReportMeeting`
Abre na aba Reuniões a reunião tocada no Meu Relatório, perguntando antes sobre alterações não salvas, como no toque numa aba. Visibilidade: privado.

#### Entrada
- `meetingId: number` (identificador da reunião tocada no Meu Relatório)

#### Retorno
- `void`: sem valor de retorno.

### `open`
Guarda a reunião escolhida no relatório (openMeeting) e troca para a aba Reuniões, que a abre. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `read`
Faz um GET autenticado numa rota da API, usado pela Ajuda para ler as organizações e as comissões presididas da conta. Visibilidade: privado.

#### Entrada
- `path: string` (rota da API lida pela Ajuda: /organizations/mine ou /committees/presided)

#### Retorno
- `Promise<any>`: Corpo JSON da rota lida; a promessa é rejeitada quando a resposta HTTP não é de sucesso.

### `changeSection`
Troca a seção após conferir o descarte das alterações pendentes. Visibilidade: privado.

#### Entrada
- `next: SettingsSection` (próximo valor ou estado do fluxo)

#### Retorno
- `void`: sem valor de retorno.

### `switchSection`
Aplica a troca de seção e limpa os estados que não devem persistir. Visibilidade: privado.

#### Entrada
- `next: SettingsSection` (próximo valor ou estado do fluxo)

#### Retorno
- `void`: sem valor de retorno.

### `mapFieldErrors`
Relaciona os erros de validação da API aos campos do perfil. Visibilidade: privado.

#### Entrada
- `data: Record<string, unknown>` (corpo do erro de validação da API, cujas mensagens serão associadas aos campos de Ajustes)
- `target: 'profile' | 'password'` (alvo da ação ou elemento que receberá foco)

#### Retorno
- `void`: sem valor de retorno.

### `handleSaveProfile`
Valida e envia os dados do perfil, grava a foto pendente e atualiza a sessão. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<boolean>`: True quando o perfil e eventual foto em rascunho foram confirmados; false em bloqueio, validação, perda de contexto ou falha, inclusive falha isolada da foto.

### `handleSaveStatus`
Salva na hora o status de presença tocado no menu de Ajustes, reenviando o tema salvo sem mudança, e exibe o aviso de confirmação. Visibilidade: privado.

#### Entrada
- `value: PresenceStatus` (status de presença tocado no menu de Ajustes: PRESENT, AWAY ou BUSY)

#### Retorno
- `Promise<void>`: Nenhum valor; ao concluir, o status salvo fica marcado e o aviso foi exibido, ou a mensagem de falha aparece abaixo das opções. Não envia nada se o status tocado já é o atual.

### `endSession`
Encerra a sessão atual e retorna à tela de acesso. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<number | undefined>`: Geração da sessão após encerrar o acesso e limpar o armazenamento; undefined quando a tela já perdeu o contexto atual.

### `handleChangePassword`
Confere a identidade, envia senha atual e nova senha e encerra a sessão após a alteração. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `handleDeleteAccount`
Confere a palavra EXCLUIR, pede a biometria quando o bloqueio está habilitado, envia DELETE /users/me com fetchWithin e, com a resposta de sucesso, encerra a sessão, volta ao login e mostra o aviso "Conta excluída". Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void>`: Conclusão da exclusão: com sucesso, a sessão encerrada e a tela de login; com falha, a mensagem em deleteError e a sessão mantida.

### `togglePasswordByCode`
Alterna a página Segurança entre trocar a senha com a senha atual e definir a senha com um código enviado por e-mail, limpando os campos digitados. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `sendPasswordCode`
Envia POST /auth/forgot-password com o e-mail da conta autenticada para ela receber o código de seis dígitos e inicia a espera de 60 segundos para reenviar. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `handlePasswordCodeChange`
Guarda o código digitado só com dígitos e limpa as mensagens de erro da senha. Visibilidade: privado.

#### Entrada
- `text: string` (texto digitado no campo do código da senha)

#### Retorno
- `void`: sem valor de retorno.

### `handleSetPasswordByCode`
Confere o código e a nova senha, pede a biometria quando ativa e envia POST /auth/reset-password com o e-mail da conta, o código e a nova senha; depois encerra a sessão para a pessoa entrar com a senha nova. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `handleLogout`
Solicita confirmação e encerra a sessão, considerando alterações locais não salvas. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `openEmailChangeModal`
Abre a troca de e-mail e solicita o código enviado ao endereço atual. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `handleResendCurrentCode`
Solicita outro código para a primeira etapa da troca de e-mail. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `handleAdvanceToStep2`
Confere o código atual e o novo e-mail antes de avançar à confirmação do endereço novo. Visibilidade: privado.

#### Entrada
- `enteredCode?: string` (código digitado pelo usuário)

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `tryVerifyCurrentCode`
Inicia a validação do código atual quando os dados necessários estão preenchidos. Visibilidade: privado.

#### Entrada
- `enteredCode: string` (código digitado pelo usuário)

#### Retorno
- `Promise<void> | undefined`: Sem valor de resultado; a função realiza a ação descrita quando suas condições de execução estão atendidas.

### `handleCurrentCodeChange`
Normaliza o código do e-mail atual e limpa a falha anterior. Visibilidade: privado.

#### Entrada
- `text: string` (texto digitado no código enviado ao e-mail atual)

#### Retorno
- `Promise<void> | undefined`: Sem valor de resultado; a função realiza a ação descrita quando suas condições de execução estão atendidas.

### `handleResendNewEmailCode`
Solicita novo código para confirmar o endereço de e-mail pendente. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `handleCompleteEmailChange`
Confere o código do endereço novo e conclui a troca, atualizando o perfil da sessão. Visibilidade: privado.

#### Entrada
- `enteredCode?: string` (código digitado pelo usuário)

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `handleNewEmailCodeChange`
Normaliza o código do endereço novo e prepara sua validação. Visibilidade: privado.

#### Entrada
- `text: string` (texto digitado no código enviado ao novo e-mail)

#### Retorno
- `Promise<void> | undefined`: Sem valor de resultado; a função realiza a ação descrita quando suas condições de execução estão atendidas.

### `closeEmailChangeModal`
Fecha a folha de troca de e-mail e limpa códigos e mensagens locais. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `feedback`
Renderiza o aviso de sucesso ou falha da seção de Ajustes. Visibilidade: privado.

#### Entrada
- `message: string` (mensagem apresentada ou enviada)

#### Retorno
- `React.JSX.Element | null`: Conteúdo visual produzido pela função; null indica que não há conteúdo a mostrar.

### `renderPassword`
Renderiza os campos de senha atual, nova senha e confirmação. Visibilidade: privado.

#### Entrada
- `field: keyof PasswordValues` (campo do formulário)
- `label: string` (rótulo visível)
- `placeholder: string` (texto de orientação do campo vazio)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `toggle`
Renderiza o controle de seleção de uma preferência. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `renderProfile`
Renderiza foto, nome, telefone e biografia com seus campos de edição. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `menuItem`
Renderiza uma entrada do menu de Ajustes com ícone e descrição. Visibilidade: privado.

#### Entrada
- `target: SettingsSection` (alvo da ação ou elemento que receberá foco)
- `icon: React.ComponentProps<typeof Ionicons>['name']` (nome do ícone)
- `title: string` (título apresentado)
- `subtitle: string` (subtítulo)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `renderMenu`
Renderiza o menu de acesso às páginas de Ajustes, relatório e Ajuda. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `renderSecurity`
Renderiza troca de senha, troca de e-mail e bloqueio biométrico. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

## Referências chamáveis e callbacks JSX

São funções recebidas, aliases ou funções anônimas identificadas pela propriedade JSX. Não são novos métodos de uma classe nem implementações próprias de APIs externas. O tipo explicita as entradas e a saída.

| Nome usado | Vínculo no código | Tipo da função |
|---|---|---|
| `signOut` | `signOut` | `() => Promise<void>` |
| `updateSession` | `updateSession` | `(partial: Partial<AuthState>) => void` |
| `getSession` | `getSession` | `() => SessionSnapshot` |
| `discardPhoto` | `discardPhoto` | `() => void` |
| `removeGuard` | `removeGuard` | `() => void` |
| `onToggleVisibility` | `PasswordInput.onToggleVisibility` | `() => void` |
| `onBlur` | `PasswordInput.onBlur` | `Noop` |
| `onChangeText` | `PasswordInput.onChangeText` | `(value: string) => void` |
| `onBlur` | `FormField.onBlur` | `Noop` |
| `onChangeText` | `FormField.onChangeText` | `(value: string) => void` |
| `onPress` | `TouchableOpacity.onPress` | `() => Promise<void>` |
| `onPress` | `TouchableOpacity.onPress` | `() => void` |
| `onChangeText` | `OtpInput.onChangeText` | `(text: string) => void` |
| `onPress` | `FormButton.onPress` | `() => Promise<void>` |
| `onScroll` | `FormScrollView.onScroll` | `((...args: Array<any>) => void) \| undefined` |
| `onPress` | `FormButton.onPress` | `() => void` |
| `onOpenMeeting` | `AttendanceReport.onOpenMeeting` | `(meetingId: number) => void` |
| `onRetry` | `HelpCenter.onRetry` | `() => void` |
| `onOpenTopic` | `HelpCenter.onOpenTopic` | `React.Dispatch<React.SetStateAction<string \| null>>` |
| `onQuery` | `HelpCenter.onQuery` | `React.Dispatch<React.SetStateAction<string>>` |
| `onOpenProfile` | `HelpCenter.onOpenProfile` | `React.Dispatch<React.SetStateAction<HelpProfile \| null>>` |
| `onRequestClose` | `Modal.onRequestClose` | `() => void` |
| `onChangeText` | `OtpInput.onChangeText` | `(text: string) => Promise<void> \| undefined` |
| `onEndEditing` | `FormField.onEndEditing` | `() => Promise<void> \| undefined` |

## Tipo TypeScript `PresenceStatus`

`PresenceStatus = 'PRESENT' | 'AWAY' | 'BUSY'`

## Tipo TypeScript `SettingsSection`

`SettingsSection = 'menu' | 'profile' | 'security' | 'report' | 'help'`

## Tipo TypeScript `ProfileValues`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `name` | `string` | Sim | Nome da conta, editado no perfil. |
| `bio` | `string` | Sim | Biografia do perfil. |

## Tipo TypeScript `PreferenceValues`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `status` | `PresenceStatus` | Sim | Disponibilidade escolhida pelo usuário para seu perfil: presente, online, ocupado ou ausente. |
| `theme` | `ThemeType` | Sim | Tema usado na renderização. |

## Tipo TypeScript `PasswordValues`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `currentPassword` | `string` | Sim | Senha atual usada para confirmar a alteração. |
| `newPassword` | `string` | Sim | Nova senha escolhida. |
| `confirmPassword` | `string` | Sim | Repetição da nova senha para conferência. |

## Tipo TypeScript `EmailValues`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `currentCode` | `string` | Sim | Código enviado ao e-mail atual na primeira etapa da troca. |
| `newEmail` | `string` | Sim | Novo endereço de e-mail solicitado. |
| `newEmailCode` | `string` | Sim | Código enviado ao novo endereço na segunda etapa da troca. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
