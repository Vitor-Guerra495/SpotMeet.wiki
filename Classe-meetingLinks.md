Leitura do endereço spotmeet://reunioes/{id} que abre uma reunião a partir do e-mail, e abertura de uma reunião na aba "Reuniões", também usada pelo relatório (RF47).

**Camada:** Aplicativo (utilitário). **Arquivo:** [utils/meetingLinks.ts](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/utils/meetingLinks.ts#L1).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

### `parseMeetingLink`
Extrai e valida o identificador da reunião no link recebido. Visibilidade: público.

#### Entrada
- `url?: string | null` (endereço a consultar ou abrir)

#### Retorno
- `number | null`: Identificador numérico extraído do endereço spotmeet://reunioes/{id}, ou null se o padrão não corresponder.

### `takePendingMeeting`
Consome o identificador de reunião que aguardava a sessão estar pronta. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `number | null`: Identificador da reunião aguardando abertura, ou null; a leitura limpa a pendência armazenada.

### `onMeetingLink`
Registra uma função para receber pedidos de abertura de reunião. Visibilidade: público.

#### Entrada
- `listener: (meetingId: number) => void` (função inscrita para receber eventos)

#### Retorno
- `() => void`: Função que remove somente o observador registrado por esta chamada.

### `openMeeting`
Deixa a reunião pedida à espera e troca para a aba Reuniões, que a abre; usado pelos links de reunião e pelas linhas do Meu Relatório. Visibilidade: público.

#### Entrada
- `meetingId: number` (identificador da reunião a abrir na aba Reuniões)
- `goToMeetings: () => void` (função que troca para a aba Reuniões)

#### Retorno
- `void`: sem valor de retorno.

### `startMeetingLinks`
Passa a observar links iniciais e recebidos enquanto o aplicativo está aberto. Visibilidade: público.

#### Entrada
- `onOpen: () => void` (Abre o detalhe associado)

#### Retorno
- `() => void`: Função que remove a assinatura de novos eventos de URL do React Native.

### `handle`
Interpreta o link recebido e entrega a reunião aos assinantes ou a guarda até a navegação estar pronta. Visibilidade: privado.

#### Entrada
- `url?: string | null` (endereço a consultar ou abrir)

#### Retorno
- `void`: sem valor de retorno.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
