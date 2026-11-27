Padrão da chave de acesso e normalização de espaços de nome, chave e CNPJ, compartilhados pelo DTO, pelo serviço e pelo banco.

**Camada:** API (dto). **Arquivo:** [dto/ValidationPatterns.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/ValidationPatterns.java#L6).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `EMAIL` | `String` | Expressão de validação do endereço de e-mail. |
| `OTP` | `String` | Expressão de validação dos seis dígitos do código. |
| `NAME_WHITESPACE` | `String` | Expressão usada para normalizar espaços no nome. |
| `ORGANIZATION_ACCESS_KEY` | `String` | Expressão dos caracteres permitidos na chave da organização. |
| `COMMITTEE_NAME` | `String` | Expressão dos caracteres permitidos no nome da comissão. |
| `ORGANIZATION_WHITESPACE` | `String` | Expressão que identifica espaços repetidos no nome da organização. |
| `ORGANIZATION_SPACES` | `Pattern` | Expressão de espaços usada na normalização da organização. |
| `ORGANIZATION_EDGES` | `Pattern` | Expressão que remove espaços das extremidades do nome da organização. |

## Métodos ou funções declarados

### `normalizeOrganizationName`
Remove espaços externos e agrupa espaços internos do nome da organização. Visibilidade: público, estático.

#### Entrada
- `value: String` (nome de organização ou comissão a aparar e normalizar quanto aos espaços)

#### Retorno
- `String`: Texto com grupos dos espaços reconhecidos substituídos por um espaço e extremidades aparadas; preserva null.

### `normalizeOrganizationValue`
Normaliza o valor usado na comparação de nomes ou chaves de organizações. Visibilidade: público, estático.

#### Entrada
- `value: String` (nome ou chave de organização a normalizar para comparação de duplicidade)

#### Retorno
- `String`: Texto sem os espaços reconhecidos nas extremidades, preservando os espaços internos; preserva null.

### `ValidationPatterns`
Inicializa a instância com os argumentos declarados. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `ValidationPatterns`: Instância de `ValidationPatterns` inicializada com as entradas indicadas nesta linha.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
