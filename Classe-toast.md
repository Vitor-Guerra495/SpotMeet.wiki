Tipos de aviso e funções que pedem ao ToastHost para mostrar ou esconder um aviso, inclusive fora dos componentes.

**Camada:** Aplicativo (utilitário). **Arquivo:** [utils/toast.ts](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/utils/toast.ts#L1).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

### `registerToastHost`
Registra as funções que apresentam e fecham avisos e devolve sua remoção. Visibilidade: público.

#### Entrada
- `show: ToastHandler` (função que apresenta um aviso no componente registrado)
- `close?: CloseHandler` (função que fecha, no componente registrado, o aviso com o identificador recebido)

#### Retorno
- `() => void`: Função que remove o apresentador de avisos registrado por esta chamada.

### `closeToast`
Fecha o aviso informado em todos os componentes registrados, para não sobrar cópia embaixo de uma janela aberta. Visibilidade: público.

#### Entrada
- `id: number` (identificador do aviso que a pessoa fechou com um toque ou um arraste)

#### Retorno
- `void`: sem valor de retorno.

### `isToastHostMounted`
Indica se existe um componente disponível para apresentar avisos. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: True quando existe um componente disponível para apresentar avisos; false caso contrário.

### `inferVariant`
Escolhe o tipo visual do aviso a partir das palavras do título. Visibilidade: público.

#### Entrada
- `title: string` (Título apresentado)

#### Retorno
- `ToastVariant`: Categoria visual do aviso determinada pelas palavras do título.

### `showToast`
Solicita a exibição do aviso no host registrado. Visibilidade: público.

#### Entrada
- `title: string` (Título apresentado)
- `message: string` (Mensagem apresentada ou enviada)
- `variant?: ToastVariant` (Variante visual do aviso ou botão)

#### Retorno
- `boolean`: True quando o aviso foi encaminhado aos apresentadores registrados; false quando não existe apresentador.

## Tipo TypeScript `ToastVariant`

`ToastVariant = 'success' | 'error' | 'warning' | 'info'`

## Tipo TypeScript `ToastPayload`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `id` | `number` | Sim | Identificador do aviso. |
| `title` | `string` | Sim | Título do aviso. |
| `message` | `string` | Sim | Mensagem apresentada ou enviada. |
| `variant` | `ToastVariant` | Sim | Variante visual do aviso ou botão. |

## Tipo TypeScript `ToastHandler`

`ToastHandler = (toast: ToastPayload) => void`

## Tipo TypeScript `CloseHandler`

`CloseHandler = (id: number) => void`

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
