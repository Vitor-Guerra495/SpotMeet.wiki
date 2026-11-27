Acesso à tabela poll_votes: votos das votações da reunião e voto de uma pessoa numa votação, para conferir o voto anterior e trocá-lo.

**Camada:** API (repository). **Arquivo:** [repository/PollVoteRepository.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/repository/PollVoteRepository.java#L11).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

### `findByPollIdInOrderByVotedAtAsc`
Consulta registros de `PollVote`, filtrando por identificador da votação; ordena por instante do voto em ordem crescente. Visibilidade: público.

#### Entrada
- `pollIds: Collection<Long>` (identificadores das votações)

#### Retorno
- `List<PollVote>`: Lista de votos das votações recebidas, por instante de voto crescente; vazia quando não há correspondências.

### `findByPollIdAndUserId`
Consulta registros de `PollVote`, filtrando por identificador da votação, identificador da conta de usuário. Visibilidade: público.

#### Entrada
- `pollId: Long` (identificador da votação)
- `userId: Long` (identificador da conta de usuário)

#### Retorno
- `Optional<PollVote>`: Voto identificado por participante, escolha e justificativa opcional da abstenção; a ausência representa recurso não encontrado ou operação sem resultado.

## Operações herdadas usadas nas sequências

A interface herda as operações do Spring Data JPA. T é `PollVote`, ID é `Long` e S é um subtipo de T. Não são métodos reimplementados pelo serviço.

| Operação herdada | Entradas | Saída |
|---|---|---|
| `save` | `entity: S`: instância de `PollVote` a inserir ou atualizar. | `S`: entidade persistida, incluindo o identificador atribuído quando aplicável. |
| `saveAll` | `entities: Iterable<S>`: conjunto de entidades a inserir ou atualizar. | `List<S>`: entidades resultantes da persistência. |
| `findById` | `id: Long`: identificador de `PollVote` procurado. | `Optional<PollVote>`: entidade encontrada, ou Optional vazio quando não existe. |
| `delete` | `entity: PollVote`: entidade cujo registro será removido. | `void`: sem valor de retorno; remove o registro indicado. |
| `deleteAll` | `entities: Iterable<? extends PollVote>`: entidades a remover; sem argumento, abrange todos os registros dessa entidade. | `void`: sem valor de retorno após a exclusão solicitada. |
| `deleteAllInBatch` | Nenhuma entrada: abrange todos os registros de `PollVote`. | `void`: sem valor de retorno; executa a exclusão em lote. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
