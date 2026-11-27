ThemeProvider: tema atual, cores, setTheme (prévia local) e loadThemeFromProfile.

**Camada:** Aplicativo (contexto). **Arquivo:** [context/ThemeContext.tsx](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/context/ThemeContext.tsx#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `darkTheme` | `ThemeColors` | Paleta do tema escuro. |
| `lightTheme` | `ThemeColors` | Paleta do tema claro. |
| `theme` | `ThemeType` | Tema usado na renderização. |
| `themeRevision` | `React.RefObject<number>` | Versão que invalida respostas antigas de gravação do tema. |

## Métodos ou funções declarados

### `ThemeProvider`
Mantém o tema atual e fornece paleta e ações de prévia e persistência às telas. Visibilidade: público.

#### Entrada
- `{ children }: { children: React.ReactNode }` (componentes filhos que receberão tema, paleta e ações de alteração da aparência)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `loadThemeFromProfile`
Consulta o tema salvo no perfil e o aplica à sessão ainda atual. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `setTheme`
Aplica o tema escolhido e o grava no servidor quando a operação solicita persistência. Visibilidade: privado.

#### Entrada
- `newTheme: ThemeType` (novo tema solicitado)
- `persistToBackend?: boolean` (indicação de que a mudança de tema deve ser enviada ao servidor)

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `useTheme`
Obtém a paleta e as ações do tema fornecidas pelo provedor. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `ThemeContextType`: Tema e paleta atuais, preferência e ações de alteração disponibilizados pelo ThemeProvider.

## Referências chamáveis e callbacks JSX

São funções recebidas, aliases ou funções anônimas identificadas pela propriedade JSX. Não são novos métodos de uma classe nem implementações próprias de APIs externas. O tipo explicita as entradas e a saída.

| Nome usado | Vínculo no código | Tipo da função |
|---|---|---|
| `ThemeContext` | `ThemeContext` | `React.Context<ThemeContextType \| null>` |
| `getSession` | `getSession` | `() => SessionSnapshot` |

## Tipo TypeScript `PreferredTheme`

`PreferredTheme = 'LIGHT' | 'DARK' | 'SYSTEM'`

## Tipo TypeScript `ThemeType`

`ThemeType = 'LIGHT' | 'DARK'`

## Tipo TypeScript `ThemeColors`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `background` | `string` | Sim | Cor de fundo. |
| `card` | `string` | Sim | Cor de fundo dos cartões. |
| `text` | `string` | Sim | Cor do texto principal no tema atual. |
| `subtext` | `string` | Sim | Texto complementar. |
| `inputBg` | `string` | Sim | Cor de fundo dos campos. |
| `border` | `string` | Sim | Cor das bordas. |
| `primary` | `string` | Sim | Cor principal das ações. |
| `tabBarBg` | `string` | Sim | Cor de fundo da barra de abas. |
| `tabBarBorder` | `string` | Sim | Cor da borda da barra de abas. |
| `tabBarActive` | `string` | Sim | Cor da aba selecionada. |
| `tabBarInactive` | `string` | Sim | Cor das abas não selecionadas. |
| `itemBg` | `string` | Sim | Cor de fundo de itens internos. |
| `success` | `string` | Sim | Cor usada para indicar sucesso no tema atual. |
| `warning` | `string` | Sim | Cor de alerta. |
| `danger` | `string` | Sim | Indicação de apresentação de alerta grave. |
| `isDark` | `boolean` | Sim | Indicação de tema escuro. |

## Tipo TypeScript `ThemeContextType`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `theme` | `ThemeType` | Sim | Tema usado na renderização. |
| `colors` | `ThemeColors` | Sim | Paleta de cores do tema. |
| `setTheme` | `(newTheme: ThemeType, persistToBackend?: boolean) => Promise<void>` | Sim | Função disponibilizada: Aplica o tema escolhido e o grava no servidor quando a operação solicita persistência. |
| `loadThemeFromProfile` | `() => Promise<void>` | Sim | Função disponibilizada: Consulta o tema salvo no perfil e o aplica à sessão ainda atual. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
