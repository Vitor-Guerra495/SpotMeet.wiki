# UC111 – Escolher as datas do período

Este caso de uso faz parte da área Relatório Individual e corresponde ao requisito RF47 – Consultar Meu Relatório de Reuniões.

Para maiores informações sobre o requisito, consulte o [RF47](RF47).

## Atores
Usuário

## Pré-condição
Estar autenticado, na página "Meu Relatório", e tocar em "Escolher as datas".

## Pós-condição
Com a data final igual ou depois da inicial, "Aplicar Período" consulta o relatório das datas escolhidas e o filtro mostra "De 1 de novembro a 7 de novembro.". Com a data final antes da inicial, a mensagem "A data final não pode ser antes da data inicial." é exibida, nada é enviado ao servidor e o período anterior continua valendo. "Cancelar" volta ao relatório sem mudar o período.

Voltar para [Casos de Uso](Casos-de-Uso).
