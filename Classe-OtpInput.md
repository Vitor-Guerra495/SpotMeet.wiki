Campo de seis casas numéricas do código de confirmação.

**Camada:** Aplicativo (componente). **Arquivo:** [components/forms/OtpInput.tsx](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/components/forms/OtpInput.tsx#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `focused` | `boolean` | Indicação de campo com foco. |

## Métodos ou funções declarados

### `OtpInput`
Campo de seis casas numéricas do código de confirmação. Visibilidade: público.

#### Entrada
- `{ label, error, hint, onFocus, onBlur, ...props }: OtpInputProps` (valor do código, callback de edição, rótulo, bloqueio e estado de erro do campo de seis dígitos)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

## Referências chamáveis e callbacks JSX

São funções recebidas, aliases ou funções anônimas identificadas pela propriedade JSX. Não são novos métodos de uma classe nem implementações próprias de APIs externas. O tipo explicita as entradas e a saída.

| Nome usado | Vínculo no código | Tipo da função |
|---|---|---|
| `revealInput` | `revealInput` | `(target: number) => void` |
| `onFocus` | `TextInput.onFocus` | `(event: Readonly<{ bubbles: boolean \| undefined; cancelable: boolean \| undefined; currentTarget: number \| HostInstance; defaultPrevented: boolean \| undefined; dispatchConfig: Readonly<{ registrationName: string; }>; eventPhase: number \| undefined; preventDefault: () => void; isDefaultPrevented: () => boolean; stopPropagation: () => void; isPropagationStopped: () => boolean; isTrusted: boolean \| undefined; nativeEvent: Readonly<{ target: number; }>; persist: () => void; target: (number \| undefined) \| HostInstance; timeStamp: number; type: string \| undefined; }>) => void` |
| `onBlur` | `TextInput.onBlur` | `(event: Readonly<{ bubbles: boolean \| undefined; cancelable: boolean \| undefined; currentTarget: number \| HostInstance; defaultPrevented: boolean \| undefined; dispatchConfig: Readonly<{ registrationName: string; }>; eventPhase: number \| undefined; preventDefault: () => void; isDefaultPrevented: () => boolean; stopPropagation: () => void; isPropagationStopped: () => boolean; isTrusted: boolean \| undefined; nativeEvent: Readonly<{ target: number; }>; persist: () => void; target: (number \| undefined) \| HostInstance; timeStamp: number; type: string \| undefined; }>) => void` |

## Tipo TypeScript `OtpInputProps`

Herda as propriedades de `Omit<TextInputProps, 'placeholder'>`. As propriedades herdadas da biblioteca não são redefinidas aqui.

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `label` | `string` | Sim | Rótulo visível. |
| `error` | `string` | Não | Mensagem ou objeto da falha. |
| `hint` | `string` | Não | Orientação exibida junto ao campo. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
