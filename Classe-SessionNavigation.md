Envolve a navegação com o bloqueio biométrico e guarda a tela aberta enquanto a sessão, o usuário e o servidor forem os mesmos.

**Camada:** Aplicativo (componente). **Arquivo:** [components/auth/SessionNavigation.tsx](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/components/auth/SessionNavigation.tsx#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `saved` | `React.RefObject<SavedNavigation \| null>` | Estado de navegação preservado durante o bloqueio. |

## Métodos ou funções declarados

### `SessionNavigation`
Envolve a navegação com o bloqueio biométrico e guarda a tela aberta enquanto a sessão, o usuário e o servidor forem os mesmos. Visibilidade: público.

#### Entrada
- `{ navigationRef, children }: Props` (dados e callbacks de entrada de `SessionNavigation`, detalhados na ficha do tipo Props desta unidade)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `remember`
Guarda o estado da navegação associado à sessão atual. Visibilidade: privado.

#### Entrada
- `state: NavigationState | undefined` (estado corrente do fluxo)

#### Retorno
- `void`: sem valor de retorno.

## Referências chamáveis e callbacks JSX

São funções recebidas, aliases ou funções anônimas identificadas pela propriedade JSX. Não são novos métodos de uma classe nem implementações próprias de APIs externas. O tipo explicita as entradas e a saída.

| Nome usado | Vínculo no código | Tipo da função |
|---|---|---|
| `getSession` | `getSession` | `() => SessionSnapshot` |
| `onStateChange` | `NavigationContainer.onStateChange` | `(state: NavigationState \| undefined) => void` |

## Tipo TypeScript `Props`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `navigationRef` | `NavigationContainerRefWithCurrent<ParamListBase>` | Sim | Referência ao navegador do aplicativo. |
| `children` | `React.ReactNode` | Sim | Conteúdo React inserido dentro do componente. |

## Tipo TypeScript `SavedNavigation`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `token` | `string \| null` | Sim | Token JWT da sessão SpotMeet. |
| `version` | `number` | Sim | Geração da sessão à qual pertence o estado de navegação salvo. |
| `userId` | `number \| null` | Sim | Identificador da conta de usuário. |
| `role` | `string \| null` | Sim | Papel da conta ou do vínculo. |
| `apiBaseUrl` | `string` | Sim | Endereço base da API usada pela sessão. |
| `state` | `NavigationState` | Não | Estado corrente do fluxo. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
