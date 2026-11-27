Lançada ao atingir o limite; carrega o tempo de espera usado no 429.

**Camada:** API (exceção). **Arquivo:** [exception/TooManyAttemptsException.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/exception/TooManyAttemptsException.java#L3).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `retryAfterSeconds` | `long` | Segundos restantes do bloqueio temporário. |

## Métodos ou funções declarados

### `TooManyAttemptsException`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
- `retryAfterSeconds: long` (Segundos restantes do bloqueio temporário)

#### Retorno
- `TooManyAttemptsException`: Instância de `TooManyAttemptsException` inicializada com as entradas indicadas nesta linha.

### `getRetryAfterSeconds`
Retorna o campo `retryAfterSeconds`: segundos restantes do bloqueio temporário. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `long`: Segundos restantes do bloqueio temporário.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
