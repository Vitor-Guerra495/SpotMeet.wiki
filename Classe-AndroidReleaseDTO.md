Resposta da versão do APK anunciada: applicationId, version, versionCode e downloadUrl.

**Camada:** API (dto). **Arquivo:** [dto/AndroidReleaseDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/AndroidReleaseDTO.java#L3).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `applicationId` | `String` | Identificador do pacote Android. |
| `version` | `String` | Identificador de versão do recurso. |
| `versionCode` | `int` | Número da compilação Android. |
| `downloadUrl` | `String` | Endereço público para obter a atualização. |

## Métodos ou funções declarados

### `applicationId`
Devolve identificador do pacote Android. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Identificador do pacote Android.

### `version`
Devolve identificador de versão do recurso. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Identificador de versão do recurso.

### `versionCode`
Devolve número da compilação Android. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `int`: Número da compilação Android.

### `downloadUrl`
Devolve endereço público para obter a atualização. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Endereço público para obter a atualização.

O Java também fornece o construtor canônico, equals, hashCode e toString do record. A ficha enumera os acessores e as operações próprias, sem repetir os métodos padrão de Object.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
