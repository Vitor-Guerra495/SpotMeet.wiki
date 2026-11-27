Registra a janela de confirmação (registerConfirmationHost) e envia a ela os pedidos de confirmação (requestConfirmation).

**Camada:** Aplicativo (utilitário). **Arquivo:** [utils/confirmation.ts](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/utils/confirmation.ts#L1).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

### `registerConfirmationHost`
Registra a função que apresenta a janela de confirmação e devolve sua remoção. Visibilidade: público.

#### Entrada
- `handler: (request: Confirmation) => void` (função registrada para receber a solicitação)

#### Retorno
- `() => void`: Função que remove o apresentador de confirmação registrado por esta chamada.

### `requestConfirmation`
Entrega o pedido ao host registrado ou indica que não há host disponível. Visibilidade: público.

#### Entrada
- `request: Omit<Confirmation, 'onClosed'> & { onClosed?: () => void }` (requisição recebida ou em andamento)

#### Retorno
- `void`: sem valor de retorno.

### `onClosed`
Conclui o pedido pendente após o fechamento da janela de confirmação. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

## Referências chamáveis e callbacks JSX

São funções recebidas, aliases ou funções anônimas identificadas pela propriedade JSX. Não são novos métodos de uma classe nem implementações próprias de APIs externas. O tipo explicita as entradas e a saída.

| Nome usado | Vínculo no código | Tipo da função |
|---|---|---|
| `host` | `host` | `((request: Confirmation) => void) \| undefined` |

## Tipo TypeScript `Confirmation`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `title` | `string` | Sim | Título da janela de confirmação. |
| `message` | `string` | Sim | Mensagem apresentada ou enviada. |
| `confirmText` | `string` | Sim | Texto do botão de confirmar. |
| `destructive` | `boolean` | Sim | Indicação de ação que remove dados ou vínculos. |
| `onConfirm` | `() => void \| Promise<void>` | Sim | Executa a ação depois da confirmação. |
| `onClosed` | `() => void` | Sim | Notifica que a confirmação foi fechada. |
| `cancelText` | `string` | Não | Texto do botão de cancelar. |
| `extraText` | `string` | Não | Texto da ação adicional. |
| `onExtra` | `() => void` | Não | Executa a ação adicional da confirmação. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
