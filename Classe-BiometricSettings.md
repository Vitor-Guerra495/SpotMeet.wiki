Cartão "Bloqueio biométrico" de Ajustes: chave habilitar e desabilitar e escolha do prazo.

**Camada:** Aplicativo (componente). **Arquivo:** [components/auth/BiometricSettings.tsx](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/components/auth/BiometricSettings.tsx#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `active` | `React.RefObject<boolean>` | Indica se o componente ainda está montado, para ignorar conclusões assíncronas após sua saída. |
| `focusedRef` | `React.RefObject<boolean>` | Referência persistente entre renderizações para indicação de campo com foco. |
| `toggling` | `boolean` | Indicação de ativação ou desativação em andamento. |

## Métodos ou funções declarados

### `BiometricSettings`
Cartão "Bloqueio biométrico" de Ajustes: chave habilitar e desabilitar e escolha do prazo. Visibilidade: público.

#### Entrada
- `{ disabled = false }: { disabled?: boolean }` (indicador opcional que impede alterar as preferências biométricas enquanto outra gravação está em andamento)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `isCurrent`
Confere se o componente está montado e focado e se token e geração da sessão continuam iguais aos capturados. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: True quando o componente está montado e focado e se token e geração da sessão continuam iguais aos capturados; false caso contrário.

### `toggle`
Ativa ou desativa o bloqueio biométrico, respeitando o estado da sessão e a operação em andamento. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

## Referências chamáveis e callbacks JSX

São funções recebidas, aliases ou funções anônimas identificadas pela propriedade JSX. Não são novos métodos de uma classe nem implementações próprias de APIs externas. O tipo explicita as entradas e a saída.

| Nome usado | Vínculo no código | Tipo da função |
|---|---|---|
| `getSession` | `getSession` | `() => SessionSnapshot` |
| `onPress` | `TouchableOpacity.onPress` | `() => Promise<void>` |
| `onPress` | `TouchableOpacity.onPress` | `() => Promise<void> \| undefined` |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
