ProfilePhotoProvider: estado da foto e operações refresh, select, save, remove e discard contra /api/users/me/photo.

**Camada:** Aplicativo (contexto). **Arquivo:** [context/ProfilePhotoContext.tsx](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/context/ProfilePhotoContext.tsx#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `state` | `PhotoState` | Estado corrente do fluxo. |
| `stateRef` | `React.RefObject<PhotoState>` | Referência persistente entre renderizações para estado corrente do fluxo. |
| `authRef` | `React.RefObject<AuthContextType>` | Referência ao contexto de sessão do aplicativo, usada para conferir token e versão durante operações com a foto. |
| `bioRef` | `React.RefObject<BiometricContextType>` | Referência ao contexto de bloqueio biométrico, usada para conferir prontidão e liberar temporariamente câmera ou galeria. |
| `mounted` | `React.RefObject<boolean>` | Indicação de componente ainda montado. |
| `visible` | `React.RefObject<boolean>` | Indicação de conteúdo visível. |
| `pending` | `React.RefObject<Operation \| null>` | Operação de carregar, selecionar, salvar ou remover foto atualmente em andamento, vinculada ao contexto capturado. |
| `request` | `React.RefObject<AbortController \| null>` | Requisição recebida ou em andamento. |
| `nativeBusy` | `React.RefObject<boolean>` | Indicação de autenticação nativa em andamento. |
| `refreshQueued` | `React.RefObject<boolean>` | Indicação de atualização da foto aguardando outra operação terminar. |

## Métodos ou funções declarados

### `saveErrorMessage`
Traduz falhas de tamanho, conteúdo e conexão em mensagens de edição da foto. Visibilidade: módulo.

#### Entrada
- `error: unknown` (mensagem ou objeto da falha)

#### Retorno
- `"A foto passou do limite de 1 MB. Escolha outra imagem." | "O servidor não aceitou esta imagem. Escolha outra foto." | "Não foi possível salvar a foto. Verifique a conexão e tente novamente."`: Mensagem em português específica para excesso de tamanho, imagem inválida ou falha genérica ao salvar a foto.

### `ProfilePhotoProvider`
Mantém foto salva, rascunho e operações em andamento vinculados à sessão atual. Visibilidade: público.

#### Entrada
- `{ children }: { children: React.ReactNode }` (componentes filhos que compartilharão estado e operações da foto de perfil)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `scope`
Obtém token, versão, conta, perfil e servidor que identificam a operação de foto. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Scope | null`: Identificação do contexto capturado para a operação assíncrona; os campos estão na ficha do tipo; a ausência representa recurso não encontrado ou operação sem resultado.

### `same`
Confere se o contexto recebido ainda corresponde à conta, token, versão, papel e servidor atuais. Visibilidade: privado.

#### Entrada
- `expected: Scope | null` (valor esperado na conferência)

#### Retorno
- `boolean`: True quando o contexto recebido ainda corresponde à conta, token, versão, papel e servidor atuais; false caso contrário.

### `unlocked`
Indica se o aplicativo está visível e a proteção biométrica permite consultar ou alterar a foto. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: True quando o aplicativo está visível e a proteção biométrica permite consultar ou alterar a foto; false caso contrário.

### `current`
Confere se a operação continua ativa no mesmo contexto, incluindo a exceção de tela nativa quando solicitada. Visibilidade: privado.

#### Entrada
- `operation: Operation` (operação a executar)
- `native?: boolean` (indicação de operação que usa a interface nativa do aparelho)

#### Retorno
- `boolean`: True quando a operação ainda é a pendente, o componente está montado, o contexto coincide e a exigência de desbloqueio está atendida.

### `publish`
Mescla o estado da foto e atualiza a interface enquanto o provedor estiver montado. Visibilidade: privado.

#### Entrada
- `partial: Partial<PhotoState>` (campos presentes em uma atualização parcial)

#### Retorno
- `void`: sem valor de retorno.

### `cancelRequest`
Cancela a requisição HTTP da foto e libera seu controle. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `begin`
Reserva uma operação de foto, recusando sessão inválida, bloqueio ou outra operação em andamento. Visibilidade: privado.

#### Entrada
- `kind: Operation['kind']` (categoria da operação)

#### Retorno
- `{ scope: Scope; kind: "remove" | "save" | "load" | "select"; } | null`: Operação reservada com contexto e tipo, ou null quando falta sessão/desbloqueio, o componente saiu ou outra operação impede o início.

### `finish`
Libera a operação atual e executa uma atualização que tenha ficado pendente. Visibilidade: privado.

#### Entrada
- `operation: Operation` (operação a executar)

#### Retorno
- `void`: sem valor de retorno.

### `call`
Executa GET, PUT ou DELETE da foto com prazo máximo, valida o resultado e ignora respostas de contexto antigo. Visibilidade: privado.

#### Entrada
- `operation: Operation` (operação a executar)
- `method: 'GET' | 'PUT' | 'DELETE'` (método HTTP)
- `body?: FormData` (corpo enviado na requisição)

#### Retorno
- `Promise<ProfilePhotoData | null>`: Foto validada para o usuário da operação; na remoção, foto e versão null. Retorna null se a operação ficou desatualizada e lança erro para falhas HTTP ou resposta inválida.

### `refresh`
Consulta a foto atual ou agenda a consulta para depois da operação em andamento. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `select`
Abre câmera ou galeria sob a exceção biométrica e mantém a imagem escolhida como rascunho local. Visibilidade: privado.

#### Entrada
- `source: PhotoSource` (origem da imagem ou dos dados recebidos)

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `save`
Envia o JPEG do rascunho, confirma a nova versão e libera o arquivo temporário após o sucesso. Visibilidade: privado.

#### Entrada
- `options?: { quiet?: boolean }` (quiet=true suprime o aviso de sucesso quando a foto é salva junto com os dados do perfil)

#### Retorno
- `Promise<boolean>`: True quando a nova foto foi confirmada e publicada no mesmo contexto; false se não há rascunho, a operação é bloqueada, falha ou fica desatualizada.

### `remove`
Remove a foto pelo servidor, limpa o cache do avatar e atualiza o estado local. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `discard`
Libera o arquivo temporário e descarta somente o rascunho ainda não gravado. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `clear`
Cancela a operação, libera o rascunho e limpa a foto ao mudar o contexto da sessão. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `useProfilePhoto`
Obtém a foto atual, o rascunho e as ações do provedor de fotos. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `ProfilePhotoContextType`: Estado da foto e do rascunho, erro, carregamento e ações de consultar, selecionar, salvar, remover e descartar.

## Referências chamáveis e callbacks JSX

São funções recebidas, aliases ou funções anônimas identificadas pela propriedade JSX. Não são novos métodos de uma classe nem implementações próprias de APIs externas. O tipo explicita as entradas e a saída.

| Nome usado | Vínculo no código | Tipo da função |
|---|---|---|
| `Context` | `Context` | `React.Context<ProfilePhotoContextType \| null>` |
| `endExternalScreen` | `endExternalScreen` | `() => void` |
| `unsubscribe` | `unsubscribe` | `() => void` |

## Tipo TypeScript `Scope`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `token` | `string` | Sim | Token JWT da sessão SpotMeet. |
| `version` | `number` | Sim | Geração da sessão à qual pertence a operação de foto. |
| `userId` | `number` | Sim | Identificador da conta de usuário. |
| `role` | `string \| null` | Sim | Papel da conta ou do vínculo. |
| `api` | `string` | Sim | Informações ou endereço da API. |

## Tipo TypeScript `Operation`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `scope` | `Scope` | Sim | Identificação da sessão e do recurso aos quais pertence a operação. |
| `kind` | `'load' \| 'select' \| 'save' \| 'remove'` | Sim | Categoria da operação. |

## Tipo TypeScript `PhotoState`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `scope` | `Scope \| null` | Sim | Identificação da sessão e do recurso aos quais pertence a operação. |
| `photo` | `ProfilePhotoData \| null` | Sim | Foto de perfil. |
| `draft` | `DraftPhoto \| null` | Sim | Foto ou formulário ainda não confirmado. |
| `busy` | `Operation['kind'] \| null` | Sim | Indicação de operação em andamento. |
| `error` | `string` | Sim | Mensagem ou objeto da falha. |
| `loaded` | `boolean` | Sim | Indicação de dados já carregados. |

## Tipo TypeScript `ProfilePhotoContextType`

Herda as propriedades de `Omit<PhotoState, 'scope'>`. As propriedades herdadas da biblioteca não são redefinidas aqui.

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `refresh` | `() => Promise<void>` | Sim | Função disponibilizada: Consulta a foto atual ou agenda a consulta para depois da operação em andamento. |
| `select` | `(source: PhotoSource) => Promise<void>` | Sim | Função disponibilizada: Abre câmera ou galeria sob a exceção biométrica e mantém a imagem escolhida como rascunho local. |
| `save` | `(options?: { quiet?: boolean }) => Promise<boolean>` | Sim | Função disponibilizada: Envia o JPEG do rascunho, confirma a nova versão e libera o arquivo temporário após o sucesso. |
| `remove` | `() => Promise<void>` | Sim | Função disponibilizada: Remove a foto pelo servidor, limpa o cache do avatar e atualiza o estado local. |
| `discard` | `() => void` | Sim | Função disponibilizada: Libera o arquivo temporário e descarta somente o rascunho ainda não gravado. |
| `cancelRequest` | `() => void` | Sim | Função disponibilizada: Cancela a requisição HTTP da foto e libera seu controle. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
