Valida o motivo de recusa e de bloqueio (validateModerationReason: 3 a 500 caracteres, sem caracteres de controle).

**Camada:** Aplicativo (utilitário). **Arquivo:** [utils/moderation.ts](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/utils/moderation.ts#L1).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

### `validateModerationReason`
Confere se a justificativa de recusa ou bloqueio foi preenchida dentro do limite. Visibilidade: público.

#### Entrada
- `value: string` (justificativa de recusa ou bloqueio digitada pelo administrador)

#### Retorno
- `true | string`: True para justificativa aceita; mensagem em português quando falta texto ou o limite de tamanho é excedido.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
