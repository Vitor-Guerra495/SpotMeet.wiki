Encerra a sessão local ao receber 401 de rota protegida e consulta GET /api/users/me a cada 15 segundos em primeiro plano.

**Camada:** Aplicativo (componente). **Arquivo:** [components/auth/SessionGuard.tsx](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/components/auth/SessionGuard.tsx#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `pendingReset` | `React.RefObject<number \| null>` | Indicação de retorno ao login solicitado. |

## Métodos ou funções declarados

### `SessionGuard`
Encerra a sessão local ao receber 401 de rota protegida e consulta GET /api/users/me a cada 15 segundos em primeiro plano. Visibilidade: público.

#### Entrada
- `{ navigationRef }: Props` (dados e callbacks de entrada de `SessionGuard`, detalhados na ficha do tipo Props desta unidade)

#### Retorno
- `null`: Null: o componente acompanha a validade da sessão, sem produzir conteúdo visual próprio.

### `resetToLogin`
Limpa a navegação protegida e retorna à tela de login quando a sessão termina. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `checkSession`
Consulta o perfil da sessão ativa e encerra o acesso quando a API indica sessão inválida. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `stopChecking`
Interrompe a checagem periódica da sessão e cancela a consulta pendente. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `startChecking`
Inicia a conferência imediata e periódica da sessão em primeiro plano. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

## Referências chamáveis e callbacks JSX

São funções recebidas, aliases ou funções anônimas identificadas pela propriedade JSX. Não são novos métodos de uma classe nem implementações próprias de APIs externas. O tipo explicita as entradas e a saída.

| Nome usado | Vínculo no código | Tipo da função |
|---|---|---|
| `getSession` | `getSession` | `() => SessionSnapshot` |
| `signOut` | `signOut` | `() => Promise<void>` |
| `removeReadyListener` | `removeReadyListener` | `() => void` |
| `restoreFetch` | `restoreFetch` | `() => void` |

## Tipo TypeScript `Props`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `navigationRef` | `NavigationContainerRefWithCurrent<ParamListBase>` | Sim | Referência ao navegador do aplicativo. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
