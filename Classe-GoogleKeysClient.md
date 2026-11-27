Obtém as chaves públicas usadas para conferir a assinatura do token de identidade do Google.

**Camada:** API (service). **Arquivo:** [service/GoogleKeysClient.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/service/GoogleKeysClient.java#L8).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `KEYS_URL` | `String` | Endereço público das chaves de assinatura do Google. |
| `http` | `RestClient` | Configuração das regras de segurança HTTP. |

## Métodos ou funções declarados

### `fetch`
Consulta as chaves públicas de assinatura do Google e converte a resposta para a estrutura usada na validação do token. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `JsonNode`: Árvore JSON com as chaves públicas do Google; pode ser null se a resposta não tiver corpo. Falhas HTTP são propagadas.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
