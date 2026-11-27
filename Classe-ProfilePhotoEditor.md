Exibe a foto ou o avatar e as ações Galeria, Câmera, Salvar foto, Cancelar foto e Remover foto na página Perfil; a foto tem 120 pixels e diminui ao rolar a página.

**Camada:** Aplicativo (componente). **Arquivo:** [components/profile/ProfilePhotoEditor.tsx](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/components/profile/ProfilePhotoEditor.tsx#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `mounted` | `React.RefObject<boolean>` | Indicação de componente ainda montado. |
| `confirmation` | `React.RefObject<boolean>` | Dados da confirmação solicitada. |
| `failedImage` | `string \| null` | Indicação de erro ao carregar a prévia da foto. |

## Métodos ou funções declarados

### `ProfilePhotoEditor`
Exibe a foto ou o avatar e as ações Galeria, Câmera, Salvar foto, Cancelar foto e Remover foto na página Perfil; a foto tem 120 pixels e diminui ao rolar a página. Visibilidade: público.

#### Entrada
- `{ name, disabled, scrollY }: { name: string; disabled: boolean; scrollY?: Animated.Value }` (nome para o avatar, bloqueio da edição e posição de rolagem opcional da tela)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `current`
Confere se a ação ainda pertence à sessão e à edição atuais. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: True quando a ação ainda pertence à sessão e à edição atuais; false caso contrário.

### `button`
Renderiza uma ação de selecionar, substituir ou remover a foto. Visibilidade: privado.

#### Entrada
- `label: string` (rótulo visível)
- `icon: IoniconsIconName` (nome do ícone)
- `action: () => unknown` (ação solicitada ou registrada na auditoria)
- `destructive?: boolean` (indicação de ação que remove dados ou vínculos)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `remove`
Confirma e solicita a remoção da foto do perfil. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

## Referências chamáveis e callbacks JSX

São funções recebidas, aliases ou funções anônimas identificadas pela propriedade JSX. Não são novos métodos de uma classe nem implementações próprias de APIs externas. O tipo explicita as entradas e a saída.

| Nome usado | Vínculo no código | Tipo da função |
|---|---|---|
| `getSession` | `getSession` | `() => SessionSnapshot` |
| `onPress` | `TouchableOpacity.onPress` | `() => unknown` |
| `onError` | `Image.onError` | `() => void` |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
