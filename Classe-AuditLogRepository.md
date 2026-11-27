Acesso à tabela audit_logs (save, count, findTop100ByOrderByCreatedAtDesc, deleteAllExceptAdminLogs).

**Camada:** API (repository). **Arquivo:** [repository/AuditLogRepository.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/repository/AuditLogRepository.java#L13).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

### `findByUserIdOrderByCreatedAtDesc`
Consulta registros de `AuditLog`, filtrando por identificador da conta de usuário; ordena por instante de criação em ordem decrescente. Visibilidade: público.

#### Entrada
- `userId: Long` (identificador da conta de usuário)

#### Retorno
- `List<AuditLog>`: Lista de registros de auditoria da pessoa, do mais recente para o mais antigo; vazia quando não há correspondências.

### `findByActionOrderByCreatedAtDesc`
Consulta registros de `AuditLog`, filtrando por ação solicitada ou registrada na auditoria; ordena por instante de criação em ordem decrescente. Visibilidade: público.

#### Entrada
- `action: String` (ação solicitada ou registrada na auditoria)

#### Retorno
- `List<AuditLog>`: Lista de registros da ação recebida, do mais recente para o mais antigo; vazia quando não há correspondências.

### `findByPeriod`
Consulta eventos de auditoria dentro do intervalo de datas informado. Visibilidade: público.

#### Entrada
- `start: LocalDateTime` (início do intervalo)
- `end: LocalDateTime` (fim do intervalo)

#### Retorno
- `List<AuditLog>`: Lista de registros entre início e fim inclusivos, por criação decrescente; vazia quando não há correspondências.

### `findTop100ByOrderByCreatedAtDesc`
Consulta os cem eventos de auditoria mais recentes. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `List<AuditLog>`: Lista de até cem registros de auditoria mais recentes; vazia quando não há correspondências.

### `deleteAllExceptAdminLogs`
Exclui os registros de auditoria não preservados para o administrador executor do reset. Visibilidade: público.

#### Entrada
- `adminId: Long` (identificador do administrador preservado pelo reset)

#### Retorno
- `void`: sem valor de retorno.

## Operações herdadas usadas nas sequências

A interface herda as operações do Spring Data JPA. T é `AuditLog`, ID é `Long` e S é um subtipo de T. Não são métodos reimplementados pelo serviço.

| Operação herdada | Entradas | Saída |
|---|---|---|
| `save` | `entity: S`: instância de `AuditLog` a inserir ou atualizar. | `S`: entidade persistida, incluindo o identificador atribuído quando aplicável. |
| `saveAll` | `entities: Iterable<S>`: conjunto de entidades a inserir ou atualizar. | `List<S>`: entidades resultantes da persistência. |
| `findById` | `id: Long`: identificador de `AuditLog` procurado. | `Optional<AuditLog>`: entidade encontrada, ou Optional vazio quando não existe. |
| `delete` | `entity: AuditLog`: entidade cujo registro será removido. | `void`: sem valor de retorno; remove o registro indicado. |
| `deleteAll` | `entities: Iterable<? extends AuditLog>`: entidades a remover; sem argumento, abrange todos os registros dessa entidade. | `void`: sem valor de retorno após a exclusão solicitada. |
| `deleteAllInBatch` | Nenhuma entrada: abrange todos os registros de `AuditLog`. | `void`: sem valor de retorno; executa a exclusão em lote. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
