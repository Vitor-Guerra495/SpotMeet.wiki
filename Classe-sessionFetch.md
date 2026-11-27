Substitui o fetch global para detectar respostas 401 das rotas protegidas e chamar a rotina de sessão expirada.

**Camada:** Aplicativo (utilitário). **Arquivo:** [utils/sessionFetch.ts](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/utils/sessionFetch.ts#L1).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

### `isProtectedApiRequest`
Identifica chamadas protegidas da API cuja resposta pode invalidar a sessão. Visibilidade: módulo.

#### Entrada
- `input: RequestInfo | URL` (valor de entrada a interpretar)
- `apiBaseUrl: string` (endereço base da API usada pela sessão)

#### Retorno
- `boolean`: True para URL da mesma origem e prefixo da API, exceto /auth e seus subcaminhos; false para outras URLs ou endereço inválido.

### `installSessionFetch`
Instala o observador das respostas HTTP protegidas e devolve a função de restauração. Visibilidade: público.

#### Entrada
- `getApiBaseUrl: () => string` (função que obtém o endereço atual da API)
- `getSession: () => SessionSnapshot` (Token e geração da sessão capturados para invalidar operações de sessões anteriores)
- `onExpired: (session: SessionSnapshot) => void` (Trata a sessão expirada)

#### Retorno
- `() => void`: Função que remove a interceptação instalada e restaura o fetch anterior quando ainda corresponde à instalação atual.

### `sessionFetch`
Executa a chamada HTTP observada e comunica a expiração quando uma resposta protegida é HTTP 401. Visibilidade: privado.

#### Entrada
- `input: string | Request | URL` (valor de entrada a interpretar)
- `init: RequestInit | undefined` (opções iniciais da requisição HTTP)

#### Retorno
- `Promise<Response>`: Resposta HTTP recebida do servidor.

## Referências chamáveis e callbacks JSX

São funções recebidas, aliases ou funções anônimas identificadas pela propriedade JSX. Não são novos métodos de uma classe nem implementações próprias de APIs externas. O tipo explicita as entradas e a saída.

| Nome usado | Vínculo no código | Tipo da função |
|---|---|---|
| `originalFetch` | `originalFetch` | `{ (input: RequestInfo \| URL, init?: RequestInit): Promise<Response>; (input: global.RequestInfo, init?: RequestInit): Promise<Response>; }` |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
