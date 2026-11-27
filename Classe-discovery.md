Procura o servidor na sub-rede /24 do aparelho por GET /actuator/info (discoverBackendHost, isSpotMeetBackend, clearDiscoveryCache).

**Camada:** Aplicativo (configuração). **Arquivo:** [config/discovery.ts](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/config/discovery.ts#L1).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

### `fetchWithTimeout`
Executa a consulta HTTP com cancelamento quando o tempo máximo termina. Visibilidade: módulo.

#### Entrada
- `url: string` (endereço a consultar ou abrir)
- `timeoutMs: number` (limite de espera em milissegundos)

#### Retorno
- `Promise<Response>`: Resposta HTTP recebida do servidor.

### `isSpotMeetBackend`
Consulta a identificação pública da API e confere se o endereço responde como SpotMeet. Visibilidade: público.

#### Entrada
- `host: string` (endereço do servidor)
- `timeoutMs?: number` (limite de espera em milissegundos)

#### Retorno
- `Promise<boolean>`: True quando a consulta de identificação ao host responde como uma API SpotMeet; false quando falha ou não corresponde.

### `getOwnIpv4`
Obtém o endereço IPv4 do aparelho na rede local. Visibilidade: módulo.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<string | null>`: IPv4 local do aparelho quando disponível e aceito, ou null quando a leitura não permite descobrir a rede.

### `buildCandidates`
Monta os endereços candidatos priorizando os hosts conhecidos e a rede local. Visibilidade: módulo.

#### Entrada
- `ownIp: string` (IPv4 do aparelho na rede local)
- `preferred: string[]` (endereço preferido para começar a busca do servidor)

#### Retorno
- `string[]`: Lista de hosts candidatos sem duplicatas, priorizando os endereços conhecidos antes dos demais hosts da rede local.

### `push`
Acrescenta um endereço válido à lista de candidatos, sem duplicá-lo. Visibilidade: privado.

#### Entrada
- `h: string` (endereço candidato do servidor)

#### Retorno
- `void`: sem valor de retorno.

### `discoverBackendHost`
Procura um servidor SpotMeet acessível e informa o progresso da busca. Visibilidade: público.

#### Entrada
- `onProgress?: (scanned: number, total: number) => void` (Informa o avanço da busca do servidor)

#### Retorno
- `Promise<DiscoveryResult>`: Host encontrado ou null, IPv4 local quando consultado e indicador fromCache da origem do resultado.

### `clearDiscoveryCache`
Descarta o resultado anterior da descoberta de servidor. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

## Tipo TypeScript `DiscoveryResult`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `host` | `string \| null` | Sim | Endereço do servidor. |
| `ownIp` | `string \| null` | Sim | IPv4 do aparelho na rede local. |
| `fromCache` | `boolean` | Sim | Indicação de servidor encontrado pelo resultado em cache. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
