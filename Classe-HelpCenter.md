Página "Ajuda" de Ajustes e janela "Ajuda" do administrador: campo de busca, cartões dos perfis que a pessoa vê com os seus tópicos, aviso de carregando e de sem conexão, resultados da busca e página do tópico com passo a passo, destaque e "Veja também"; só texto, sem imagens.

**Camada:** Aplicativo (componente). **Arquivo:** [components/settings/HelpCenter.tsx](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/components/settings/HelpCenter.tsx#L1).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

### `HelpCenter`
Página "Ajuda" de Ajustes e janela "Ajuda" do administrador: campo de busca, cartões dos perfis que a pessoa vê com os seus tópicos, aviso de carregando e de sem conexão, resultados da busca e página do tópico com passo a passo, destaque e "Veja também"; só texto, sem imagens. Visibilidade: público.

#### Entrada
- `{ access, offline, onRetry, topicId, onOpenTopic, query, onQuery: setQuery, openProfile, onOpenProfile: setOpenProfile }: Props` (dados e callbacks de entrada de `HelpCenter`, detalhados na ficha do tipo Props desta unidade)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `topicRow`
Renderiza um resultado ou entrada de tópico e sua ação de abertura. Visibilidade: privado.

#### Entrada
- `topic: HelpTopic` (tópico do manual)
- `showProfile?: boolean` (indicação de mostrar o perfil junto ao resultado da pesquisa)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

## Referências chamáveis e callbacks JSX

São funções recebidas, aliases ou funções anônimas identificadas pela propriedade JSX. Não são novos métodos de uma classe nem implementações próprias de APIs externas. O tipo explicita as entradas e a saída.

| Nome usado | Vínculo no código | Tipo da função |
|---|---|---|
| `onPress` | `TouchableOpacity.onPress` | `() => void` |
| `onPress` | `FormButton.onPress` | `() => void` |
| `onChangeText` | `TextInput.onChangeText` | `(query: string) => void` |

## Tipo TypeScript `Props`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `access` | `HelpAccess \| null` | Sim | Papéis de quem lê, que decidem os perfis e os tópicos mostrados; null enquanto os papéis são lidos. |
| `offline` | `boolean` | Não | Indica que os papéis não puderam ser lidos; a Ajuda mostra o aviso de sem conexão e só Primeiros Passos, Membro e Problemas e soluções. |
| `onRetry` | `() => void` | Não | Lê de novo os papéis de quem lê; é o botão "Tentar Novamente" do aviso de sem conexão. |
| `topicId` | `string \| null` | Sim | Identificador do tópico aberto; null mostra a lista. |
| `onOpenTopic` | `(topicId: string \| null) => void` | Sim | Abre o tópico de ajuda escolhido. |
| `query` | `string` | Sim | Texto digitado na busca da Ajuda. |
| `onQuery` | `(query: string) => void` | Sim | Atualiza o texto de pesquisa da Ajuda. |
| `openProfile` | `HelpProfile \| null` | Sim | Perfil com os tópicos expandidos na lista; null quando todos estão fechados. |
| `onOpenProfile` | `(profile: HelpProfile \| null) => void` | Sim | Expande ou recolhe o perfil da Ajuda. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
