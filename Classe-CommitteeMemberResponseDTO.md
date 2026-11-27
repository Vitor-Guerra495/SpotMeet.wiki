Saída de um vínculo, convite ou solicitação (usuário, comissão, status, papel, datas e quem convidou).

**Camada:** API (dto). **Arquivo:** [dto/CommitteeMemberResponseDTO.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/dto/CommitteeMemberResponseDTO.java#L12).

## Atributos ou valores mantidos pela unidade

| Nome | Tipo | Descrição |
|---|---|---|
| `id` | `Long` | Identificador do vínculo com a comissão. |
| `userId` | `Long` | Identificador da conta do integrante ou convidado do vínculo. |
| `userName` | `String` | Nome do integrante ou convidado do vínculo. |
| `userEmail` | `String` | E-mail do integrante ou convidado do vínculo. |
| `committeeId` | `Long` | Identificador da comissão do vínculo. |
| `committeeName` | `String` | Nome da comissão do vínculo. |
| `organizationId` | `Long` | Identificador da organização da comissão do vínculo. |
| `status` | `CommitteeMembershipStatus` | Situação do vínculo com a comissão. |
| `role` | `CommitteeRole` | Papel da conta ou do vínculo. |
| `requestedAt` | `LocalDateTime` | Instante do convite ou do pedido de entrada que criou o vínculo com a comissão. |
| `respondedAt` | `LocalDateTime` | Instante em que a resposta foi registrada. |
| `invitedByName` | `String` | Nome de conta que enviou o convite. |

## Métodos ou funções declarados

### `CommitteeMemberResponseDTO`
Inicializa a instância com os argumentos declarados. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `CommitteeMemberResponseDTO`: Instância de `CommitteeMemberResponseDTO` inicializada com as entradas indicadas nesta linha.

### `fromEntity`
Monta o objeto de resposta a partir da entidade recebida. Visibilidade: público, estático.

#### Entrada
- `cm: CommitteeMember` (Vínculo entre usuário e comissão (tabela committee_members): status (PENDING_USER_ACCEPTANCE, PENDING_LEADER_APPROVAL, ACTIVE, DECLINED), papel, quem convidou e datas; um vínculo por usuário e comissão (uq_committee_member))

#### Retorno
- `CommitteeMemberResponseDTO`: Novo DTO do vínculo com pessoa, comissão, organização, situação, papel e datas; nome de quem convidou fica null se não houver autor.

### `getId`
Retorna o campo `id`: identificador do vínculo com a comissão. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador do vínculo com a comissão.

### `getUserId`
Retorna o campo `userId`: identificador da conta do integrante ou convidado do vínculo. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador da conta do integrante ou convidado do vínculo.

### `getUserName`
Retorna o campo `userName`: nome do integrante ou convidado do vínculo. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Nome do integrante ou convidado do vínculo.

### `getUserEmail`
Retorna o campo `userEmail`: e-mail do integrante ou convidado do vínculo. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: E-mail do integrante ou convidado do vínculo.

### `getCommitteeId`
Retorna o campo `committeeId`: identificador da comissão do vínculo. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador da comissão do vínculo.

### `getCommitteeName`
Retorna o campo `committeeName`: nome da comissão do vínculo. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Nome da comissão do vínculo.

### `getOrganizationId`
Retorna o campo `organizationId`: identificador da organização da comissão do vínculo. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Long`: Identificador da organização da comissão do vínculo.

### `getStatus`
Retorna o campo `status`: situação do vínculo com a comissão. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `CommitteeMembershipStatus`: Situação do vínculo com a comissão.

### `getRole`
Retorna o campo `role`: papel da conta ou do vínculo. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `CommitteeRole`: Papel da conta ou do vínculo.

### `getRequestedAt`
Retorna o campo `requestedAt`: instante do convite ou do pedido de entrada que criou o vínculo com a comissão. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Instante do convite ou do pedido de entrada que criou o vínculo com a comissão.

### `getRespondedAt`
Retorna o campo `respondedAt`: instante em que a resposta foi registrada. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `LocalDateTime`: Instante em que a resposta foi registrada.

### `getInvitedByName`
Retorna o campo `invitedByName`: nome de conta que enviou o convite. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `String`: Nome de conta que enviou o convite.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
