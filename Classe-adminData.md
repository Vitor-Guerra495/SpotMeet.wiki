Validação das respostas do painel (parseStatus, parseReport, parseDetails), formatação dos valores, texto dos erros HTTP e rótulos em português das ações de auditoria.

**Camada:** Aplicativo (utilitário). **Arquivo:** [utils/adminData.ts](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/utils/adminData.ts#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `AUDIT_LABELS` | `Record<string, string>` | Traduções dos códigos de auditoria para rótulos em português. |

## Métodos ou funções declarados

### `isRecord`
Confere se o valor é um objeto não nulo e não é uma lista. Visibilidade: público.

#### Entrada
- `value: unknown` (valor ainda sem tipo confiável, que será validado ou normalizado segundo o contrato de saída desta função)

#### Retorno
- `value is Record<string, unknown>`: True quando o valor é um objeto não nulo e não é vetor; false caso contrário.

### `isAdminRole`
Confere se o perfil recebido possui acesso administrativo. Visibilidade: público.

#### Entrada
- `role: string | null` (papel da conta ou do vínculo)

#### Retorno
- `boolean`: True para ADMIN ou SYSADMIN; false para outros papéis e null.

### `numberValue`
Lê um valor numérico válido de uma resposta desconhecida. Visibilidade: público.

#### Entrada
- `value: unknown` (valor ainda sem tipo confiável, que será validado ou normalizado segundo o contrato de saída desta função)

#### Retorno
- `number | null`: Número finito não negativo recebido, ou null quando o valor não atende a essas condições.

### `textValue`
Lê um campo textual de uma resposta desconhecida. Visibilidade: público.

#### Entrada
- `value: unknown` (valor ainda sem tipo confiável, que será validado ou normalizado segundo o contrato de saída desta função)

#### Retorno
- `string | null`: String original quando contém texto após trim; null para texto vazio ou valores de outros tipos.

### `recordValue`
Lê um objeto estruturado de uma resposta desconhecida. Visibilidade: público.

#### Entrada
- `value: unknown` (valor ainda sem tipo confiável, que será validado ou normalizado segundo o contrato de saída desta função)

#### Retorno
- `Record<string, unknown>`: Objeto recebido quando não é null nem vetor; objeto vazio nos demais casos.

### `identifier`
Confere se o identificador recebido é inteiro positivo. Visibilidade: módulo.

#### Entrada
- `value: unknown` (valor ainda sem tipo confiável, que será validado ou normalizado segundo o contrato de saída desta função)

#### Retorno
- `value is number`: True quando o valor é um número inteiro seguro maior que zero; false caso contrário.

### `rows`
Lê e valida as linhas de uma coleção recebida. Visibilidade: módulo.

#### Entrada
- `value: unknown` (lista recebida da API, cujos itens devem ser objetos)

#### Retorno
- `Record<string, unknown>[]`: Vetor de objetos recebido; lança erro se não for vetor ou se algum item não for um objeto aceito.

### `parseOrganizations`
Valida as organizações retornadas para a tela administrativa. Visibilidade: público.

#### Entrada
- `value: unknown` (resposta da consulta administrativa de organizações)

#### Retorno
- `AdminOrganization[]`: Organizações administrativas validadas, com dados mascarados, situação, motivos e contadores; dados obrigatórios inválidos geram erro.

### `parseMembers`
Valida os integrantes retornados para a organização. Visibilidade: público.

#### Entrada
- `value: unknown` (resposta da consulta administrativa de integrantes da organização)

#### Retorno
- `AdminMember[]`: Lista validada com identificador, nome, e-mail e papel dos integrantes; dados obrigatórios inválidos geram erro.

### `parseResources`
Valida as métricas de memória, CPU e tempo de atividade. Visibilidade: público.

#### Entrada
- `value: unknown` (bloco de métricas de memória, CPU e processadores recebido da API)

#### Retorno
- `ResourceInfo`: Métricas normalizadas de memória e CPU, com null nas medidas ausentes ou inválidas.

### `parseStatus`
Valida a situação geral e dos subsistemas administrativos. Visibilidade: público.

#### Entrada
- `value: unknown` (resposta do monitoramento com situação geral e diagnósticos dos subsistemas)

#### Retorno
- `SystemStatus`: Situação geral, versão, tempo ativo, instante e diagnósticos de banco, rede e memória validados.

### `subsystem`
Lê e valida os dados de um subsistema no diagnóstico. Visibilidade: privado.

#### Entrada
- `data: Record<string, unknown>` (bloco de diagnóstico do subsistema, do qual serão lidos status e details)

#### Retorno
- `{ status: string | null; details: string | null; }`: Objeto com status e details como texto não vazio ou null.

### `parseReport`
Valida contagens e atividades recentes do relatório administrativo. Visibilidade: público.

#### Entrada
- `value: unknown` (resposta do relatório administrativo com contagens e atividades recentes)

#### Retorno
- `AdminReport`: Contagens administrativas e atividades recentes validadas; valores numéricos inválidos ficam null.

### `parseDetails`
Valida os detalhes do subsistema selecionado. Visibilidade: público.

#### Entrada
- `value: unknown` (resposta de detalhes do banco, API e recursos do servidor)

#### Retorno
- `SystemDetails`: Instante, dados de banco e API e recursos normalizados; lança erro quando os blocos essenciais não são objetos.

### `formatNumber`
Formata o número com separadores usados em português. Visibilidade: público.

#### Entrada
- `value: unknown` (medida numérica recebida da API, validada como finita e não negativa antes da formatação)
- `suffix?: string` (sufixo acrescentado ao texto)

#### Retorno
- `string`: Número em português com até duas casas decimais e sufixo; Indisponível para valor inválido.

### `formatPercent`
Formata a proporção como percentual legível. Visibilidade: público.

#### Entrada
- `value: unknown` (percentual esperado entre 0 e 100)

#### Retorno
- `string`: Percentual entre 0 e 100 formatado com o símbolo %, ou Indisponível fora dessa faixa ou para valor inválido.

### `formatBytes`
Converte a quantidade de bytes em unidade legível. Visibilidade: público.

#### Entrada
- `value: unknown` (tamanho em bytes, sujeito à validação numérica antes da formatação)

#### Retorno
- `string`: Tamanho formatado em MiB ou GiB, ou Indisponível para valor inválido.

### `formatUptime`
Converte o tempo de atividade em uma duração legível. Visibilidade: público.

#### Entrada
- `value: unknown` (tempo de execução em segundos, sujeito à validação numérica)

#### Retorno
- `string`: Tempo de execução em horas, minutos e segundos inteiros, ou Indisponível para valor inválido.

### `formatTimestamp`
Formata o instante de auditoria em data e hora. Visibilidade: público.

#### Entrada
- `value: unknown` (instante ou data e hora local recebidos da API)

#### Retorno
- `string`: Data e hora em português; data local sem fuso recebe a indicação servidor, e valor inválido recebe Horário indisponível.

### `apiError`
Converte a falha da API em uma mensagem legível para a tela administrativa. Visibilidade: público.

#### Entrada
- `res: Response` (resposta HTTP recebida)
- `text: string` (corpo textual da resposta HTTP de falha, que pode conter JSON com message)

#### Retorno
- `string`: Mensagem apropriada ao status HTTP, mensagem segura extraída do corpo ou aviso genérico quando não há texto aproveitável.

### `auditLabel`
Traduz o código da ação de auditoria para o rótulo apresentado. Visibilidade: público.

#### Entrada
- `action: string` (Ação solicitada ou registrada na auditoria)

#### Retorno
- `string`: Rótulo conhecido da ação de auditoria, ou Operação registrada para ação sem rótulo cadastrado.

## Tipo TypeScript `AdminOrganization`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `id` | `number` | Sim | Identificador da organização vista pelo administrador. |
| `name` | `string` | Sim | Nome da organização vista pelo administrador. |
| `accessKey` | `string` | Sim | Chave pública de acesso à organização, com prefixo #. |
| `ownerId` | `number \| null` | Sim | Identificador do dono da organização. |
| `ownerName` | `string` | Sim | Nome do dono da organização. |
| `ownerEmailMasked` | `string \| null` | Sim | E-mail do dono com parte dos caracteres ocultos. |
| `cnpjMasked` | `string \| null` | Sim | CNPJ com parte dos caracteres ocultos. |
| `approved` | `boolean` | Sim | Indica se a organização foi aprovada pelo administrador. |
| `status` | `string` | Sim | Situação da organização vista pelo administrador. |
| `moderationReason` | `string \| null` | Sim | Justificativa da decisão administrativa sobre a organização. |
| `createdAt` | `string \| null` | Sim | Instante de criação da organização vista pelo administrador. |
| `totalMembers` | `number \| null` | Sim | Quantidade total de integrantes consultados. |
| `totalCommittees` | `number \| null` | Sim | Quantidade total de comissões consultadas. |
| `resubmissionNote` | `string \| null` | Sim | Justificativa do responsável ao reenviar a organização. |
| `resubmittedAt` | `string \| null` | Sim | Instante de reenvio para análise. |

## Tipo TypeScript `AdminMember`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `userId` | `number` | Sim | Identificador da conta do integrante. |
| `name` | `string` | Sim | Nome do integrante. |
| `email` | `string` | Sim | E-mail do integrante da organização aberta no detalhe do administrador. |
| `role` | `string` | Sim | Papel da conta ou do vínculo. |

## Tipo TypeScript `SubsystemInfo`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `status` | `string \| null` | Sim | Situação do subsistema. |
| `details` | `string \| null` | Sim | Informações detalhadas da consulta. |

## Tipo TypeScript `ResourceInfo`

Herda as propriedades de `SubsystemInfo`. As propriedades herdadas da biblioteca não são redefinidas aqui.

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `totalMb` | `number \| null` | Sim | Memória total em megabytes. |
| `usedMb` | `number \| null` | Sim | Memória usada em megabytes. |
| `freeMb` | `number \| null` | Sim | Memória livre em megabytes. |
| `maxMb` | `number \| null` | Sim | Limite de memória em megabytes. |
| `processors` | `number \| null` | Sim | Quantidade de processadores disponíveis. |
| `usagePercent` | `number \| null` | Sim | Percentual de uso. |
| `processCpuPercent` | `number \| null` | Sim | Uso de CPU do processo em porcentagem. |

## Tipo TypeScript `SystemStatus`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `overallStatus` | `string` | Sim | Situação geral dos subsistemas. |
| `version` | `string \| null` | Sim | Identificador de versão do recurso. |
| `uptimeSeconds` | `number \| null` | Sim | Tempo de execução do servidor em segundos. |
| `timestamp` | `string \| null` | Sim | Data e hora do evento. |
| `database` | `SubsystemInfo` | Sim | Métricas e situação do banco de dados. |
| `network` | `SubsystemInfo` | Sim | Endereços e situação da rede do servidor. |
| `memory` | `ResourceInfo` | Sim | Métricas de memória da JVM. |

## Tipo TypeScript `AuditActivity`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `id` | `number` | Sim | Identificador do evento de auditoria. |
| `action` | `string` | Sim | Ação solicitada ou registrada na auditoria. |
| `executorName` | `string \| null` | Sim | Nome do executor da ação administrativa. |
| `executorEmailMasked` | `string \| null` | Sim | E-mail do executor com parte dos caracteres ocultos. |
| `sanitizedDetails` | `string \| null` | Sim | Detalhes da auditoria com dados pessoais ocultos. |
| `createdAt` | `string \| null` | Sim | Instante de criação do evento de auditoria. |

## Tipo TypeScript `AdminReport`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `totalUsers` | `number \| null` | Sim | Quantidade total de contas. |
| `verifiedUsers` | `number \| null` | Sim | Quantidade de contas com e-mail confirmado. |
| `totalOrganizations` | `number \| null` | Sim | Quantidade total de organizações. |
| `approvedOrganizations` | `number \| null` | Sim | Quantidade de organizações aprovadas. |
| `pendingOrganizations` | `number \| null` | Sim | Quantidade de organizações aguardando análise. |
| `totalCommittees` | `number \| null` | Sim | Quantidade total de comissões consultadas. |
| `totalAuditLogs` | `number \| null` | Sim | Quantidade total de eventos da auditoria. |
| `usersByRole` | `Record<string, unknown>` | Sim | Quantidade de usuários agrupada por papel. |
| `recentActivities` | `AuditActivity[]` | Sim | Eventos recentes da auditoria. |
| `generatedAt` | `string \| null` | Sim | Instante de geração. |

## Tipo TypeScript `SystemDetails`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `timestamp` | `string \| null` | Sim | Data e hora do evento. |
| `database` | `Record<string, unknown>` | Sim | Métricas e situação do banco de dados. |
| `api` | `Record<string, unknown>` | Sim | Informações ou endereço da API. |
| `resources` | `ResourceInfo` | Sim | Métricas dos recursos do servidor. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
