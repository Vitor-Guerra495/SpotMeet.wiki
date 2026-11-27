PASSWORD_REGEX, isValidEmail e normalizeEmail, isValidOtp e normalizeOtp, isValidName e normalizeName.

**Camada:** Aplicativo (utilitário). **Arquivo:** [utils/validators.ts](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/utils/validators.ts#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `PASSWORD_REGEX` | `RegExp` | Expressão que exige tamanho mínimo, maiúscula, minúscula e número na senha. |
| `EMAIL_REGEX` | `RegExp` | Expressão que valida o formato aceito de endereço de e-mail. |
| `OTP_LENGTH` | `6` | Quantidade de dígitos exigida no código de verificação. |
| `OTP_REGEX` | `RegExp` | Expressão que aceita somente o código numérico completo. |
| `NAME_MIN_LENGTH` | `2` | Quantidade mínima de caracteres do nome do usuário. |
| `NAME_MAX_LENGTH` | `100` | Quantidade máxima de caracteres do nome do usuário. |

## Métodos ou funções declarados

### `checkPasswordRules`
Avalia tamanho, letra maiúscula, minúscula e número da senha e devolve o resultado por regra. Visibilidade: público.

#### Entrada
- `password: string` (senha informada)

#### Retorno
- `PasswordRulesResult`: Indicadores de comprimento mínimo, maiúscula, minúscula e dígito; valid é true somente quando todos são atendidos.

### `normalizeEmail`
Remove espaços externos do endereço de e-mail. Visibilidade: público.

#### Entrada
- `email: string` (e-mail digitado num formulário do aplicativo)

#### Retorno
- `string`: Endereço sem caracteres invisíveis específicos e espaços externos, convertido para minúsculas.

### `isValidEmail`
Confere o formato do endereço de e-mail aceito pelo sistema. Visibilidade: público.

#### Entrada
- `email: string` (e-mail digitado num formulário do aplicativo)

#### Retorno
- `boolean`: True quando o e-mail normalizado satisfaz o padrão de formato e limites; false caso contrário.

### `normalizeOtp`
Mantém somente os dígitos permitidos no código de verificação. Visibilidade: público.

#### Entrada
- `code: string` (código de verificação informado)

#### Retorno
- `string`: Somente os primeiros seis dígitos ASCII do texto recebido.

### `isValidOtp`
Confere se o código contém exatamente os dígitos exigidos. Visibilidade: público.

#### Entrada
- `code: string` (código de verificação informado)

#### Retorno
- `boolean`: True somente quando o texto possui exatamente seis dígitos ASCII.

### `normalizeName`
Remove os espaços das extremidades do nome. Visibilidade: público.

#### Entrada
- `name: string` (nome de exibição)

#### Retorno
- `string`: Nome sem espaços nas extremidades, preservando os espaços internos.

### `isValidName`
Confere conteúdo e tamanho do nome do usuário. Visibilidade: público.

#### Entrada
- `name: string` (nome de exibição)

#### Retorno
- `boolean`: True quando o nome aparado tem de 2 a 100 caracteres.

## Tipo TypeScript `PasswordRulesResult`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `hasMinLength` | `boolean` | Sim | Senha com o tamanho mínimo exigido. |
| `hasUppercase` | `boolean` | Sim | Senha com letra maiúscula. |
| `hasLowercase` | `boolean` | Sim | Senha com letra minúscula. |
| `hasNumber` | `boolean` | Sim | Senha com número. |
| `valid` | `boolean` | Sim | Indicação de valor válido. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
