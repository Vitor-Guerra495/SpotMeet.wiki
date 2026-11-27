Chamada autenticada ao servidor que devolve o corpo lido ou a mensagem de erro a exibir; usada pelo relatório, pela ata e pela votação.

**Camada:** Aplicativo (utilitário). **Arquivo:** [utils/apiRequest.ts](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/utils/apiRequest.ts#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `NO_ANSWER` | `"Sem resposta do servidor. Confira se a ação foi feita antes de tentar de novo."` | Mensagem das alterações sem resposta do servidor, que pede para conferir se a ação foi feita antes de tentar de novo. |
| `REQUEST_TIMEOUT_MS` | `30000` | Tempo máximo de espera por uma resposta do servidor, em milissegundos (30 segundos). |

## Métodos ou funções declarados

### `fetchWithin`
Faz a requisição HTTP e desiste depois de REQUEST_TIMEOUT_MS (30 segundos), para que o botão não fique carregando sem fim numa rede instável. Visibilidade: público.

#### Entrada
- `url: string` (endereço a consultar ou abrir)
- `init?: RequestInit` (opções iniciais da requisição HTTP)

#### Retorno
- `Promise<Response>`: Resposta HTTP recebida dentro de REQUEST_TIMEOUT_MS; sem resposta nesse tempo, a requisição é cancelada e a promessa é rejeitada.

### `apiRequest`
Envia a requisição HTTP com o token e corpo opcional, com o limite de 30 segundos (fetchWithin), convertendo sucesso e falhas para ApiResult. Visibilidade: público.

#### Entrada
- `token: string | null` (token JWT da sessão SpotMeet)
- `path: string` (caminho da requisição)
- `method?: 'GET' | 'POST' | 'PUT'` (método HTTP)
- `body?: unknown` (corpo enviado na requisição)

#### Retorno
- `Promise<ApiResult>`: No sucesso, ok=true e data com JSON ou null; na falha, ok=false, status HTTP (0 sem resposta ou sem conexão) e a mensagem: a do servidor, NO_ANSWER nas alterações sem resposta ou a de conexão nas leituras.

## Tipo TypeScript `ApiResult`

`ApiResult = { ok: true; data: unknown } | { ok: false; status: number; error: string }`

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
