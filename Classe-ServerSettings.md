Rodapé da tela de login que mostra o servidor em uso e permite informar o IP, procurar na rede ou voltar ao automático.

**Camada:** Aplicativo (componente). **Arquivo:** [components/auth/ServerSettings.tsx](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/components/auth/ServerSettings.tsx#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `expanded` | `boolean` | Indicação de seção expandida. |
| `draft` | `string` | Foto ou formulário ainda não confirmado. |
| `scanning` | `boolean` | Indicação de busca automática do servidor em andamento. |
| `scanProgress` | `string` | Progresso da busca do servidor na rede. |

## Métodos ou funções declarados

### `ServerSettings`
Rodapé da tela de login que mostra o servidor em uso e permite informar o IP, procurar na rede ou voltar ao automático. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `scan`
Procura um servidor SpotMeet na rede e apresenta o progresso da busca. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `save`
Valida e salva o endereço de servidor informado manualmente. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `reset`
Limpa o endereço manual para voltar à descoberta automática. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

## Referências chamáveis e callbacks JSX

São funções recebidas, aliases ou funções anônimas identificadas pela propriedade JSX. Não são novos métodos de uma classe nem implementações próprias de APIs externas. O tipo explicita as entradas e a saída.

| Nome usado | Vínculo no código | Tipo da função |
|---|---|---|
| `forceRender` | `forceRender` | `React.Dispatch<React.SetStateAction<number>>` |
| `onPress` | `TouchableOpacity.onPress` | `() => void` |
| `onPress` | `TouchableOpacity.onPress` | `() => Promise<void>` |
| `onChangeText` | `TextInput.onChangeText` | `React.Dispatch<React.SetStateAction<string>>` |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
