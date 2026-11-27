# UC90 – Escrever a ata da reunião

Este caso de uso faz parte da área Ata de Reunião e corresponde ao requisito RF37 – Escrever e Salvar Rascunho da Ata.

Para maiores informações sobre o requisito, consulte o [RF37](RF37).

## Atores
Usuário

## Pré-condição
Estar autenticado; ser o presidente (integrante ativo com papel COMMITTEE_ADMIN) da comissão; a reunião estar encerrada (pelo horário de término ou pelo presidente, RF49) e não cancelada; a reunião ainda não ter ata; ao menos um dos três campos preenchido.

## Pós-condição
Ata criada com situação "Rascunho" (DRAFT), autor, data da alteração e a regra do empate escolhida; só o presidente vê o texto, e a aba "Ata" continua com o número 1 até o envio; a auditoria é registrada.

Voltar para [Casos de Uso](Casos-de-Uso).
