Resolve e guarda o endereço da API (loadPersistedApiHost, needsDiscovery, setApiHost, setDiscoveredHost) e expõe API_BASE_URL.

**Camada:** Aplicativo (configuração). **Arquivo:** [config/api.ts](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/config/api.ts#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `API_BASE_URL` | `string` | Endereço base utilizado nas chamadas à API. |

## Métodos ou funções declarados

### `resolveHostFromBundle`
Extrai o endereço do computador usado pelo bundle de desenvolvimento. Visibilidade: módulo.

#### Entrada
Nenhuma.

#### Retorno
- `string | undefined`: Host do bundle Expo quando existe e não é localhost/127.0.0.1; undefined nos demais casos.

### `getAutoDetectedHost`
Obtém o endereço extraído do bundle ou do ambiente de desenvolvimento. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `string`: Host definido no ambiente, no bundle ou no padrão da plataforma, nessa ordem.

### `isServedByDevServer`
Indica se o endereço automático veio de um servidor de desenvolvimento do Expo. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: True quando existe um host válido no bundle de desenvolvimento.

### `buildBaseUrl`
Monta o endereço HTTP da API com host, porta e prefixo esperados. Visibilidade: módulo.

#### Entrada
- `host: string` (endereço do servidor)

#### Retorno
- `string`: URL formada pelo protocolo, host e porta configurados, terminada em /api.

### `getApiHost`
Obtém o host efetivamente usado pelas requisições da API. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `string`: Host em uso, priorizando escolha do usuário, ambiente, bundle, descoberta de rede e padrão da plataforma.

### `getDiscoveredHost`
Obtém o host guardado pela descoberta automática na rede local. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `string | null`: Host encontrado pela descoberta de rede, ou null quando não está definido.

### `setDiscoveredHost`
Guarda o servidor encontrado na rede e atualiza o endereço base usado nas chamadas. Visibilidade: público.

#### Entrada
- `host: string | null` (endereço do servidor)

#### Retorno
- `void`: sem valor de retorno.

### `needsDiscovery`
Indica se é necessário procurar automaticamente o servidor na rede. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: True quando não há host escolhido, host de ambiente nem servidor do bundle de desenvolvimento.

### `getUserApiHost`
Obtém o endereço configurado manualmente pelo usuário. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `string | null`: Host escolhido pelo usuário, ou null quando não há substituição manual.

### `getApiPort`
Obtém a porta usada para acessar o servidor da API. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `string`: Porta configurada para a API, com 8080 como padrão.

### `loadPersistedApiHost`
Recupera a preferência de servidor salva no aparelho. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `setApiHost`
Valida e persiste o endereço informado pelo usuário, atualizando o endereço base da API. Visibilidade: público.

#### Entrada
- `input: string | null` (valor de entrada a interpretar)

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
