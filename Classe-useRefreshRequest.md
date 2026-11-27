Hook que serializa as leituras do painel, com limite de 15 segundos e cancelamento ao perder o foco.

**Camada:** Aplicativo (hook). **Arquivo:** [hooks/useRefreshRequest.ts](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/hooks/useRefreshRequest.ts#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `mounted` | `React.RefObject<boolean>` | Indicação de componente ainda montado. |
| `scope` | `React.RefObject<{ token: string \| null; contextKey: string \| number \| null; isFocused: boolean; }>` | Identificação da sessão e do recurso aos quais pertence a operação. |
| `request` | `React.RefObject<{ controller: AbortController; promise: Promise<T \| undefined>; } \| null>` | Requisição recebida ou em andamento. |

## Métodos ou funções declarados

### `useRefreshRequest`
Hook que serializa as leituras do painel, com limite de 15 segundos e cancelamento ao perder o foco. Visibilidade: público.

Genéricos: `T = void`.

#### Entrada
- `contextKey?: string | number | null` (identificação do contexto atual para cancelar respostas de outro recurso)

#### Retorno
- `{ run: (task: (context: RefreshContext) => Promise<T | undefined>) => Promise<T | undefined>; cancel: () => void; isActive: () => boolean; isCurrentScope: () => boolean; }`: Ações run/cancel e verificações isActive/isCurrentScope para leituras vinculadas à tela, sessão e servidor atuais.

### `cancel`
Cancela a consulta atual e invalida seu resultado. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `isCurrentScope`
Confere se a sessão e o recurso consultados ainda são os atuais. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: True quando a sessão e o recurso consultados ainda são os atuais; false caso contrário.

### `isActive`
Confere se a consulta ainda pode aplicar resultados à tela. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: True quando a consulta ainda pode aplicar resultados à tela; false caso contrário.

### `run`
Reutiliza a leitura em andamento; se a anterior já foi cancelada, aguarda seu término e inicia outra com prazo e verificações de contexto. Visibilidade: privado.

#### Entrada
- `task: (context: RefreshContext) => Promise<T | undefined>` (operação a executar)

#### Retorno
- `Promise<T | undefined>`: Resultado T da tarefa de leitura ou undefined se a execução não começa ou não produz resultado; chamadas simultâneas reutilizam a promessa ainda ativa.

### `isCurrent`
Confere se o contexto de leitura continua ativo e se o sinal de cancelamento da requisição não foi acionado. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: True quando o contexto de leitura continua ativo e se o sinal de cancelamento da requisição não foi acionado; false caso contrário.

## Referências chamáveis e callbacks JSX

São funções recebidas, aliases ou funções anônimas identificadas pela propriedade JSX. Não são novos métodos de uma classe nem implementações próprias de APIs externas. O tipo explicita as entradas e a saída.

| Nome usado | Vínculo no código | Tipo da função |
|---|---|---|
| `getSession` | `getSession` | `() => SessionSnapshot` |
| `unsubscribe` | `unsubscribe` | `() => void` |

## Tipo TypeScript `RefreshContext`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `signal` | `AbortSignal` | Sim | Sinal para cancelar a requisição. |
| `isCurrent` | `() => boolean` | Sim | Função disponibilizada: Confere se o contexto de leitura continua ativo e se o sinal de cancelamento da requisição não foi acionado. |
| `isActive` | `() => boolean` | Sim | Função disponibilizada: Confere se a consulta ainda pode aplicar resultados à tela. |
| `isCurrentScope` | `() => boolean` | Sim | Função disponibilizada: Confere se a sessão e o recurso consultados ainda são os atuais. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
