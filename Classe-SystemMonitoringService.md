Coleta versão, tempo em execução, recursos da JVM, estado geral e os detalhes do banco (com o número de linhas das 19 tabelas da lista TABLES) e da API.

**Camada:** API (service). **Arquivo:** [service/SystemMonitoringService.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/service/SystemMonitoringService.java#L30).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `TABLES` | `List<String>` | Tabelas consideradas nas contagens administrativas. |
| `MONITORING_ROUTES` | `Set<String>` | Rotas cujas métricas são reunidas no monitoramento. |
| `DATABASE_SUMMARY_SQL` | `String` | Consulta parametrizada do resumo de tamanho e uso do banco. |
| `dataSource` | `DataSource` | Fonte de conexões com o banco de dados. |
| `meterRegistry` | `MeterRegistry` | Registro de métricas da aplicação. |
| `version` | `String` | Identificador de versão do recurso. |
| `memoryBean` | `MemoryMXBean` | Acesso às métricas de memória da JVM. |
| `operatingSystemBean` | `OperatingSystemMXBean` | Acesso às métricas do processo e do sistema operacional. |

## Métodos ou funções declarados

### `getVersion`
Retorna o campo `version`: identificador de versão do recurso. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Versão configurada, ou unknown se estiver ausente, vazia ou ainda contiver o marcador de filtragem do build.

### `getUptimeSeconds`
Lê o tempo de execução da JVM e converte milissegundos em segundos inteiros. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `long`: Tempo de execução da JVM em segundos inteiros.

### `collect`
Reúne as métricas de banco, API e recursos usadas no diagnóstico administrativo. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `SystemDetailsDTO`: DTO com os detalhes do banco, API e memória e o instante de coleta.

### `collectResources`
Lê memória, processadores, CPU e tempo de execução da JVM. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `MemoryInfo`: Métricas do heap em MB, percentual de uso, CPU e situação. Sem limite do heap, máximo/percentual permanecem null e a situação é WARNING; CPU indisponível também retorna null, independentemente dessa situação.

### `getOverallStatus`
Resume os estados do banco, rede e recursos como operacional ou degradado. Visibilidade: público.

#### Entrada
- `database: String` (métricas e situação do banco de dados)
- `network: String` (endereços e situação da rede do servidor)
- `resources: String` (métricas dos recursos do servidor)

#### Retorno
- `String`: OPERATIONAL quando todos os subsistemas recebidos estão ONLINE ou ACTIVE; DEGRADED nos demais casos.

### `processCpuPercent`
Converte o uso de CPU do processo em percentual, tratando medições indisponíveis. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Double`: Percentual de uso de CPU do processo entre 0 e 100; null se a plataforma ou a amostragem não fornecer valor válido.

### `databaseDetails`
Consulta tamanho e contagens do banco e acrescenta as informações do pool de conexões. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `DatabaseDetails`: Detalhes da conexão, tempo da consulta, tamanho, contagens e pool quando disponíveis; falhas preservam o objeto e deixam métricas indisponíveis null.

### `connectionPool`
Lê os contadores disponíveis do pool Hikari. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `ConnectionPool`: Métricas do pool Hikari; null quando o DataSource não o expõe, o pool está ausente ou a coleta falha.

### `apiDetails`
Obtém os contadores das requisições e as informações de funcionamento da API. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `ApiDetails`: Informações da JVM/API, totais de requisições e erros, tempo médio, até três rotas mais usadas e métricas de requisições ativas/threads quando disponíveis.

### `gaugeCount`
Lê uma medida do registro de métricas, usando o valor padrão quando não estiver disponível. Visibilidade: privado.

#### Entrada
- `name: String` (nome de exibição)

#### Retorno
- `Integer`: Soma inteira dos gauges do nome recebido; null se não houver gauges, houver valor inválido/negativo ou a soma ultrapassar Integer.MAX_VALUE.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
