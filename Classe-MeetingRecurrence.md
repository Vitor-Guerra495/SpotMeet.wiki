Cálculo das datas de uma regra de repetição a partir da data escolhida.

**Camada:** API (service). **Arquivo:** [service/MeetingRecurrence.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/service/MeetingRecurrence.java#L22).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

### `MeetingRecurrence`
Inicializa a instância com os argumentos declarados. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `MeetingRecurrence`: Instância de `MeetingRecurrence` inicializada com as entradas indicadas nesta linha.

### `weekDays`
Converte os dias da semana persistidos em texto no conjunto de inteiros usado para gerar ocorrências. Visibilidade: pacote, estático.

#### Entrada
- `value: String` (dias da semana serializados na regra persistida da série)

#### Retorno
- `Set<DayOfWeek>`: Conjunto de dias da semana convertidos dos números separados por vírgula; conjunto vazio para null ou texto em branco.

### `weekDaysText`
Ordena os dias da semana e os serializa no formato armazenado pela série. Visibilidade: pacote, estático.

#### Entrada
- `days: Set<DayOfWeek>` (dias incluídos no cálculo)

#### Retorno
- `String`: Números ISO dos dias da semana em ordem crescente, separados por vírgula; texto vazio para conjunto vazio.

### `window`
Calcula o limite de geração antecipada das ocorrências, respeitando a data final da série. Visibilidade: pacote, estático.

#### Entrada
- `series: MeetingSeries` (série de repetição da reunião)
- `after: LocalDate` (valor posterior)
- `until: LocalDate` (data limite da geração de ocorrências)

#### Retorno
- `Window`: Registro Window com as datas da regra posteriores a after e até until, e exhausted indicando que o limite de ocorrências ou a data final foi alcançado.

### `firstDate`
Obtém a data inicial da série para avaliar os intervalos de repetição. Visibilidade: pacote, estático.

#### Entrada
- `series: MeetingSeries` (série de repetição da reunião)
- `limit: LocalDate` (limite da consulta ou geração)

#### Retorno
- `LocalDate`: Primeira data válida da regra até o limite informado; null se nenhuma ocorrer nessa janela.

### `matches`
Verifica se uma data pertence à repetição diária, semanal, mensal ou anual definida na série. Visibilidade: privado, estático.

#### Entrada
- `series: MeetingSeries` (série de repetição da reunião)
- `anchor: LocalDate` (elemento usado como referência de posicionamento)
- `days: Set<DayOfWeek>` (dias incluídos no cálculo)
- `day: LocalDate` (dia do mês ou da semana no cálculo)

#### Retorno
- `boolean`: True se a data corresponde à frequência, intervalo e regra de dias da série; false caso contrário.

### `weekStart`
Encontra a segunda-feira da semana usada como base da repetição semanal. Visibilidade: privado, estático.

#### Entrada
- `day: LocalDate` (dia do mês ou da semana no cálculo)

#### Retorno
- `LocalDate`: Domingo que inicia a semana da data recebida; devolve a própria data se ela já for domingo.

### `weekOfMonth`
Calcula a posição ordinal do dia da semana no mês. Visibilidade: pacote, estático.

#### Entrada
- `day: LocalDate` (dia do mês ou da semana no cálculo)

#### Retorno
- `int`: Número de 1 a 5 obtido pela divisão do dia do mês em blocos de sete dias.

### `sameWeekOfMonth`
Confere se a data tem a mesma posição do dia da semana da ocorrência inicial. Visibilidade: privado, estático.

#### Entrada
- `anchor: LocalDate` (elemento usado como referência de posicionamento)
- `day: LocalDate` (dia do mês ou da semana no cálculo)

#### Retorno
- `boolean`: True quando as datas ocupam o mesmo bloco semanal do mês; uma quinta ocorrência na âncora é interpretada como a última ocorrência do mês.

## Tipo interno `MeetingRecurrence.Window`

Datas da série que caem na janela de geração e indicação de que a série já não tem mais datas.

**Camada:** API (service). **Arquivo:** [service/MeetingRecurrence.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/service/MeetingRecurrence.java#L25).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `dates` | `List<LocalDate>` | Datas calculadas para as ocorrências da série. |
| `exhausted` | `boolean` | Indicação de que o limite da repetição foi alcançado. |

### Métodos ou funções declarados

#### `dates`
Devolve datas calculadas para as ocorrências da série. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `List<LocalDate>`: Datas calculadas para as ocorrências da série.

#### `exhausted`
Devolve indicação de que o limite da repetição foi alcançado. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `boolean`: Indicação de que o limite da repetição foi alcançado.

O Java também fornece o construtor canônico, equals, hashCode e toString do record. A ficha enumera os acessores e as operações próprias, sem repetir os métodos padrão de Object.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
