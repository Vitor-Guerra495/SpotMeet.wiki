Textos da reunião em português para os e-mails (datas, horário, frequência, modalidade e tamanho do anexo).

**Camada:** API (service). **Arquivo:** [service/MeetingText.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/service/MeetingText.java#L22).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `PT_BR` | `Locale` | Localidade brasileira usada para formatar os textos e datas. |
| `MONTH_DAY` | `DateTimeFormatter` | Formato de dia e mês nas descrições de reunião. |
| `TIME` | `DateTimeFormatter` | Formato do horário sem data. |
| `SHORT` | `DateTimeFormatter` | Formato abreviado de data e hora. |
| `WEEKDAYS` | `String[]` | Nomes dos dias da semana em português. |
| `ORDINALS` | `String[]` | Ordinais usados para descrever a posição semanal no mês. |
| `ORDINALS_MALE` | `String[]` | Ordinais no masculino usados nas descrições de repetição. |

## Métodos ou funções declarados

### `MeetingText`
Inicializa a instância com os argumentos declarados. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `MeetingText`: Instância de `MeetingText` inicializada com as entradas indicadas nesta linha.

### `mail`
Monta os dados textuais da reunião usados nos e-mails de convite, alteração e cancelamento. Visibilidade: pacote, estático.

#### Entrada
- `meeting: Meeting` (reunião cujos dados são formatados para o e-mail)
- `appLink: String` (endereço que abre a reunião no aplicativo)

#### Retorno
- `Mail`: Registro Mail com os textos de título, comissão, datas, horários, modalidade, pauta, local, links e anexo para o e-mail; frequência e anexo são null quando ausentes.

### `weekday`
Obtém o nome em português do dia da semana informado. Visibilidade: pacote, estático.

#### Entrada
- `day: DayOfWeek` (dia do mês ou da semana no cálculo)

#### Retorno
- `String`: Nome do dia da semana em português, conforme a tabela WEEKDAYS.

### `day`
Formata a data local para apresentação nos avisos de reunião. Visibilidade: pacote, estático.

#### Entrada
- `date: LocalDate` (data de referência)

#### Retorno
- `String`: Data com dia da semana e nome do mês em português; acrescenta o ano quando diferente do ano atual.

### `dates`
Monta a descrição das datas da reunião, evitando repetir a data quando ocorre em um único dia. Visibilidade: pacote, estático.

#### Entrada
- `meeting: Meeting` (reunião cujos dados são formatados para o e-mail)

#### Retorno
- `String`: Data única ou intervalo de datas da reunião, com a primeira letra maiúscula.

### `times`
Monta o intervalo de horários ou indica reunião de dia inteiro. Visibilidade: pacote, estático.

#### Entrada
- `meeting: Meeting` (reunião cujos dados são formatados para o e-mail)

#### Retorno
- `String`: Texto Dia inteiro ou intervalo de horários; inclui as datas abreviadas quando início e fim pertencem a dias diferentes.

### `when`
Combina datas e horários na descrição do período da reunião. Visibilidade: pacote, estático.

#### Entrada
- `meeting: Meeting` (reunião cujos dados são formatados para o e-mail)

#### Retorno
- `String`: Data inicial e horário usados no assunto do e-mail; usa dia inteiro para reuniões dessa modalidade de horário.

### `modality`
Traduz a modalidade e acrescenta local ou link quando aplicável. Visibilidade: pacote, estático.

#### Entrada
- `modality: MeetingModality` (modalidade presencial, online ou híbrida)

#### Retorno
- `String`: Texto Presencial, Online ou Híbrida; null se a modalidade for null.

### `size`
Converte o tamanho do anexo em uma unidade legível. Visibilidade: pacote, estático.

#### Entrada
- `bytes: long` (tamanho ou conteúdo em bytes)

#### Retorno
- `String`: Tamanho formatado em KB inteiros (mínimo 1 KB) ou em MB com uma casa decimal.

### `recurrence`
Monta a descrição da frequência, intervalo e limites da repetição. Visibilidade: pacote, estático.

#### Entrada
- `series: MeetingSeries` (série de repetição da reunião)

#### Retorno
- `String`: Descrição em português da frequência, intervalo, dias e limite da série.

### `male`
Seleciona a concordância masculina na descrição da repetição. Visibilidade: privado, estático.

#### Entrada
- `day: DayOfWeek` (dia do mês ou da semana no cálculo)

#### Retorno
- `boolean`: True para sábado ou domingo, cujos nomes usam concordância masculina; false para os demais dias.

### `nthWeekday`
Descreve a posição do dia da semana no mês. Visibilidade: privado, estático.

#### Entrada
- `anchor: LocalDate` (elemento usado como referência de posicionamento)

#### Retorno
- `String`: Ordinal e dia da semana da âncora em português; a quinta ocorrência é descrita como a última.

### `everyWeekday`
Monta a indicação de repetição em cada dia da semana escolhido. Visibilidade: privado, estático.

#### Entrada
- `days: Set<DayOfWeek>` (dias incluídos no cálculo)

#### Retorno
- `String`: Texto todo se todos os dias recebidos forem masculinos; toda caso contrário.

### `onDays`
Monta a descrição dos dias da semana definidos na regra. Visibilidade: privado, estático.

#### Entrada
- `days: Set<DayOfWeek>` (dias incluídos no cálculo)

#### Retorno
- `String`: Texto no se todos os dias recebidos forem masculinos; na caso contrário.

### `joinDays`
Une os dias selecionados com separadores e conjunção em português. Visibilidade: privado, estático.

#### Entrada
- `days: Set<DayOfWeek>` (dias incluídos no cálculo)

#### Retorno
- `String`: Nomes dos dias em ordem semanal, separados por vírgulas e pela conjunção e antes do último.

### `capitalize`
Coloca a inicial do texto em maiúscula para apresentação. Visibilidade: pacote, estático.

#### Entrada
- `text: String` (texto formatado da reunião cuja primeira letra será convertida para maiúscula)

#### Retorno
- `String`: Texto com a primeira letra maiúscula; preserva null e texto vazio.

## Tipo interno `MeetingText.Mail`

Dados da reunião já formatados em português para compor os e-mails.

**Camada:** API (service). **Arquivo:** [service/MeetingText.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/service/MeetingText.java#L25).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `title` | `String` | Título apresentado. |
| `committee` | `String` | Comissão. |
| `date` | `String` | Data de referência. |
| `time` | `String` | Hora de referência. |
| `frequency` | `String` | Frequência de repetição. |
| `modality` | `String` | Modalidade presencial, online ou híbrida. |
| `location` | `String` | Local físico da reunião. |
| `link` | `String` | Endereço da reunião online. |
| `agenda` | `String` | Pauta da reunião. |
| `attachment` | `String` | Anexo da pauta. |
| `appLink` | `String` | Endereço que abre a reunião no aplicativo. |
| `when` | `String` | Descrição das datas e horários da reunião. |

### Métodos ou funções declarados

#### `details`
Monta os pares de rótulo e valor dos detalhes da reunião, incluindo somente os dados opcionais presentes. Visibilidade: pacote.

##### Entrada
Nenhuma.

##### Retorno
- `String[]`: Vetor de pares rótulo/valor para comissão, data e horário, acrescido somente dos dados opcionais presentes (frequência, modalidade, local, link, pauta e anexo).

#### `title`
Devolve título apresentado. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Título apresentado.

#### `committee`
Devolve comissão. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Comissão.

#### `date`
Devolve data de referência. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Data de referência.

#### `time`
Devolve hora de referência. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Hora de referência.

#### `frequency`
Devolve frequência de repetição. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Frequência de repetição.

#### `modality`
Devolve modalidade presencial, online ou híbrida. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Modalidade presencial, online ou híbrida.

#### `location`
Devolve local físico da reunião. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Local físico da reunião.

#### `link`
Devolve endereço da reunião online. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Endereço da reunião online.

#### `agenda`
Devolve pauta da reunião. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Pauta da reunião.

#### `attachment`
Devolve anexo da pauta. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Anexo da pauta.

#### `appLink`
Devolve endereço que abre a reunião no aplicativo. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Endereço que abre a reunião no aplicativo.

#### `when`
Devolve descrição das datas e horários da reunião. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Descrição das datas e horários da reunião.

O Java também fornece o construtor canônico, equals, hashCode e toString do record. A ficha enumera os acessores e as operações próprias, sem repetir os métodos padrão de Object.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
