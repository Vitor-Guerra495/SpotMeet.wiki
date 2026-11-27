Define o executor emailExecutor (uma thread e fila de 20 envios).

**Camada:** API (configuração). **Arquivo:** [config/EmailAsyncConfig.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/config/EmailAsyncConfig.java#L12).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `log` | `Logger` | Registrador de eventos e falhas do servidor. |

## Métodos ou funções declarados

### `emailExecutor`
Configura o executor usado para entregar e-mails fora da requisição HTTP. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `ThreadPoolTaskExecutor`: Executor configurado para uma thread de envio e fila de vinte tarefas, registrado como bean.

### `getAsyncUncaughtExceptionHandler`
Fornece o tratamento que registra falhas de tarefas assíncronas sem expor conteúdo sensível. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `AsyncUncaughtExceptionHandler`: Callback que registra aviso quando uma execução assíncrona sem retorno lança uma exceção não tratada.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
