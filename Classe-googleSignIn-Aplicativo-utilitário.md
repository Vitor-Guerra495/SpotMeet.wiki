Consulta a disponibilidade do Google e faz o login nativo do Android antes de solicitar a sessão ao servidor.

**Camada:** Aplicativo (utilitário). **Arquivo:** [utils/googleSignIn.ts](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/utils/googleSignIn.ts#L1).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

### `loadGoogleModule`
Carrega o módulo nativo de login Google quando ele está disponível na compilação. Visibilidade: módulo.

#### Entrada
Nenhuma.

#### Retorno
- `GoogleModule | null`: Módulo nativo de login Google disponível na compilação, ou null quando ele não está instalado/disponível.

### `readServerStatus`
Consulta se o servidor habilitou o login com Google. Visibilidade: módulo.

#### Entrada
- `apiBase: string` (endereço base da API)

#### Retorno
- `Promise<{ enabled: boolean; clientId: string }>`: Indicador enabled e clientId devolvidos pela API para configurar o login Google.

### `signInWithGoogle`
Obtém a identidade pelo módulo nativo do Google e solicita a sessão à API. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<GoogleSignInResult>`: Resultado do fluxo nativo e da autenticação na API, conforme as variantes de GoogleSignInResult documentadas nesta unidade.

## Tipo TypeScript `GoogleSignInResult`

`GoogleSignInResult = | { status: 'success'; session: AuthSession } | { status: 'cancelled' } | { status: 'unavailable'; message: string } | { status: 'error'; message: string }`

## Tipo TypeScript `GoogleModule`

`GoogleModule = typeof import('@react-native-google-signin/google-signin')`

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
