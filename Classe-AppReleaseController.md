Rota pública GET /api/app/android-release, que responde 200 com a versão anunciada ou 204.

**Camada:** API (controller). **Arquivo:** [controller/AppReleaseController.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/controller/AppReleaseController.java#L12).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `releases` | `AppReleaseService` | Dependência `AppReleaseService`: Valida, na inicialização, as propriedades spotmeet.app.android.* e devolve a versão do APK anunciada. |

## Métodos ou funções declarados

### `AppReleaseController`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
- `releases: AppReleaseService` (Dependência `AppReleaseService`: Valida, na inicialização, as propriedades spotmeet.app.android.* e devolve a versão do APK anunciada)

#### Retorno
- `AppReleaseController`: Instância de `AppReleaseController` inicializada com as entradas indicadas nesta linha.

### `androidRelease`
Recebe GET no caminho `/android-release` do controller, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `ResponseEntity<AndroidReleaseDTO>`: HTTP 200 com AndroidReleaseDTO quando há publicação Android válida; caso contrário, HTTP 204 sem corpo. Ambos usam Cache-Control: no-store.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
