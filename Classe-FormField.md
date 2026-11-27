Campo de formulário com rótulo, marca de obrigatório, prefixo "#" e mensagem de erro.

**Camada:** Aplicativo (componente). **Arquivo:** [components/forms/FormField.tsx](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/components/forms/FormField.tsx#L1).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

Sem operações declaradas nesta unidade.

## Referências chamáveis e callbacks JSX

São funções recebidas, aliases ou funções anônimas identificadas pela propriedade JSX. Não são novos métodos de uma classe nem implementações próprias de APIs externas. O tipo explicita as entradas e a saída.

| Nome usado | Vínculo no código | Tipo da função |
|---|---|---|
| `FormField` | `FormField` | `React.ForwardRefExoticComponent<FormFieldProps & React.RefAttributes<_TextInputInstance>>` |
| `revealInput` | `revealInput` | `(target: number) => void` |
| `onFocus` | `TextInput.onFocus` | `(event: Readonly<{ bubbles: boolean \| undefined; cancelable: boolean \| undefined; currentTarget: number \| HostInstance; defaultPrevented: boolean \| undefined; dispatchConfig: Readonly<{ registrationName: string; }>; eventPhase: number \| undefined; preventDefault: () => void; isDefaultPrevented: () => boolean; stopPropagation: () => void; isPropagationStopped: () => boolean; isTrusted: boolean \| undefined; nativeEvent: Readonly<{ target: number; }>; persist: () => void; target: (number \| undefined) \| HostInstance; timeStamp: number; type: string \| undefined; }>) => void` |
| `onBlur` | `TextInput.onBlur` | `(event: Readonly<{ bubbles: boolean \| undefined; cancelable: boolean \| undefined; currentTarget: number \| HostInstance; defaultPrevented: boolean \| undefined; dispatchConfig: Readonly<{ registrationName: string; }>; eventPhase: number \| undefined; preventDefault: () => void; isDefaultPrevented: () => boolean; stopPropagation: () => void; isPropagationStopped: () => boolean; isTrusted: boolean \| undefined; nativeEvent: Readonly<{ target: number; }>; persist: () => void; target: (number \| undefined) \| HostInstance; timeStamp: number; type: string \| undefined; }>) => void` |

## Tipo TypeScript `FormFieldProps`

Herda as propriedades de `TextInputProps`. As propriedades herdadas da biblioteca não são redefinidas aqui.

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `label` | `string` | Sim | Rótulo visível. |
| `required` | `boolean` | Não | Indicação de campo obrigatório. |
| `error` | `string` | Não | Mensagem ou objeto da falha. |
| `icon` | `IoniconsIconName` | Não | Nome do ícone. |
| `prefix` | `string` | Não | Prefixo acrescentado ao texto. |
| `trailing` | `React.ReactNode` | Não | Conteúdo exibido depois do texto principal. |
| `showCount` | `boolean` | Não | Indicação de exibição do contador de caracteres. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
