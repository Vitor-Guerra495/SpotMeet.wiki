Repete a leitura das listas a cada 15 segundos e ao receber eventos do syncBus, pausada durante edição e gravação.

**Camada:** Aplicativo (hook). **Arquivo:** [hooks/useLiveSync.ts](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/hooks/useLiveSync.ts#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `onSyncRef` | `React.RefObject<(event?: SyncEvent) => void \| Promise<void>>` | Referência à função atual de sincronização. |
| `isSyncingRef` | `React.RefObject<boolean>` | Indicação persistente de sincronização em andamento. |
| `pendingRef` | `React.RefObject<true \| SyncEvent \| null>` | Referência persistente entre renderizações para quantidade ou conjunto de respostas pendentes. |
| `runnerRef` | `React.RefObject<((event?: SyncEvent, force?: boolean) => Promise<void>) \| null>` | Referência à função que inicia a sincronização. |
| `wasEnabledRef` | `React.RefObject<boolean>` | Valor anterior da habilitação da sincronização. |

## Métodos ou funções declarados

### `useLiveSync`
Repete a leitura das listas a cada 15 segundos e ao receber eventos do syncBus, pausada durante edição e gravação. Visibilidade: público.

#### Entrada
- `onSync: (event?: SyncEvent) => void | Promise<void>` (Atualiza os dados quando ocorre sincronização)
- `options?: LiveSyncOptions` (intervalo de consulta em milissegundos, eventos observados e habilitação; padrões de 4 segundos, todos os eventos e ativo)

#### Retorno
- `void`: sem valor de retorno.

### `runSync`
Executa a atualização quando o contexto está ativo, evitando sobreposição de consultas. Visibilidade: privado.

#### Entrada
- `event?: SyncEvent` (evento recebido pela assinatura)
- `force?: boolean` (indicação de execução mesmo quando há resultado em cache)

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `stopTimer`
Interrompe o temporizador de atualização periódica. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `startTimer`
Inicia a atualização periódica enquanto a tela está habilitada e o aplicativo visível. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

## Referências chamáveis e callbacks JSX

São funções recebidas, aliases ou funções anônimas identificadas pela propriedade JSX. Não são novos métodos de uma classe nem implementações próprias de APIs externas. O tipo explicita as entradas e a saída.

| Nome usado | Vínculo no código | Tipo da função |
|---|---|---|
| `unsubscribeVisibility` | `unsubscribeVisibility` | `() => void` |

## Tipo TypeScript `LiveSyncOptions`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `intervalMs` | `number` | Não | Intervalo entre execuções em milissegundos. |
| `eventTypes` | `(SyncEventType \| '*')[]` | Não | Categorias de evento que solicitam atualização. |
| `enabled` | `boolean` | Não | Indicação de recurso habilitado. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
