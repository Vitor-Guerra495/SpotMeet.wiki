Mostra a tela "SpotMeet bloqueado" numa janela por cima do aplicativo, sem desmontar as telas abertas depois do primeiro desbloqueio da sessão (descartadas só se a sessão muda durante o bloqueio); pede a digital ao aparecer, oferece os botões "Desbloquear" e "Usar a senha do aparelho", o link "Sair desta conta" com confirmação e o pedido "Deseja habilitar a biometria?"; o voltar do Android na tela de bloqueio fecha o aplicativo.

**Camada:** Aplicativo (componente). **Arquivo:** [components/auth/BiometricGate.tsx](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/components/auth/BiometricGate.tsx#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `attemptedUnlock` | `React.RefObject<boolean>` | Indicação de tentativa automática de desbloqueio já iniciada. |
| `unlockedSession` | `React.RefObject<string \| null>` | Sessão (token e papel) desbloqueada por último; enquanto for a sessão atual, as telas continuam montadas sob o bloqueio. |
| `wasLocked` | `React.RefObject<boolean>` | Indica se o aplicativo estava bloqueado na renderização anterior, para perceber o desbloqueio. |
| `screensKey` | `React.RefObject<number>` | Chave das telas do aplicativo; muda quando a sessão desbloqueada é outra, para as telas abrirem do começo. |

## Métodos ou funções declarados

### `BiometricGate`
Mostra a tela "SpotMeet bloqueado" numa janela por cima do aplicativo, sem desmontar as telas abertas depois do primeiro desbloqueio da sessão (descartadas só se a sessão muda durante o bloqueio); pede a digital ao aparecer, oferece os botões "Desbloquear" e "Usar a senha do aparelho", o link "Sair desta conta" com confirmação e o pedido "Deseja habilitar a biometria?"; o voltar do Android na tela de bloqueio fecha o aplicativo. Visibilidade: público.

#### Entrada
- `{ children }: { children: React.ReactNode }` (conteúdo do aplicativo cuja exibição depende do bloqueio biométrico)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `signOut`
Encerra a sessão no aplicativo. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

## Referências chamáveis e callbacks JSX

São funções recebidas, aliases ou funções anônimas identificadas pela propriedade JSX. Não são novos métodos de uma classe nem implementações próprias de APIs externas. O tipo explicita as entradas e a saída.

| Nome usado | Vínculo no código | Tipo da função |
|---|---|---|
| `onPress` | `FormButton.onPress` | `() => Promise<void>` |
| `onPress` | `TouchableOpacity.onPress` | `() => Promise<void>` |
| `onPress` | `TouchableOpacity.onPress` | `() => void` |
| `onRequestClose` | `Modal.onRequestClose` | `() => void` |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
