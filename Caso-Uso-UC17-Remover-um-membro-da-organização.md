# UC17 – Remover um membro da organização

Este caso de uso faz parte da área Cadastro de Usuário e corresponde ao requisito RF05 – Manter Membros da Organização.

Para maiores informações sobre o requisito, consulte o [RF05](RF05).

## Atores
Usuário

## Pré-condição
Estar autenticado; ser dono (remove qualquer integrante), vice (remove membro e subdono) ou subdono (remove membro); o alvo é integrante, diferente do executor e do dono.

## Pós-condição
O alvo perde o vínculo com a organização, com as comissões dela, e as suas solicitações e convites nela são excluídos; ACCESS_REVOKED é gravada. Em caso de falha, nada é removido.

Voltar para [Casos de Uso](Casos-de-Uso).
