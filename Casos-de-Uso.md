Os casos de uso descrevem o comportamento básico do sistema. Esta página reúne os 118 casos de uso dos Incrementos 1 a 3, organizados em 10 áreas, com a visão geral, o diagrama de cada área e uma página por caso de uso, com o ator, a pré-condição e a pós-condição. Cada caso de uso aparece uma única vez, no diagrama e na tabela da sua área. Nos diagramas, o rótulo entre colchetes ([Visitante], [Usuário], [Administrador] ou [Usuário e Administrador]) identifica quem participa de cada caso, sem depender da cor ou de seguir as linhas de associação. Nos diagramas de área com os três atores, os casos ficam agrupados por ator e, em cada grupo, em ordem de código. Os papéis e as condições de acesso, inclusive estar ou não autenticado, constam na pré-condição de cada caso.

## Atores

O sistema tem três atores, definidos pelo tipo de conta:

| Ator | Quem é |
|---|---|
| Visitante | Qualquer pessoa com o aplicativo instalado, tenha ou não uma conta. É o ator dos casos que não dependem do tipo de conta: criar a conta, confirmar o e-mail, entrar com e-mail e senha ou com o Google, recuperar a conta, localizar ou configurar o endereço do servidor e atualizar o aplicativo. |
| Usuário | Visitante que entrou com uma conta comum (perfil global USER). Vê as abas Reuniões, Organização e Ajustes. |
| Administrador do sistema | Pessoa responsável pela operação da plataforma. No aplicativo, é o Visitante que entrou com uma conta de perfil global ADMIN ou SYSADMIN e vê as abas administrativas. Também inicia o processo do servidor, no computador que hospeda a API: essa operação exige acesso ao ambiente, não uma sessão do SpotMeet, e é ela que cria a primeira conta SYSADMIN. |

Antes de entrar, toda pessoa é Visitante. O Usuário e o Administrador do sistema são Visitantes que entraram; por isso, nos diagramas, os dois herdam do Visitante (seta de generalização) e também fazem o que ele faz, como entrar de novo depois de sair, recuperar a conta ou trocar o endereço do servidor. O que distingue os atores é o tipo de conta. Estar ou não autenticado é condição de cada caso de uso e consta na pré-condição: "Estar autenticado" nos casos que exigem a sessão iniciada e "Não estar autenticado" nos que só existem antes do login. Os casos que não se encaixam nessas duas formas dizem a sua condição: entrar por biometria (UC06) exige a sessão guardada no aparelho; abrir o aplicativo e localizar o servidor (UC57) e atualizar o aplicativo (UC59) valem com ou sem sessão; abrir a reunião pelo e-mail (UC76) pede o login quando necessário; e iniciar o servidor (UC56) acontece fora do aplicativo.

Os papéis dentro de uma organização (dono, vice-líder, subdono e membro) e de uma comissão (presidente e integrante), assim como ter registrado entrada em uma reunião, não são atores: são condições dos casos de uso e aparecem na pré-condição de cada um. O mesmo Usuário pode ser dono de uma organização, integrante de outra e presidente de uma comissão. Os líderes da organização (dono, vice-líder e subdono) respondem pelas comissões; o presidente de cada comissão responde pelas reuniões dela.

**Figura 3 – Visão geral dos casos de uso: atores e áreas**

![Visão geral dos casos de uso: atores e áreas](imagens/Diagrama_Casos_de_Uso_Visao_Geral.png)

Fonte: próprio autor

| Área | Casos de uso | Atores |
|---|---|---|
| [Cadastro de usuário (RF01 a RF05)](Casos-de-Uso#cadastro-de-usuário) | UC01 a UC18 | Visitante, Usuário e Administrador do sistema |
| [Cadastro de organização (RF06 a RF08)](Casos-de-Uso#cadastro-de-organização) | UC19 a UC29 | Usuário e Administrador do sistema |
| [Cadastro de comissão (RF09 a RF13)](Casos-de-Uso#cadastro-de-comissão) | UC30 a UC41 | Usuário |
| [Configurações de usuário (RF14 a RF18, RF36 e RF50)](Casos-de-Uso#configurações-de-usuário) | UC42 a UC55 | Visitante, Usuário e Administrador do sistema |
| [Informações do sistema (RF19 a RF23)](Casos-de-Uso#informações-do-sistema) | UC56 a UC64 | Visitante e Administrador do sistema |
| [Reuniões e lista de presença (RF24 a RF35 e RF49)](Casos-de-Uso#reuniões-e-lista-de-presença-incremento-2) | UC65 a UC89 | Usuário |
| [Ata de reunião (RF37 a RF42)](Casos-de-Uso#ata-de-reunião-incremento-3) | UC90 a UC99 | Usuário |
| [Votação em reunião (RF43 a RF46)](Casos-de-Uso#votação-em-reunião-incremento-3) | UC100 a UC108 | Usuário |
| [Relatório individual (RF47)](Casos-de-Uso#relatório-individual-incremento-3) | UC109 a UC114 | Usuário |
| [Manual de utilização (RF48)](Casos-de-Uso#manual-de-utilização-incremento-3) | UC115 a UC118 | Usuário e Administrador do sistema |

## Casos de uso

### Cadastro de Usuário

Requisitos: [RF01 – Cadastrar Usuário](RF01), [RF02 – Autenticar Usuário](RF02), [RF03 – Solicitar Acesso à Organização](RF03), [RF04 – Avaliar Solicitação de Acesso](RF04) e [RF05 – Manter Membros da Organização](RF05).

**Figura 4 – Diagrama de casos de uso: cadastro de usuário (UC01 a UC18)**

![Diagrama de casos de uso: cadastro de usuário (UC01 a UC18)](imagens/Diagrama_Casos_de_Uso_Conta.png)

Fonte: próprio autor

- [UC01 – Cadastrar conta](Caso-Uso-UC01-Cadastrar-conta) (RF01)
- [UC02 – Confirmar o e-mail com o código](Caso-Uso-UC02-Confirmar-o-e-mail-com-o-código) (RF01)
- [UC03 – Reenviar o código de confirmação](Caso-Uso-UC03-Reenviar-o-código-de-confirmação) (RF01)
- [UC04 – Autenticar com e-mail e senha](Caso-Uso-UC04-Autenticar-com-e-mail-e-senha) (RF02)
- [UC05 – Autenticar com Google](Caso-Uso-UC05-Autenticar-com-Google) (RF02)
- [UC06 – Entrar por biometria ao reabrir o aplicativo](Caso-Uso-UC06-Entrar-por-biometria-ao-reabrir-o-aplicativo) (RF02)
- [UC07 – Solicitar acesso a uma organização pela chave](Caso-Uso-UC07-Solicitar-acesso-a-uma-organização-pela-chave) (RF03)
- [UC08 – Consultar os convites de organização recebidos](Caso-Uso-UC08-Consultar-os-convites-de-organização-recebidos) (RF03)
- [UC09 – Responder a um convite de organização](Caso-Uso-UC09-Responder-a-um-convite-de-organização) (RF03)
- [UC10 – Consultar as solicitações de acesso pendentes](Caso-Uso-UC10-Consultar-as-solicitações-de-acesso-pendentes) (RF04)
- [UC11 – Aprovar uma solicitação de acesso](Caso-Uso-UC11-Aprovar-uma-solicitação-de-acesso) (RF04)
- [UC12 – Rejeitar uma solicitação de acesso](Caso-Uso-UC12-Rejeitar-uma-solicitação-de-acesso) (RF04)
- [UC13 – Convidar uma pessoa para a organização](Caso-Uso-UC13-Convidar-uma-pessoa-para-a-organização) (RF04)
- [UC14 – Consultar os membros da organização](Caso-Uso-UC14-Consultar-os-membros-da-organização) (RF05)
- [UC15 – Promover um membro](Caso-Uso-UC15-Promover-um-membro) (RF05)
- [UC16 – Rebaixar um membro](Caso-Uso-UC16-Rebaixar-um-membro) (RF05)
- [UC17 – Remover um membro da organização](Caso-Uso-UC17-Remover-um-membro-da-organização) (RF05)
- [UC18 – Transferir a liderança da organização](Caso-Uso-UC18-Transferir-a-liderança-da-organização) (RF05)

### Cadastro de Organização

Requisitos: [RF06 – Cadastrar Organização](RF06), [RF07 – Manter Organização](RF07) e [RF08 – Gerenciar Organizações](RF08).

**Figura 5 – Diagrama de casos de uso: cadastro de organização (UC19 a UC29)**

![Diagrama de casos de uso: cadastro de organização (UC19 a UC29)](imagens/Diagrama_Casos_de_Uso_Organizacao.png)

Fonte: próprio autor

- [UC19 – Cadastrar organização](Caso-Uso-UC19-Cadastrar-organização) (RF06)
- [UC20 – Consultar minhas organizações](Caso-Uso-UC20-Consultar-minhas-organizações) (RF07)
- [UC21 – Editar organização](Caso-Uso-UC21-Editar-organização) (RF07)
- [UC22 – Excluir organização](Caso-Uso-UC22-Excluir-organização) (RF07)
- [UC23 – Transferir a liderança de uma organização pelo painel administrativo](Caso-Uso-UC23-Transferir-a-liderança-de-uma-organização-pelo-painel-administrativo) (RF07)
- [UC24 – Consultar organizações cadastradas](Caso-Uso-UC24-Consultar-organizações-cadastradas) (RF08)
- [UC25 – Consultar organizações pendentes](Caso-Uso-UC25-Consultar-organizações-pendentes) (RF08)
- [UC26 – Aprovar ou reativar organização](Caso-Uso-UC26-Aprovar-ou-reativar-organização) (RF08)
- [UC27 – Recusar organização](Caso-Uso-UC27-Recusar-organização) (RF08)
- [UC28 – Bloquear organização](Caso-Uso-UC28-Bloquear-organização) (RF08)
- [UC29 – Pedir reavaliação de organização recusada](Caso-Uso-UC29-Pedir-reavaliação-de-organização-recusada) (RF07)

### Cadastro de Comissão

Requisitos: [RF09 – Cadastrar Comissão](RF09), [RF10 – Manter Comissão](RF10), [RF11 – Convidar Membro para Comissão](RF11), [RF12 – Solicitar Entrada em Comissão](RF12) e [RF13 – Manter Integrantes da Comissão](RF13).

**Figura 6 – Diagrama de casos de uso: cadastro de comissão (UC30 a UC41)**

![Diagrama de casos de uso: cadastro de comissão (UC30 a UC41)](imagens/Diagrama_Casos_de_Uso_Comissao.png)

Fonte: próprio autor

- [UC30 – Cadastrar comissão](Caso-Uso-UC30-Cadastrar-comissão) (RF09)
- [UC31 – Consultar comissões da organização](Caso-Uso-UC31-Consultar-comissões-da-organização) (RF10)
- [UC32 – Editar comissão](Caso-Uso-UC32-Editar-comissão) (RF10)
- [UC33 – Excluir comissão](Caso-Uso-UC33-Excluir-comissão) (RF10)
- [UC34 – Convidar integrante para comissão](Caso-Uso-UC34-Convidar-integrante-para-comissão) (RF11)
- [UC35 – Consultar convites de comissão](Caso-Uso-UC35-Consultar-convites-de-comissão) (RF11)
- [UC36 – Aceitar ou recusar convite de comissão](Caso-Uso-UC36-Aceitar-ou-recusar-convite-de-comissão) (RF11)
- [UC37 – Solicitar entrada em comissão](Caso-Uso-UC37-Solicitar-entrada-em-comissão) (RF12)
- [UC38 – Consultar solicitações de entrada em comissão](Caso-Uso-UC38-Consultar-solicitações-de-entrada-em-comissão) (RF12)
- [UC39 – Aprovar ou rejeitar solicitação de entrada em comissão](Caso-Uso-UC39-Aprovar-ou-rejeitar-solicitação-de-entrada-em-comissão) (RF12)
- [UC40 – Consultar a situação de um integrante nas comissões](Caso-Uso-UC40-Consultar-a-situação-de-um-integrante-nas-comissões) (RF13)
- [UC41 – Remover integrante da comissão](Caso-Uso-UC41-Remover-integrante-da-comissão) (RF13)

### Configurações de Usuário

Requisitos: [RF14 – Alterar Senha](RF14), [RF15 – Recuperar Conta](RF15), [RF16 – Alterar Dados Pessoais](RF16), [RF17 – Definir Tema](RF17), [RF18 – Alterar E-mail](RF18), [RF36 – Configurar Bloqueio Biométrico](RF36) e [RF50 – Excluir Conta](RF50).

**Figura 7 – Diagrama de casos de uso: configurações de usuário (UC42 a UC55)**

![Diagrama de casos de uso: configurações de usuário (UC42 a UC55)](imagens/Diagrama_Casos_de_Uso_Configuracoes.png)

Fonte: próprio autor

- [UC42 – Alterar senha](Caso-Uso-UC42-Alterar-senha) (RF14)
- [UC43 – Recuperar conta](Caso-Uso-UC43-Recuperar-conta) (RF15)
- [UC44 – Consultar dados pessoais](Caso-Uso-UC44-Consultar-dados-pessoais) (RF16)
- [UC45 – Alterar nome e biografia](Caso-Uso-UC45-Alterar-nome-e-biografia) (RF16)
- [UC46 – Alterar disponibilidade](Caso-Uso-UC46-Alterar-disponibilidade) (RF16)
- [UC47 – Adicionar ou trocar foto de perfil](Caso-Uso-UC47-Adicionar-ou-trocar-foto-de-perfil) (RF16)
- [UC48 – Remover foto de perfil](Caso-Uso-UC48-Remover-foto-de-perfil) (RF16)
- [UC49 – Ver a foto de outra pessoa](Caso-Uso-UC49-Ver-a-foto-de-outra-pessoa) (RF16)
- [UC50 – Definir tema](Caso-Uso-UC50-Definir-tema) (RF17)
- [UC51 – Alterar e-mail](Caso-Uso-UC51-Alterar-e-mail) (RF18)
- [UC52 – Habilitar o bloqueio biométrico](Caso-Uso-UC52-Habilitar-o-bloqueio-biométrico) (RF36)
- [UC53 – Definir o prazo do bloqueio](Caso-Uso-UC53-Definir-o-prazo-do-bloqueio) (RF36)
- [UC54 – Desabilitar o bloqueio biométrico](Caso-Uso-UC54-Desabilitar-o-bloqueio-biométrico) (RF36)
- [UC55 – Excluir a própria conta](Caso-Uso-UC55-Excluir-a-própria-conta) (RF50)

### Informações do Sistema

Requisitos: [RF19 – Inicializar Sistema](RF19), [RF20 – Consultar Status do Sistema](RF20), [RF21 – Consultar Relatórios](RF21), [RF22 – Reiniciar Subsistemas](RF22) e [RF23 – Resetar Sistema](RF23).

**Figura 8 – Diagrama de casos de uso: informações do sistema (UC56 a UC64)**

![Diagrama de casos de uso: informações do sistema (UC56 a UC64)](imagens/Diagrama_Casos_de_Uso_Administracao.png)

Fonte: próprio autor

- [UC56 – Iniciar o servidor](Caso-Uso-UC56-Iniciar-o-servidor) (RF19)
- [UC57 – Abrir o aplicativo e localizar o servidor](Caso-Uso-UC57-Abrir-o-aplicativo-e-localizar-o-servidor) (RF19)
- [UC58 – Configurar o endereço do servidor](Caso-Uso-UC58-Configurar-o-endereço-do-servidor) (RF19)
- [UC59 – Atualizar o aplicativo Android](Caso-Uso-UC59-Atualizar-o-aplicativo-Android) (RF19)
- [UC60 – Consultar o status do sistema](Caso-Uso-UC60-Consultar-o-status-do-sistema) (RF20)
- [UC61 – Consultar os detalhes de banco, API e recursos](Caso-Uso-UC61-Consultar-os-detalhes-de-banco-API-e-recursos) (RF20)
- [UC62 – Consultar os relatórios](Caso-Uso-UC62-Consultar-os-relatórios) (RF21)
- [UC63 – Reiniciar um subsistema](Caso-Uso-UC63-Reiniciar-um-subsistema) (RF22)
- [UC64 – Resetar o sistema](Caso-Uso-UC64-Resetar-o-sistema) (RF23)

### Reuniões e Lista de Presença (Incremento 2)

Requisitos: [RF24 – Designar Presidente da Comissão](RF24), [RF25 – Agendar Reunião](RF25), [RF26 – Editar Reunião](RF26), [RF27 – Cancelar Reunião](RF27), [RF28 – Consultar Reuniões](RF28), [RF29 – Convidar Integrantes para a Reunião](RF29), [RF30 – Responder Convite de Reunião](RF30), [RF31 – Registrar Entrada na Reunião](RF31), [RF32 – Registrar Saída da Reunião](RF32), [RF33 – Corrigir Registros de Presença](RF33), [RF34 – Gerar Lista de Presença](RF34), [RF35 – Consultar Lista de Presença](RF35) e [RF49 – Encerrar Reunião](RF49).

**Figura 9 – Diagrama de casos de uso: reuniões e lista de presença (UC65 a UC89)**

![Diagrama de casos de uso: reuniões e lista de presença (UC65 a UC89)](imagens/Diagrama_Casos_de_Uso_Reunioes.png)

Fonte: próprio autor

- [UC65 – Consultar os integrantes ativos de uma comissão](Caso-Uso-UC65-Consultar-os-integrantes-ativos-de-uma-comissão) (RF24)
- [UC66 – Designar o presidente da comissão](Caso-Uso-UC66-Designar-o-presidente-da-comissão) (RF24)
- [UC67 – Agendar reunião](Caso-Uso-UC67-Agendar-reunião) (RF25)
- [UC68 – Agendar reunião que se repete](Caso-Uso-UC68-Agendar-reunião-que-se-repete) (RF25)
- [UC69 – Anexar documento à pauta](Caso-Uso-UC69-Anexar-documento-à-pauta) (RF25)
- [UC70 – Editar reunião](Caso-Uso-UC70-Editar-reunião) (RF26)
- [UC71 – Cancelar reunião](Caso-Uso-UC71-Cancelar-reunião) (RF27)
- [UC72 – Consultar minhas reuniões](Caso-Uso-UC72-Consultar-minhas-reuniões) (RF28)
- [UC73 – Consultar o detalhe de uma reunião](Caso-Uso-UC73-Consultar-o-detalhe-de-uma-reunião) (RF28)
- [UC74 – Consultar os convites sem resposta](Caso-Uso-UC74-Consultar-os-convites-sem-resposta) (RF28)
- [UC75 – Baixar o anexo da pauta](Caso-Uso-UC75-Baixar-o-anexo-da-pauta) (RF28)
- [UC76 – Abrir a reunião pelo e-mail](Caso-Uso-UC76-Abrir-a-reunião-pelo-e-mail) (RF28)
- [UC77 – Escolher os convidados da reunião](Caso-Uso-UC77-Escolher-os-convidados-da-reunião) (RF29)
- [UC78 – Aceitar convite de reunião](Caso-Uso-UC78-Aceitar-convite-de-reunião) (RF30)
- [UC79 – Recusar convite de reunião](Caso-Uso-UC79-Recusar-convite-de-reunião) (RF30)
- [UC80 – Registrar a própria entrada](Caso-Uso-UC80-Registrar-a-própria-entrada) (RF31)
- [UC81 – Registrar a entrada de outro convidado](Caso-Uso-UC81-Registrar-a-entrada-de-outro-convidado) (RF31)
- [UC82 – Registrar a entrada de todos que aceitaram](Caso-Uso-UC82-Registrar-a-entrada-de-todos-que-aceitaram) (RF31)
- [UC83 – Registrar a própria saída](Caso-Uso-UC83-Registrar-a-própria-saída) (RF32)
- [UC84 – Registrar a saída de outro convidado](Caso-Uso-UC84-Registrar-a-saída-de-outro-convidado) (RF32)
- [UC85 – Registrar a saída de todos que estão dentro](Caso-Uso-UC85-Registrar-a-saída-de-todos-que-estão-dentro) (RF32)
- [UC86 – Corrigir os registros de presença de um convidado](Caso-Uso-UC86-Corrigir-os-registros-de-presença-de-um-convidado) (RF33)
- [UC87 – Gerar a lista de presença](Caso-Uso-UC87-Gerar-a-lista-de-presença) (RF34)
- [UC88 – Consultar a lista de presença](Caso-Uso-UC88-Consultar-a-lista-de-presença) (RF35)
- [UC89 – Encerrar reunião](Caso-Uso-UC89-Encerrar-reunião) (RF49)

### Ata de Reunião (Incremento 3)

Requisitos: [RF37 – Escrever e Salvar Rascunho da Ata](RF37), [RF38 – Enviar Ata para Aprovação](RF38), [RF39 – Aprovar ou Reprovar Ata](RF39), [RF40 – Encerrar Aprovação da Ata](RF40), [RF41 – Corrigir e Reenviar Ata](RF41) e [RF42 – Consultar Ata](RF42).

**Figura 10 – Diagrama de casos de uso: ata de reunião (UC90 a UC99)**

![Diagrama de casos de uso: ata de reunião (UC90 a UC99)](imagens/Diagrama_Casos_de_Uso_Ata.png)

Fonte: próprio autor

- [UC90 – Escrever a ata da reunião](Caso-Uso-UC90-Escrever-a-ata-da-reunião) (RF37)
- [UC91 – Editar o rascunho da ata](Caso-Uso-UC91-Editar-o-rascunho-da-ata) (RF37)
- [UC92 – Enviar a ata para aprovação](Caso-Uso-UC92-Enviar-a-ata-para-aprovação) (RF38)
- [UC93 – Aprovar a ata](Caso-Uso-UC93-Aprovar-a-ata) (RF39)
- [UC94 – Reprovar a ata com motivo](Caso-Uso-UC94-Reprovar-a-ata-com-motivo) (RF39)
- [UC95 – Acompanhar as respostas da ata](Caso-Uso-UC95-Acompanhar-as-respostas-da-ata) (RF40)
- [UC96 – Encerrar a aprovação da ata](Caso-Uso-UC96-Encerrar-a-aprovação-da-ata) (RF40)
- [UC97 – Corrigir e reenviar a ata reprovada](Caso-Uso-UC97-Corrigir-e-reenviar-a-ata-reprovada) (RF41)
- [UC98 – Consultar a ata da reunião](Caso-Uso-UC98-Consultar-a-ata-da-reunião) (RF42)
- [UC99 – Consultar as atas para responder](Caso-Uso-UC99-Consultar-as-atas-para-responder) (RF42)

### Votação em Reunião (Incremento 3)

Requisitos: [RF43 – Abrir Votação](RF43), [RF44 – Votar](RF44), [RF45 – Encerrar Votação](RF45) e [RF46 – Consultar Resultado da Votação](RF46).

**Figura 11 – Diagrama de casos de uso: votação em reunião (UC100 a UC108)**

![Diagrama de casos de uso: votação em reunião (UC100 a UC108)](imagens/Diagrama_Casos_de_Uso_Votacao.png)

Fonte: próprio autor

- [UC100 – Abrir votação](Caso-Uso-UC100-Abrir-votação) (RF43)
- [UC101 – Votar Sim ou Não](Caso-Uso-UC101-Votar-Sim-ou-Não) (RF44)
- [UC102 – Abster-se, com justificativa opcional](Caso-Uso-UC102-Abster-se-com-justificativa-opcional) (RF44)
- [UC103 – Trocar o voto](Caso-Uso-UC103-Trocar-o-voto) (RF44)
- [UC104 – Encerrar votação](Caso-Uso-UC104-Encerrar-votação) (RF45)
- [UC105 – Consultar as votações da reunião](Caso-Uso-UC105-Consultar-as-votações-da-reunião) (RF46)
- [UC106 – Acompanhar a votação aberta](Caso-Uso-UC106-Acompanhar-a-votação-aberta) (RF46)
- [UC107 – Consultar o resultado da votação](Caso-Uso-UC107-Consultar-o-resultado-da-votação) (RF46)
- [UC108 – Exportar as votações em PDF](Caso-Uso-UC108-Exportar-as-votações-em-PDF) (RF46)

### Relatório Individual (Incremento 3)

Requisitos: [RF47 – Consultar Meu Relatório de Reuniões](RF47).

**Figura 12 – Diagrama de casos de uso: relatório individual (UC109 a UC114)**

![Diagrama de casos de uso: relatório individual (UC109 a UC114)](imagens/Diagrama_Casos_de_Uso_Relatorio.png)

Fonte: próprio autor

- [UC109 – Consultar o meu relatório de reuniões](Caso-Uso-UC109-Consultar-o-meu-relatório-de-reuniões) (RF47)
- [UC110 – Filtrar o relatório por período](Caso-Uso-UC110-Filtrar-o-relatório-por-período) (RF47)
- [UC111 – Escolher as datas do período](Caso-Uso-UC111-Escolher-as-datas-do-período) (RF47)
- [UC112 – Filtrar o relatório por organização](Caso-Uso-UC112-Filtrar-o-relatório-por-organização) (RF47)
- [UC113 – Filtrar o relatório por comissão](Caso-Uso-UC113-Filtrar-o-relatório-por-comissão) (RF47)
- [UC114 – Abrir uma reunião do relatório](Caso-Uso-UC114-Abrir-uma-reunião-do-relatório) (RF47)

### Manual de Utilização (Incremento 3)

Requisitos: [RF48 – Consultar a Ajuda](RF48).

**Figura 13 – Diagrama de casos de uso: manual de utilização (UC115 a UC118)**

![Diagrama de casos de uso: manual de utilização (UC115 a UC118)](imagens/Diagrama_Casos_de_Uso_Ajuda.png)

Fonte: próprio autor

- [UC115 – Consultar os tópicos por perfil](Caso-Uso-UC115-Consultar-os-tópicos-por-perfil) (RF48)
- [UC116 – Buscar um tópico](Caso-Uso-UC116-Buscar-um-tópico) (RF48)
- [UC117 – Abrir um tópico e os relacionados](Caso-Uso-UC117-Abrir-um-tópico-e-os-relacionados) (RF48)
- [UC118 – Baixar o manual em PDF](Caso-Uso-UC118-Baixar-o-manual-em-PDF) (RF48)

Voltar para [Documentação](Documentação).
