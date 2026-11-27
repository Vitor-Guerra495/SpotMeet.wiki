Resposta do relatório: filtros recebidos, totais calculados (reuniões, minutos só das reuniões com saída, comissões e aviso de saída não registrada), reuniões, opções de organização e de comissão e organizações de que o usuário participa.

**Camada:** API (dto). **Arquivo:** [dto/AttendanceReportDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/AttendanceReportDTO.java#L12).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `from` | `LocalDate` | Início do intervalo consultado. |
| `to` | `LocalDate` | Fim do intervalo consultado. |
| `organizationId` | `Long` | Identificador da organização. |
| `committeeId` | `Long` | Identificador da comissão. |
| `totalMeetings` | `int` | Quantidade total de reuniões consultadas. |
| `totalMinutes` | `long` | Soma das durações de participação em minutos. |
| `totalCommittees` | `int` | Quantidade total de comissões consultadas. |
| `missingExit` | `boolean` | Indicação de participação sem saída registrada. |
| `rows` | `List<Row>` | Linhas da lista ou do relatório. |
| `organizations` | `List<OrganizationOption>` | Organizações consultadas. |
| `committees` | `List<CommitteeOption>` | Comissões consultadas. |
| `memberships` | `List<OrganizationMembership>` | Onde a conta participa hoje, independente dos filtros: organizações aprovadas com o papel nelas e as comissões ativas dentro de cada uma. |

## Métodos ou funções declarados

### `AttendanceReportDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
- `from: LocalDate` (Início do intervalo consultado)
- `to: LocalDate` (Fim do intervalo consultado)
- `organizationId: Long` (Identificador da organização)
- `committeeId: Long` (Identificador da comissão)
- `rows: List<Row>` (Linhas da lista ou do relatório)
- `organizations: List<OrganizationOption>` (Organizações consultadas)
- `committees: List<CommitteeOption>` (Comissões consultadas)
- `memberships: List<OrganizationMembership>` (Onde a conta participa hoje, independente dos filtros: organizações aprovadas com o papel nelas e as comissões ativas dentro de cada uma)

#### Retorno
- `AttendanceReportDTO`: Instância de `AttendanceReportDTO` inicializada com as entradas indicadas nesta linha.

### `getFrom`
Retorna o campo `from`: início do intervalo consultado. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDate`: Início do intervalo consultado.

### `getTo`
Retorna o campo `to`: fim do intervalo consultado. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDate`: Fim do intervalo consultado.

### `getOrganizationId`
Retorna o campo `organizationId`: identificador da organização. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador da organização.

### `getCommitteeId`
Retorna o campo `committeeId`: identificador da comissão. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador da comissão.

### `getTotalMeetings`
Retorna o campo `totalMeetings`: quantidade total de reuniões consultadas. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `int`: Quantidade total de reuniões consultadas.

### `getTotalMinutes`
Retorna o campo `totalMinutes`: soma das durações de participação em minutos. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `long`: Soma das durações de participação em minutos.

### `getTotalCommittees`
Retorna o campo `totalCommittees`: quantidade total de comissões consultadas. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `int`: Quantidade total de comissões consultadas.

### `isMissingExit`
Retorna o indicador `missingExit`: indicação de participação sem saída registrada. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `boolean`: Indicação de participação sem saída registrada.

### `getRows`
Retorna o campo `rows`: linhas da lista ou do relatório. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `List<Row>`: Linhas da lista ou do relatório.

### `getOrganizations`
Retorna o campo `organizations`: organizações consultadas. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `List<OrganizationOption>`: Organizações consultadas.

### `getCommittees`
Retorna o campo `committees`: comissões consultadas. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `List<CommitteeOption>`: Comissões consultadas.

### `getMemberships`
Retorna o campo `memberships`: onde a conta participa hoje, independente dos filtros: organizações aprovadas com o papel nelas e as comissões ativas dentro de cada uma. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `List<OrganizationMembership>`: Onde a conta participa hoje, independente dos filtros: organizações aprovadas com o papel nelas e as comissões ativas dentro de cada uma.

## Tipo interno `AttendanceReportDTO.Row`

Reunião em que a conta registrou entrada: comissão, organização, entrada, saída, duração e se ainda pode ser aberta.

**Camada:** API (dto). **Arquivo:** [dto/AttendanceReportDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/AttendanceReportDTO.java#L15).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `meetingId` | `Long` | Identificador da reunião da reunião. |
| `title` | `String` | Título da reunião da linha. |
| `committeeId` | `Long` | Identificador da comissão da reunião. |
| `committeeName` | `String` | Nome da comissão da reunião. |
| `organizationId` | `Long` | Identificador da organização da comissão da reunião. |
| `organizationName` | `String` | Nome da organização da comissão da reunião. |
| `startsAt` | `LocalDateTime` | Data e hora local de início da reunião. |
| `enteredAt` | `LocalDateTime` | Instante da entrada registrada na reunião. |
| `leftAt` | `LocalDateTime` | Instante da saída registrada da reunião. |
| `durationMinutes` | `Long` | Minutos entre a entrada e a saída registradas na linha; null quando falta um dos registros. |
| `accessible` | `boolean` | Indica se a conta ainda pode abrir a reunião da linha (integrante ativo da comissão ou líder da organização). |

### Métodos ou funções declarados

#### `meetingId`
Devolve identificador da reunião da reunião. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `Long`: Identificador da reunião da reunião.

#### `title`
Devolve título da reunião da linha. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Título da reunião da linha.

#### `committeeId`
Devolve identificador da comissão da reunião. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `Long`: Identificador da comissão da reunião.

#### `committeeName`
Devolve nome da comissão da reunião. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Nome da comissão da reunião.

#### `organizationId`
Devolve identificador da organização da comissão da reunião. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `Long`: Identificador da organização da comissão da reunião.

#### `organizationName`
Devolve nome da organização da comissão da reunião. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Nome da organização da comissão da reunião.

#### `startsAt`
Devolve data e hora local de início da reunião. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `LocalDateTime`: Data e hora local de início da reunião.

#### `enteredAt`
Devolve instante da entrada registrada na reunião. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `LocalDateTime`: Instante da entrada registrada na reunião.

#### `leftAt`
Devolve instante da saída registrada da reunião. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `LocalDateTime`: Instante da saída registrada da reunião.

#### `durationMinutes`
Devolve minutos entre a entrada e a saída registradas na linha; null quando falta um dos registros. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `Long`: Minutos entre a entrada e a saída registradas na linha; null quando falta um dos registros.

#### `accessible`
Devolve indica se a conta ainda pode abrir a reunião da linha (integrante ativo da comissão ou líder da organização). Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `boolean`: Indica se a conta ainda pode abrir a reunião da linha (integrante ativo da comissão ou líder da organização).

O Java também fornece o construtor canônico, equals, hashCode e toString do record. A ficha enumera os acessores e as operações próprias, sem repetir os métodos padrão de Object.

## Tipo interno `AttendanceReportDTO.OrganizationOption`

Organização oferecida no filtro do relatório.

**Camada:** API (dto). **Arquivo:** [dto/AttendanceReportDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/AttendanceReportDTO.java#L18).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `organizationId` | `Long` | Identificador da organização oferecida no filtro do relatório. |
| `organizationName` | `String` | Nome da organização oferecida no filtro do relatório. |

### Métodos ou funções declarados

#### `organizationId`
Devolve identificador da organização oferecida no filtro do relatório. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `Long`: Identificador da organização oferecida no filtro do relatório.

#### `organizationName`
Devolve nome da organização oferecida no filtro do relatório. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Nome da organização oferecida no filtro do relatório.

O Java também fornece o construtor canônico, equals, hashCode e toString do record. A ficha enumera os acessores e as operações próprias, sem repetir os métodos padrão de Object.

## Tipo interno `AttendanceReportDTO.CommitteeOption`

Comissão oferecida no filtro do relatório, com a organização a que pertence.

**Camada:** API (dto). **Arquivo:** [dto/AttendanceReportDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/AttendanceReportDTO.java#L20).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `committeeId` | `Long` | Identificador da comissão oferecida no filtro do relatório. |
| `committeeName` | `String` | Nome da comissão oferecida no filtro do relatório. |
| `organizationId` | `Long` | Identificador da organização da comissão oferecida no filtro. |
| `organizationName` | `String` | Nome da organização da comissão oferecida no filtro. |

### Métodos ou funções declarados

#### `committeeId`
Devolve identificador da comissão oferecida no filtro do relatório. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `Long`: Identificador da comissão oferecida no filtro do relatório.

#### `committeeName`
Devolve nome da comissão oferecida no filtro do relatório. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Nome da comissão oferecida no filtro do relatório.

#### `organizationId`
Devolve identificador da organização da comissão oferecida no filtro. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `Long`: Identificador da organização da comissão oferecida no filtro.

#### `organizationName`
Devolve nome da organização da comissão oferecida no filtro. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Nome da organização da comissão oferecida no filtro.

O Java também fornece o construtor canônico, equals, hashCode e toString do record. A ficha enumera os acessores e as operações próprias, sem repetir os métodos padrão de Object.

## Tipo interno `AttendanceReportDTO.CommitteeMembership`

Comissão em que a conta está ativa hoje, com o papel nela.

**Camada:** API (dto). **Arquivo:** [dto/AttendanceReportDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/AttendanceReportDTO.java#L23).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `committeeId` | `Long` | Identificador da comissão em que a conta está ativa. |
| `committeeName` | `String` | Nome da comissão em que a conta está ativa. |
| `role` | `String` | Papel da conta ou do vínculo. |

### Métodos ou funções declarados

#### `committeeId`
Devolve identificador da comissão em que a conta está ativa. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `Long`: Identificador da comissão em que a conta está ativa.

#### `committeeName`
Devolve nome da comissão em que a conta está ativa. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Nome da comissão em que a conta está ativa.

#### `role`
Devolve papel da conta ou do vínculo. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Papel da conta ou do vínculo.

O Java também fornece o construtor canônico, equals, hashCode e toString do record. A ficha enumera os acessores e as operações próprias, sem repetir os métodos padrão de Object.

## Tipo interno `AttendanceReportDTO.OrganizationMembership`

Organização aprovada de que a conta participa hoje, com o papel nela e as comissões ativas dentro dela.

**Camada:** API (dto). **Arquivo:** [dto/AttendanceReportDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/AttendanceReportDTO.java#L26).

### Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `organizationId` | `Long` | Identificador da organização aprovada de que a conta participa. |
| `organizationName` | `String` | Nome da organização aprovada de que a conta participa. |
| `role` | `String` | Papel da conta ou do vínculo. |
| `committees` | `List<CommitteeMembership>` | Comissões consultadas. |

### Métodos ou funções declarados

#### `organizationId`
Devolve identificador da organização aprovada de que a conta participa. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `Long`: Identificador da organização aprovada de que a conta participa.

#### `organizationName`
Devolve nome da organização aprovada de que a conta participa. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Nome da organização aprovada de que a conta participa.

#### `role`
Devolve papel da conta ou do vínculo. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `String`: Papel da conta ou do vínculo.

#### `committees`
Devolve comissões consultadas. Visibilidade: público.

##### Entrada
Nenhuma.

##### Retorno
- `List<CommitteeMembership>`: Comissões consultadas.

O Java também fornece o construtor canônico, equals, hashCode e toString do record. A ficha enumera os acessores e as operações próprias, sem repetir os métodos padrão de Object.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
