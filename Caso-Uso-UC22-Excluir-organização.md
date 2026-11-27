# UC22 – Excluir organização

Este caso de uso faz parte da área Cadastro de Organização e corresponde ao requisito RF07 – Manter Organização.

Para maiores informações sobre o requisito, consulte o [RF07](RF07).

## Atores
Usuário

## Pré-condição
Estar autenticado; ser o dono (ORG_OWNER) ou o vice-líder (ORG_VICE_OWNER) da organização, que deve existir em qualquer estado.

## Pós-condição
Organização, comissões, vínculos, convites, solicitações de acesso e integrantes removidos; as contas permanecem. Auditoria ORGANIZATION_DELETED. Em caso de falha, nada é removido.

Voltar para [Casos de Uso](Casos-de-Uso).
