Módulo nativo que configura o cliente Google, confere Play Services e obtém a identidade escolhida no Android.

**Camada:** Biblioteca. **Arquivo:** `biblioteca @react-native-google-signin/google-signin`.

Classe ou interface de biblioteca externa. Não é implementada pelo SpotMeet e não possui atributos internos mantidos pelo projeto.

São documentadas abaixo somente as operações utilizadas nos fluxos. Quando a ficha não enumera uma operação, a assinatura deve ser consultada na API da biblioteca, não atribuída a uma classe do projeto.

### `configure`
Configura o cliente Google e as opções do login nativo Android. Visibilidade: público.

#### Entrada
- `options?: ConfigureParams` (identificador de cliente Web e demais opções de configuração do login Google nativo)

#### Retorno
- `void`: sem valor de retorno.

### `hasPlayServices`
Verifica a disponibilidade do Google Play Services usado pelo login nativo no Android. Visibilidade: público.

#### Entrada
- `options?: HasPlayServicesParams` (opções da verificação de Google Play Services, incluindo a apresentação do aviso de atualização)

#### Retorno
- `Promise<boolean>`: Indicador de disponibilidade devolvido pela verificação nativa de Google Play Services.

### `signIn`
Abre a escolha da conta Google e retorna sua identidade ao aplicativo. Visibilidade: público.

#### Entrada
- `options?: SignInParams` (opções do início da escolha/autenticação da conta Google aceitas pelo módulo nativo)

#### Retorno
- `Promise<SignInResponse>`: Resposta do login nativo; o aplicativo confere a variante de sucesso antes de ler a identidade e o idToken.

### `signOut`
Limpa a conta Google anterior no módulo nativo; não encerra a sessão SpotMeet no AuthContext. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<null>`: Promessa concluída com null após a operação de saída do módulo nativo.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
