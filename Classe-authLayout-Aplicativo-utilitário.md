Cálculos das telas de acesso: altura da marca e modo compacto conforme a altura útil da tela e o tamanho da fonte, e quando a tela precisa rolar.

**Camada:** Aplicativo (utilitário). **Arquivo:** [utils/authLayout.ts](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/utils/authLayout.ts#L1).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

### `getAuthLayoutMetrics`
Calcula dimensões e espaçamentos do formulário de acesso conforme a tela e a escala de fonte. Visibilidade: público.

#### Entrada
- `height: number` (altura disponível)
- `top: number` (distância superior)
- `bottom: number` (distância inferior)
- `fontScale?: number` (escala de fonte configurada no aparelho)

#### Retorno
- `{ compact: boolean; dense: boolean; brandHeight: number; }`: Indicadores compact/dense e altura brandHeight calculados para adaptar o formulário à área disponível.

### `shouldScrollAuth`
Decide se o formulário de acesso precisa rolar conforme teclado, conteúdo e altura disponível. Visibilidade: público.

#### Entrada
- `mode: 'login' | 'flow'` (modo selecionado no fluxo)
- `keyboardVisible: boolean` (indicação de teclado aberto)
- `contentHeight: number` (altura total do conteúdo)
- `viewportHeight: number` (altura visível da área rolável)

#### Retorno
- `boolean`: True fora do modo login, com teclado visível ou quando o conteúdo excede a área disponível em mais de dois pixels.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
