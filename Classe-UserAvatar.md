Bolinha de pessoa nas listas e no cartão do menu de Ajustes: mostra as iniciais (initials) e, quando a pessoa tem foto, a imagem lida de /api/users/{userId}/photo, guardada por 1 minuto (forgetUserPhoto descarta a cópia).

**Camada:** Aplicativo (componente). **Arquivo:** [components/profile/UserAvatar.tsx](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/components/profile/UserAvatar.tsx#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `image` | `string \| null` | Imagem carregada para o avatar. |
| `failed` | `boolean` | Indicação de falha na operação ou no carregamento da imagem. |

## Métodos ou funções declarados

### `loadPhoto`
Consulta e valida a foto de perfil para exibir no avatar. Visibilidade: módulo.

#### Entrada
- `token: string` (token JWT da sessão SpotMeet)
- `userId: number` (identificador da conta de usuário)

#### Retorno
- `Promise<string | null>`: JPEG em Base64 validado para a conta, reutilizando o cache recente; null quando não há imagem ou a consulta falha.

### `initials`
Obtém as iniciais do nome usadas quando não há foto de perfil. Visibilidade: público.

#### Entrada
- `name: string` (Nome de exibição)

#### Retorno
- `string`: Até duas iniciais maiúsculas, do primeiro nome e do próximo nome que não seja conector como de ou da.

### `forgetUserPhoto`
Descarta a imagem em cache da conta informada. Visibilidade: público.

#### Entrada
- `userId: number` (identificador da conta de usuário)

#### Retorno
- `void`: sem valor de retorno.

### `UserAvatar`
Bolinha de pessoa nas listas e no cartão do menu de Ajustes: mostra as iniciais (initials) e, quando a pessoa tem foto, a imagem lida de /api/users/{userId}/photo, guardada por 1 minuto (forgetUserPhoto descarta a cópia). Visibilidade: público.

#### Entrada
- `{ userId, name, style, textStyle }: UserAvatarProps` (identificação e nome da conta, foto/versão quando fornecidas e dimensões do avatar)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

## Referências chamáveis e callbacks JSX

São funções recebidas, aliases ou funções anônimas identificadas pela propriedade JSX. Não são novos métodos de uma classe nem implementações próprias de APIs externas. O tipo explicita as entradas e a saída.

| Nome usado | Vínculo no código | Tipo da função |
|---|---|---|
| `onError` | `Image.onError` | `() => void` |

## Tipo TypeScript `UserAvatarProps`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `userId` | `number \| null` | Não | Identificador da conta de usuário. |
| `name` | `string` | Sim | Nome de exibição. |
| `style` | `StyleProp<ViewStyle>` | Sim | Estilos adicionais de apresentação. |
| `textStyle` | `StyleProp<TextStyle>` | Sim | Estilos adicionais do texto. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
