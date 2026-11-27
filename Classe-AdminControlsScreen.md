Aba "Controles": reinício de subsistema, reset total, troca da senha administrativa (RF14) e saída da sessão administrativa.

**Camada:** Aplicativo (tela). **Arquivo:** [screens/admin/AdminControlsScreen.tsx](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/screens/admin/AdminControlsScreen.tsx#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `subsystem` | `Subsystem \| null` | Subsistema administrativo selecionado. |
| `modal` | `ModalMode` | Janela modal aberta. |
| `showPasswords` | `boolean` | Indicação de exibição do texto das senhas. |

## Métodos ou funções declarados

### `AdminControlsScreen`
Aba "Controles": reinício de subsistema, reset total, troca da senha administrativa (RF14) e saída da sessão administrativa. Visibilidade: público.

#### Entrada
- `{ navigation }: Props` (dados e callbacks de entrada de `AdminControlsScreen`, detalhados na ficha do tipo Props desta unidade)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `clearForms`
Limpa os campos e erros dos controles administrativos. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `open`
Abre a folha da ação administrativa selecionada. Visibilidade: privado.

#### Entrada
- `mode: ModalMode` (modo selecionado no fluxo)

#### Retorno
- `void`: sem valor de retorno.

### `close`
Fecha a folha administrativa e limpa seus campos. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `endSession`
Encerra a sessão depois da ação que exige nova autenticação. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<number | undefined>`: Geração da sessão após encerrar o acesso e limpar o armazenamento; undefined quando a operação administrativa já perdeu o contexto atual.

### `submit`
Valida e envia a ação administrativa escolhida, incluindo senha e justificativa quando exigidas. Visibilidade: privado.

#### Entrada
- `action: () => Promise<void>` (ação solicitada ou registrada na auditoria)

#### Retorno
- `Promise<void> | undefined`: Sem valor de resultado; a função realiza a ação descrita quando suas condições de execução estão atendidas.

### `passwordField`
Renderiza o campo de senha com controle de visibilidade. Visibilidade: privado.

#### Entrada
- `field: keyof PasswordFields` (campo do formulário)
- `label: string` (rótulo visível)
- `placeholder: string` (texto de orientação do campo vazio)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `logout`
Confirma e executa a saída da conta administradora. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `reasonField`
Renderiza o campo de justificativa da ação administrativa. Visibilidade: privado.

#### Entrada
- `form: typeof restartForm` (estado e métodos do formulário)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `createStyles`
Monta os estilos da tela conforme a paleta de cores recebida. Visibilidade: módulo.

#### Entrada
- `colors: ThemeColors` (paleta de cores do tema)

#### Retorno
- `ReturnType<typeof createStyles>`: Objeto de estilos dos elementos visuais desta unidade, calculados com as cores e medidas recebidas ou com o tema atual.

## Referências chamáveis e callbacks JSX

São funções recebidas, aliases ou funções anônimas identificadas pela propriedade JSX. Não são novos métodos de uma classe nem implementações próprias de APIs externas. O tipo explicita as entradas e a saída.

| Nome usado | Vínculo no código | Tipo da função |
|---|---|---|
| `signOut` | `signOut` | `() => Promise<void>` |
| `getSession` | `getSession` | `() => SessionSnapshot` |
| `restart` | `restart` | `(e?: React.BaseSyntheticEvent) => Promise<void \| undefined>` |
| `reset` | `reset` | `(e?: React.BaseSyntheticEvent) => Promise<void \| undefined>` |
| `changePassword` | `changePassword` | `(e?: React.BaseSyntheticEvent) => Promise<void \| undefined>` |
| `onToggleVisibility` | `PasswordInput.onToggleVisibility` | `() => void` |
| `onBlur` | `PasswordInput.onBlur` | `Noop` |
| `onChangeText` | `PasswordInput.onChangeText` | `(value: string) => void` |
| `onBlur` | `FormField.onBlur` | `Noop` |
| `onChangeText` | `FormField.onChangeText` | `(value: string) => void` |
| `onPress` | `TouchableOpacity.onPress` | `() => void` |
| `onPress` | `AdminAction.onPress` | `() => void` |
| `onClose` | `AdminSheet.onClose` | `() => void` |
| `onPress` | `FormButton.onPress` | `() => Promise<void> \| undefined` |

## Tipo TypeScript `Subsystem`

`Subsystem = 'DATABASE' | 'RESOURCES'`

## Tipo TypeScript `ModalMode`

`ModalMode = 'restart' | 'reset' | 'password' | null`

## Tipo TypeScript `ControlFields`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `confirmation` | `string` | Sim | Dados da confirmação solicitada. |
| `reason` | `string` | Sim | Justificativa da decisão. |

## Tipo TypeScript `PasswordFields`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `currentPassword` | `string` | Sim | Senha atual usada para confirmar a alteração. |
| `newPassword` | `string` | Sim | Nova senha escolhida. |
| `confirmPassword` | `string` | Sim | Repetição da nova senha para conferência. |

## Tipo TypeScript `Props`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `navigation` | `{ reset: (state: { index: number; routes: { name: string; params: { mode: string } }[] }) => void }` | Sim | Operações de navegação entre telas. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
