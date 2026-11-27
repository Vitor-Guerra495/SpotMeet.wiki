Disponibilidade da biometria, confirmação do aparelho, leitura, gravação e remoção da sessão guardada (armazenamento seguro e local) e da preferência mantida entre a troca de senha e o próximo login.

**Camada:** Aplicativo (utilitário). **Arquivo:** [utils/biometricSession.ts](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/utils/biometricSession.ts#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `BIOMETRIC_DELAYS` | `typeof BIOMETRIC_DELAYS` | Prazos oferecidos para exigir novamente o desbloqueio biométrico. |

## Métodos ou funções declarados

### `enqueue`
Serializa operações no armazenamento seguro para evitar gravações fora de ordem. Visibilidade: módulo.

Genéricos: `T`.

#### Entrada
- `operation: () => Promise<T>` (operação a executar)

#### Retorno
- `Promise<T>`: Resultado T da tarefa, cuja execução começa após a operação anterior da fila terminar.

### `isBiometricDelay`
Confere se o prazo recebido é uma das opções de bloqueio oferecidas. Visibilidade: público.

#### Entrada
- `value: unknown` (intervalo de bloqueio a conferir entre as opções permitidas)

#### Retorno
- `value is number`: True quando o número pertence às opções de intervalo de bloqueio oferecidas pelo aplicativo.

### `needsBiometricLock`
Avalia se o tempo em segundo plano exige novo desbloqueio. Visibilidade: público.

#### Entrada
- `delay: number` (Prazo configurado para exigir novamente o desbloqueio biométrico)
- `backgroundAt: number` (instante em que o aplicativo foi para segundo plano)
- `now: number` (instante de referência usado no cálculo)

#### Retorno
- `boolean`: True para intervalo inválido, relógio anterior à saída ou tempo decorrido maior ou igual ao intervalo configurado.

### `parseBiometricConfig`
Valida as preferências de habilitação e prazo do bloqueio biométrico. Visibilidade: público.

#### Entrada
- `raw: string | null` (valor ainda não validado ou normalizado)

#### Retorno
- `BiometricConfig | null`: Configuração biométrica validada, ou null para dados ausentes/inválidos.

### `parseBiometricSession`
Valida os dados de usuário, token e servidor lidos do armazenamento seguro. Visibilidade: público.

#### Entrada
- `raw: string | null` (valor ainda não validado ou normalizado)
- `config: BiometricConfig` (configuração recebida)

#### Retorno
- `StoredBiometricSession | null`: Sessão armazenável com token, identificação da conta e servidor validados, ou null quando os dados não são aceitos.

### `getBiometricAvailability`
Confere hardware, credenciais cadastradas e disponibilidade da autenticação nativa. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<BiometricAvailability>`: Indicador de disponibilidade e mensagem explicativa, conforme suporte da plataforma e credenciais nativas cadastradas.

### `unavailable`
Monta a resposta que explica por que a autenticação nativa está indisponível. Visibilidade: privado.

#### Entrada
- `message: string` (Mensagem apresentada ou enviada)

#### Retorno
- `{ available: boolean; message: string; }`: Objeto com available=false e a mensagem recebida para explicar a indisponibilidade.

### `authenticateBiometricDevice`
Solicita digital, rosto ou credencial do aparelho e trata cancelamentos e indisponibilidade. Visibilidade: público.

#### Entrada
- `enabling: boolean` (indicação de autenticação solicitada para ativar a biometria)
- `devicePassword?: boolean` (permissão para usar a credencial do aparelho)

#### Retorno
- `Promise<boolean>`: Indicador success devolvido pela autenticação nativa; false quando a autenticação não é concluída com sucesso.

### `readBiometricConfig`
Lê as preferências de bloqueio salvas no aparelho. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<BiometricConfig | null>`: Configuração validada do armazenamento seguro, ou null quando ausente ou não aproveitável.

### `readBiometricSession`
Lê e valida a sessão guardada no armazenamento seguro. Visibilidade: público.

#### Entrada
- `config: BiometricConfig` (configuração recebida)

#### Retorno
- `Promise<StoredBiometricSession | null>`: Sessão validada do armazenamento seguro, ou null quando ausente ou não aproveitável.

### `saveBiometricSession`
Grava a sessão atual no armazenamento seguro para as próximas aberturas. Visibilidade: público.

#### Entrada
- `session: StoredBiometricSession` (usuário, token e servidor da sessão autenticada)
- `config: BiometricConfig` (configuração recebida)
- `isCurrent: () => boolean` (função que verifica se a operação ainda pertence à sessão atual)

#### Retorno
- `Promise<boolean>`: True quando configuração e sessão foram gravadas mantendo o contexto válido; false quando a versão do armazenamento ou a sessão fica desatualizada.

### `current`
Confere se a gravação ou remoção ainda pertence à operação válida antes de alterar o armazenamento seguro. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: True quando a gravação ou remoção ainda pertence à operação válida antes de alterar o armazenamento seguro; false caso contrário.

### `saveBiometricRearm`
Guarda os dados necessários para rearmar a proteção após a troca de senha. Visibilidade: público.

#### Entrada
- `rearm: BiometricRearm` (dados necessários para rearmar a proteção após troca de senha)

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `takeBiometricRearm`
Lê e consome a informação de rearme pendente. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<BiometricRearm | null>`: Dados válidos do rearme pendente ou null; a leitura consome o sinal armazenado.

### `clearBiometricSession`
Remove a configuração e a sessão biométrica protegida; o sinal de rearme é consumido separadamente. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<boolean>`: True quando todas as remoções de configuração e sessão terminaram com sucesso; false se alguma rejeitou.

## Tipo TypeScript `BiometricConfig`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `apiBaseUrl` | `string` | Sim | Endereço base da API usada pela sessão. |
| `delay` | `number` | Sim | Prazo configurado para exigir novamente o desbloqueio biométrico. |

## Tipo TypeScript `StoredBiometricSession`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `token` | `string` | Sim | Token JWT da sessão SpotMeet. |
| `userId` | `number` | Sim | Identificador da conta de usuário. |
| `apiBaseUrl` | `string` | Sim | Endereço base da API usada pela sessão. |

## Tipo TypeScript `BiometricAvailability`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `available` | `boolean` | Sim | Disponibilidade do recurso no aparelho. |
| `message` | `string` | Sim | Mensagem apresentada ou enviada. |

## Tipo TypeScript `BiometricRearm`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `userId` | `number` | Sim | Identificador da conta de usuário. |
| `apiBaseUrl` | `string` | Sim | Endereço base da API usada pela sessão. |
| `delay` | `number` | Sim | Prazo configurado para exigir novamente o desbloqueio biométrico. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
