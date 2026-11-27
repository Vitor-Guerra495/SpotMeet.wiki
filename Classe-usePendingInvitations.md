Consulta a quantidade de convites de reunião sem resposta para o selo da aba Reuniões.

**Camada:** Aplicativo (hook). **Arquivo:** [hooks/usePendingInvitations.ts](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/hooks/usePendingInvitations.ts#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `count` | `number` | Número de convites de reunião pendentes retornado pela API para o usuário atual. |

## Métodos ou funções declarados

### `usePendingInvitations`
Consulta a quantidade de convites de reunião sem resposta para o selo da aba Reuniões. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `number`: Contagem atual dos convites de reunião ainda pendentes para a sessão acompanhada pelo hook.

### `load`
Consulta a quantidade de convites sem resposta para atualizar o selo da aba Reuniões. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
