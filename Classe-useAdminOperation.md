Hook que envia as operações administrativas de escrita (reinício e reset), com trava contra toques repetidos e descarte de respostas de sessão antiga.

**Camada:** Aplicativo (hook). **Arquivo:** [hooks/useAdminOperation.ts](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/hooks/useAdminOperation.ts#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `mounted` | `React.RefObject<boolean>` | Indicação de componente ainda montado. |
| `scope` | `React.RefObject<{ token: string \| null; role: string \| null; contextKey: string; focused: boolean; }>` | Identificação da sessão e do recurso aos quais pertence a operação. |
| `write` | `React.RefObject<object \| null>` | Operação de escrita em andamento ou indicação de bloqueio para escrita. |
| `dialog` | `React.RefObject<object \| null>` | Pedido de confirmação exibido. |
| `executingDialog` | `React.RefObject<object \| null>` | Confirmação cuja operação já está em execução. |
| `generation` | `React.RefObject<number>` | Número da geração da operação assíncrona. |
| `busy` | `boolean` | Indicação de operação em andamento. |
| `confirming` | `boolean` | Indicação de confirmação aguardando resposta. |
| `error` | `string` | Mensagem ou objeto da falha. |

## Métodos ou funções declarados

### `useAdminOperation`
Hook que envia as operações administrativas de escrita (reinício e reset), com trava contra toques repetidos e descarte de respostas de sessão antiga. Visibilidade: público.

#### Entrada
- `contextKey: string` (identificação do contexto atual para cancelar respostas de outro recurso)
- `cancelReads?: () => void` (ação que cancela consultas antes de uma alteração)

#### Retorno
- `ReturnType<typeof useAdminOperation>`: Ações de executar e confirmar operações administrativas, indicadores de envio/confirmação e mensagem de erro.

### `isCurrent`
Confere montagem, foco, visibilidade, papel de administrador, contexto, token, geração da sessão e servidor antes da ação administrativa. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: True quando a tela está montada, focada e visível e papel, contexto, token, geração e servidor continuam válidos para a ação capturada.

### `blocked`
Indica se a tela não pode iniciar outra ação administrativa neste momento. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: True quando a tela não pode iniciar outra ação administrativa neste momento; false caso contrário.

### `execute`
Serializa a alteração administrativa, cancela leituras e atualiza erro e processamento somente no contexto atual. Visibilidade: privado.

#### Entrada
- `operation: Operation` (operação a executar)

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `current`
Confere se a resposta ainda pertence à operação administrativa em andamento. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: True quando a resposta ainda pertence à operação administrativa em andamento; false caso contrário.

### `confirm`
Solicita confirmação e executa a ação uma única vez se o contexto da tela continuar válido. Visibilidade: privado.

#### Entrada
- `title: string` (título apresentado)
- `message: string` (mensagem apresentada ou enviada)
- `onConfirm: () => void | Promise<void>` (Executa a ação depois da confirmação)
- `label?: string` (rótulo visível)
- `destructive?: boolean` (indicação de ação que remove dados ou vínculos)

#### Retorno
- `void`: sem valor de retorno.

### `closed`
Libera a confirmação atual quando a janela é fechada. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

## Referências chamáveis e callbacks JSX

São funções recebidas, aliases ou funções anônimas identificadas pela propriedade JSX. Não são novos métodos de uma classe nem implementações próprias de APIs externas. O tipo explicita as entradas e a saída.

| Nome usado | Vínculo no código | Tipo da função |
|---|---|---|
| `getSession` | `getSession` | `() => SessionSnapshot` |
| `unsubscribe` | `unsubscribe` | `() => void` |

## Tipo TypeScript `Operation`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `path` | `string` | Sim | Caminho da requisição. |
| `method` | `string` | Sim | Método HTTP. |
| `body` | `unknown` | Não | Corpo enviado na requisição. |
| `accept` | `(data: unknown) => boolean` | Não | Decisão de aceitar ou recusar. |
| `onSuccess` | `(data: unknown) => void \| Promise<void>` | Não | Atualiza a interface após a operação bem-sucedida. |
| `onDenied` | `() => void` | Não | Trata a falta de autorização. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
