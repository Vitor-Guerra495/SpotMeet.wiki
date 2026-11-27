PickProfilePhoto: abre a Galeria ou a Câmera e prepara o JPEG quadrado de até 512 pixels.

**Camada:** Aplicativo (utilitário). **Arquivo:** [utils/profilePhotoPicker.ts](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/utils/profilePhotoPicker.ts#L1).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

### `releaseDraftPhoto`
Remove o arquivo temporário do rascunho de foto quando ele deixa de ser usado. Visibilidade: público.

#### Entrada
- `photo: DraftPhoto | null` (foto de perfil)

#### Retorno
- `void`: sem valor de retorno.

### `pickProfilePhoto`
Abre câmera ou galeria, permite recorte e produz o JPEG reduzido usado como rascunho da foto. Visibilidade: público.

#### Entrada
- `source: PhotoSource` (origem da imagem ou dos dados recebidos)
- `isCurrent?: () => boolean` (função que verifica se a operação ainda pertence à sessão atual)

#### Retorno
- `Promise<DraftPhoto | null>`: Rascunho da imagem selecionada e preparada em JPEG, ou null quando a seleção não produz uma foto.

## Tipo TypeScript `PhotoSource`

`PhotoSource = 'camera' | 'library'`

## Tipo TypeScript `DraftPhoto`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `uri` | `string` | Sim | Endereço local do arquivo. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
