Componente raiz: resolve o endereço do servidor antes de montar a navegação, escolhe as abas do administrador (Aprovações, Organizações, Monitoramento e Controles) ou do usuário comum e exibe a tela de login.

**Camada:** Aplicativo (componente). **Arquivo:** [App.tsx](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/App.tsx#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `ready` | `boolean` | Indicação de inicialização concluída. |
| `statusText` | `string` | Descrição da situação exibida ao usuário. |

## Métodos ou funções declarados

### `AdminTabs`
Monta as abas Aprovações, Organizações, Monitoramento e Controles para o administrador. Visibilidade: módulo.

#### Entrada
Nenhuma.

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `UserTabs`
Monta as abas Reuniões, Organização e Ajustes para o usuário comum. Visibilidade: módulo.

#### Entrada
Nenhuma.

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `AppTabs`
Seleciona a navegação por abas adequada ao perfil autenticado. Visibilidade: módulo.

#### Entrada
Nenhuma.

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `MeetingLinkHandler`
Escuta pedidos de abertura de reunião e navega quando a sessão e a navegação estão prontas. Visibilidade: módulo.

#### Entrada
Nenhuma.

#### Retorno
- `null`: Null: o componente instala o tratamento de links, sem produzir conteúdo visual próprio.

### `AppNavigation`
Seleciona o fluxo de autenticação ou a navegação protegida conforme a sessão. Visibilidade: módulo.

#### Entrada
Nenhuma.

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `App`
Componente raiz: resolve o endereço do servidor antes de montar a navegação, escolhe as abas do administrador (Aprovações, Organizações, Monitoramento e Controles) ou do usuário comum e exibe a tela de login. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
