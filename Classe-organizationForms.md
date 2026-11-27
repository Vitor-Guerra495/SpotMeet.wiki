Normaliza e valida nome e chave de organização (validateOrganizationName, validateAccessKey, normalizeAccessKey) e filtra por busca (matchesSearch).

**Camada:** Aplicativo (utilitário). **Arquivo:** [utils/organizationForms.ts](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/utils/organizationForms.ts#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `ACCESS_KEY_PATTERN` | `RegExp` | Expressão que valida os caracteres da chave de acesso da organização. |
| `COMMITTEE_NAME_PATTERN` | `RegExp` | Expressão que valida os caracteres do nome da comissão. |

## Métodos ou funções declarados

### `normalizeOrganizationName`
Remove espaços externos e agrupa espaços internos do nome da organização. Visibilidade: público.

#### Entrada
- `value: string` (nome de organização ou comissão digitado no formulário)

#### Retorno
- `string`: Texto com sequências de espaços e separadores Unicode reduzidas a um espaço e sem espaços nas extremidades.

### `validateOrganizationName`
Confere conteúdo e tamanho do nome da organização antes do envio. Visibilidade: público.

#### Entrada
- `value: string` (nome da organização a conferir após normalizar espaços)

#### Retorno
- `true | string`: True para nome normalizado não vazio com até 255 caracteres; mensagem de validação nos demais casos.

### `validateAccessKey`
Confere formato e tamanho da chave de acesso da organização. Visibilidade: público.

#### Entrada
- `value: string` (chave de acesso da organização digitada no formulário)

#### Retorno
- `true | string`: True para chave normalizada com # seguido de 2 a 50 caracteres permitidos; mensagem de validação caso contrário.

### `normalizeAccessKey`
Normaliza a chave, mantendo o prefixo # usado pelo sistema. Visibilidade: público.

#### Entrada
- `value: string` (chave digitada, com ou sem # inicial)

#### Retorno
- `string`: Chave aparada com um # inicial, ou texto vazio quando não existe conteúdo após retirar o # informado.

### `validateCommitteeName`
Confere formato e tamanho do nome da comissão. Visibilidade: público.

#### Entrada
- `value: string` (nome da comissão a conferir quanto a comprimento e caracteres permitidos)

#### Retorno
- `true | string`: True para nome normalizado de 2 a 50 caracteres permitidos; mensagem de validação caso contrário.

### `matchesSearch`
Compara o termo pesquisado aos textos normalizados, sem diferenciar acentos e maiúsculas. Visibilidade: público.

#### Entrada
- `query: string` (texto usado na pesquisa)
- `values: string[]` (valores usados na seleção ou atualização)

#### Retorno
- `boolean`: True se algum texto contém a consulta normalizada, sem diferenciar maiúsculas de minúsculas.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
