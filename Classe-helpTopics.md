Texto do manual: os 32 tópicos (HELP_TOPICS), os nomes e as descrições das seis partes, os cinco perfis e Problemas e soluções (PROFILE_LABELS e PROFILE_HINTS), os papéis de quem lê (HelpAccess, helpAccessFrom), o filtro por papel (canSeeTopic, visibleTopics e relatedTopics) e a busca por início de palavra, sem acentos (searchTopics); a mesma fonte gera o Doc/06.

**Camada:** Aplicativo (utilitário). **Arquivo:** [utils/helpTopics.ts](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/utils/helpTopics.ts#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `HELP_PROFILES` | `HelpProfile[]` | Ordem das partes na Ajuda e no PDF do manual: Primeiros Passos, Membro, Presidente da comissão, Líderes da organização, Administrador do sistema e Problemas e soluções. |
| `PROFILE_LABELS` | `Record<HelpProfile, string>` | Nomes das partes do manual de utilização: os perfis e Problemas e soluções. |
| `PROFILE_HINTS` | `Record<HelpProfile, string>` | Explicações de quem lê cada parte do manual. |
| `HELP_TOPICS` | `HelpTopic[]` | Conteúdo dos tópicos da Ajuda, com passos, avisos e referências relacionadas. |
| `BASIC_ACCESS` | `HelpAccess` | Papéis usados sem conexão: só Primeiros Passos, Membro e Problemas e soluções aparecem. |
| `ADMIN_ACCESS` | `HelpAccess` | Papéis da Ajuda do administrador: só os tópicos do administrador aparecem. |

## Métodos ou funções declarados

### `helpAccessFrom`
Calcula os papéis de quem lê a Ajuda a partir das respostas de GET /organizations/mine (myRole de cada organização) e GET /committees/presided. Visibilidade: público.

#### Entrada
- `organizations: unknown` (resposta de GET /organizations/mine, com o papel da conta (myRole) em cada organização)
- `presided: unknown` (resposta de GET /committees/presided, com as comissões presididas pela conta)

#### Retorno
- `HelpAccess`: Papéis de quem lê: admin sempre false; president quando a conta preside alguma comissão; leader para dono, vice-líder ou subdono; ownerOrVice para dono ou vice-líder.

### `canSeeTopic`
Diz se o tópico aparece para quem lê: o administrador vê só os tópicos do administrador; os demais veem Primeiros Passos, Membro e Problemas e soluções; o presidente, também os da presidência; os líderes, também os de líder, e os marcados ownerOrViceOnly só aparecem para dono e vice-líder. Visibilidade: público.

#### Entrada
- `topic: HelpTopic` (tópico da Ajuda a conferir ou cujo "Veja também" é montado)
- `access: HelpAccess` (papéis de quem lê a Ajuda, que decidem os tópicos visíveis)

#### Retorno
- `boolean`: True quando o tópico aparece para quem lê, pelas regras de perfil; false caso contrário.

### `visibleTopics`
Filtra os 32 tópicos da Ajuda pelos papéis de quem lê, mantendo a ordem do manual. Visibilidade: público.

#### Entrada
- `access: HelpAccess` (papéis de quem lê a Ajuda, que decidem os tópicos visíveis)

#### Retorno
- `HelpTopic[]`: Tópicos que quem lê pode ver, na ordem de HELP_TOPICS.

### `relatedTopics`
Monta o "Veja também" do tópico só com os tópicos relacionados que quem lê pode ver. Visibilidade: público.

#### Entrada
- `topic: HelpTopic` (tópico da Ajuda a conferir ou cujo "Veja também" é montado)
- `access: HelpAccess` (papéis de quem lê a Ajuda, que decidem os tópicos visíveis)

#### Retorno
- `HelpTopic[]`: Tópicos relacionados ao tópico aberto que quem lê pode ver, na ordem de related; os que não pode ver ficam de fora.

### `fold`
Normaliza o texto da Ajuda para busca sem diferenciar acentos e maiúsculas. Visibilidade: módulo.

#### Entrada
- `text: string` (trecho do manual ou consulta digitada a preparar para busca)

#### Retorno
- `string`: Texto preparado para busca, sem acentos nem distinção de maiúsculas e minúsculas.

### `searchTopics`
Pesquisa título, resumo, passos e destaque dos tópicos do manual. Visibilidade: público.

#### Entrada
- `query: string` (texto usado na pesquisa)
- `access: HelpAccess` (papéis de quem lê a Ajuda, que decidem os tópicos visíveis)

#### Retorno
- `HelpTopic[]`: Tópicos do manual que atendem à consulta de busca na ordem definida pela fonte da ajuda.

## Tipo TypeScript `HelpProfile`

`HelpProfile = 'all' | 'member' | 'president' | 'owner' | 'admin' | 'problems'`

## Tipo TypeScript `HelpTopic`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `id` | `string` | Sim | Identificador do tópico da Ajuda. |
| `profile` | `HelpProfile` | Sim | Perfil de público do manual. |
| `title` | `string` | Sim | Título do tópico da Ajuda. |
| `summary` | `string` | Sim | Resumo apresentado ao leitor. |
| `steps` | `string[]` | Sim | Passos de utilização apresentados no tópico. |
| `note` | `{ title: string; text: string }` | Não | Aviso complementar do tópico. |
| `related` | `string[]` | Sim | Identificadores dos tópicos relacionados. |
| `ownerOrViceOnly` | `boolean` | Não | Tópico de líder que só aparece para dono e vice-líder, como aprovar pedidos de acesso. |

## Tipo TypeScript `HelpAccess`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `admin` | `boolean` | Sim | Quem lê é o administrador do sistema: vê só a parte do administrador, sem Primeiros Passos nem Problemas e soluções. |
| `president` | `boolean` | Sim | Quem lê preside ao menos uma comissão. |
| `leader` | `boolean` | Sim | Quem lê é dono, vice-líder ou subdono de ao menos uma organização. |
| `ownerOrVice` | `boolean` | Sim | Quem lê é dono ou vice-líder de ao menos uma organização; só eles aprovam pedidos de acesso. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
