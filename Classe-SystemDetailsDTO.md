Resposta dos detalhes de banco, API e recursos.

**Camada:** API (dto). **Arquivo:** [dto/SystemDetailsDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/SystemDetailsDTO.java#L8).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `timestamp` | `Instant` | Data e hora do evento. |
| `database` | `DatabaseDetails` | Métricas e situação do banco de dados. |
| `api` | `ApiDetails` | Informações ou endereço da API. |
| `resources` | `MemoryInfo` | Métricas dos recursos do servidor. |

## Métodos ou funções declarados

### `SystemDetailsDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
- `database: DatabaseDetails` (Métricas e situação do banco de dados)
- `api: ApiDetails` (Informações ou endereço da API)
- `resources: MemoryInfo` (Métricas dos recursos do servidor)

#### Retorno
- `SystemDetailsDTO`: Instância de `SystemDetailsDTO` inicializada com as entradas indicadas nesta linha.

### `getTimestamp`
Retorna o campo `timestamp`: data e hora do evento. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Instant`: Data e hora do evento.

### `getDatabase`
Retorna o campo `database`: métricas e situação do banco de dados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `DatabaseDetails`: Métricas e situação do banco de dados.

### `getApi`
Retorna o campo `api`: informações ou endereço da API. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `ApiDetails`: Informações ou endereço da API.

### `getResources`
Retorna o campo `resources`: métricas dos recursos do servidor. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `MemoryInfo`: Métricas dos recursos do servidor.

## Tipo interno `SystemDetailsDTO.DatabaseDetails`

Situação do banco, tamanho, contagens das tabelas e utilização do pool de conexões.

**Camada:** API (dto). **Arquivo:** [dto/SystemDetailsDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/SystemDetailsDTO.java#L25).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `status` | `String` | Situação do banco de dados. |
| `details` | `String` | Informações detalhadas da consulta. |
| `name` | `String` | Nome do banco PostgreSQL consultado. |
| `version` | `String` | Versão do PostgreSQL informada pelo servidor. |
| `sizeBytes` | `Long` | Tamanho ocupado pelo banco de dados em bytes. |
| `responseTimeMs` | `Double` | Tempo da consulta de diagnóstico em milissegundos. |
| `pool` | `ConnectionPool` | Contagens do pool de conexões com o banco. |
| `tableRows` | `Map<String, Long>` | Quantidade de registros por tabela consultada. |

### Métodos ou funções declarados

#### `getStatus`
Retorna o campo `status`: situação do banco de dados. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Situação do banco de dados.

#### `setStatus`
Altera o campo `status`: situação do banco de dados. Visibilidade: público.

##### Entrada
- `status: String` (Situação do banco de dados)

##### Retorno
- `void`: sem valor de retorno.

#### `getDetails`
Retorna o campo `details`: informações detalhadas da consulta. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Informações detalhadas da consulta.

#### `setDetails`
Altera o campo `details`: informações detalhadas da consulta. Visibilidade: público.

##### Entrada
- `details: String` (Informações detalhadas da consulta)

##### Retorno
- `void`: sem valor de retorno.

#### `getName`
Retorna o campo `name`: nome do banco PostgreSQL consultado. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Nome do banco PostgreSQL consultado.

#### `setName`
Altera o campo `name`: nome do banco PostgreSQL consultado. Visibilidade: público.

##### Entrada
- `name: String` (Nome do banco PostgreSQL consultado)

##### Retorno
- `void`: sem valor de retorno.

#### `getVersion`
Retorna o campo `version`: versão do PostgreSQL informada pelo servidor. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Versão do PostgreSQL informada pelo servidor.

#### `setVersion`
Altera o campo `version`: versão do PostgreSQL informada pelo servidor. Visibilidade: público.

##### Entrada
- `version: String` (Versão do PostgreSQL informada pelo servidor)

##### Retorno
- `void`: sem valor de retorno.

#### `getSizeBytes`
Retorna o campo `sizeBytes`: tamanho ocupado pelo banco de dados em bytes. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `Long`: Tamanho ocupado pelo banco de dados em bytes.

#### `setSizeBytes`
Altera o campo `sizeBytes`: tamanho ocupado pelo banco de dados em bytes. Visibilidade: público.

##### Entrada
- `sizeBytes: Long` (Tamanho ocupado pelo banco de dados em bytes)

##### Retorno
- `void`: sem valor de retorno.

#### `getResponseTimeMs`
Retorna o campo `responseTimeMs`: tempo da consulta de diagnóstico em milissegundos. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `Double`: Tempo da consulta de diagnóstico em milissegundos.

#### `setResponseTimeMs`
Altera o campo `responseTimeMs`: tempo da consulta de diagnóstico em milissegundos. Visibilidade: público.

##### Entrada
- `value: Double` (Tempo da consulta de diagnóstico em milissegundos)

##### Retorno
- `void`: sem valor de retorno.

#### `getPool`
Retorna o campo `pool`: contagens do pool de conexões com o banco. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `ConnectionPool`: Contagens do pool de conexões com o banco.

#### `setPool`
Altera o campo `pool`: contagens do pool de conexões com o banco. Visibilidade: público.

##### Entrada
- `pool: ConnectionPool` (Contagens do pool de conexões com o banco)

##### Retorno
- `void`: sem valor de retorno.

#### `getTableRows`
Retorna o campo `tableRows`: quantidade de registros por tabela consultada. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `Map<String, Long>`: Quantidade de registros por tabela consultada.

#### `setTableRows`
Altera o campo `tableRows`: quantidade de registros por tabela consultada. Visibilidade: público.

##### Entrada
- `tableRows: Map<String, Long>` (Quantidade de registros por tabela consultada)

##### Retorno
- `void`: sem valor de retorno.

## Tipo interno `SystemDetailsDTO.ConnectionPool`

Contadores de conexões ativas, ociosas, em espera, totais e limite do pool Hikari.

**Camada:** API (dto). **Arquivo:** [dto/SystemDetailsDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/SystemDetailsDTO.java#L53).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `active` | `int` | Quantidade de conexões atualmente emprestadas pelo pool. |
| `idle` | `int` | Quantidade de conexões disponíveis no pool. |
| `waiting` | `int` | Quantidade de solicitações aguardando conexão. |
| `total` | `int` | Quantidade total de conexões do pool. |
| `maximum` | `int` | Limite máximo de conexões configurado no pool. |

### Métodos ou funções declarados

#### `ConnectionPool`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

##### Entrada
- `active: int` (Quantidade de conexões atualmente emprestadas pelo pool)
- `idle: int` (Quantidade de conexões disponíveis no pool)
- `waiting: int` (Quantidade de solicitações aguardando conexão)
- `total: int` (Quantidade total de conexões do pool)
- `maximum: int` (Limite máximo de conexões configurado no pool)

##### Retorno
- `ConnectionPool`: Instância de `ConnectionPool` inicializada com as entradas indicadas nesta linha.

#### `getActive`
Retorna o campo `active`: quantidade de conexões atualmente emprestadas pelo pool. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `int`: Quantidade de conexões atualmente emprestadas pelo pool.

#### `getIdle`
Retorna o campo `idle`: quantidade de conexões disponíveis no pool. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `int`: Quantidade de conexões disponíveis no pool.

#### `getWaiting`
Retorna o campo `waiting`: quantidade de solicitações aguardando conexão. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `int`: Quantidade de solicitações aguardando conexão.

#### `getTotal`
Retorna o campo `total`: quantidade total de conexões do pool. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `int`: Quantidade total de conexões do pool.

#### `getMaximum`
Retorna o campo `maximum`: limite máximo de conexões configurado no pool. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `int`: Limite máximo de conexões configurado no pool.

## Tipo interno `SystemDetailsDTO.ApiDetails`

Versão, tempo de execução, requisições, erros, latências e threads da API.

**Camada:** API (dto). **Arquivo:** [dto/SystemDetailsDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/SystemDetailsDTO.java#L71).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `version` | `String` | Identificador de versão do recurso. |
| `countersSince` | `Instant` | Instante a partir do qual os contadores foram acumulados. |
| `uptimeSeconds` | `long` | Tempo de execução do servidor em segundos. |
| `requestMetricsAvailable` | `boolean` | Indicação de métricas HTTP disponíveis no registro de monitoramento. |
| `totalRequests` | `long` | Quantidade total de requisições registradas. |
| `averageResponseTimeMs` | `Double` | Tempo médio de resposta em milissegundos; ausente quando não há medições. |
| `clientErrors` | `long` | Quantidade de respostas HTTP 4xx. |
| `serverErrors` | `long` | Quantidade de respostas HTTP 5xx. |
| `activeRequests` | `Long` | Quantidade de requisições atualmente em processamento. |
| `jvmThreads` | `int` | Quantidade de threads da JVM. |
| `tomcatCurrentThreads` | `Integer` | Quantidade atual de threads do conector Tomcat. |
| `tomcatBusyThreads` | `Integer` | Quantidade de threads ocupadas do Tomcat. |
| `topRoutes` | `List<RouteDetails>` | Rotas com contagens e tempos de resposta. |

### Métodos ou funções declarados

#### `getVersion`
Retorna o campo `version`: identificador de versão do recurso. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Identificador de versão do recurso.

#### `setVersion`
Altera o campo `version`: identificador de versão do recurso. Visibilidade: público.

##### Entrada
- `version: String` (Identificador de versão do recurso)

##### Retorno
- `void`: sem valor de retorno.

#### `getCountersSince`
Retorna o campo `countersSince`: instante a partir do qual os contadores foram acumulados. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `Instant`: Instante a partir do qual os contadores foram acumulados.

#### `setCountersSince`
Altera o campo `countersSince`: instante a partir do qual os contadores foram acumulados. Visibilidade: público.

##### Entrada
- `countersSince: Instant` (Instante a partir do qual os contadores foram acumulados)

##### Retorno
- `void`: sem valor de retorno.

#### `getUptimeSeconds`
Retorna o campo `uptimeSeconds`: tempo de execução do servidor em segundos. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `long`: Tempo de execução do servidor em segundos.

#### `setUptimeSeconds`
Altera o campo `uptimeSeconds`: tempo de execução do servidor em segundos. Visibilidade: público.

##### Entrada
- `uptimeSeconds: long` (Tempo de execução do servidor em segundos)

##### Retorno
- `void`: sem valor de retorno.

#### `isRequestMetricsAvailable`
Retorna o indicador `requestMetricsAvailable`: indicação de métricas HTTP disponíveis no registro de monitoramento. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `boolean`: Indicação de métricas HTTP disponíveis no registro de monitoramento.

#### `setRequestMetricsAvailable`
Altera o campo `requestMetricsAvailable`: indicação de métricas HTTP disponíveis no registro de monitoramento. Visibilidade: público.

##### Entrada
- `value: boolean` (Indicação de métricas HTTP disponíveis no registro de monitoramento)

##### Retorno
- `void`: sem valor de retorno.

#### `getTotalRequests`
Retorna o campo `totalRequests`: quantidade total de requisições registradas. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `long`: Quantidade total de requisições registradas.

#### `setTotalRequests`
Altera o campo `totalRequests`: quantidade total de requisições registradas. Visibilidade: público.

##### Entrada
- `totalRequests: long` (Quantidade total de requisições registradas)

##### Retorno
- `void`: sem valor de retorno.

#### `getAverageResponseTimeMs`
Retorna o campo `averageResponseTimeMs`: tempo médio de resposta em milissegundos; ausente quando não há medições. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `Double`: Tempo médio de resposta em milissegundos; ausente quando não há medições.

#### `setAverageResponseTimeMs`
Altera o campo `averageResponseTimeMs`: tempo médio de resposta em milissegundos; ausente quando não há medições. Visibilidade: público.

##### Entrada
- `value: Double` (Tempo médio de resposta em milissegundos; ausente quando não há medições)

##### Retorno
- `void`: sem valor de retorno.

#### `getClientErrors`
Retorna o campo `clientErrors`: quantidade de respostas HTTP 4xx. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `long`: Quantidade de respostas HTTP 4xx.

#### `setClientErrors`
Altera o campo `clientErrors`: quantidade de respostas HTTP 4xx. Visibilidade: público.

##### Entrada
- `clientErrors: long` (Quantidade de respostas HTTP 4xx)

##### Retorno
- `void`: sem valor de retorno.

#### `getServerErrors`
Retorna o campo `serverErrors`: quantidade de respostas HTTP 5xx. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `long`: Quantidade de respostas HTTP 5xx.

#### `setServerErrors`
Altera o campo `serverErrors`: quantidade de respostas HTTP 5xx. Visibilidade: público.

##### Entrada
- `serverErrors: long` (Quantidade de respostas HTTP 5xx)

##### Retorno
- `void`: sem valor de retorno.

#### `getActiveRequests`
Retorna o campo `activeRequests`: quantidade de requisições atualmente em processamento. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `Long`: Quantidade de requisições atualmente em processamento.

#### `setActiveRequests`
Altera o campo `activeRequests`: quantidade de requisições atualmente em processamento. Visibilidade: público.

##### Entrada
- `activeRequests: Long` (Quantidade de requisições atualmente em processamento)

##### Retorno
- `void`: sem valor de retorno.

#### `getJvmThreads`
Retorna o campo `jvmThreads`: quantidade de threads da JVM. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `int`: Quantidade de threads da JVM.

#### `setJvmThreads`
Altera o campo `jvmThreads`: quantidade de threads da JVM. Visibilidade: público.

##### Entrada
- `jvmThreads: int` (Quantidade de threads da JVM)

##### Retorno
- `void`: sem valor de retorno.

#### `getTomcatCurrentThreads`
Retorna o campo `tomcatCurrentThreads`: quantidade atual de threads do conector Tomcat. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `Integer`: Quantidade atual de threads do conector Tomcat.

#### `setTomcatCurrentThreads`
Altera o campo `tomcatCurrentThreads`: quantidade atual de threads do conector Tomcat. Visibilidade: público.

##### Entrada
- `value: Integer` (Quantidade atual de threads do conector Tomcat)

##### Retorno
- `void`: sem valor de retorno.

#### `getTomcatBusyThreads`
Retorna o campo `tomcatBusyThreads`: quantidade de threads ocupadas do Tomcat. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `Integer`: Quantidade de threads ocupadas do Tomcat.

#### `setTomcatBusyThreads`
Altera o campo `tomcatBusyThreads`: quantidade de threads ocupadas do Tomcat. Visibilidade: público.

##### Entrada
- `value: Integer` (Quantidade de threads ocupadas do Tomcat)

##### Retorno
- `void`: sem valor de retorno.

#### `getTopRoutes`
Retorna o campo `topRoutes`: rotas com contagens e tempos de resposta. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `List<RouteDetails>`: Rotas com contagens e tempos de resposta.

#### `setTopRoutes`
Altera o campo `topRoutes`: rotas com contagens e tempos de resposta. Visibilidade: público.

##### Entrada
- `topRoutes: List<RouteDetails>` (Rotas com contagens e tempos de resposta)

##### Retorno
- `void`: sem valor de retorno.

## Tipo interno `SystemDetailsDTO.RouteDetails`

Contagem de chamadas, erros e tempos de resposta de uma rota monitorada.

**Camada:** API (dto). **Arquivo:** [dto/SystemDetailsDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/SystemDetailsDTO.java#L114).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `method` | `String` | Método HTTP. |
| `route` | `String` | Padrão da rota HTTP que reúne as métricas. |
| `requests` | `long` | Quantidade de requisições registradas para a rota. |
| `totalTimeMs` | `double` | Soma dos tempos das requisições em milissegundos. |

### Métodos ou funções declarados

#### `RouteDetails`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

##### Entrada
- `method: String` (Método HTTP)
- `route: String` (Padrão da rota HTTP que reúne as métricas)

##### Retorno
- `RouteDetails`: Instância de `RouteDetails` inicializada com as entradas indicadas nesta linha.

#### `add`
Acumula a quantidade de requisições e seu tempo total para calcular a média da rota. Visibilidade: público.

##### Entrada
- `requests: long` (Quantidade de requisições registradas para a rota)
- `totalTimeMs: double` (Soma dos tempos das requisições em milissegundos)

##### Retorno
- `void`: sem valor de retorno.

#### `getMethod`
Retorna o campo `method`: método HTTP. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Método HTTP.

#### `getRoute`
Retorna o campo `route`: padrão da rota HTTP que reúne as métricas. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Padrão da rota HTTP que reúne as métricas.

#### `getRequests`
Retorna o campo `requests`: quantidade de requisições registradas para a rota. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `long`: Quantidade de requisições registradas para a rota.

#### `getAverageResponseTimeMs`
Divide o tempo total pela quantidade de requisições, retornando null quando nenhuma requisição foi registrada. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `Double`: Tempo total acumulado dividido pela quantidade de requisições, em milissegundos; null quando requests é zero.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
