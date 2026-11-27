# UC39 – Aprovar ou rejeitar solicitação de entrada em comissão

Este caso de uso faz parte da área Cadastro de Comissão e corresponde ao requisito RF12 – Solicitar Entrada em Comissão.

Para maiores informações sobre o requisito, consulte o [RF12](RF12).

## Atores
Usuário

## Pré-condição
Estar autenticado e ser líder da organização da comissão. O vínculo deve existir e estar em PENDING_LEADER_APPROVAL.

## Pós-condição
Sucesso: vínculo ACTIVE (aprovação) ou DECLINED (rejeição), com responded_at; auditoria COMMITTEE_JOIN_APPROVED ou COMMITTEE_JOIN_REJECTED. Falha (solicitação inexistente ou já respondida): nada é alterado.

Voltar para [Casos de Uso](Casos-de-Uso).
