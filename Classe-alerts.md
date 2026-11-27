Mostra os avisos (toast) e os diálogos de confirmação do aplicativo.

**Camada:** Aplicativo (utilitário). **Arquivo:** [utils/alerts.ts](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/utils/alerts.ts#L1).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

### `showAlert`
Solicita a apresentação de um aviso temporário com título e mensagem. Visibilidade: público.

#### Entrada
- `title: string` (título apresentado)
- `message: string` (mensagem apresentada ou enviada)

#### Retorno
- `void`: sem valor de retorno.

### `confirmAction`
Solicita confirmação e executa a ação somente após a decisão positiva. Visibilidade: público.

#### Entrada
- `title: string` (título apresentado)
- `message: string` (mensagem apresentada ou enviada)
- `onConfirm: () => void | Promise<void>` (Executa a ação depois da confirmação)
- `confirmText?: string` (texto do botão de confirmar)
- `destructive?: boolean` (indicação de ação que remove dados ou vínculos)
- `onClosed?: () => void` (Notifica que a confirmação foi fechada)

#### Retorno
- `void`: sem valor de retorno.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
