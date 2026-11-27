Este apêndice registra como os requisitos foram levantados e as decisões tomadas pela equipe em cada incremento.

# 11.1. Levantamento com a comunidade (Incremento 2)

O enunciado do Incremento 2 pede levantar com a comunidade os itens válidos para uma reunião. Em 20/10/2026 a equipe aplicou, por mensagem, um questionário de seis perguntas, respondido por quatro pessoas: João, Lavínia, Enrico e Guilherme. É uma amostra pequena e formada pelos próprios integrantes, usada para decidir os campos e as regras da reunião; não se trata de uma pesquisa de mercado.

| Pergunta | João | Lavínia | Enrico | Guilherme |
|---|---|---|---|---|
| 1. Quando você marca uma reunião, quais informações coloca? (título, data de início, data de término, pauta, local, link, outras) | Título, data de início, pauta e link | Título, data e hora de início e de fim, local | Título, link, local, início e término | Título, assunto, link e data de início |
| 2. Quais dessas informações são indispensáveis para você aceitar um convite? | Prioridade | Título e data | Pauta e prioridade | Título e data |
| 3. Prefere receber o convite para todos os integrantes automaticamente ou que o presidente escolha quem convidar? | O presidente escolhe | Escolher quem convidar | Opcional: todos ou pessoas específicas | O presidente escolhe |
| 4. O que você espera ao recusar um convite? (só recusar, informar o motivo, sugerir outro horário) | Informar o motivo | As três opções, como no Outlook | Recusar com comentário opcional | Informar o motivo |
| 5. Como você acha que a presença deve ser registrada? (cada um marca entrada e saída, o presidente marca, os dois) | O sistema marca automaticamente quem entrou e quem saiu | O sistema registra sozinho quando o líder escolher | Os dois, como verificação dupla | O presidente marca os dois |
| 6. O que você gostaria de ver numa lista de presença? (nome, horário de entrada, horário de saída, tempo total, resposta ao convite) | Nome, horários de entrada e saída e resposta | Só nome e horários | Nome, horário e resposta | Nome, horário e resposta |

Como as respostas foram aplicadas:

- **Dados da reunião (RF25):** título, início, término e pauta, pedidos no enunciado, mais local, link e prioridade (baixa, média ou alta), citados nas respostas.
- **Convidados (RF25 e RF26):** as quatro respostas pedem que o presidente escolha. Todos os integrantes ativos da comissão vêm marcados e o presidente desmarca quem não participa.
- **Recusa (RF30):** três respostas pedem o motivo ou um comentário, e a recusa aceita um comentário opcional de até 200 caracteres. As outras opções citadas uma vez ("talvez" e sugerir outro horário) ficaram fora, porque o enunciado pede aceite e recusa.
- **Presença (RF31 a RF33):** duas respostas pedem marcação automática, uma pede que o presidente marque e uma pede as duas formas. O aplicativo não detecta a presença sozinho (não usa localização nem câmera): cada integrante registra a própria entrada e saída, o presidente registra a de qualquer convidado e tem botões para registrar a entrada ou a saída de todos de uma vez. O horário gravado é sempre o do servidor.
- **Lista de presença (RF34 e RF35):** nome, resposta ao convite e horários de entrada e de saída de cada convidado, como pedido nas respostas.

# 11.2. Levantamento e decisões do Incremento 3

O enunciado do Incremento 3 estabeleceu ata de reunião, votação, relatório individual, manual de utilização e atualização tecnológica. Em 06/11/2026, a equipe definiu os responsáveis e comparou as regras propostas com os desenhos das telas. As divergências foram resolvidas no mesmo dia e complementadas em 07/11, antes da implementação. As decisões adotadas estão na tabela abaixo.

| Data | Assunto | Decisão adotada | Requisitos |
|---|---|---|---|
| 06/11 | Responsáveis | Enrico: ata; João: votação; Lavínia: relatório; Guilherme: manual; Vitor: SDK 58 e manutenção dos requisitos existentes | RF37 a RF48 e RNF14 |
| 06/11 | Conteúdo da ata | Três campos: Assuntos tratados e Decisões tomadas, obrigatórios no envio para aprovação, e Observações, opcional. Rascunho pode ser parcial | RF37, RF38 |
| 06/11 | Quem responde à ata | Pessoas que registraram entrada, exceto quem escreveu a ata. Quem não registrou entrada pode consultar, mas não responder | RF39, RF42 |
| 06/11 | Encerramento da aprovação | O presidente encerra. Aprovações em número maior que reprovações aprovam a ata; empate ou ausência de respostas reprovam | RF40 |
| 06/11 | Votação nominal | Quem registrou entrada pode votar uma vez, inclusive se já registrou saída. Sim, Não e Abstenção são opções distintas; justificativa é opcional na abstenção | RF44 |
| 06/11 | Visibilidade da votação | O presidente acompanha a contagem ao vivo. Os demais veem apenas o próprio voto enquanto a votação está aberta; depois do encerramento, o resultado nominal fica disponível aos usuários autorizados a consultar a reunião | RF43 a RF46 |
| 06/11 | Resultado da votação | Sem votos significa nenhum voto registrado. Sim igual a Não é empate, inclusive quando só houve abstenções | RF45, RF46 |
| 07/11 | Fechamento da votação | O presidente encerra ou o fim da reunião encerra a votação pelo horário. Não há fechamento automático só porque todos os presentes naquele momento votaram | RF45, RF46 |
| 07/11 | Presença após envio da ata | A correção de presença fica bloqueada desde o primeiro envio da ata, inclusive enquanto ela está Reprovada | RF33, RF38 |
| 07/11 | Ata reprovada | Continua Reprovada durante a correção. O reenvio inicia nova rodada de aprovação e limpa as respostas anteriores. Ata Aprovada não pode ser editada | RF41 |
| 06 e 07/11 | Reunião e ata | Uma ata por reunião, inclusive uma para cada ocorrência de série; ata somente após reunião encerrada e não cancelada. O envio exige alguém além do autor com entrada registrada | RF37, RF38 |
| 06 e 07/11 | Relatório individual | Consulta as próprias reuniões com entrada registrada. O período usa a data de início da reunião; sem saída, não se calcula tempo de participação nem se soma esse registro às horas totais | RF47 |
| 06 e 07/11 | Manual | Ajuda por perfil, cobrindo o aplicativo inteiro, com busca, passos e destaques textuais. Não usa imagens dentro do aplicativo. O mesmo conteúdo compõe o Doc/06 | RF48 |
| 06 e 07/11 | E-mails | Ata para aprovar, ata aprovada e ata reprovada têm aviso por e-mail. Votações não enviam e-mail | RF38, RF40, RF41 |

# 11.3. Decisões revistas para a apresentação final

Depois do retorno do professor de 17/11/2026, a equipe reviu decisões do Incremento 3 e acrescentou o encerramento da reunião pelo presidente. A maioria das mudanças foi aprovada em 21/11, e a confirmação do término em outro dia, em 25/11; todas foram implementadas de 22 a 25/11. Depois da reavaliação da ata pelo professor, em 26/11, a equipe aprovou e implementou em 27/11 as mudanças da ata e, no mesmo dia, os achados do grupo nos testes de 26/11 com o APK 1.4.0, os de 27/11, com a exclusão da conta (RF50), e a exportação em PDF das votações e do manual (RF46 e RF48). As linhas abaixo substituem as decisões da seção 11.2 sobre o mesmo assunto.

| Data | Assunto | Decisão adotada | Requisitos |
|---|---|---|---|
| 22/11 | Encerramento da reunião | O presidente encerra a reunião em andamento antes do término previsto. O término passa a ser o momento do encerramento (o previsto fica só na auditoria), quem ainda está presente tem a saída registrada nesse instante, as votações abertas são encerradas e a ata fica liberada. Não há e-mail de encerramento, e a reunião não pode ser reaberta | RF49 |
| 22/11 | Voto depois da saída | Vota quem registrou entrada e ainda não registrou saída. Substitui a decisão de 06/11 que permitia votar depois da saída | RF44 |
| 22/11 | Ajuda | A Ajuda do usuário mostra os tópicos de presidente de comissão e de líder da organização só para quem tem esses papéis. O administrador do sistema tem a própria Ajuda, no botão "Ajuda" das telas administrativas, só com os tópicos dele e sem Primeiros Passos | RF48 |
| 23/11 | Relatório individual | O relatório mostra onde a pessoa participa (organizações aprovadas e comissões ativas, com o papel), a organização de cada reunião, o filtro por organização e o link para abrir a reunião. A reunião de uma comissão de que a pessoa saiu continua no relatório, mas não abre | RF47 |
| 24/11 | Opções da votação | Na abertura, o presidente escolhe se a votação é secreta, se o voto pode ser trocado enquanto ela estiver aberta e, na que não é secreta, se o resultado parcial (só os números) aparece a todos. Na secreta, ninguém, nem o presidente, vê a contagem antes do encerramento nem quem votou em quê, e a abstenção não tem justificativa; o presidente vê quem ainda não votou. Na que não é secreta, o presidente acompanha ao vivo a contagem e os votos com nome. A própria pessoa sempre vê o seu voto. Substitui a decisão de 06/11 sobre a visibilidade | RF43 a RF46 |
| 24/11 | Tela da reunião | O detalhe da reunião tem as abas Detalhes, Presença, Votações e Ata. Presença aparece em toda situação; Votações, com a reunião em andamento ou encerrada; Ata, só com a reunião encerrada. O voltar leva da página interna para a aba de origem, da aba para Detalhes e de Detalhes para a lista | RF25 a RF35 e RF37 a RF46 |
| 24/11 | Monitoramento | O Monitoramento passa a mostrar as 17 tabelas do banco | RF20 |
| 25/11 | Término em outro dia | Com "Dia inteiro" desmarcado, quando o término cai em outro dia, o aplicativo pede a confirmação "Conferir o horário" antes de agendar ou de salvar a edição. A reunião de dia inteiro pode durar vários dias sem essa confirmação | RF25, RF26 |
| 27/11 | Quem responde à ata | Pessoas que registraram entrada, o presidente que escreveu a ata incluído. O envio continua exigindo alguém além do presidente com entrada, e o e-mail "Ata para aprovar" vai aos presentes, menos o presidente. Substitui a decisão de 06/11 | RF38, RF39, RF42 |
| 27/11 | Empate na aprovação | Ao escrever ou corrigir a ata, o presidente escolhe se o empate aprova ou reprova; sem escolha, o empate reprova, como nas atas anteriores. Sem respostas, a ata continua reprovada. Substitui a decisão de 06/11 sobre o empate | RF37, RF38, RF40, RF41 |
| 27/11 | Versões reprovadas | O reenvio guarda a versão reprovada (texto, datas, regra do empate, totais e respostas) antes de limpar as respostas. Quem vê a reunião lê as versões e os totais e a própria resposta; o presidente vê a resposta de cada pessoa. Complementa a decisão de 07/11 sobre a ata reprovada | RF41, RF42 |
| 27/11 | Data e hora das respostas | A data e a hora de cada resposta e do encerramento, já gravadas, aparecem na lista de respostas do presidente, nas versões anteriores e no cartão e na página da ata | RF40, RF42 |
| 27/11 | Erros da ata | O rascunho vazio e o envio incompleto mostram o erro do mesmo jeito: embaixo do campo e repetido acima dos botões | RF37, RF38 |
| 27/11 | Monitoramento | O Monitoramento passa a mostrar as 19 tabelas do banco, com as duas das versões reprovadas da ata | RF20 |
| 27/11 | Reunião repetida | O servidor recusa agendar uma reunião igual a outra não cancelada da mesma comissão: mesmo título, sem diferença de maiúsculas, mesmo início e mesmo término. Na série, vale a primeira data. A edição não faz essa verificação | RF25 |
| 27/11 | Sem resposta do servidor | As alterações de reunião, presença, votação e ata, as ações da aba Organização e a exclusão da conta esperam até 30 segundos pela resposta. Sem resposta, o aplicativo pede para conferir se a ação foi feita antes de tentar de novo, em vez de "Tente novamente" | RF25, RNF09 |
| 27/11 | Regra da senha no login | O login mostra a regra da senha embaixo do campo, só como informação. O cadastro, a recuperação e os Ajustes continuam com a lista de regras marcadas | RF02 |
| 27/11 | Botão aguardando o servidor | Nas ações da aba Organização, como aprovar um pedido de acesso, o botão tocado mostra o indicador de carregamento até a resposta | RF04 |
| 27/11 | Avisos no topo | Um toque no aviso, ou um arraste para cima ou para o lado, fecha o aviso; fora do cartão, o toque passa para o que está atrás | RNF09 |
| 27/11 | Problemas e soluções | A Ajuda ganha a parte "Problemas e soluções", com 8 tópicos, para todos menos o administrador, também sem conexão com o servidor | RF48 |
| 27/11 | Exclusão da conta | A própria pessoa exclui a conta em Ajustes > Segurança, digitando EXCLUIR. A conta é anonimizada na hora ("Usuário excluído"), a sessão termina em todos os aparelhos e o e-mail fica livre. Os vínculos, as presenças, as atas, os votos e a auditoria continuam com esse nome; pedidos, convites, convites de reuniões futuras e a foto saem. O dono de uma organização passa a liderança ou exclui a organização antes; o administrador do sistema não exclui a conta | RF50 |
| 27/11 | Capa em segundo plano | Com a biometria habilitada, a capa que esconde o conteúdo na lista de aplicativos recentes repete a abertura do aplicativo, sem cadeado, para não parecer a tela de bloqueio ao voltar antes do prazo | RF02, RF36 |
| 27/11 | Pendência da ata | Sem ninguém além do presidente com entrada, a aba Ata não mostra pendência e o cartão explica que a ata não pode ser enviada, porque a entrada não pode mais ser registrada depois do término | RF37 |
| 27/11 | Exportação em PDF | Na aba Votações, "Exportar Votações em PDF" gera o PDF das votações da reunião a partir da lista já carregada, mantendo o sigilo da votação secreta e deixando de fora o próprio voto; na Ajuda, "Baixar Manual em PDF" gera o PDF com os tópicos do papel da pessoa (também sem conexão, com as partes básicas), usando a biblioteca `expo-print` | RF46, RF48 |

# 11.4. Rastreabilidade e revisão

As decisões deste apêndice são detalhadas nos formulários e sequências da seção 6.3. Campos, limites e relações persistidas constam nas fichas das seções 6.2 e 7. Os casos de teste da seção 10.3 verificam o comportamento esperado. Quando uma regra muda, esses registros são revistos em conjunto, com a data da decisão.

Voltar para [Documentação](Documentação).
