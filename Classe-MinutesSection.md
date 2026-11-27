Cartão "Ata" da aba de mesmo nome, que só existe na reunião encerrada, e páginas "Escrever ata" (ou "Corrigir ata"), "Ata da reunião", "Reprovar ata", "Aprovação da ata" e "Versões anteriores": escrever, escolher a regra do empate, salvar rascunho, enviar e reenviar, aprovar e reprovar (o presidente também), acompanhar com o horário de cada resposta, encerrar a aprovação e consultar as versões reprovadas.

**Camada:** Aplicativo (componente). **Arquivo:** [components/meetings/MinutesSection.tsx](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/components/meetings/MinutesSection.tsx#L1).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `minutes` | `Minutes \| null` | Ata da reunião aberta, lida da API; null enquanto não foi escrita ou não foi carregada. |
| `loadFailed` | `boolean` | Indicação de falha ao carregar os dados. |
| `busy` | `boolean` | Indicação de operação em andamento. |
| `error` | `string` | Mensagem ou objeto da falha. |
| `topics` | `string` | Assuntos tratados digitados na ata em edição. |
| `decisions` | `string` | Decisões registradas digitadas na ata em edição. |
| `notes` | `string` | Observações adicionais digitadas na ata em edição. |
| `reason` | `string` | Motivo da reprovação digitado por quem responde à ata. |
| `tieApproves` | `boolean` | Regra do empate marcada na página Escrever ata ou Corrigir ata: true aprova a ata no empate. Começa com a regra salva na ata e é enviada no rascunho e no envio. |
| `fieldErrors` | `{ topics?: string; decisions?: string; reason?: string; }` | Mensagens de validação por campo. |
| `filled` | `React.RefObject<boolean>` | Indica que os campos de edição já foram preenchidos com a ata carregada, evitando sobrescrever a digitação ao atualizar a consulta. |
| `busyRef` | `React.RefObject<boolean>` | Referência persistente entre renderizações para indicação de operação em andamento. |

## Métodos ou funções declarados

### `minutesTitle`
Escolhe o título da página interna da ata. Visibilidade: público.

#### Entrada
- `page: MinutesPage` (Página da ata aberta: o cartão, a escrita, a leitura, a reprovação, o acompanhamento da aprovação ou as versões anteriores)
- `status: MinutesStatus | null` (situação do registro)

#### Retorno
- `string`: Título em português correspondente à página interna da ata selecionada.

### `MinutesSection`
Cartão "Ata" da aba de mesmo nome, que só existe na reunião encerrada, e páginas "Escrever ata" (ou "Corrigir ata"), "Ata da reunião", "Reprovar ata", "Aprovação da ata" e "Versões anteriores": escrever, escolher a regra do empate, salvar rascunho, enviar e reenviar, aprovar e reprovar (o presidente também), acompanhar com o horário de cada resposta, encerrar a aprovação e consultar as versões reprovadas. Visibilidade: público.

#### Entrada
- `{ meeting, president, userId, token, page, onPage, onChanged }: Props` (dados e callbacks de entrada de `MinutesSection`, detalhados na ficha do tipo Props desta unidade)

#### Retorno
- `React.JSX.Element | null`: Conteúdo visual produzido pela função; null indica que não há conteúdo a mostrar.

### `send`
Envia uma operação da ata, valida a resposta e atualiza seu conteúdo e a reunião. Visibilidade: privado.

#### Entrada
- `path: string` (caminho da requisição)
- `method: 'POST' | 'PUT'` (método HTTP)
- `body: unknown` (corpo enviado na requisição)
- `title: string` (título apresentado)
- `message: string` (mensagem apresentada ou enviada)

#### Retorno
- `Promise<Minutes | null>`: Dados da ata, seu estado de aprovação, respostas dos participantes e totais por decisão; a ausência representa recurso não encontrado ou operação sem resultado.

### `open`
Seleciona a página da ata e prepara os textos para leitura ou edição. Visibilidade: privado.

#### Entrada
- `next: MinutesPage` (próximo valor ou estado do fluxo)

#### Retorno
- `void`: sem valor de retorno.

### `sectionText`
Renderiza uma seção textual da ata, com numeração quando solicitada. Visibilidade: privado.

#### Entrada
- `label: string` (rótulo visível)
- `value: string | null` (conteúdo da seção da ata, ou null quando não foi preenchido)
- `numbered?: boolean` (indicação de apresentação do texto como itens numerados)

#### Retorno
- `React.JSX.Element | null`: Conteúdo visual produzido pela função; null indica que não há conteúdo a mostrar.

### `people`
Renderiza a lista de presentes envolvidos na aprovação da ata. Visibilidade: privado.

#### Entrada
- `list: Minutes` (lista de dados que será apresentada)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `answerBadge`
Escolhe o selo visual da aprovação, reprovação ou resposta pendente. Visibilidade: privado.

#### Entrada
- `answer: MinutesAnswer` (decisão do participante recebida ou exibida)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `answerRow`
Renderiza a resposta da pessoa, com o horário da resposta e o motivo quando informado. Visibilidade: privado.

#### Entrada
- `answer: MinutesAnswer` (decisão do participante recebida ou exibida)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `validate`
Valida assuntos e decisões exigidos para enviar a ata, marca o campo vazio e repete a primeira mensagem acima dos botões. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: True quando assuntos e decisões contêm texto após trim; false quando algum desses campos está vazio.

### `submit`
Valida e envia ou reenvia a ata aos presentes para aprovação, com a regra do empate escolhida. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `saveDraft`
Recusa localmente os três campos vazios, com o erro no campo Assuntos tratados e acima dos botões, e envia ao servidor o rascunho parcial com a regra do empate. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `reject`
Confere o motivo da reprovação e confirma o registro dessa decisão. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `Promise<void>`: Conclusão assíncrona da ação descrita, sem um valor de resultado.

### `close`
Pede confirmação, com a regra do empate, e solicita o encerramento da aprovação da ata pelo presidente. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

### `versionCard`
Renderiza uma versão reprovada: número, datas do envio, da reprovação e da substituição, totais, texto e as respostas (para o presidente) ou a própria resposta de quem consulta. Visibilidade: privado.

#### Entrada
- `version: MinutesVersion` (versão reprovada da ata a apresentar)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `approve`
Pede confirmação e registra a aprovação da ata pelo usuário presente. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `void`: sem valor de retorno.

## Referências chamáveis e callbacks JSX

São funções recebidas, aliases ou funções anônimas identificadas pela propriedade JSX. Não são novos métodos de uma classe nem implementações próprias de APIs externas. O tipo explicita as entradas e a saída.

| Nome usado | Vínculo no código | Tipo da função |
|---|---|---|
| `onPress` | `MeetingAction.onPress` | `() => void` |
| `onPress` | `MeetingAction.onPress` | `() => undefined` |
| `onChangeText` | `FormField.onChangeText` | `(value: string) => void` |
| `onPress` | `TouchableOpacity.onPress` | `() => void` |
| `onPress` | `FormButton.onPress` | `() => Promise<void>` |
| `onPress` | `FormButton.onPress` | `() => void` |

## Tipo TypeScript `MinutesPage`

`MinutesPage = 'card' | 'minutes-write' | 'minutes-read' | 'minutes-reject' | 'minutes-approval' | 'minutes-versions'`

## Tipo TypeScript `Props`

| Propriedade de entrada ou estrutura | Tipo | Obrigatória | Descrição |
|---|---|---|---|
| `meeting` | `Meeting` | Sim | Reunião encerrada aberta no detalhe, cuja ata a seção mostra. |
| `president` | `boolean` | Sim | Indica se o usuário atual preside a comissão da reunião. |
| `userId` | `number \| null` | Sim | Identificador da conta de usuário. |
| `token` | `string \| null` | Sim | Token JWT da sessão SpotMeet. |
| `page` | `MinutesPage` | Sim | Página da ata aberta: o cartão, a escrita, a leitura, a reprovação, o acompanhamento da aprovação ou as versões anteriores. |
| `onPage` | `(page: MinutesPage) => void` | Sim | Seleciona a página interna da reunião. |
| `onChanged` | `() => void` | Sim | Recarrega os dados após uma alteração concluída. |

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
