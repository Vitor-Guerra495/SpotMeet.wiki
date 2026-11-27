O SpotMeet é um aplicativo mobile, para Android e iOS, destinado a organizar equipes em organizações e comissões e a gerir as suas reuniões. O Incremento 1 entregou o cadastro de usuários, o cadastro de organizações com aprovação do administrador do sistema, o cadastro de comissões dentro das organizações, as configurações da conta do usuário e as informações do sistema para o administrador. O Incremento 2 entregou o agendamento de reuniões pelo presidente da comissão, o convite e a resposta dos integrantes, o registro de entrada e saída e a lista de presença. O Incremento 3 entregou a ata da reunião, com a aprovação dos presentes, a votação durante a reunião, o relatório individual de presença, o manual de utilização dentro do aplicativo e a atualização para o Expo SDK 58. A versão final, da apresentação final, trouxe as correções pedidas no retorno do Incremento 3, o encerramento da reunião pelo presidente (RF49), a exclusão da própria conta (RF50) e a exportação das votações e do manual em PDF (RF46 e RF48).

O SpotMeet foi desenvolvido na disciplina de Projeto e Desenvolvimento de Sistemas II, do curso superior de Tecnologia em Análise e Desenvolvimento de Sistemas do Instituto Federal de São Paulo. Esta wiki traz a documentação completa dos Incrementos 1 a 3, organizada nas áreas a seguir.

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

O sistema tem três atores, definidos pelo tipo de conta:

| Ator | Quem é |
|---|---|
| Visitante | Qualquer pessoa com o aplicativo instalado, tenha ou não uma conta. É o ator dos casos que não dependem do tipo de conta: criar a conta, confirmar o e-mail, entrar com e-mail e senha ou com o Google, recuperar a conta, localizar ou configurar o endereço do servidor e atualizar o aplicativo. |
| Usuário | Visitante que entrou com uma conta comum (perfil global USER). Vê as abas Reuniões, Organização e Ajustes. |
| Administrador do sistema | Pessoa responsável pela operação da plataforma. No aplicativo, é o Visitante que entrou com uma conta de perfil global ADMIN ou SYSADMIN e vê as abas administrativas. Também inicia o processo do servidor, no computador que hospeda a API: essa operação exige acesso ao ambiente, não uma sessão do SpotMeet, e é ela que cria a primeira conta SYSADMIN. |

Responsáveis por requisito:

| Requisito | Requisitos funcionais | Responsável |
|---|---|---|
| Cadastro de usuário | RF01 a RF05; no Incremento 2, RF29 e RF30 (convite e resposta); no Incremento 3, RF43 a RF46 (votação) | João |
| Cadastro de organização | RF06 a RF08; no Incremento 2, RF25 a RF28 (agendar, editar, cancelar e consultar reuniões); no Incremento 3, RF47 (relatório individual) | Lavínia |
| Cadastro de comissão | RF09 a RF13; no Incremento 2, RF24 (presidente da comissão); no Incremento 3, RF37 a RF42 (ata de reunião); na versão final, RF49 (encerrar reunião) | Enrico |
| Configurações de usuário | RF14 a RF18, RF36 (bloqueio biométrico) e, na versão final, RF50 (excluir conta); no Incremento 2, RF34 e RF35 (lista de presença); no Incremento 3, RNF14 (Expo SDK 58) e a reorganização de Ajustes | Vitor |
| Informações do sistema | RF19 a RF23; no Incremento 2, RF31 a RF33 (entrada, saída e correção de presença); no Incremento 3, RF48 (manual de utilização) | Guilherme |

Para visualizar a documentação, consulte:

- [Arquitetura](Arquitetura), para informações sobre a arquitetura utilizada no *software*;
- [Tecnologias](Tecnologias), para o catálogo das tecnologias e das licenças dos *softwares* utilizados;
- [Documentação](Documentação), para visualização dos requisitos e demais informações sobre a documentação do sistema;
- [Manual de Uso](Manual-de-Uso), para o passo a passo de cada função do aplicativo, com as telas.
