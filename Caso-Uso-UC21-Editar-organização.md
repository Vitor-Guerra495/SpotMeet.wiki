# UC21 – Editar organização

Este caso de uso faz parte da área Cadastro de Organização e corresponde ao requisito RF07 – Manter Organização.

Para maiores informações sobre o requisito, consulte o [RF07](RF07).

## Atores
Usuário

## Pré-condição
Estar autenticado; ser o dono (ORG_OWNER) ou o vice-líder (ORG_VICE_OWNER) da organização, que deve existir em qualquer estado. O novo nome e a nova chave não coincidem com os de outra organização.

## Pós-condição
Nome, chave e escolha de aparecer na lista atualizados; estado de aprovação, dono e CNPJ preservados; a chave anterior deixa de localizar a organização. Auditoria ORGANIZATION_UPDATED. Em caso de falha, nada é alterado.

Voltar para [Casos de Uso](Casos-de-Uso).
