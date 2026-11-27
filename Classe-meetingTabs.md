Abas da reunião aberta ("Detalhes", "Presença", "Votações" e "Ata") conforme a situação da reunião, aba a que volta cada página da reunião e número da aba "Ata" quando a ata espera a pessoa.

**Camada:** Aplicativo (utilitário). **Arquivo:** [utils/meetingTabs.ts](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/utils/meetingTabs.ts#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `TAB_LABELS` | `Record<MeetingTab, string>` | Nomes das abas exibidos na reunião: "Detalhes", "Presença", "Votações" e "Ata". |

## Métodos ou funções declarados

### `meetingTabs`
Define as abas da reunião aberta: a reunião agendada ou cancelada não tem votações, e a ata só é escrita depois do fim. Visibilidade: público.

#### Entrada
- `status: MeetingStatus` (situação da reunião aberta)

#### Retorno
- `MeetingTab[]`: "Detalhes" e "Presença" na reunião agendada ou cancelada; "Detalhes", "Presença" e "Votações" na reunião em andamento; as quatro abas na reunião encerrada.

### `tabOfPage`
Diz a aba que a reunião mostra quando a pessoa sai de uma das suas páginas. Visibilidade: público.

#### Entrada
- `page: string` (página da reunião de onde a pessoa volta: lista de presença, página de uma votação, página da ata ou outra)

#### Retorno
- `MeetingTab`: "Presença" para a lista de presença, "Votações" para as páginas de votação, "Ata" para as páginas da ata e "Detalhes" para as demais.

### `othersEntered`
Diz se alguém além de quem consulta registrou entrada na reunião aberta, pelos participantes do detalhe; null enquanto eles não foram lidos. Visibilidade: público.

#### Entrada
- `meeting: Meeting` (reunião aberta no detalhe, com os participantes quando já foram lidos)
- `userId: number | null` (identificador de quem consulta, que não conta como outra entrada)

#### Retorno
- `boolean | null`: True quando algum participante diferente de quem consulta tem a entrada registrada; false quando ninguém além dele entrou; null quando os participantes ainda não foram lidos.

### `pendingMinutes`
Calcula o número da aba "Ata": para o presidente, ata ainda não escrita ou em rascunho (só quando alguém além dele registrou entrada, porque sem isso ninguém aprovaria a ata), reprovada ou que espera a resposta dele; para os demais, ata que espera a resposta da pessoa (`minutesToAnswer`). Visibilidade: público.

#### Entrada
- `meeting: Meeting` (reunião aberta no detalhe)
- `president: boolean` (indica se quem consulta preside a comissão da reunião)
- `userId?: number | null` (identificador de quem consulta; serve para saber se alguém além do presidente registrou entrada)

#### Retorno
- `number`: 1 quando a ata espera a pessoa; 0 caso contrário, sempre que a reunião não está encerrada e, para o presidente sem ata enviada, quando ninguém além dele registrou entrada.

## Tipo TypeScript `MeetingTab`

`MeetingTab = 'details' | 'presence' | 'polls' | 'minutes'`

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
