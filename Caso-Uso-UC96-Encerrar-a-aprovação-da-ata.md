# UC96 – Encerrar a aprovação da ata

Este caso de uso faz parte da área Ata de Reunião e corresponde ao requisito RF40 – Encerrar Aprovação da Ata.

Para maiores informações sobre o requisito, consulte o [RF40](RF40).

## Atores
Usuário

## Pré-condição
Estar autenticado; ser o presidente da comissão; a ata estar "Em aprovação".

## Pós-condição
Ata "Aprovada", quando as aprovações superam as reprovações ou, no empate, quando a regra escolhida no envio aprova, ou "Reprovada", na maioria contra, sem respostas ou no empate com a regra que reprova, com a data do encerramento; cada presente recebe o e-mail "Ata aprovada" ou "Ata reprovada"; a ata aprovada não pode mais ser alterada, e a reprovada volta a mostrar o número 1 na aba "Ata" do presidente; a auditoria é registrada.

Voltar para [Casos de Uso](Casos-de-Uso).
