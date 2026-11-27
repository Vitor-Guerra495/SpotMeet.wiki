Folha para designar o presidente da comissão.

**Camada:** Aplicativo (componente). **Arquivo:** [components/meetings/PresidentSheet.tsx](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/components/meetings/PresidentSheet.tsx#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `members` | `CommitteeMemberRow[] \| null` | Integrantes ativos da comissão que podem ser escolhidos como presidente; null enquanto carregam. |
| `error` | `string` | Mensagem ou objeto da falha. |
| `busy` | `boolean` | Indicação de operação em andamento. |

## Métodos ou funções declarados

### `PresidentSheet`
Folha para designar o presidente da comissão. Visibilidade: público.

#### Entrada
- `{ committee, onClose, onChanged }: Props` (dados e callbacks de entrada de `PresidentSheet`, detalhados na ficha do tipo Props desta unidade)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `load`
Consulta os integrantes ativos que podem ser designados presidentes da comissão. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `designate`
Confirma e envia a escolha do novo presidente, notificando a tela após sucesso. Visibilidade: privado.

#### Entrada
- `member: CommitteeMemberRow` (integrante escolhido como novo presidente da comissão)

#### Retorno
- `void`: sem valor de retorno.

## Referências chamáveis e callbacks JSX

São funções recebidas, aliases ou funções anônimas identificadas pela propriedade JSX. Não são novos métodos de uma classe nem implementações próprias de APIs externas. O tipo explicita as entradas e a saída.

| Nome usado | Vínculo no código | Tipo da função |
|---|---|---|
| `onRequestClose` | `Modal.onRequestClose` | `() => void` |
| `onPress` | `TouchableOpacity.onPress` | `() => void` |
| `onPress` | `MeetingAction.onPress` | `() => void` |

## Tipo TypeScript `Props`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `committee` | `{ id: number; name: string } \| null` | Sim | Comissão cujo presidente está sendo escolhido; null com a janela fechada. |
| `onClose` | `() => void` | Sim | Fecha a folha ou janela atual. |
| `onChanged` | `() => void` | Sim | Recarrega os dados após uma alteração concluída. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
