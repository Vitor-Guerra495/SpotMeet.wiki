Botão dos formulários ("Criar organização", "Salvar alterações", "Cancelar") com indicação de envio.

**Camada:** Aplicativo (componente). **Arquivo:** [components/forms/FormButton.tsx](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/components/forms/FormButton.tsx#L1).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

### `FormButton`
Botão dos formulários ("Criar organização", "Salvar alterações", "Cancelar") com indicação de envio. Visibilidade: público.

#### Entrada
- `{ label, icon, onPress, disabled, loading, secondary }: FormButtonProps` (rótulo e propriedades do botão de formulário, incluindo ação, carregamento e bloqueio)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

## Referências chamáveis e callbacks JSX

São funções recebidas, aliases ou funções anônimas identificadas pela propriedade JSX. Não são novos métodos de uma classe nem implementações próprias de APIs externas. O tipo explicita as entradas e a saída.

| Nome usado | Vínculo no código | Tipo da função |
|---|---|---|
| `onPress` | `TouchableOpacity.onPress` | `(() => void \| Promise<void>) \| undefined` |

## Tipo TypeScript `FormButtonProps`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `label` | `string` | Sim | Rótulo visível. |
| `icon` | `IoniconsIconName` | Não | Nome do ícone. |
| `onPress` | `() => void \| Promise<void>` | Não | Trata o toque no componente. |
| `disabled` | `boolean` | Não | Indicação de ação desabilitada. |
| `loading` | `boolean` | Não | Indicação de carregamento em andamento. |
| `secondary` | `boolean` | Não | Variante secundária do botão ou cor de destaque secundária. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
