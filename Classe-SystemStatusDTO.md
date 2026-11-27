Resposta do status, com os tipos aninhados SubsystemInfo e MemoryInfo.

**Camada:** API (dto). **Arquivo:** [dto/SystemStatusDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/SystemStatusDTO.java#L8).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `overallStatus` | `String` | Situação geral dos subsistemas. |
| `version` | `String` | Identificador de versão do recurso. |
| `uptimeSeconds` | `long` | Tempo de execução do servidor em segundos. |
| `timestamp` | `LocalDateTime` | Data e hora do evento. |
| `database` | `SubsystemInfo` | Métricas e situação do banco de dados. |
| `network` | `SubsystemInfo` | Endereços e situação da rede do servidor. |
| `memory` | `MemoryInfo` | Métricas de memória da JVM. |

## Métodos ou funções declarados

### `SystemStatusDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `SystemStatusDTO`: Instância de `SystemStatusDTO` inicializada com as entradas indicadas nesta linha.

### `getOverallStatus`
Retorna o campo `overallStatus`: situação geral dos subsistemas. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Situação geral dos subsistemas.

### `setOverallStatus`
Altera o campo `overallStatus`: situação geral dos subsistemas. Visibilidade: público.

#### Entrada
- `overallStatus: String` (Situação geral dos subsistemas)

#### Retorno
- `void`: sem valor de retorno.

### `getVersion`
Retorna o campo `version`: identificador de versão do recurso. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Identificador de versão do recurso.

### `setVersion`
Altera o campo `version`: identificador de versão do recurso. Visibilidade: público.

#### Entrada
- `version: String` (Identificador de versão do recurso)

#### Retorno
- `void`: sem valor de retorno.

### `getUptimeSeconds`
Retorna o campo `uptimeSeconds`: tempo de execução do servidor em segundos. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `long`: Tempo de execução do servidor em segundos.

### `setUptimeSeconds`
Altera o campo `uptimeSeconds`: tempo de execução do servidor em segundos. Visibilidade: público.

#### Entrada
- `uptimeSeconds: long` (Tempo de execução do servidor em segundos)

#### Retorno
- `void`: sem valor de retorno.

### `getTimestamp`
Retorna o campo `timestamp`: data e hora do evento. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Data e hora do evento.

### `setTimestamp`
Altera o campo `timestamp`: data e hora do evento. Visibilidade: público.

#### Entrada
- `timestamp: LocalDateTime` (Data e hora do evento)

#### Retorno
- `void`: sem valor de retorno.

### `getDatabase`
Retorna o campo `database`: métricas e situação do banco de dados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `SubsystemInfo`: Métricas e situação do banco de dados.

### `setDatabase`
Altera o campo `database`: métricas e situação do banco de dados. Visibilidade: público.

#### Entrada
- `database: SubsystemInfo` (Métricas e situação do banco de dados)

#### Retorno
- `void`: sem valor de retorno.

### `getNetwork`
Retorna o campo `network`: endereços e situação da rede do servidor. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `SubsystemInfo`: Endereços e situação da rede do servidor.

### `setNetwork`
Altera o campo `network`: endereços e situação da rede do servidor. Visibilidade: público.

#### Entrada
- `network: SubsystemInfo` (Endereços e situação da rede do servidor)

#### Retorno
- `void`: sem valor de retorno.

### `getMemory`
Retorna o campo `memory`: métricas de memória da JVM. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `MemoryInfo`: Métricas de memória da JVM.

### `setMemory`
Altera o campo `memory`: métricas de memória da JVM. Visibilidade: público.

#### Entrada
- `memory: MemoryInfo` (Métricas de memória da JVM)

#### Retorno
- `void`: sem valor de retorno.

## Tipo interno `SystemStatusDTO.SubsystemInfo`

Situação de um subsistema do servidor (banco, rede ou API) com o detalhe mostrado no monitoramento.

**Camada:** API (dto). **Arquivo:** [dto/SystemStatusDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/SystemStatusDTO.java#L21).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `name` | `String` | Nome do subsistema. |
| `status` | `String` | Situação do subsistema. |
| `details` | `String` | Informações detalhadas da consulta. |

### Métodos ou funções declarados

#### `SubsystemInfo`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `SubsystemInfo`: Instância de `SubsystemInfo` inicializada com as entradas indicadas nesta linha.

#### `SubsystemInfo`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

##### Entrada
- `name: String` (Nome do subsistema)
- `status: String` (Situação do subsistema)
- `details: String` (Informações detalhadas da consulta)

##### Retorno
- `SubsystemInfo`: Instância de `SubsystemInfo` inicializada com as entradas indicadas nesta linha.

#### `getName`
Retorna o campo `name`: nome do subsistema. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Nome do subsistema.

#### `setName`
Altera o campo `name`: nome do subsistema. Visibilidade: público.

##### Entrada
- `name: String` (Nome do subsistema)

##### Retorno
- `void`: sem valor de retorno.

#### `getStatus`
Retorna o campo `status`: situação do subsistema. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Situação do subsistema.

#### `setStatus`
Altera o campo `status`: situação do subsistema. Visibilidade: público.

##### Entrada
- `status: String` (Situação do subsistema)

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

## Tipo interno `SystemStatusDTO.MemoryInfo`

Memória da JVM em MB, processadores disponíveis, CPU e situação dos recursos.

**Camada:** API (dto). **Arquivo:** [dto/SystemStatusDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/SystemStatusDTO.java#L42).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `name` | `String` | Nome do subsistema de recursos. |
| `status` | `String` | Situação do subsistema de recursos. |
| `details` | `String` | Informações detalhadas da consulta. |
| `totalMb` | `long` | Memória total em megabytes. |
| `usedMb` | `long` | Memória usada em megabytes. |
| `freeMb` | `long` | Memória livre em megabytes. |
| `processors` | `int` | Quantidade de processadores disponíveis. |
| `maxMb` | `Long` | Limite de memória em megabytes. |
| `usagePercent` | `Double` | Percentual de uso. |
| `processCpuPercent` | `Double` | Uso de CPU do processo em porcentagem. |

### Métodos ou funções declarados

#### `MemoryInfo`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `MemoryInfo`: Instância de `MemoryInfo` inicializada com as entradas indicadas nesta linha.

#### `MemoryInfo`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

##### Entrada
- `totalMb: long` (Memória total em megabytes)
- `usedMb: long` (Memória usada em megabytes)
- `freeMb: long` (Memória livre em megabytes)
- `processors: int` (Quantidade de processadores disponíveis)

##### Retorno
- `MemoryInfo`: Instância de `MemoryInfo` inicializada com as entradas indicadas nesta linha.

#### `getName`
Retorna o campo `name`: nome do subsistema de recursos. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Nome do subsistema de recursos.

#### `setName`
Altera o campo `name`: nome do subsistema de recursos. Visibilidade: público.

##### Entrada
- `name: String` (Nome do subsistema de recursos)

##### Retorno
- `void`: sem valor de retorno.

#### `getStatus`
Retorna o campo `status`: situação do subsistema de recursos. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Situação do subsistema de recursos.

#### `setStatus`
Altera o campo `status`: situação do subsistema de recursos. Visibilidade: público.

##### Entrada
- `status: String` (Situação do subsistema de recursos)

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

#### `getTotalMb`
Retorna o campo `totalMb`: memória total em megabytes. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `long`: Memória total em megabytes.

#### `setTotalMb`
Altera o campo `totalMb`: memória total em megabytes. Visibilidade: público.

##### Entrada
- `totalMb: long` (Memória total em megabytes)

##### Retorno
- `void`: sem valor de retorno.

#### `getUsedMb`
Retorna o campo `usedMb`: memória usada em megabytes. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `long`: Memória usada em megabytes.

#### `setUsedMb`
Altera o campo `usedMb`: memória usada em megabytes. Visibilidade: público.

##### Entrada
- `usedMb: long` (Memória usada em megabytes)

##### Retorno
- `void`: sem valor de retorno.

#### `getFreeMb`
Retorna o campo `freeMb`: memória livre em megabytes. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `long`: Memória livre em megabytes.

#### `setFreeMb`
Altera o campo `freeMb`: memória livre em megabytes. Visibilidade: público.

##### Entrada
- `freeMb: long` (Memória livre em megabytes)

##### Retorno
- `void`: sem valor de retorno.

#### `getProcessors`
Retorna o campo `processors`: quantidade de processadores disponíveis. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `int`: Quantidade de processadores disponíveis.

#### `setProcessors`
Altera o campo `processors`: quantidade de processadores disponíveis. Visibilidade: público.

##### Entrada
- `processors: int` (Quantidade de processadores disponíveis)

##### Retorno
- `void`: sem valor de retorno.

#### `getMaxMb`
Retorna o campo `maxMb`: limite de memória em megabytes. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `Long`: Limite de memória em megabytes.

#### `setMaxMb`
Altera o campo `maxMb`: limite de memória em megabytes. Visibilidade: público.

##### Entrada
- `maxMb: Long` (Limite de memória em megabytes)

##### Retorno
- `void`: sem valor de retorno.

#### `getUsagePercent`
Retorna o campo `usagePercent`: percentual de uso. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `Double`: Percentual de uso.

#### `setUsagePercent`
Altera o campo `usagePercent`: percentual de uso. Visibilidade: público.

##### Entrada
- `usagePercent: Double` (Percentual de uso)

##### Retorno
- `void`: sem valor de retorno.

#### `getProcessCpuPercent`
Retorna o campo `processCpuPercent`: uso de CPU do processo em porcentagem. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `Double`: Uso de CPU do processo em porcentagem.

#### `setProcessCpuPercent`
Altera o campo `processCpuPercent`: uso de CPU do processo em porcentagem. Visibilidade: público.

##### Entrada
- `processCpuPercent: Double` (Uso de CPU do processo em porcentagem)

##### Retorno
- `void`: sem valor de retorno.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
