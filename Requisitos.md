# Requisitos Funcionais

Descrevem as funcionalidades do sistema de maneira simples e concisa. Cada requisito funcional tem uma página própria, com o formulário completo, o diagrama de sequência e os casos de uso.

## Cadastro de Usuário

### RF01 – Cadastrar Usuário
O sistema deve permitir que uma pessoa crie uma conta informando nome, e-mail e senha (repetida na confirmação) e a ative confirmando o e-mail com um código de 6 dígitos, podendo pedir um novo código; ao confirmar, a pessoa já entra no aplicativo. Consulte o [RF01](RF01) para mais detalhes. Casos de uso: [UC01](Caso-Uso-UC01-Cadastrar-conta), [UC02](Caso-Uso-UC02-Confirmar-o-e-mail-com-o-código), [UC03](Caso-Uso-UC03-Reenviar-o-código-de-confirmação).

### RF02 – Autenticar Usuário
O sistema deve permitir que o usuário e o administrador do sistema entrem no aplicativo informando e-mail e senha ou escolhendo uma conta Google no APK Android compatível, criando a conta local no primeiro acesso pelo Google quando necessário. Quando a biometria estiver habilitada, deve permitir desbloquear o aplicativo com a sessão guardada e encerrar a sessão quando o token deixar de valer. Consulte o [RF02](RF02) para mais detalhes. Casos de uso: [UC04](Caso-Uso-UC04-Autenticar-com-e-mail-e-senha), [UC05](Caso-Uso-UC05-Autenticar-com-Google), [UC06](Caso-Uso-UC06-Entrar-por-biometria-ao-reabrir-o-aplicativo).

### RF03 – Solicitar Acesso à Organização
O sistema deve permitir ao usuário solicitar acesso a uma organização aprovada informando a chave de acesso dela ou escolhendo-a na lista das organizações aprovadas que aceitam aparecer, e aceitar ou recusar os convites de organização que receber. Consulte o [RF03](RF03) para mais detalhes. Casos de uso: [UC07](Caso-Uso-UC07-Solicitar-acesso-a-uma-organização-pela-chave), [UC08](Caso-Uso-UC08-Consultar-os-convites-de-organização-recebidos), [UC09](Caso-Uso-UC09-Responder-a-um-convite-de-organização).

### RF04 – Avaliar Solicitação de Acesso
O sistema deve permitir ao dono ou ao vice-líder da organização consultar, aprovar ou rejeitar as solicitações de acesso e convidar pessoas já cadastradas para a organização. Consulte o [RF04](RF04) para mais detalhes. Casos de uso: [UC10](Caso-Uso-UC10-Consultar-as-solicitações-de-acesso-pendentes), [UC11](Caso-Uso-UC11-Aprovar-uma-solicitação-de-acesso), [UC12](Caso-Uso-UC12-Rejeitar-uma-solicitação-de-acesso), [UC13](Caso-Uso-UC13-Convidar-uma-pessoa-para-a-organização).

### RF05 – Manter Membros da Organização
O sistema deve permitir aos líderes da organização consultar os membros, promovê-los, rebaixá-los e revogar o seu acesso, respeitando a hierarquia de cargos, e ao dono transferir a liderança a outro integrante. Consulte o [RF05](RF05) para mais detalhes. Casos de uso: [UC14](Caso-Uso-UC14-Consultar-os-membros-da-organização), [UC15](Caso-Uso-UC15-Promover-um-membro), [UC16](Caso-Uso-UC16-Rebaixar-um-membro), [UC17](Caso-Uso-UC17-Remover-um-membro-da-organização), [UC18](Caso-Uso-UC18-Transferir-a-liderança-da-organização).

## Cadastro de Organização

### RF06 – Cadastrar Organização
O sistema deve permitir ao usuário cadastrar uma nova organização, informando o nome, a chave de acesso e se ela aparece na lista de organizações da aba "Entrar", que fica pendente até a aprovação do administrador do sistema e tem o próprio usuário como dono. Consulte o [RF06](RF06) para mais detalhes. Casos de uso: [UC19](Caso-Uso-UC19-Cadastrar-organização).

### RF07 – Manter Organização
O sistema deve permitir ao usuário consultar as suas organizações, ao dono ou ao vice-líder editar a organização, inclusive se ela aparece na lista de organizações, ou excluí-la, ao dono pedir uma única reavaliação de uma organização recusada e ao dono, ou ao administrador do sistema com perfil SYSADMIN, transferir a liderança de uma organização aprovada para outro integrante. Consulte o [RF07](RF07) para mais detalhes. Casos de uso: [UC20](Caso-Uso-UC20-Consultar-minhas-organizações), [UC21](Caso-Uso-UC21-Editar-organização), [UC22](Caso-Uso-UC22-Excluir-organização), [UC23](Caso-Uso-UC23-Transferir-a-liderança-de-uma-organização-pelo-painel-administrativo), [UC29](Caso-Uso-UC29-Pedir-reavaliação-de-organização-recusada).

### RF08 – Gerenciar Organizações
O sistema deve permitir ao administrador do sistema consultar as organizações e aprovar, recusar, bloquear ou reativar o seu cadastro, informando um motivo na recusa e no bloqueio. Consulte o [RF08](RF08) para mais detalhes. Casos de uso: [UC24](Caso-Uso-UC24-Consultar-organizações-cadastradas), [UC25](Caso-Uso-UC25-Consultar-organizações-pendentes), [UC26](Caso-Uso-UC26-Aprovar-ou-reativar-organização), [UC27](Caso-Uso-UC27-Recusar-organização), [UC28](Caso-Uso-UC28-Bloquear-organização).

## Cadastro de Comissão

### RF09 – Cadastrar Comissão
O sistema deve permitir ao dono, ao vice-líder e ao subdono de uma organização aprovada cadastrar comissões dentro dela, com nome único na organização (sem diferenciar maiúsculas, minúsculas e espaços extras) e descrição opcional. Consulte o [RF09](RF09) para mais detalhes. Casos de uso: [UC30](Caso-Uso-UC30-Cadastrar-comissão).

### RF10 – Manter Comissão
O sistema deve permitir aos integrantes da organização consultar as comissões dela, com a quantidade de integrantes ativos e de vínculos pendentes, e ao dono, ao vice-líder e ao subdono editar o nome e a descrição das comissões. O aplicativo oferece a exclusão da comissão ao dono e ao vice-líder. Consulte o [RF10](RF10) para mais detalhes. Casos de uso: [UC31](Caso-Uso-UC31-Consultar-comissões-da-organização), [UC32](Caso-Uso-UC32-Editar-comissão), [UC33](Caso-Uso-UC33-Excluir-comissão).

### RF11 – Convidar Membro para Comissão
O sistema deve permitir ao dono, ao vice-líder e ao subdono convidar para uma comissão os integrantes da organização que ainda não participam dela, escolhendo-os numa lista na própria comissão, e ao convidado consultar os seus convites pendentes e aceitar ou recusar cada um. Consulte o [RF11](RF11) para mais detalhes. Casos de uso: [UC34](Caso-Uso-UC34-Convidar-integrante-para-comissão), [UC35](Caso-Uso-UC35-Consultar-convites-de-comissão), [UC36](Caso-Uso-UC36-Aceitar-ou-recusar-convite-de-comissão).

### RF12 – Solicitar Entrada em Comissão
O sistema deve permitir ao integrante da organização solicitar a entrada em uma comissão, e ao dono, ao vice-líder e ao subdono consultar as solicitações pendentes e aprová-las ou rejeitá-las. Consulte o [RF12](RF12) para mais detalhes. Casos de uso: [UC37](Caso-Uso-UC37-Solicitar-entrada-em-comissão), [UC38](Caso-Uso-UC38-Consultar-solicitações-de-entrada-em-comissão), [UC39](Caso-Uso-UC39-Aprovar-ou-rejeitar-solicitação-de-entrada-em-comissão).

### RF13 – Manter Integrantes da Comissão
O sistema deve permitir consultar a situação de um integrante em cada comissão da organização e, ao dono, ao vice-líder e ao subdono, remover o vínculo do integrante com uma comissão. Consulte o [RF13](RF13) para mais detalhes. Casos de uso: [UC40](Caso-Uso-UC40-Consultar-a-situação-de-um-integrante-nas-comissões), [UC41](Caso-Uso-UC41-Remover-integrante-da-comissão).

## Configurações de Usuário

### RF14 – Alterar Senha
O sistema deve permitir ao usuário autenticado trocar a sua senha, informando a senha atual ou, se não a tiver (conta criada pelo Google ou senha esquecida), um código enviado ao e-mail da conta. Ao concluir, as sessões abertas da conta são encerradas e o usuário entra novamente com a nova senha. Consulte o [RF14](RF14) para mais detalhes. Casos de uso: [UC42](Caso-Uso-UC42-Alterar-senha).

### RF15 – Recuperar Conta
O sistema deve permitir ao usuário que esqueceu a senha recuperar a conta por meio de um código de seis dígitos enviado ao seu e-mail, em três etapas: solicitar o código, validá-lo e definir a nova senha. Consulte o [RF15](RF15) para mais detalhes. Casos de uso: [UC43](Caso-Uso-UC43-Recuperar-conta).

### RF16 – Alterar Dados Pessoais
O sistema deve permitir ao usuário consultar e alterar os seus dados pessoais: nome, biografia, status de presença (Presente, Ausente ou Ocupado) e foto de perfil. O status de presença é visto pelos demais integrantes na lista de membros da organização. O e-mail é exibido apenas para leitura e é alterado pelo RF18. Consulte o [RF16](RF16) para mais detalhes. Casos de uso: [UC44](Caso-Uso-UC44-Consultar-dados-pessoais), [UC45](Caso-Uso-UC45-Alterar-nome-e-biografia), [UC46](Caso-Uso-UC46-Alterar-disponibilidade), [UC47](Caso-Uso-UC47-Adicionar-ou-trocar-foto-de-perfil), [UC48](Caso-Uso-UC48-Remover-foto-de-perfil), [UC49](Caso-Uso-UC49-Ver-a-foto-de-outra-pessoa).

### RF17 – Definir Tema
O sistema deve permitir ao usuário escolher entre o tema claro e o tema escuro do aplicativo, com prévia imediata, e gravar a escolha para os próximos acessos. Consulte o [RF17](RF17) para mais detalhes. Casos de uso: [UC50](Caso-Uso-UC50-Definir-tema).

### RF18 – Alterar E-mail
O sistema deve permitir ao usuário trocar o seu e-mail, confirmando a posse do e-mail atual e do novo e-mail por códigos de seis dígitos. Consulte o [RF18](RF18) para mais detalhes. Casos de uso: [UC51](Caso-Uso-UC51-Alterar-e-mail).

### RF36 – Configurar Bloqueio Biométrico
O sistema deve permitir ao usuário habilitar ou desabilitar o bloqueio do aplicativo por biometria e escolher depois de quanto tempo fora do aplicativo o desbloqueio volta a ser pedido. Consulte o [RF36](RF36) para mais detalhes. Casos de uso: [UC52](Caso-Uso-UC52-Habilitar-o-bloqueio-biométrico), [UC53](Caso-Uso-UC53-Definir-o-prazo-do-bloqueio), [UC54](Caso-Uso-UC54-Desabilitar-o-bloqueio-biométrico).

### RF50 – Excluir Conta
O sistema deve permitir ao usuário excluir a própria conta, confirmando com a palavra EXCLUIR. A exclusão é imediata e encerra a sessão em todos os aparelhos; nas organizações, comissões e reuniões de que a pessoa participou, ela passa a aparecer como "Usuário excluído", e o e-mail fica livre para um novo cadastro. Consulte o [RF50](RF50) para mais detalhes. Casos de uso: [UC55](Caso-Uso-UC55-Excluir-a-própria-conta).

## Informações do Sistema

### RF19 – Inicializar Sistema
O sistema deve criar o banco de dados, as tabelas e a conta do administrador do sistema quando o servidor é iniciado, e o aplicativo deve localizar o servidor na rede, permitir informar o seu endereço e avisar sobre uma versão mais nova do aplicativo Android. Consulte o [RF19](RF19) para mais detalhes. Casos de uso: [UC56](Caso-Uso-UC56-Iniciar-o-servidor), [UC57](Caso-Uso-UC57-Abrir-o-aplicativo-e-localizar-o-servidor), [UC58](Caso-Uso-UC58-Configurar-o-endereço-do-servidor), [UC59](Caso-Uso-UC59-Atualizar-o-aplicativo-Android).

### RF20 – Consultar Status do Sistema
O sistema deve permitir ao administrador do sistema consultar o estado geral do sistema e dos subsistemas Banco de dados, Rede e Recursos, com a versão, o tempo em execução e os detalhes do banco de dados (inclusive o número de linhas de cada tabela), da API e da JVM. Consulte o [RF20](RF20) para mais detalhes. Casos de uso: [UC60](Caso-Uso-UC60-Consultar-o-status-do-sistema), [UC61](Caso-Uso-UC61-Consultar-os-detalhes-de-banco-API-e-recursos).

### RF21 – Consultar Relatórios
O sistema deve permitir ao administrador do sistema consultar relatórios com os totais de usuários, organizações, comissões e registros de auditoria e as atividades recentes, com e-mails mascarados e detalhes sanitizados. Consulte o [RF21](RF21) para mais detalhes. Casos de uso: [UC62](Caso-Uso-UC62-Consultar-os-relatórios).

### RF22 – Reiniciar Subsistemas
O sistema deve permitir ao administrador do sistema reiniciar um subsistema por vez (Banco de dados ou Recursos no aplicativo, e também Rede pela API), informando o motivo, com registro em auditoria. Consulte o [RF22](RF22) para mais detalhes. Casos de uso: [UC63](Caso-Uso-UC63-Reiniciar-um-subsistema).

### RF23 – Resetar Sistema
O sistema deve permitir ao administrador do sistema apagar todos os dados, preservando apenas a conta do administrador que executa a ação, mediante a digitação de um texto de confirmação, e encerrar todas as sessões. Consulte o [RF23](RF23) para mais detalhes. Casos de uso: [UC64](Caso-Uso-UC64-Resetar-o-sistema).

## Reuniões e Lista de Presença (Incremento 2)

### RF24 – Designar Presidente da Comissão
O sistema deve permitir ao dono, ao vice-líder ou ao subdono da organização designar, entre os integrantes ativos de uma comissão, o seu presidente, e substituí-lo quando necessário. Consulte o [RF24](RF24) para mais detalhes. Casos de uso: [UC65](Caso-Uso-UC65-Consultar-os-integrantes-ativos-de-uma-comissão), [UC66](Caso-Uso-UC66-Designar-o-presidente-da-comissão).

### RF25 – Agendar Reunião
O sistema deve permitir ao presidente da comissão agendar uma reunião, informando título, datas e horários (ou dia inteiro), frequência de repetição, modalidade, local, link, pauta, anexo da pauta e prioridade, e avisar os convidados por e-mail, sem agendar duas vezes a mesma reunião. Consulte o [RF25](RF25) para mais detalhes. Casos de uso: [UC67](Caso-Uso-UC67-Agendar-reunião), [UC68](Caso-Uso-UC68-Agendar-reunião-que-se-repete), [UC69](Caso-Uso-UC69-Anexar-documento-à-pauta).

### RF26 – Editar Reunião
O sistema deve permitir ao presidente da comissão editar os dados e a lista de convidados de uma reunião agendada ou em andamento, avisando os convidados por e-mail do que mudou; numa reunião que se repete, só a data escolhida é alterada. Consulte o [RF26](RF26) para mais detalhes. Casos de uso: [UC70](Caso-Uso-UC70-Editar-reunião).

### RF27 – Cancelar Reunião
O sistema deve permitir ao presidente da comissão cancelar uma reunião que ainda não terminou, com motivo opcional enviado por e-mail aos convidados; numa reunião que se repete, só a data escolhida é cancelada. Consulte o [RF27](RF27) para mais detalhes. Casos de uso: [UC71](Caso-Uso-UC71-Cancelar-reunião).

### RF28 – Consultar Reuniões
O sistema deve permitir aos integrantes da comissão e aos líderes da organização consultar as reuniões e baixar o anexo da pauta, e ao usuário consultar as reuniões para as quais foi convidado, com a sua resposta, os convites ainda sem resposta, as reuniões das comissões que preside, com as recusas dos convidados, e, para o dono, o vice-líder e o subdono, as reuniões de todas as comissões da organização, só para leitura. Consulte o [RF28](RF28) para mais detalhes. Casos de uso: [UC72](Caso-Uso-UC72-Consultar-minhas-reuniões), [UC73](Caso-Uso-UC73-Consultar-o-detalhe-de-uma-reunião), [UC74](Caso-Uso-UC74-Consultar-os-convites-sem-resposta), [UC75](Caso-Uso-UC75-Baixar-o-anexo-da-pauta), [UC76](Caso-Uso-UC76-Abrir-a-reunião-pelo-e-mail).

### RF29 – Convidar Integrantes para a Reunião
O sistema deve permitir ao presidente da comissão escolher, entre os integrantes ativos, quem é convidado para a reunião. Consulte o [RF29](RF29) para mais detalhes. Casos de uso: [UC77](Caso-Uso-UC77-Escolher-os-convidados-da-reunião).

### RF30 – Responder Convite de Reunião
O sistema deve permitir ao convidado aceitar ou recusar o convite, com comentário opcional na recusa, enquanto a reunião não terminar nem for cancelada, e avisar o presidente de cada recusa por e-mail; numa reunião que se repete, cada data tem a sua resposta. Consulte o [RF30](RF30) para mais detalhes. Casos de uso: [UC78](Caso-Uso-UC78-Aceitar-convite-de-reunião), [UC79](Caso-Uso-UC79-Recusar-convite-de-reunião).

### RF31 – Registrar Entrada na Reunião
O sistema deve permitir a cada convidado registrar a própria entrada e ao presidente registrar a entrada de qualquer convidado, individualmente ou de todos que aceitaram, enquanto a reunião está em andamento. Consulte o [RF31](RF31) para mais detalhes. Casos de uso: [UC80](Caso-Uso-UC80-Registrar-a-própria-entrada), [UC81](Caso-Uso-UC81-Registrar-a-entrada-de-outro-convidado), [UC82](Caso-Uso-UC82-Registrar-a-entrada-de-todos-que-aceitaram).

### RF32 – Registrar Saída da Reunião
O sistema deve permitir a cada convidado registrar a própria saída e ao presidente registrar a saída de qualquer convidado, individualmente ou de todos que estão dentro, enquanto a reunião está em andamento. Consulte o [RF32](RF32) para mais detalhes. Casos de uso: [UC83](Caso-Uso-UC83-Registrar-a-própria-saída), [UC84](Caso-Uso-UC84-Registrar-a-saída-de-outro-convidado), [UC85](Caso-Uso-UC85-Registrar-a-saída-de-todos-que-estão-dentro).

### RF33 – Corrigir Registros de Presença
O sistema deve permitir ao presidente da comissão apagar a entrada e a saída registradas de um convidado. Consulte o [RF33](RF33) para mais detalhes. Casos de uso: [UC86](Caso-Uso-UC86-Corrigir-os-registros-de-presença-de-um-convidado).

### RF34 – Gerar Lista de Presença
O sistema deve permitir ao presidente da comissão gerar a lista de presença de uma reunião que já começou e não foi cancelada. Consulte o [RF34](RF34) para mais detalhes. Casos de uso: [UC87](Caso-Uso-UC87-Gerar-a-lista-de-presença).

### RF35 – Consultar Lista de Presença
O sistema deve permitir aos integrantes da comissão e aos líderes da organização consultar a lista de presença depois de gerada. Consulte o [RF35](RF35) para mais detalhes. Casos de uso: [UC88](Caso-Uso-UC88-Consultar-a-lista-de-presença).

### RF49 – Encerrar Reunião
O sistema deve permitir ao presidente da comissão encerrar uma reunião em andamento antes do horário de término, registrando a saída de quem ainda está presente e encerrando as votações abertas, para que a ata possa ser escrita. Consulte o [RF49](RF49) para mais detalhes. Casos de uso: [UC89](Caso-Uso-UC89-Encerrar-reunião).

## Ata de Reunião (Incremento 3)

### RF37 – Escrever e Salvar Rascunho da Ata
O sistema deve permitir ao presidente da comissão, depois que a reunião terminar (no horário previsto ou encerrada por ele, RF49), escrever a ata em três partes (assuntos tratados, decisões tomadas e observações), escolher se o empate na aprovação aprova ou reprova a ata e salvá-la como rascunho, visível só para ele até o envio. Consulte o [RF37](RF37) para mais detalhes. Casos de uso: [UC90](Caso-Uso-UC90-Escrever-a-ata-da-reunião), [UC91](Caso-Uso-UC91-Editar-o-rascunho-da-ata).

### RF38 – Enviar Ata para Aprovação
O sistema deve permitir ao presidente da comissão enviar a ata, com a regra do empate escolhida, para a aprovação das pessoas que registraram entrada na reunião, ele incluído, avisando as demais por e-mail; a partir do envio, a presença da reunião não pode mais ser corrigida. Consulte o [RF38](RF38) para mais detalhes. Casos de uso: [UC92](Caso-Uso-UC92-Enviar-a-ata-para-aprovação).

### RF39 – Aprovar ou Reprovar Ata
O sistema deve permitir a cada pessoa que registrou entrada na reunião, inclusive o presidente que escreveu a ata, aprová-la ou reprová-la uma vez em cada rodada de aprovação, com motivo obrigatório na reprovação. Consulte o [RF39](RF39) para mais detalhes. Casos de uso: [UC93](Caso-Uso-UC93-Aprovar-a-ata), [UC94](Caso-Uso-UC94-Reprovar-a-ata-com-motivo).

### RF40 – Encerrar Aprovação da Ata
O sistema deve permitir ao presidente da comissão acompanhar as respostas, com a data e a hora de cada uma, e encerrar a aprovação da ata, que fica aprovada quando as aprovações superam as reprovações, reprovada na maioria contra ou sem respostas e, no empate, aprovada ou reprovada conforme a regra escolhida no envio, avisando os presentes do resultado por e-mail. Consulte o [RF40](RF40) para mais detalhes. Casos de uso: [UC95](Caso-Uso-UC95-Acompanhar-as-respostas-da-ata), [UC96](Caso-Uso-UC96-Encerrar-a-aprovação-da-ata).

### RF41 – Corrigir e Reenviar Ata
O sistema deve permitir ao presidente da comissão corrigir a ata reprovada, com os motivos de cada reprovação à vista, e reenviá-la para uma nova rodada de aprovação, em que a contagem recomeça; a versão reprovada fica guardada, com o texto e as respostas. Consulte o [RF41](RF41) para mais detalhes. Casos de uso: [UC97](Caso-Uso-UC97-Corrigir-e-reenviar-a-ata-reprovada).

### RF42 – Consultar Ata
O sistema deve permitir aos integrantes da comissão e aos líderes da organização consultar a situação da ata de uma reunião e, depois do envio, o seu conteúdo, com presentes e ausentes, a data e a hora do resultado e as versões reprovadas, e ao usuário consultar as atas que ainda precisa aprovar ou reprovar. Consulte o [RF42](RF42) para mais detalhes. Casos de uso: [UC98](Caso-Uso-UC98-Consultar-a-ata-da-reunião), [UC99](Caso-Uso-UC99-Consultar-as-atas-para-responder).

## Votação em Reunião (Incremento 3)

### RF43 – Abrir Votação
O sistema deve permitir ao presidente da comissão abrir, durante uma reunião em andamento, uma votação com uma pergunta e uma descrição opcional, escolhendo se ela é secreta, se o voto pode ser trocado e se o resultado parcial aparece, para ser respondida pelas pessoas presentes na reunião. Consulte o [RF43](RF43) para mais detalhes. Casos de uso: [UC100](Caso-Uso-UC100-Abrir-votação).

### RF44 – Votar
O sistema deve permitir a quem está presente na reunião (com a entrada registrada e sem a saída) votar Sim, Não ou Abstenção numa votação aberta, com justificativa opcional na abstenção, exceto na votação secreta, e trocar o voto enquanto a votação estiver aberta, quando o presidente permitiu a troca. Consulte o [RF44](RF44) para mais detalhes. Casos de uso: [UC101](Caso-Uso-UC101-Votar-Sim-ou-Não), [UC102](Caso-Uso-UC102-Abster-se-com-justificativa-opcional), [UC103](Caso-Uso-UC103-Trocar-o-voto).

### RF45 – Encerrar Votação
O sistema deve permitir ao presidente da comissão encerrar uma votação aberta; a votação também se encerra sozinha quando a reunião termina ou é cancelada. Consulte o [RF45](RF45) para mais detalhes. Casos de uso: [UC104](Caso-Uso-UC104-Encerrar-votação).

### RF46 – Consultar Resultado da Votação
O sistema deve permitir aos integrantes da comissão e aos líderes da organização consultar as votações da reunião: enquanto a votação está aberta, o presidente acompanha quem votou e, na votação que não é secreta, a contagem e os votos, e os demais veem o próprio voto e, com o resultado parcial, a contagem sem os nomes; depois do encerramento, todos veem o resultado e, na votação que não é secreta, o voto de cada pessoa. O sistema também deve permitir exportar as votações da reunião em PDF, com o mesmo conteúdo que a pessoa vê na tela. Consulte o [RF46](RF46) para mais detalhes. Casos de uso: [UC105](Caso-Uso-UC105-Consultar-as-votações-da-reunião), [UC106](Caso-Uso-UC106-Acompanhar-a-votação-aberta), [UC107](Caso-Uso-UC107-Consultar-o-resultado-da-votação), [UC108](Caso-Uso-UC108-Exportar-as-votações-em-PDF).

## Relatório Individual (Incremento 3)

### RF47 – Consultar Meu Relatório de Reuniões
O sistema deve permitir ao usuário consultar o seu relatório de reuniões: as organizações e as comissões de que participa, com o papel em cada uma, e as reuniões em que registrou entrada, com a organização, a comissão, a entrada, a saída e o tempo em cada uma e os totais de reuniões, horas e comissões, filtrando por período, por organização e por comissão e abrindo cada reunião listada. Consulte o [RF47](RF47) para mais detalhes. Casos de uso: [UC109](Caso-Uso-UC109-Consultar-o-meu-relatório-de-reuniões), [UC110](Caso-Uso-UC110-Filtrar-o-relatório-por-período), [UC111](Caso-Uso-UC111-Escolher-as-datas-do-período), [UC112](Caso-Uso-UC112-Filtrar-o-relatório-por-organização), [UC113](Caso-Uso-UC113-Filtrar-o-relatório-por-comissão), [UC114](Caso-Uso-UC114-Abrir-uma-reunião-do-relatório).

## Manual de Utilização (Incremento 3)

### RF48 – Consultar a Ajuda
O sistema deve permitir ao usuário e ao administrador do sistema consultar no aplicativo o manual de utilização do SpotMeet, organizado por perfil e com uma parte de problemas comuns e soluções, mostrando a cada pessoa só as partes do seu papel, com busca por palavra e uma página por tópico com o passo a passo e os tópicos relacionados. O sistema também deve permitir baixar o manual em PDF, com as partes do papel da pessoa. Consulte o [RF48](RF48) para mais detalhes. Casos de uso: [UC115](Caso-Uso-UC115-Consultar-os-tópicos-por-perfil), [UC116](Caso-Uso-UC116-Buscar-um-tópico), [UC117](Caso-Uso-UC117-Abrir-um-tópico-e-os-relacionados), [UC118](Caso-Uso-UC118-Baixar-o-manual-em-PDF).

# Requisitos Não Funcionais

Descrevem as propriedades gerais do sistema de forma simples e concisa. São qualidades do sistema, e não funções: as funções estão nos requisitos funcionais (seções 4 e 6).

Descrevem as propriedades gerais do sistema de forma completa, indicando as características, as métricas utilizadas e a forma de verificação. Cada requisito tem o mesmo número do requisito não funcional de usuário correspondente.

## RNF01 – Plataformas
O aplicativo deve funcionar em celulares Android e iOS.

O aplicativo é desenvolvido com React Native 0.88.1 e Expo SDK 58, que exigem no mínimo Android 7.0 (API 24) e iOS 16.4. No Android, o aplicativo é executado pelo Expo Go ou por um APK instalável, gerado pelo EAS Build; no iOS, pelo Expo Go. O login com Google só está disponível no APK Android com o módulo nativo e com o pacote e a assinatura SHA-1 cadastrados no Google Cloud; não está disponível no iOS nem no Expo Go. O link "Abrir no SpotMeet" dos e-mails também exige o aplicativo instalado com o esquema spotmeet e não abre o aplicativo no Expo Go. O Face ID e o bloqueio biométrico completo exigem uma build própria e não funcionam no Expo Go.

Verificação: executar o aplicativo em um aparelho Android e em um iPhone reais e realizar o login com e-mail e senha; no APK Android com a assinatura cadastrada, conferir também o acesso pelo Google, e no iOS e no Expo Go, o aviso de indisponibilidade dessa opção.

## RNF02 – Segurança dos dados sensíveis
As senhas e os códigos de verificação dos usuários devem ser armazenados de forma que não possam ser lidos.

As senhas são armazenadas apenas como hash BCrypt com fator de custo 12 (Spring Security 6), na coluna `users.password`. Os códigos de verificação de seis dígitos (cadastro, recuperação de conta e troca de e-mail) também são guardados como hash BCrypt, em colunas de 255 caracteres, e valem uma só vez. Nenhuma rota da API devolve esses hashes, e nenhuma resposta da API devolve o código em texto.

Verificação: consultar `SELECT password FROM users` e confirmar que todos os valores começam com `$2a$12$`; consultar `GET /api/users/me` e confirmar que a resposta não contém os campos `password`, `verificationToken`, `recoveryToken`, `currentEmailChangeToken` e `newEmailToken`.

## RNF03 – Senha forte
O sistema deve exigir senhas com letras maiúsculas, minúsculas e números.

A senha deve ter no mínimo 6 caracteres, com pelo menos uma letra minúscula, uma letra maiúscula e um dígito (expressão `^(?=.*[a-z])(?=.*[A-Z])(?=.*\d).{6,}$`). A regra é validada no aplicativo (`validators.ts`) e no servidor (Bean Validation nos DTOs de cadastro, redefinição e troca de senha).

Verificação: tentar cadastrar a senha `abc123`; o aplicativo exibe a regra não atendida, e a chamada direta a `POST /api/auth/register` responde 400.

## RNF04 – Acesso autenticado
Os dados de usuários, organizações, comissões e reuniões devem exigir autenticação. O cadastro, o login (inclusive pelo Google) e a recuperação de conta são públicos, assim como a consulta da versão Android e a identificação e a saúde do servidor. O link público do e-mail apenas encaminha ao aplicativo, sem mostrar dados da reunião.

A autenticação usa token JWT assinado com HMAC (biblioteca JJWT 0.12.6, algoritmo escolhido pelo tamanho da chave `JWT_SECRET`), enviado no cabeçalho `Authorization: Bearer`. São públicas as rotas `/api/auth/**` (incluindo a consulta de configuração e o acesso pelo Google), `GET /api/app/android-release`, `GET /abrir/reuniao/*`, `/actuator/health` e `/actuator/info`. A página `/abrir/reuniao/*` apenas encaminha ao aplicativo, sem mostrar dados da reunião; o detalhe continua protegido. O Spring Security também libera `/error` e os despachos internos ERROR e FORWARD para o tratamento técnico das requisições, além das requisições OPTIONS de preflight do CORS; essas exceções não tornam públicas as operações de negócio. Fora dessas exceções, a ausência de autenticação válida responde HTTP 401; `/api/admin/**` exige ADMIN ou SYSADMIN e as demais rotas `/actuator/**` exigem SYSADMIN, com 403 para uma conta autenticada sem o perfil necessário. Uma falha de banco durante a consulta da conta pelo filtro JWT responde 503, não 401.

Verificação: chamar `GET /api/users/me` e `GET /api/meetings/mine` sem o cabeçalho `Authorization` e com um token inválido e confirmar a resposta 401. Executado em 20/10/2026: 401 sem token em `/api/users/me`, `/api/meetings/mine` e `/api/admin/reports`, e com token inválido em `/api/users/me`.

## RNF05 – Validade das sessões
A sessão do usuário deve ter prazo de validade e deixar de valer quando a senha for trocada.

O token JWT vale 24 horas (`JWT_EXPIRATION_MS=86400000`, padrão em `application.properties`). A coluna `users.tokens_valid_after` guarda o instante a partir do qual os tokens são aceitos: ao trocar ou redefinir a senha, ao confirmar pelo Google uma conta ainda pendente e ao resetar o sistema, os tokens emitidos antes são recusados com HTTP 401, e o aplicativo volta ao login. Com o aplicativo em primeiro plano, a validade da sessão é consultada a cada 15 segundos.

Verificação: entrar em dois aparelhos com a mesma conta, trocar a senha em um e confirmar que o outro volta ao login em até 15 segundos.

## RNF06 – Proteção contra tentativas repetidas
O sistema deve bloquear temporariamente as tentativas repetidas de adivinhar senhas e códigos.

Cada finalidade (login com e-mail e senha, senha atual, código de cadastro, de recuperação e das duas etapas da troca de e-mail) tem um limite de 10 falhas em 15 minutos para a mesma identidade. O acesso pelo Google não passa por esse contador de tentativas. Ao atingi-lo, o servidor bloqueia novas tentativas por 15 minutos e responde HTTP 429, com o cabeçalho `Retry-After` e o campo `retryAfterSeconds`. O controle fica na memória do servidor (`AuthenticationAttempts`) e é zerado quando ele reinicia.

Verificação: enviar códigos de cadastro incorretos para o mesmo e-mail e confirmar HTTP 429 já na 10ª falha; a 11ª tentativa também deve responder 429 durante a pausa, mesmo com o código correto.

## RNF07 – Tempo de resposta
As telas devem responder rapidamente às ações do usuário.

Em rede local, as operações de consulta devem responder em até 1 segundo, e o login com e-mail e senha em até 2 segundos. Nesse conjunto, o login é a operação mais lenta por causa do cálculo do BCrypt. Esses valores não medem a escolha de conta nem a comunicação externa com o Google. Medido em 20/10/2026, com servidor e banco no mesmo computador e o banco quase vazio, em cinco chamadas de cada rota: `POST /api/auth/login` entre 0,27 e 0,29 s (a primeira chamada levou 0,74 s, por causa do aquecimento do servidor), `GET /api/users/me` entre 0,013 e 0,021 s (a primeira, 0,099 s) e `GET /api/meetings/mine` entre 0,015 e 0,026 s (a primeira, 0,046 s). As consultas de comissões, de organizações e do monitoramento não são paginadas; o tempo cresce com a quantidade de dados.

Verificação: medir com `curl -w "%{time_total}"` cinco chamadas de cada rota.

## RNF08 – Integridade em acessos simultâneos
Duas pessoas que alterem o mesmo dado ao mesmo tempo não devem deixá-lo em estado inconsistente.

As escritas que podem ser disputadas são serializadas no banco: a criação e a edição de organizações e de comissões bloqueiam a tabela de organizações durante a transação (`LOCK TABLE organizations`, isolamento `READ_COMMITTED`); a designação do presidente bloqueia a organização (`findByIdForUpdate`); senha, códigos e foto usam o bloqueio da linha do usuário (`findByEmailForUpdate`); resposta ao convite, entrada, saída e correção de presença bloqueiam a linha do participante (`findForUpdate`); escrever, enviar, responder e encerrar a ata bloqueiam a linha da ata (`MeetingMinutesRepository.findForUpdate`); votar e encerrar uma votação bloqueiam a linha da votação (`MeetingPollRepository.findForUpdate`). Restrições de unicidade do banco (`uq_committee_member`, `uq_committee_org_name`, `uq_meeting_participant`, `uq_poll_vote`, entre outras) impedem duplicidades que escapem da verificação.

Verificação: enviar duas respostas simultâneas ao mesmo convite de reunião e duas designações simultâneas de presidente e confirmar que sobra uma única linha de participante e um único presidente por comissão.

## RNF09 – Usabilidade
O aplicativo deve apresentar todos os textos em português, conferir os campos exigidos pela operação antes de enviar os dados ao servidor, exibir mensagens de erro compreensíveis, mostrar quanto do limite de caracteres já foi usado nos textos longos e respeitar o botão voltar do Android em todas as telas. Rascunhos podem ser parciais quando o requisito permitir; um rascunho de ata completamente vazio deve ser recusado antes do envio.

Os textos do aplicativo e as mensagens de erro do servidor são apresentados em português, sem códigos técnicos. Os formulários validam os campos obrigatórios, os formatos e os limites antes de enviar os dados, usando react-hook-form ou validação local do componente. O erro aparece junto do campo ou no aviso do formulário. No rascunho da ata, basta preencher um dos três campos; quando todos estão vazios ou contêm somente espaços, o aplicativo avisa e não envia a requisição. As ações que apagam dados ou afetam outras pessoas (exclusão de organização e de comissão, remoção de vínculo, cancelamento de reunião, geração da lista de presença, reinício e reset do sistema) pedem confirmação antes de executar.

Os textos longos (motivos de recusa, de cancelamento, de reprovação da ata e da moderação, pauta, ata, descrições, biografia, justificativas, título da reunião e pergunta da votação) mostram embaixo do campo o contador "usados/limite" (FormField com showCount), que fica vermelho ao chegar ao limite. O botão voltar do Android fecha primeiro o que está mais por dentro (folha, janela, página interna como Membros, Solicitações, Comissões, Convites e Pendências, ou a escolha de datas do relatório); na aba "Organização", as abas internas "Entrar", "Criar" e "Gerenciar" voltam para "Minhas", descartando o rascunho como o toque na aba; na raiz de uma aba que não é a primeira, volta para a primeira aba; na tela "SpotMeet bloqueado", fecha o aplicativo; na raiz da primeira aba, o aplicativo vai para o segundo plano. Os avisos de sucesso e de erro aparecem no topo e somem sozinhos em 3,5 segundos; um toque no aviso, ou um arraste para cima ou para o lado, fecha o aviso antes, e um arraste curto o devolve ao lugar (ToastHost). Fora do cartão do aviso, o toque passa para o que está atrás. As alterações de reunião, presença, votação e ata, as ações da aba Organização e a exclusão da conta esperam até 30 segundos pela resposta do servidor (fetchWithin, em utils/apiRequest.ts); sem resposta, o aplicativo mostra "Sem resposta do servidor. Confira se a ação foi feita antes de tentar de novo.", porque a alteração pode ter sido gravada, e o servidor recusa a reunião repetida (RF25).

Verificação: enviar cada formulário com os campos obrigatórios vazios ou com formato inválido e confirmar, no registro de rede, que a operação não foi enviada e que o aviso aparece; tentar salvar uma ata com os três campos vazios ou somente espaços e depois com apenas um campo preenchido, confirmando bloqueio no primeiro caso e envio no segundo; acionar cada ação com confirmação e escolher "Cancelar", confirmando que nada é alterado; digitar num campo longo até o limite e conferir o contador; num Android, abrir cada página interna e cada folha e tocar no botão voltar do aparelho, conferindo que volta um nível por vez; com um aviso na tela, tocar nele e conferir que fecha; repetir arrastando um aviso para o lado e outro para cima; com o formulário "Agendar reunião" preenchido, desligar a internet do celular e tocar em "Agendar reunião", conferindo a mensagem "Sem resposta do servidor. Confira se a ação foi feita antes de tentar de novo.".

## RNF10 – Horário das reuniões
As datas e os horários das reuniões devem ser exibidos exatamente como foram agendados, como data e hora local, sem conversão quando muda o fuso configurado no aparelho.

As datas e os horários de início e término das reuniões são enviados e gravados como data e hora local, sem fuso (por exemplo, `2026-10-23T14:00:00`), e exibidos pelo aplicativo sem conversão de fuso. Servidor e usuários devem operar na mesma região de fuso horário. A métrica é nenhuma diferença de horas ou minutos entre o valor enviado, o gravado e o exibido em aparelhos diferentes.

Verificação: agendar uma reunião para as 14:00 e comparar o valor enviado à API, o gravado no PostgreSQL e a exibição em dois aparelhos configurados para a região do servidor. Todos devem representar 14:00. As regras para início futuro, dia inteiro e repetição são funcionais e ficam nos RF25 e RF26.

## RNF11 – Preservação dos dados
A atualização do sistema entre incrementos não deve apagar os dados já cadastrados.

O esquema do banco é atualizado pelo Hibernate com `spring.jpa.hibernate.ddl-auto=update`, que cria tabelas e colunas novas sem apagar as existentes. O Incremento 2 acrescentou as tabelas `meetings` e `meeting_participants` dessa forma. Uma coluna nova obrigatória recebe um valor padrão (`@ColumnDefault`), que preenche as linhas antigas: a coluna `organizations.listed` (08/11/2026) nasce com `true`, e as organizações já cadastradas continuam na lista da aba "Entrar". O administrador do sistema só é criado na inicialização quando ainda não existe.

Verificação: cadastrar dados, parar e iniciar o servidor novamente com a versão atual do código e confirmar que os dados continuam no banco.

## RNF12 – Execução do servidor
O servidor deve poder ser executado em computadores com Windows ou Linux que tenham Java 21 e PostgreSQL 18.

O servidor é um arquivo JAR executável (Spring Boot 3.3.5, Tomcat embutido na porta 8080, configurável por `SERVER_PORT`) que exige Java 21 e um PostgreSQL 18 acessível. Foi executado em Windows, com o PostgreSQL em contêiner Docker no WSL; por ser um JAR Java, não depende do sistema operacional. O banco é criado na primeira execução, se não existir. A conexão e as chaves são configuradas por variáveis de ambiente ou pelo arquivo `backend/.env`, que não faz parte do repositório.

Verificação: compilar com `./mvnw package`, executar o JAR em um computador com Java 21 e PostgreSQL 18 e consultar `GET /actuator/health`, que deve responder `UP`.

## RNF13 – Custo zero
Todas as tecnologias utilizadas devem ser gratuitas e não exigir assinatura.

As principais tecnologias de desenvolvimento são gratuitas e de código aberto: Java 21 (OpenJDK, GPLv2 com Classpath Exception), Spring Boot 3.3.5 (Apache 2.0), PostgreSQL 18 (PostgreSQL License), React Native 0.88.1 (MIT), Expo SDK 58 (MIT), JJWT 0.12.6 (Apache 2.0) e react-hook-form 7.90.0 (MIT). Os fluxos usados não exigem assinatura paga. O envio de e-mail usa uma conta gratuita do Gmail, e o acesso nativo pelo Google depende de conta Google e Google Play Services; são serviços externos opcionais, não apresentados como software de código aberto.

Verificação: conferir as licenças nas páginas oficiais de cada projeto.

## RNF14 – Plataforma do aplicativo atualizada
O aplicativo deve usar o Expo SDK 58, com as versões do React Native e do React que acompanham essa versão.

O aplicativo usa o Expo SDK 58: pacote `expo` 58.1.0 (fixado em `~58.1.0` no `SpotMeetApp/package.json`), React Native 0.88.1, React 19.3.0 e TypeScript 6.0.3. Os demais pacotes `expo-*` estão na linha 58, nas versões indicadas pelo `npx expo install`. A atualização não mudou os mínimos de plataforma do RNF01 (Android 7.0 e iOS 16.4). A métrica é a ausência de divergências: nenhuma dependência fora da versão esperada pelo SDK 58 no momento do último APK e nenhum erro de tipo; as versões da linha 58 publicadas no npm depois dele entram na atualização seguinte, que pede um APK novo.

Verificação: na pasta `SpotMeetApp`, `npx expo install --check` deve responder "Dependencies are up to date"; `npm ls expo react-native react` deve listar `expo@58.1.0`, `react-native@0.88.1` e `react@19.3.0`; `npx expo config --type public` deve mostrar `sdkVersion: '58.0.0'`; `npx expo-doctor` deve terminar sem problemas; e `npx tsc --noEmit`, sem erros. No aparelho Android, as informações do aplicativo instalado devem mostrar a versão 1.4.5 (campo `version` do `app.json`), a da versão final. Executado em 31/10/2026, depois da migração: `expo-doctor` com 20 de 20 verificações sem problema e `tsc --noEmit` sem erros. Em 22/11/2026, depois do `npx expo install --fix`, que levou 12 pacotes às versões de correção esperadas pelo SDK 58: `expo install --check` sem divergências, `expo-doctor` com 20 de 20, `tsc --noEmit` sem erros e `npm ls` e `expo config` com os valores acima. Em 27/11/2026, o `expo install --check` apontou cinco versões da linha 58 publicadas no npm em 26/11, depois da atualização de 22/11 usada no APK 1.4.4: `expo` 58.1.0, `expo-file-system` 58.0.15, `expo-network` 58.0.6, `expo-sharing` 58.0.24 e `expo-splash-screen` 58.0.15. No mesmo dia, o `npx expo install --fix` as instalou e o APK 1.4.5 foi gerado com elas: `expo install --check` sem divergências, `expo-doctor` com 20 de 20, `tsc --noEmit` sem erros, 913 testes do aplicativo sem falha e `npm ls` e `expo config` com os valores acima (CT47).

Voltar para [Documentação](Documentação).
