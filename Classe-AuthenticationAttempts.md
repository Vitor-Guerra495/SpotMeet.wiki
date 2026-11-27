Limita as tentativas de login e de confirmação por e-mail (10 falhas em 15 minutos) e lança TooManyAttemptsException.

**Camada:** API (segurança). **Arquivo:** [security/AuthenticationAttempts.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/security/AuthenticationAttempts.java#L16).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `MAX_FAILURES` | `int` | Quantidade de falhas consecutivas que inicia a pausa de autenticação. |
| `WINDOW_MILLIS` | `long` | Duração da janela e do bloqueio de tentativas, em milissegundos. |
| `CLEANUP_MILLIS` | `long` | Intervalo de limpeza dos controles de tentativas expirados. |
| `windows` | `Map<Key, Window>` | Controles de tentativas agrupados por conta e finalidade. |
| `ticker` | `LongSupplier` | Contador que provoca atualização periódica. |
| `capacity` | `int` | Quantidade máxima de controles de tentativas mantidos em memória. |
| `nextCleanup` | `long` | Instante previsto para limpar controles de tentativas expirados. |

## Métodos ou funções declarados

### `AuthenticationAttempts`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `AuthenticationAttempts`: Instância de `AuthenticationAttempts` inicializada com as entradas indicadas nesta linha.

### `AuthenticationAttempts`
Inicializa a instância com os argumentos declarados. Visibilidade: pacote.

#### Entrada
- `ticker: LongSupplier` (Contador que provoca atualização periódica)
- `capacity: int` (Quantidade máxima de controles de tentativas mantidos em memória)

#### Retorno
- `AuthenticationAttempts`: Instância de `AuthenticationAttempts` inicializada com as entradas indicadas nesta linha.

### `verify`
Executa a verificação sob controle de tentativas; limpa falhas no sucesso ou aplica pausa ao alcançar o limite. Visibilidade: público.

Genéricos: `T`.

#### Entrada
- `purpose: Purpose` (finalidade da verificação para separar os limites de tentativas)
- `identity: String` (identidade da conta cujo limite é verificado)
- `verification: Supplier<T>` (função que confere a senha ou o código)

#### Retorno
- `T`: O próprio resultado T produzido pelo Supplier quando a verificação tem sucesso, inclusive null se o Supplier o devolver; falhas são propagadas ou convertidas em bloqueio temporário.

### `begin`
Obtém o controle da conta e finalidade e recusa a tentativa quando a pausa ainda está vigente. Visibilidade: privado.

#### Entrada
- `key: Key` (chave usada para identificar ou consultar o valor)

#### Retorno
- `Window`: Janela de tentativas da chave, com uma tentativa em andamento reservada; lança exceção se não houver capacidade ou a chave estiver bloqueada.

### `succeeded`
Zera o histórico de falhas da finalidade após verificação correta. Visibilidade: privado.

#### Entrada
- `window: Window` (controle das falhas e do prazo da pausa)

#### Retorno
- `void`: sem valor de retorno.

### `failed`
Incrementa a contagem de falhas e inicia o bloqueio de quinze minutos na décima tentativa incorreta. Visibilidade: privado.

#### Entrada
- `window: Window` (controle das falhas e do prazo da pausa)

#### Retorno
- `long`: Segundos restantes de bloqueio após registrar a falha; zero quando não há bloqueio ativo.

### `release`
Libera o controle de concorrência usado na tentativa. Visibilidade: privado.

#### Entrada
- `window: Window` (controle das falhas e do prazo da pausa)

#### Retorno
- `void`: sem valor de retorno.

### `resetExpired`
Reinicia a contagem ou a pausa quando o prazo termina. Visibilidade: privado, estático.

#### Entrada
- `window: Window` (controle das falhas e do prazo da pausa)
- `now: long` (instante de referência usado no cálculo)

#### Retorno
- `void`: sem valor de retorno.

### `seconds`
Converte o tempo restante em segundos para o cabeçalho Retry-After. Visibilidade: privado, estático.

#### Entrada
- `millis: long` (duração em milissegundos)

#### Retorno
- `long`: Milissegundos convertidos para segundos com arredondamento para cima, com mínimo de um segundo.

## Tipo interno `AuthenticationAttempts.Purpose`

Tipo de verificação controlada: login, senha atual, códigos de confirmação, de recuperação e de troca de e-mail.

**Camada:** API (segurança). **Arquivo:** [security/AuthenticationAttempts.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/security/AuthenticationAttempts.java#L18).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `LOGIN` | `Purpose` | Controle de tentativas de login por senha. |
| `CURRENT_PASSWORD` | `Purpose` | Controle da conferência da senha atual nas configurações. |
| `EMAIL_VERIFICATION` | `Purpose` | Controle da confirmação do cadastro por código. |
| `RECOVERY` | `Purpose` | Controle do código de recuperação de senha. |
| `CURRENT_EMAIL` | `Purpose` | Controle do código enviado ao e-mail atual na troca de endereço. |
| `NEW_EMAIL` | `Purpose` | Controle do código enviado ao endereço novo. |

### Métodos ou funções declarados

Sem operações declaradas nesta unidade.

## Tipo interno `AuthenticationAttempts.Key`

Chave da contagem de falhas: o tipo de verificação e a identidade (e-mail ou conta).

**Camada:** API (segurança). **Arquivo:** [security/AuthenticationAttempts.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/security/AuthenticationAttempts.java#L107).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `purpose` | `Purpose` | Finalidade da verificação para separar os limites de tentativas. |
| `identity` | `String` | Identidade da conta cujo limite é verificado. |

### Métodos ou funções declarados

#### `purpose`
Devolve finalidade da verificação para separar os limites de tentativas. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `Purpose`: Finalidade da verificação para separar os limites de tentativas.

#### `identity`
Devolve identidade da conta cujo limite é verificado. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Identidade da conta cujo limite é verificado.

O Java também fornece o construtor canônico, equals, hashCode e toString do record. A ficha enumera os acessores e as operações próprias, sem repetir os métodos padrão de Object.

## Tipo interno `AuthenticationAttempts.Window`

Falhas, verificações em andamento e início da janela de contagem de uma chave.

**Camada:** API (segurança). **Arquivo:** [security/AuthenticationAttempts.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/security/AuthenticationAttempts.java#L109).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `failures` | `int` | Quantidade de tentativas incorretas acumuladas. |
| `pending` | `int` | Quantidade de verificações de autenticação em andamento nessa janela de controle de tentativas. |
| `startedAt` | `long` | Instante de início da janela de tentativas. |
| `lastUsed` | `long` | Instante do último acesso ao controle de tentativas. |
| `blockedUntil` | `long` | Instante até o qual a conta permanece bloqueada. |

### Métodos ou funções declarados

#### `Window`
Inicializa a instância com os argumentos declarados. Visibilidade: pacote.

##### Entrada
- `now: long` (instante de referência usado no cálculo)

##### Retorno
- `Window`: Instância de `Window` inicializada com as entradas indicadas nesta linha.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
