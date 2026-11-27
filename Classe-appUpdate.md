Regras de comparação da versão instalada com a anunciada e de validação da página da build no Expo.

**Camada:** Aplicativo (utilitário). **Arquivo:** [utils/appUpdate.ts](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/utils/appUpdate.ts#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `ANDROID_APPLICATION_ID` | `"com.anonymous.SpotMeetApp"` | Identificador esperado do aplicativo Android ao conferir uma atualização. |

## Métodos ou funções declarados

### `isExpoBuildPage`
Confere se o endereço é uma página válida de compilação do Expo. Visibilidade: público.

#### Entrada
- `value: unknown` (endereço candidato da página de instalação, ainda sem tipo confiável)

#### Retorno
- `value is string`: True quando a string corresponde ao endereço de build Expo permitido e não tem espaços externos; false caso contrário.

### `installedAndroidApp`
Obtém pacote, versão e número da compilação realmente instalados no Android. Visibilidade: público.

#### Entrada
- `input: { platform: string; development: boolean; environment: string; applicationId: string | null; version: string | null; build: string | null; }` (valor de entrada a interpretar)

#### Retorno
- `InstalledAndroidApp | null`: Identificador do pacote, versão e código da instalação Android, ou null quando a plataforma/dados não permitem a comparação.

### `availableAndroidUpdate`
Compara a versão oferecida com o aplicativo instalado e valida seu endereço de instalação. Visibilidade: público.

#### Entrada
- `value: unknown` (metadados da versão Android oferecida pela API, ainda sem validação de identidade, versão e link)
- `installed: InstalledAndroidApp` (dados da versão instalada)

#### Retorno
- `AndroidRelease | null`: Versão válida do mesmo aplicativo com código maior e versão não regressiva, ou null quando não há atualização aceitável.

## Tipo TypeScript `InstalledAndroidApp`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `applicationId` | `string` | Sim | Identificador do pacote Android. |
| `version` | `string` | Sim | Identificador de versão do recurso. |
| `versionCode` | `number` | Sim | Número da compilação Android. |

## Tipo TypeScript `AndroidRelease`

Herda as propriedades de `InstalledAndroidApp`. As propriedades herdadas da biblioteca não são redefinidas aqui.

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `downloadUrl` | `string` | Sim | Endereço público para obter a atualização. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
