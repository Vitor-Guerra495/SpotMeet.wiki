Janela de confirmação (botão "Cancelar" e o botão da ação) de exclusões, transferências, aprovações, recusas e bloqueios.

**Camada:** Aplicativo (componente). **Arquivo:** [components/ui/ConfirmationHost.tsx](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/components/ui/ConfirmationHost.tsx#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `request` | `Confirmation \| null` | Requisição recebida ou em andamento. |
| `busy` | `boolean` | Indicação de operação em andamento. |
| `error` | `string` | Mensagem ou objeto da falha. |
| `current` | `React.RefObject<Confirmation \| null>` | Operação ou valor corrente. |
| `executing` | `React.RefObject<Confirmation \| null>` | Indicação de ação confirmada em execução. |
| `attempted` | `React.RefObject<Confirmation \| null>` | Indicação de confirmação já tentada. |
| `mounted` | `React.RefObject<boolean>` | Indicação de componente ainda montado. |

## Métodos ou funções declarados

### `ConfirmationHost`
Janela de confirmação (botão "Cancelar" e o botão da ação) de exclusões, transferências, aprovações, recusas e bloqueios. Visibilidade: público.

#### Entrada
- `{ active = true }: { active?: boolean }` (indicador que autoriza este componente a apresentar pedidos de confirmação)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `close`
Fecha a confirmação e notifica o solicitante de seu encerramento. Visibilidade: privado.

#### Entrada
- `force?: boolean` (indicação de execução mesmo quando há resultado em cache)

#### Retorno
- `void`: sem valor de retorno.

### `confirm`
Executa uma única vez a ação confirmada pelo usuário. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `cancel`
Fecha a confirmação sem executar a ação principal. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `extra`
Executa a ação adicional configurada na confirmação. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

## Referências chamáveis e callbacks JSX

São funções recebidas, aliases ou funções anônimas identificadas pela propriedade JSX. Não são novos métodos de uma classe nem implementações próprias de APIs externas. O tipo explicita as entradas e a saída.

| Nome usado | Vínculo no código | Tipo da função |
|---|---|---|
| `getSession` | `getSession` | `() => SessionSnapshot` |
| `unregister` | `unregister` | `() => void` |
| `unsubscribe` | `unsubscribe` | `() => void` |
| `onRequestClose` | `Modal.onRequestClose` | `() => void` |
| `onDismiss` | `Modal.onDismiss` | `() => void` |
| `onPress` | `TouchableOpacity.onPress` | `() => void` |
| `onPress` | `TouchableOpacity.onPress` | `() => Promise<void>` |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
