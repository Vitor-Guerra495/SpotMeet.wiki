Campo de senha com o botão de olho para mostrar ou ocultar o texto digitado.

**Camada:** Aplicativo (componente). **Arquivo:** [components/forms/PasswordInput.tsx](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/components/forms/PasswordInput.tsx#L1).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

Sem operações declaradas nesta unidade.

## Referências chamáveis e callbacks JSX

São funções recebidas, aliases ou funções anônimas identificadas pela propriedade JSX. Não são novos métodos de uma classe nem implementações próprias de APIs externas. O tipo explicita as entradas e a saída.

| Nome usado | Vínculo no código | Tipo da função |
|---|---|---|
| `PasswordInput` | `PasswordInput` | `React.ForwardRefExoticComponent<PasswordInputProps & React.RefAttributes<_TextInputInstance>>` |
| `onPress` | `TouchableOpacity.onPress` | `() => void` |

## Tipo TypeScript `PasswordInputProps`

Herda as propriedades de `Omit<FormFieldProps, 'secureTextEntry' | 'trailing'>`. As propriedades herdadas da biblioteca não são redefinidas aqui.

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `visible` | `boolean` | Sim | Indicação de conteúdo visível. |
| `onToggleVisibility` | `() => void` | Sim | Alterna a exibição da senha. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
