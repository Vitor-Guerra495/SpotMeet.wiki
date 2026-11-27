Exibição da lista de presença gerada.

**Camada:** Aplicativo (componente). **Arquivo:** [components/meetings/AttendanceListView.tsx](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/components/meetings/AttendanceListView.tsx#L1).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

### `registeredBy`
Monta o texto de quem registrou a entrada ou saída do participante. Visibilidade: módulo.

#### Entrada
- `name: string | null` (nome de exibição)
- `owner: string` (conta proprietária da organização)

#### Retorno
- `string`: Complemento identificando quem registrou a presença quando difere do participante; texto vazio quando não há diferença ou nome.

### `AttendanceListView`
Exibição da lista de presença gerada. Visibilidade: público.

#### Entrada
- `{ list }: Props` (dados e callbacks de entrada de `AttendanceListView`, detalhados na ficha do tipo Props desta unidade)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `color`
Escolhe a cor da situação de presença apresentada na linha. Visibilidade: privado.

#### Entrada
- `row: AttendanceRow` (registro da linha apresentada)

#### Retorno
- `string`: Cor de perigo para ausente, sucesso para presente e alerta para saída não registrada.

## Tipo TypeScript `Props`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `list` | `AttendanceList` | Sim | Lista de dados que será apresentada. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
