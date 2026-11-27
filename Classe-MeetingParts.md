Cabeçalho com a data, o título e o horário da reunião (MeetingHeader) e grade de pessoas com foto ou iniciais (PeopleGrid), usados nas páginas da ata e da votação.

**Camada:** Aplicativo (componente). **Arquivo:** [components/meetings/MeetingParts.tsx](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/components/meetings/MeetingParts.tsx#L1).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

### `MeetingHeader`
Renderiza o cabeçalho da reunião com título e ação de voltar ou fechar. Visibilidade: público.

#### Entrada
- `{ meeting, children }: { meeting: Meeting; children?: React.ReactNode }` (Dados da reunião recebidos da API: identificação, agenda, horários, situação, anexo, repetição e informações de participação do usuário)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

### `PeopleGrid`
Renderiza a grade compacta de pessoas com foto ou iniciais. Visibilidade: público.

#### Entrada
- `{ people }: { people: { userId: number; userName: string }[] }` (lista de identificadores e nomes das pessoas a distribuir na grade)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
