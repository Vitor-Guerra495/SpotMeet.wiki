Contextos das telas de acesso: rolagem até o campo em foco (useAuthInputFocus) e indicação de layout compacto (useAuthCompactLayout).

**Camada:** Aplicativo (componente). **Arquivo:** [components/auth/AuthInputFocus.ts](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/components/auth/AuthInputFocus.ts#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `AuthInputFocus` | `React.Context<(target: number) => void>` | Contexto que fornece a rolagem até o campo em foco. |
| `AuthCompactLayout` | `React.Context<boolean>` | Contexto que informa o uso do layout compacto. |

## Métodos ou funções declarados

### `useAuthInputFocus`
Obtém a ação de rolagem para o campo em foco no formulário de acesso. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `(target: number) => void`: Função do contexto que recebe o identificador nativo do campo e solicita sua rolagem para a área visível.

### `useAuthCompactLayout`
Obtém a indicação de layout compacto calculada pela moldura de autenticação. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: Indicador de layout compacto fornecido pelo contexto da moldura de autenticação.

## Referências chamáveis e callbacks JSX

São funções recebidas, aliases ou funções anônimas identificadas pela propriedade JSX. Não são novos métodos de uma classe nem implementações próprias de APIs externas. O tipo explicita as entradas e a saída.

| Nome usado | Vínculo no código | Tipo da função |
|---|---|---|
| `AuthInputFocus` | `AuthInputFocus` | `React.Context<(target: number) => void>` |
| `AuthCompactLayout` | `AuthCompactLayout` | `React.Context<boolean>` |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
