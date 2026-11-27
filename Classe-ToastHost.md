Exibe os avisos no topo da tela, com cor e ícone por tipo (sucesso, erro, alerta e informação), e os esconde depois de alguns segundos ou quando a pessoa toca no aviso ou o arrasta para cima ou para o lado.

**Camada:** Aplicativo (componente). **Arquivo:** [components/ui/ToastHost.tsx](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/components/ui/ToastHost.tsx#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `toast` | `ToastPayload \| null` | Aviso temporário exibido no topo da tela. |
| `hideTimer` | `React.RefObject<number \| null>` | Temporizador que oculta o aviso. |
| `toastVersion` | `React.RefObject<number>` | Versão que evita ocultar um aviso novo por um temporizador antigo. |
| `shownId` | `React.RefObject<number>` | Identificador do aviso na tela, zero quando ele começa a sair. |

## Métodos ou funções declarados

### `ToastHost`
Exibe os avisos no topo da tela, com cor e ícone por tipo (sucesso, erro, alerta e informação), e os esconde depois de alguns segundos ou quando a pessoa toca no aviso ou o arrasta para cima ou para o lado. Visibilidade: público.

#### Entrada
- `{ active = true }: { active?: boolean }` (indicador que autoriza este componente a apresentar avisos do aplicativo)

#### Retorno
- `React.JSX.Element | null`: Conteúdo visual produzido pela função; null indica que não há conteúdo a mostrar.

### `hide`
Oculta o aviso atual, para cima ou para o lado do arraste, sem apagar um aviso mais novo. Visibilidade: privado.

#### Entrada
- `side?: number` (deslocamento horizontal para onde o aviso sai quando é arrastado para o lado; sem ele, o aviso sobe)

#### Retorno
- `void`: sem valor de retorno.

### `startTimer`
Reinicia o temporizador que esconde o aviso depois de 3,5 segundos. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `settle`
Devolve o aviso à posição de origem depois de um arraste curto e reinicia o temporizador. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

## Referências chamáveis e callbacks JSX

São funções recebidas, aliases ou funções anônimas identificadas pela propriedade JSX. Não são novos métodos de uma classe nem implementações próprias de APIs externas. O tipo explicita as entradas e a saída.

| Nome usado | Vínculo no código | Tipo da função |
|---|---|---|
| `unregister` | `unregister` | `() => void` |
| `onAccessibilityAction` | `View.onAccessibilityAction` | `() => void` |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
