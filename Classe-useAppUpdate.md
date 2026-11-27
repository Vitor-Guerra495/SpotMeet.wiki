Hook que consulta GET /api/app/android-release, valida a resposta (com appUpdate.ts) e abre a página da build no Expo.

**Camada:** Aplicativo (hook). **Arquivo:** [hooks/useAppUpdate.ts](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/hooks/useAppUpdate.ts#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `installed` | `InstalledAndroidApp \| null` | Dados da versão instalada. |
| `offer` | `Offer \| null` | Atualização ou ativação biométrica oferecida ao usuário. |
| `foreground` | `boolean` | Indicação de aplicativo em primeiro plano. |
| `opening` | `boolean` | Indicação de abertura do endereço da atualização. |
| `error` | `string` | Mensagem ou objeto da falha. |
| `checked` | `React.RefObject<Set<string>>` | Indicação de opção marcada ou verificação já concluída. |
| `alive` | `React.RefObject<boolean>` | Indicação de efeito ainda ativo. |
| `pausedRef` | `React.RefObject<boolean>` | Referência persistente entre renderizações para indicação de sincronização temporariamente suspensa. |
| `offerRef` | `React.RefObject<Offer \| null>` | Referência persistente entre renderizações para atualização ou ativação biométrica oferecida ao usuário. |
| `linkOperation` | `React.RefObject<{ timer: ReturnType<typeof setTimeout>; } \| null>` | Controle da tentativa de abrir o endereço da atualização. |

## Métodos ou funções declarados

### `useAppUpdate`
Hook que consulta GET /api/app/android-release, valida a resposta (com appUpdate.ts) e abre a página da build no Expo. Visibilidade: público.

#### Entrada
- `paused: boolean` (indicação de sincronização temporariamente suspensa)

#### Retorno
- `{ release: AndroidRelease | null; opening: boolean; error: string; dismiss: () => void; openUpdate: () => Promise<void>; }`: Versão Android disponível, estado de abertura, erro e ações de dispensar o aviso ou abrir a página de instalação.

### `cancelLink`
Cancela o controle da abertura do endereço da atualização. Visibilidade: privado.

#### Entrada
- `updateState?: boolean` (indicação de atualizar o estado visual ao cancelar a operação)

#### Retorno
- `void`: sem valor de retorno.

### `cancel`
Cancela consultas e operações de atualização pendentes. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `check`
Consulta a versão oferecida pela API e apresenta a atualização compatível com o aplicativo instalado. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `dismiss`
Oculta a oferta de atualização atual. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `openUpdate`
Valida o endereço da versão oferecida e solicita sua abertura no navegador. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

## Tipo TypeScript `Offer`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `api` | `string` | Sim | Informações ou endereço da API. |
| `release` | `AndroidRelease` | Sim | Versão disponível para instalação. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
