Valida a resposta da foto de perfil (parseProfilePhoto): conta, versão e imagem JPEG em Base64 de até 1 MB.

**Camada:** Aplicativo (utilitário). **Arquivo:** [utils/profilePhotoData.ts](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/utils/profilePhotoData.ts#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `MAX_PHOTO_BYTES` | `number` | Limite de tamanho da foto em bytes. |

## Métodos ou funções declarados

### `parseProfilePhoto`
Valida conta, versão e imagem JPEG em Base64 da resposta da foto. Visibilidade: público.

#### Entrada
- `value: unknown` (resposta de foto da API a conferir contra o usuário esperado)
- `userId: number | null` (identificador da conta de usuário)

#### Retorno
- `ProfilePhotoData`: Dados da foto confirmados para o usuário esperado, com versão e JPEG em Base64; lança erro quando a resposta é inválida.

## Tipo TypeScript `ProfilePhotoData`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `userId` | `number` | Sim | Identificador da conta de usuário. |
| `imageBase64` | `string \| null` | Sim | Imagem JPEG codificada em Base64. |
| `version` | `string \| null` | Sim | Identificador de versão do recurso. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
