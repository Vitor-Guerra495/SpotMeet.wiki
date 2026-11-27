Barramento de eventos do próprio aparelho (ORGANIZATIONS_MUTATED, MEMBERS_MUTATED, ADMIN_ORGS_MUTATED e outros) que dispara a releitura das telas.

**Camada:** Aplicativo (utilitário). **Arquivo:** [utils/syncBus.ts](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/utils/syncBus.ts#L1).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

### `dispatchVisibility`
Notifica os assinantes sobre a mudança de visibilidade do aplicativo. Visibilidade: módulo.

#### Entrada
- `visible: boolean` (indicação de conteúdo visível)

#### Retorno
- `void`: sem valor de retorno.

### `subscribeVisibility`
Registra uma função para mudanças de primeiro e segundo plano. Visibilidade: público.

#### Entrada
- `listener: (visible: boolean) => void` (função inscrita para receber eventos)

#### Retorno
- `() => void`: Função que retira o observador das mudanças de visibilidade registrado nessa chamada.

### `dispatchLocal`
Entrega um evento de sincronização aos assinantes locais. Visibilidade: módulo.

#### Entrada
- `event: SyncEvent` (evento recebido pela assinatura)

#### Retorno
- `void`: sem valor de retorno.

### `notifySync`
Emite o evento da alteração para as telas que precisam atualizar os dados. Visibilidade: público.

#### Entrada
- `type: SyncEventType` (Categoria do evento ou do dado)
- `payload?: any` (Dados transportados na mensagem)

#### Retorno
- `void`: sem valor de retorno.

### `subscribeSync`
Registra uma função para receber eventos das categorias informadas. Visibilidade: público.

#### Entrada
- `type: SyncEventType | '*'` (categoria do evento ou do dado)
- `listener: SyncListener` (função inscrita para receber eventos)

#### Retorno
- `() => void`: Função que retira o observador dos eventos de sincronização registrado nessa chamada.

### `isAppVisible`
Indica se o aplicativo está em primeiro plano. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: True quando o aplicativo está em primeiro plano; false caso contrário.

## Tipo TypeScript `SyncEventType`

`SyncEventType = | 'ORGANIZATIONS_MUTATED' | 'MEMBERS_MUTATED' | 'REQUESTS_MUTATED' | 'COMMITTEES_MUTATED' | 'MEETINGS_MUTATED' | 'ADMIN_ORGS_MUTATED' | 'MONITORING_REFRESH' | 'PROFILE_MUTATED' | 'VISIBILITY_RESTORED'`

## Tipo TypeScript `SyncEvent`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `type` | `SyncEventType` | Sim | Categoria do evento ou do dado. |
| `payload` | `any` | Não | Dados transportados na mensagem. |
| `timestamp` | `number` | Sim | Data e hora do evento. |
| `originId` | `string` | Sim | Identificação de quem emitiu o evento para evitar atualização circular. |

## Tipo TypeScript `SyncListener`

`SyncListener = (event: SyncEvent) => void`

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
