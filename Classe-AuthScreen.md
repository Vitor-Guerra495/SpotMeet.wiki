Tela de acesso com e-mail e senha, login Google no APK Android, cadastro, confirmação do e-mail e recuperação de conta; valida os formulários e inicia a sessão.

**Camada:** Aplicativo (tela). **Arquivo:** [screens/AuthScreen.tsx](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/screens/AuthScreen.tsx#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `mode` | `AuthMode` | Modo selecionado no fluxo. |
| `showPassword` | `boolean` | Indicação de senha visível. |
| `showNewPassword` | `boolean` | Indicação de nova senha visível. |
| `showConfirmPassword` | `boolean` | Indicação de confirmação de senha visível. |
| `resendCooldown` | `number` | Segundos restantes até permitir reenvio do código. |
| `verifyingCode` | `boolean` | Indicação de conferência do código em andamento. |
| `formError` | `string` | Mensagem de falha de estado e métodos do formulário. |
| `requestPending` | `React.RefObject<boolean>` | Indicação de envio em andamento de requisição recebida ou em andamento. |
| `loading` | `boolean` | Indicação de carregamento em andamento. |
| `resending` | `boolean` | Indicação de reenvio do código em andamento. |
| `cooldown` | `number` | Segundos restantes até permitir nova solicitação. |
| `verificationError` | `string` | Mensagem de falha da confirmação de cadastro. |
| `recoveryCodeError` | `string` | Mensagem de falha do código de recuperação. |
| `formVersion` | `React.RefObject<number>` | Versão de estado e métodos do formulário. |
| `formActive` | `React.RefObject<boolean>` | Indicação de formulário ainda ativo para aceitar a resposta. |
| `otpRequestPending` | `React.RefObject<boolean>` | Indicação de envio ou validação de código em andamento. |
| `verificationAttempt` | `React.RefObject<string \| null>` | Identificação da tentativa de confirmação de cadastro. |
| `recoveryAttempt` | `React.RefObject<string \| null>` | Identificação da tentativa de recuperação de senha. |
| `backRef` | `React.RefObject<(() => void) \| null>` | Referência à ação atual do botão voltar. |

## Métodos ou funções declarados

### `AuthScreen`
Tela de acesso com e-mail e senha, login Google no APK Android, cadastro, confirmação do e-mail e recuperação de conta; valida os formulários e inicia a sessão. Visibilidade: público.

#### Entrada
- `{ route, navigation }: any` (navegação e parâmetros da rota de autenticação, incluindo etapa e e-mail inicial quando fornecidos)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `setEmail`
Altera o campo `email`: endereço de e-mail da conta. Visibilidade: privado.

#### Entrada
- `value: string` (Endereço de e-mail da conta)

#### Retorno
- `void`: sem valor de retorno.

### `setPassword`
Altera o campo `password`: senha recebida na operação; não é um campo de resposta do perfil. Visibilidade: privado.

#### Entrada
- `value: string` (Senha recebida na operação; não é um campo de resposta do perfil)

#### Retorno
- `void`: sem valor de retorno.

### `setName`
Altera o campo `name`: nome de exibição. Visibilidade: privado.

#### Entrada
- `value: string` (Nome de exibição)

#### Retorno
- `void`: sem valor de retorno.

### `setCode`
Altera o campo `code`: código de verificação informado. Visibilidade: privado.

#### Entrada
- `value: string` (Código de verificação informado)

#### Retorno
- `void`: sem valor de retorno.

### `setRecoveryToken`
Altera o campo `recoveryToken`: código de recuperação da senha. Visibilidade: privado.

#### Entrada
- `value: string` (Código de recuperação da senha)

#### Retorno
- `void`: sem valor de retorno.

### `setNewPassword`
Altera o campo `newPassword`: nova senha escolhida. Visibilidade: privado.

#### Entrada
- `value: string` (Nova senha escolhida)

#### Retorno
- `void`: sem valor de retorno.

### `setConfirmPassword`
Altera o campo `confirmPassword`: repetição da nova senha para conferência. Visibilidade: privado.

#### Entrada
- `value: string` (Repetição da nova senha para conferência)

#### Retorno
- `void`: sem valor de retorno.

### `resetForm`
Limpa os campos e erros da etapa de autenticação ao trocar de fluxo. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `goTo`
Troca a etapa entre login, cadastro, confirmação e recuperação, limpando os dados que não devem persistir. Visibilidade: privado.

#### Entrada
- `nextMode: AuthMode` (etapa de autenticação para a qual a tela deve ir)

#### Retorno
- `void`: sem valor de retorno.

### `fieldError`
Obtém a mensagem de validação do campo para exibi-la junto à entrada. Visibilidade: privado.

#### Entrada
- `field: keyof AuthFormValues` (campo do formulário)
- `message: string` (mensagem apresentada ou enviada)

#### Retorno
- `void`: sem valor de retorno.

### `requireValidEmail`
Valida o e-mail informado antes de solicitar códigos ou autenticação. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: True quando o e-mail é válido; false após associar a mensagem de validação ao campo.

### `requireFields`
Valida os campos exigidos pela etapa e interrompe o envio se houver erro. Visibilidade: privado.

#### Entrada
- `fields: (keyof AuthFormValues)[]` (campos do formulário)

#### Retorno
- `boolean`: True quando todos os campos exigidos pela etapa passam nas verificações; false quando algum erro impede o envio.

### `applyServerErrors`
Associa as mensagens de validação da API aos campos do formulário. Visibilidade: privado.

#### Entrada
- `data: unknown` (corpo recebido da API, contendo mensagens de validação a associar aos campos de autenticação)
- `fallback: string` (valor usado quando a entrada não é válida)

#### Retorno
- `void`: sem valor de retorno.

### `enterSession`
Confere a resposta da autenticação e entrega usuário e token ao contexto da sessão. Visibilidade: privado.

#### Entrada
- `session: AuthSession` (Dados devolvidos pela autenticação para iniciar a sessão no aplicativo)

#### Retorno
- `void`: sem valor de retorno.

### `handleGoogle`
Inicia o login Google e trata indisponibilidade, cancelamento e falha de autenticação. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `handleLogin`
Valida e-mail e senha, solicita a autenticação e abre a sessão retornada pela API. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `handleRegister`
Valida o cadastro, envia nome, e-mail e senha e abre a etapa de confirmação do código. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `handleVerify`
Confere o código do cadastro e inicia a sessão após a confirmação bem-sucedida. Visibilidade: privado.

#### Entrada
- `enteredCode?: string` (código digitado pelo usuário)

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `isCurrentVerification`
Confere se a tela continua montada e as gerações do formulário e da sessão permanecem iguais às capturadas na tentativa. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: True quando a tela continua montada e as gerações do formulário e da sessão permanecem iguais às capturadas na tentativa; false caso contrário.

### `handleVerificationCodeChange`
Normaliza o código digitado e permite sua validação quando os seis dígitos estão preenchidos. Visibilidade: privado.

#### Entrada
- `text: string` (texto digitado ou colado no código de confirmação do cadastro)

#### Retorno
- `Promise<void> | undefined`: Sem valor de resultado; a função realiza a ação descrita quando suas condições de execução estão atendidas.

### `handleResendVerification`
Solicita outro código de confirmação respeitando o intervalo entre envios. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `handleRequestRecovery`
Solicita o código de recuperação e abre a etapa de conferência sem revelar se a conta existe. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `handleVerifyRecoveryCode`
Valida o código de recuperação e abre a escolha da nova senha. Visibilidade: privado.

#### Entrada
- `enteredCode?: string` (código digitado pelo usuário)

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `handleRecoveryCodeChange`
Atualiza os dígitos do código de recuperação e limpa os erros anteriores. Visibilidade: privado.

#### Entrada
- `text: string` (texto digitado ou colado no código de recuperação da senha)

#### Retorno
- `Promise<void> | undefined`: Sem valor de resultado; a função realiza a ação descrita quando suas condições de execução estão atendidas.

### `handleResendRecoveryCode`
Renova o código de recuperação respeitando o intervalo de reenvio. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `handleChangeRecoveryEmail`
Retorna à etapa de e-mail da recuperação, descartando o código anterior. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `returnToRecoveryCode`
Retorna da nova senha para a conferência do código de recuperação. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `handleResetPassword`
Valida a nova senha e sua confirmação, conclui a recuperação e retorna ao login. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `renderField`
Monta um campo do formulário com rótulo, validação e propriedades de entrada. Visibilidade: privado.

#### Entrada
- `field: 'email' | 'name' | 'password' | 'newPassword' | 'confirmPassword'` (campo do formulário)
- `label: string` (rótulo visível)
- `placeholder: string` (texto de orientação do campo vazio)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `toggle`
Alterna a exibição do texto da senha correspondente. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `feedback`
Renderiza o aviso da etapa de autenticação. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `React.JSX.Element | null`: Conteúdo visual produzido pela função; null indica que não há conteúdo a mostrar.

### `link`
Renderiza um atalho textual entre etapas de autenticação. Visibilidade: privado.

#### Entrada
- `label: string` (rótulo visível)
- `action: () => void` (ação solicitada ou registrada na auditoria)
- `disabled?: boolean` (indicação de ação desabilitada)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `openRegister`
Abre o cadastro e limpa os dados herdados da etapa anterior. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `renderLogin`
Renderiza e-mail, senha e opções de acesso da tela de login. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `renderRegister`
Renderiza o formulário de cadastro com nome, e-mail, senha e suas validações. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `renderVerify`
Renderiza a confirmação do cadastro por código e a ação de reenvio. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `renderForgot`
Renderiza a solicitação do código de recuperação pelo e-mail. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `renderOtp`
Renderiza a conferência do código recebido para recuperação. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `renderReset`
Renderiza a nova senha e sua confirmação para concluir a recuperação. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

## Referências chamáveis e callbacks JSX

São funções recebidas, aliases ou funções anônimas identificadas pela propriedade JSX. Não são novos métodos de uma classe nem implementações próprias de APIs externas. O tipo explicita as entradas e a saída.

| Nome usado | Vínculo no código | Tipo da função |
|---|---|---|
| `signIn` | `signIn` | `(session: AuthSession) => void` |
| `getSession` | `getSession` | `() => SessionSnapshot` |
| `clearErrors` | `clearErrors` | `UseFormClearErrors<AuthFormValues>` |
| `onToggleVisibility` | `PasswordInput.onToggleVisibility` | `() => void` |
| `onPress` | `TouchableOpacity.onPress` | `() => void` |
| `backAction` | `backAction` | `(() => void) \| null` |
| `onPress` | `FormButton.onPress` | `() => Promise<void>` |
| `onPress` | `TouchableOpacity.onPress` | `() => Promise<void>` |
| `onBack` | `AuthLayout.onBack` | `() => void` |
| `onChangeText` | `OtpInput.onChangeText` | `(text: string) => Promise<void> \| undefined` |

## Tipo TypeScript `AuthMode`

`AuthMode = 'login' | 'register' | 'verify' | 'forgot' | 'otp' | 'reset'`

## Tipo TypeScript `AuthFormValues`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `email` | `string` | Sim | E-mail digitado na tela de acesso: o da conta que entra, que é criada, que confirma o cadastro ou que recupera a senha. |
| `password` | `string` | Sim | Senha recebida na operação; não é um campo de resposta do perfil. |
| `name` | `string` | Sim | Nome da conta a criar. |
| `code` | `string` | Sim | Código de verificação informado. |
| `recoveryToken` | `string` | Sim | Código de recuperação da senha. |
| `newPassword` | `string` | Sim | Nova senha escolhida. |
| `confirmPassword` | `string` | Sim | Repetição da nova senha para conferência. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
