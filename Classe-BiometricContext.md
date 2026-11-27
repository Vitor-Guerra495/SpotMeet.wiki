Estado e operações do bloqueio biométrico: habilitar, desabilitar, definir o prazo, desbloquear, confirmar a sessão no servidor, religar depois da troca de senha e não bloquear nas telas do sistema abertas para a foto.

**Camada:** Aplicativo (contexto). **Arquivo:** [context/BiometricContext.tsx](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/context/BiometricContext.tsx#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `state` | `BiometricState` | Estado corrente do fluxo. |
| `stateRef` | `React.RefObject<BiometricState>` | Referência persistente entre renderizações para estado corrente do fluxo. |
| `authRef` | `React.RefObject<AuthState>` | Referência ao contexto de sessão do aplicativo usado para validar operações do cofre biométrico. |
| `mounted` | `React.RefObject<boolean>` | Indicação de componente ainda montado. |
| `epoch` | `React.RefObject<number>` | Número que invalida resultados de operações anteriores. |
| `config` | `React.RefObject<BiometricConfig \| null>` | Configuração usada pelo recurso. |
| `pending` | `React.RefObject<Operation \| null>` | Operação biométrica em andamento, quando existe, com a sessão e a geração capturadas. |
| `profileRequest` | `React.RefObject<AbortController \| null>` | Controle da requisição que confere o perfil da sessão. |
| `restoring` | `React.RefObject<boolean>` | Indicação de restauração da sessão protegida. |
| `backgroundAt` | `React.RefObject<number \| null>` | Instante em que o aplicativo foi para segundo plano. |
| `externalScreens` | `React.RefObject<number>` | Quantidade de telas externas temporariamente autorizadas. |
| `awayInExternalScreen` | `React.RefObject<boolean>` | Indicação de saída do aplicativo para câmera, galeria ou recorte. |
| `rearmPending` | `React.RefObject<boolean>` | Indicação de proteção biométrica aguardando ser rearmada. |
| `openRetry` | `React.RefObject<number \| null>` | Identificador do temporizador usado para repetir a tentativa de desbloqueio após abrir o aplicativo. |

## Métodos ou funções declarados

### `BiometricProvider`
Coordena armazenamento da sessão, bloqueio ao sair do aplicativo e autenticação nativa para retorno ou ações sensíveis. Visibilidade: público.

#### Entrada
- `{ children }: { children: React.ReactNode }` (componentes filhos que terão acesso ao bloqueio e às ações biométricas)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `isRenderedSession`
Confere se o token e a versão renderizados ainda pertencem à sessão atual. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: True quando o token e a versão renderizados ainda pertencem à sessão atual; false caso contrário.

### `publish`
Mescla os campos do estado biométrico e atualiza a interface se o provedor ainda está montado. Visibilidade: privado.

#### Entrada
- `partial: Partial<BiometricState>` (campos presentes em uma atualização parcial)

#### Retorno
- `void`: sem valor de retorno.

### `invalidate`
Invalida as operações biométricas anteriores e cancela a conferência de perfil em andamento. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `current`
Confere se a operação pertence à geração, sessão e servidor atuais. Visibilidade: privado.

#### Entrada
- `operation: Operation` (operação a executar)

#### Retorno
- `boolean`: True quando a operação pertence à geração, sessão e servidor atuais; false caso contrário.

### `begin`
Reserva uma operação biométrica quando o aplicativo está disponível e não há outra pendente. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `{ epoch: number; session: SessionSnapshot; apiBaseUrl: string; } | null`: Token e geração da sessão capturados para invalidar operações de sessões anteriores; a ausência representa recurso não encontrado ou operação sem resultado.

### `finish`
Libera a operação biométrica atual e encerra seu indicador de processamento. Visibilidade: privado.

#### Entrada
- `operation: Operation` (operação a executar)

#### Retorno
- `void`: sem valor de retorno.

### `savedSession`
Monta os dados de token, usuário e servidor que podem ser guardados com segurança. Visibilidade: privado.

#### Entrada
- `apiBaseUrl: string` (Endereço base da API usada pela sessão)

#### Retorno
- `StoredBiometricSession | null`: Dados da sessão atual aptos a salvar no cofre, ou null quando a identidade necessária não está disponível.

### `endSessionWithNotice`
Encerra a sessão e apresenta o aviso somente se nenhuma sessão nova substituiu a encerrada. Visibilidade: privado.

#### Entrada
- `message: string` (mensagem apresentada ou enviada)

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `confirmSession`
Consulta o perfil pelo token, confere identidade e estrutura da resposta e encerra sessões recusadas pela API. Visibilidade: privado.

#### Entrada
- `session: StoredBiometricSession` (usuário, token e servidor da sessão autenticada)
- `operation: Operation` (operação a executar)

#### Retorno
- `Promise<{ token: string; userId: number; name: string; email: string; role: string; emailVerified: boolean; } | null>`: Sessão confirmada com token e perfil da mesma conta; null em contexto antigo, identidade incompatível ou autorização recusada. Outras falhas HTTP lançam erro.

### `clearStored`
Remove a sessão guardada e avisa quando a limpeza não foi concluída. Visibilidade: privado.

#### Entrada
- `version: number` (identificador de versão do recurso)

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `onSession`
Atualiza ou limpa a proteção biométrica conforme entrada, saída, troca de token ou rearme após alteração da senha. Visibilidade: privado.

#### Entrada
- `event: AuthSessionEvent` (evento recebido pela assinatura)

#### Retorno
- `Promise<void> | undefined`: Sem valor de resultado; a função realiza a ação descrita quando suas condições de execução estão atendidas.

### `isCurrent`
Confere montagem, geração da operação, servidor, token e geração da sessão antes de atualizar o cofre biométrico. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: True quando montagem, geração, servidor, token e versão da sessão ainda coincidem com os valores capturados para atualizar o cofre.

### `enable`
Confere disponibilidade e identidade nativa, valida a sessão na API e guarda a sessão protegida. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `runUnlock`
Solicita autenticação nativa, confere a sessão guardada e libera a interface; admite uma repetição após cancelamento rápido do Android ao abrir. Visibilidade: privado.

#### Entrada
- `attempt: 'manual' | 'open' | 'retry'` (identificação da tentativa atual de autenticação)
- `devicePassword?: boolean` (permissão para usar a credencial do aparelho)

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `unlock`
Inicia o desbloqueio solicitado pelo usuário, com biometria ou credencial do aparelho. Visibilidade: privado.

#### Entrada
- `devicePassword?: boolean` (permissão para usar a credencial do aparelho)

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `unlockOnOpen`
Pede a digital quando a tela de bloqueio aparece e repete uma vez se o Android cancelar o pedido ao abrir. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `disable`
Solicita autenticação nativa e remove a sessão guardada antes de desligar a proteção. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `setDelay`
Valida e salva o prazo escolhido para exigir novo desbloqueio após sair do aplicativo. Visibilidade: privado.

#### Entrada
- `delay: number` (Prazo configurado para exigir novamente o desbloqueio biométrico)

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `returnToLogin`
Invalida a operação biométrica e encerra a sessão para voltar ao login. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `dismissOffer`
Fecha a oferta de ativação biométrica quando nenhuma operação está em andamento. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `allowExternalScreen`
Marca temporariamente a abertura de câmera, galeria ou recorte e devolve a função que encerra essa exceção. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `() => void`: Função que encerra uma única vez a liberação temporária registrada para uma tela nativa externa.

### `keepForPasswordChange`
Guarda o usuário, servidor e prazo para rearmar a biometria no login posterior à troca de senha. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `confirmIdentity`
Solicita confirmação nativa quando a biometria está habilitada; recusa durante bloqueio ou outra operação. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<boolean>`: True na web ou com biometria desabilitada, ou após autenticação nativa bem-sucedida; false durante bloqueio/ocupação, cancelamento ou falha.

### `useBiometric`
Obtém as ações e o estado de bloqueio do provedor biométrico. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `BiometricContextType`: Estado do bloqueio biométrico e ações para habilitar, desbloquear e liberar telas externas.

## Referências chamáveis e callbacks JSX

São funções recebidas, aliases ou funções anônimas identificadas pela propriedade JSX. Não são novos métodos de uma classe nem implementações próprias de APIs externas. O tipo explicita as entradas e a saída.

| Nome usado | Vínculo no código | Tipo da função |
|---|---|---|
| `BiometricContext` | `BiometricContext` | `React.Context<BiometricContextType \| null>` |
| `unsubscribe` | `unsubscribe` | `() => void` |

## Tipo TypeScript `BiometricState`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `ready` | `boolean` | Sim | Indicação de inicialização concluída. |
| `enabled` | `boolean` | Sim | Indicação de recurso habilitado. |
| `locked` | `boolean` | Sim | Indicação de sessão protegida pela tela de bloqueio. |
| `covered` | `boolean` | Sim | Indicação de conteúdo da sessão coberto pela proteção biométrica. |
| `offered` | `boolean` | Sim | Indicação de oferta do bloqueio biométrico após entrar. |
| `busy` | `boolean` | Sim | Indicação de operação em andamento. |
| `delay` | `number` | Sim | Prazo configurado para exigir novamente o desbloqueio biométrico. |
| `error` | `string` | Sim | Mensagem ou objeto da falha. |

## Tipo TypeScript `BiometricContextType`

Herda as propriedades de `BiometricState`. As propriedades herdadas da biblioteca não são redefinidas aqui.

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `enable` | `() => Promise<void>` | Sim | Função disponibilizada: Confere disponibilidade e identidade nativa, valida a sessão na API e guarda a sessão protegida. |
| `disable` | `() => Promise<void>` | Sim | Função disponibilizada: Solicita autenticação nativa e remove a sessão guardada antes de desligar a proteção. |
| `unlock` | `(devicePassword?: boolean) => Promise<void>` | Sim | Função disponibilizada: Inicia o desbloqueio solicitado pelo usuário, com biometria ou credencial do aparelho. |
| `unlockOnOpen` | `() => Promise<void>` | Sim | Função disponibilizada: Pede a digital quando a tela de bloqueio aparece e repete uma vez se o Android cancelar o pedido ao abrir. |
| `dismissOffer` | `() => void` | Sim | Função disponibilizada: Fecha a oferta de ativação biométrica quando nenhuma operação está em andamento. |
| `setDelay` | `(delay: number) => Promise<void>` | Sim | Função disponibilizada: Valida e salva o prazo escolhido para exigir novo desbloqueio após sair do aplicativo. |
| `returnToLogin` | `() => Promise<void>` | Sim | Função disponibilizada: Invalida a operação biométrica e encerra a sessão para voltar ao login. |
| `allowExternalScreen` | `() => () => void` | Sim | Função disponibilizada: Marca temporariamente a abertura de câmera, galeria ou recorte e devolve a função que encerra essa exceção. |
| `keepForPasswordChange` | `() => Promise<void>` | Sim | Função disponibilizada: Guarda o usuário, servidor e prazo para rearmar a biometria no login posterior à troca de senha. |
| `confirmIdentity` | `() => Promise<boolean>` | Sim | Função disponibilizada: Solicita confirmação nativa quando a biometria está habilitada; recusa durante bloqueio ou outra operação. |

## Tipo TypeScript `Operation`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `epoch` | `number` | Sim | Número que invalida resultados de operações anteriores. |
| `session` | `SessionSnapshot` | Sim | Instantâneo com token e versão da sessão associado à operação biométrica. |
| `apiBaseUrl` | `string` | Sim | Endereço base da API usada pela sessão. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
