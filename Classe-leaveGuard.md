Permite à tela aberta segurar a troca de aba para perguntar sobre alterações não salvas (setLeaveGuard e interceptLeave).

**Camada:** Aplicativo (utilitário). **Arquivo:** [utils/leaveGuard.ts](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/utils/leaveGuard.ts#L1).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

### `setLeaveGuard`
Registra a verificação de alterações não salvas antes da troca de aba. Visibilidade: público.

#### Entrada
- `next: LeaveGuard` (próximo valor ou estado do fluxo)

#### Retorno
- `() => void`: Função que remove a proteção de saída registrada nessa chamada.

### `interceptLeave`
Entrega a continuação de navegação à proteção registrada e informa se a saída foi interceptada. Visibilidade: público.

#### Entrada
- `proceed: () => void` (ação executada quando a saída da tela é permitida)

#### Retorno
- `boolean`: Resultado da proteção registrada, indicando se interceptou a saída; false quando não há proteção registrada.

## Referências chamáveis e callbacks JSX

São funções recebidas, aliases ou funções anônimas identificadas pela propriedade JSX. Não são novos métodos de uma classe nem implementações próprias de APIs externas. O tipo explicita as entradas e a saída.

| Nome usado | Vínculo no código | Tipo da função |
|---|---|---|
| `guard` | `guard` | `LeaveGuard \| null` |

## Tipo TypeScript `LeaveGuard`

`LeaveGuard = (proceed: () => void) => boolean`

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
