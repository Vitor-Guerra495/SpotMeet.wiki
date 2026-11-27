Guarda a sessão em memória (token, perfil, nome, e-mail, userId) e avisa os interessados em signIn, signOut e update.

**Camada:** Aplicativo (contexto). **Arquivo:** [context/AuthContext.tsx](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/context/AuthContext.tsx#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `auth` | `AuthState` | Estado da sessão no aplicativo: token, papel, nome, e-mail, usuário e confirmação do e-mail. |
| `authRef` | `React.RefObject<AuthState>` | Referência à sessão atual do AuthProvider, lida por operações assíncronas sem depender da renderização anterior. |
| `sessionVersion` | `React.RefObject<number>` | Versão usada para invalidar tarefas de uma sessão anterior. |
| `listeners` | `React.RefObject<Set<SessionListener>>` | Funções inscritas para receber eventos. |

## Métodos ou funções declarados

### `AuthProvider`
Mantém usuário, token e versão da sessão e disponibiliza ações de entrada, saída e atualização. Visibilidade: público.

#### Entrada
- `{ children }: { children: React.ReactNode }` (componentes filhos que terão acesso ao estado e às ações de sessão)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `notifySession`
Notifica os assinantes sobre entrada, saída ou atualização da sessão. Visibilidade: privado.

#### Entrada
- `reason: AuthSessionEvent['reason']` (causa da mudança de sessão: signIn, signOut ou update)

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `subscribeSession`
Registra um observador dos eventos de sessão e devolve sua remoção. Visibilidade: privado.

#### Entrada
- `listener: SessionListener` (função inscrita para receber eventos)

#### Retorno
- `() => void`: Função que remove o observador da sessão registrado nessa chamada.

### `signIn`
Inicia ou substitui a sessão no aplicativo. Visibilidade: privado.

#### Entrada
- `session: AuthSession` (Dados devolvidos pela autenticação para iniciar a sessão no aplicativo)

#### Retorno
- `void`: sem valor de retorno.

### `signOut`
Encerra a sessão no aplicativo. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `getSession`
Devolve o token e a versão atuais sem depender de uma renderização anterior. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `SessionSnapshot`: Token e geração da sessão corrente, usados para conferir se uma resposta ainda pertence à mesma sessão.

### `updateSession`
Atualiza os dados da conta ou o token da sessão e comunica a mudança aos assinantes. Visibilidade: privado.

#### Entrada
- `partial: Partial<AuthState>` (campos presentes em uma atualização parcial)

#### Retorno
- `void`: sem valor de retorno.

### `useAuth`
Obtém o contexto de autenticação fornecido pelo AuthProvider. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `AuthContextType`: Estado e ações do contexto de autenticação local disponibilizado pelo AuthProvider.

## Referências chamáveis e callbacks JSX

São funções recebidas, aliases ou funções anônimas identificadas pela propriedade JSX. Não são novos métodos de uma classe nem implementações próprias de APIs externas. O tipo explicita as entradas e a saída.

| Nome usado | Vínculo no código | Tipo da função |
|---|---|---|
| `AuthContext` | `AuthContext` | `React.Context<AuthContextType \| null>` |

## Tipo TypeScript `AuthState`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `token` | `string \| null` | Sim | Token JWT da sessão SpotMeet. |
| `role` | `string \| null` | Sim | Papel da conta ou do vínculo. |
| `name` | `string \| null` | Sim | Nome da conta com a sessão aberta. |
| `email` | `string \| null` | Sim | E-mail da conta com a sessão aberta no aparelho. |
| `userId` | `number \| null` | Sim | Identificador da conta da conta com a sessão aberta. |
| `emailVerified` | `boolean \| null` | Sim | Indicação de e-mail confirmado. |

## Tipo TypeScript `AuthSession`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `token` | `string` | Sim | Token JWT da sessão SpotMeet. |
| `role` | `string` | Sim | Papel da conta ou do vínculo. |
| `name` | `string` | Sim | Nome da conta que entrou. |
| `email` | `string \| null` | Não | E-mail da conta que acabou de entrar, devolvido pela API. |
| `userId` | `number \| null` | Não | Identificador da conta da conta que entrou. |
| `emailVerified` | `boolean \| null` | Não | Indicação de e-mail confirmado. |

## Tipo TypeScript `SessionSnapshot`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `token` | `string \| null` | Sim | Token JWT da sessão SpotMeet. |
| `version` | `number` | Sim | Geração da sessão capturada para comparar com a sessão atual. |

## Tipo TypeScript `AuthSessionEvent`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `state` | `AuthState` | Sim | Estado da sessão do aplicativo após o evento. |
| `version` | `number` | Sim | Geração da sessão após o evento; permite descartar respostas iniciadas antes da troca de conta. |
| `reason` | `'signIn' \| 'signOut' \| 'update'` | Sim | Causa da notificação de sessão: entrada (signIn), saída (signOut) ou atualização (update). |

## Tipo TypeScript `SessionListener`

`SessionListener = (event: AuthSessionEvent) => void | Promise<void>`

## Tipo TypeScript `AuthContextType`

Herda as propriedades de `AuthState`. As propriedades herdadas da biblioteca não são redefinidas aqui.

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `signIn` | `(session: AuthSession) => void` | Sim | Função disponibilizada: Inicia ou substitui a sessão no aplicativo. |
| `signOut` | `() => Promise<void>` | Sim | Função disponibilizada: Encerra a sessão no aplicativo. |
| `updateSession` | `(partial: Partial<AuthState>) => void` | Sim | Função disponibilizada: Atualiza os dados da conta ou o token da sessão e comunica a mudança aos assinantes. |
| `isAuthenticated` | `boolean` | Sim | Indicação de sessão autenticada. |
| `getSession` | `() => SessionSnapshot` | Sim | Função disponibilizada: Devolve o token e a versão atuais sem depender de uma renderização anterior. |
| `subscribeSession` | `(listener: SessionListener) => () => void` | Sim | Função disponibilizada: Registra um observador dos eventos de sessão e devolve sua remoção. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
