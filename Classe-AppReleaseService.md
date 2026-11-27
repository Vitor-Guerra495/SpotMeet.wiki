Valida, na inicialização, as propriedades spotmeet.app.android.* e devolve a versão do APK anunciada.

**Camada:** API (service). **Arquivo:** [service/AppReleaseService.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/service/AppReleaseService.java#L10).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `APPLICATION_ID` | `String` | Identificador do pacote Android publicado pelo servidor. |
| `VERSION` | `Pattern` | Versão disponibilizada para atualização. |
| `BUILD_PAGE` | `Pattern` | Endereço da página da compilação disponibilizada para instalação. |
| `release` | `Optional<AndroidReleaseDTO>` | Versão disponível para instalação. |

## Métodos ou funções declarados

### `AppReleaseService`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
- `version: String` (identificador de versão do recurso)
- `versionCode: String` (número da compilação Android)
- `downloadUrl: String` (endereço público para obter a atualização)

#### Retorno
- `AppReleaseService`: Instância de `AppReleaseService` inicializada com as entradas indicadas nesta linha.

### `getAndroidRelease`
Obtém a versão Android configurada, deixando o resultado ausente quando não há oferta válida. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Optional<AndroidReleaseDTO>`: Optional com os metadados da versão Android configurada e validada; vazio se não houver configuração válida.

### `configuredRelease`
Monta a versão Android disponibilizada pelo servidor a partir dos valores configurados. Visibilidade: privado.

#### Entrada
- `version: String` (identificador de versão do recurso)
- `versionCode: String` (número da compilação Android)
- `downloadUrl: String` (endereço público para obter a atualização)

#### Retorno
- `Optional<AndroidReleaseDTO>`: Optional com applicationId, versão, código e URL de download; vazio para configuração ausente ou fora dos formatos/limites aceitos.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
