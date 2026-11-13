Os casos de uso descrevem o comportamento básico do sistema. A figura abaixo exibe o diagrama de casos de uso do SpotMeet, com os dois atores e as áreas dos Incrementos 1 a 3. Os casos do Incremento 3 são os de código UC88 a UC111, nas áreas Ata de Reunião, Votação em Reunião, Relatório Individual e Manual de Utilização.

![Diagrama de casos de uso do sistema](imagens/Diagrama_Casos_de_Uso.png)

## Atores

O sistema tem dois atores:

| Ator | Quem é |
|---|---|
| Usuário | Qualquer pessoa que usa o aplicativo, com a conta de perfil global USER, esteja ou não com a sessão iniciada. Antes do login, realiza o cadastro, o login, a recuperação de conta e a escolha do endereço do servidor. |
| Administrador do sistema | Pessoa responsável pela operação da plataforma. Nas funções administrativas do aplicativo, usa uma conta de perfil global ADMIN ou SYSADMIN, faz login e vê as abas administrativas. Ao iniciar o processo do servidor, atua no computador que hospeda a API, antes do login no aplicativo; essa operação exige acesso ao ambiente, não uma sessão do SpotMeet. |

Os papéis dentro de uma organização (dono, vice-líder, subdono e membro) e de uma comissão (presidente e integrante), assim como ter registrado entrada em uma reunião, não são atores: são condições dos casos de uso e aparecem na pré-condição de cada um. O mesmo Usuário pode ser dono de uma organização, integrante de outra e presidente de uma comissão. Os líderes da organização (dono, vice-líder e subdono) respondem pelas comissões; o presidente de cada comissão responde pelas reuniões dela.

## Casos de uso

### Ata de Reunião

- [UC88 – Escrever a ata da reunião](Caso-Uso-UC88-Escrever-a-ata-da-reunião) (RF37)
- [UC89 – Editar o rascunho da ata](Caso-Uso-UC89-Editar-o-rascunho-da-ata) (RF37)
- [UC90 – Enviar a ata para aprovação](Caso-Uso-UC90-Enviar-a-ata-para-aprovação) (RF38)
- [UC91 – Aprovar a ata](Caso-Uso-UC91-Aprovar-a-ata) (RF39)
- [UC92 – Reprovar a ata com motivo](Caso-Uso-UC92-Reprovar-a-ata-com-motivo) (RF39)
- [UC93 – Acompanhar as respostas da ata](Caso-Uso-UC93-Acompanhar-as-respostas-da-ata) (RF40)
- [UC94 – Encerrar a aprovação da ata](Caso-Uso-UC94-Encerrar-a-aprovação-da-ata) (RF40)
- [UC95 – Corrigir e reenviar a ata reprovada](Caso-Uso-UC95-Corrigir-e-reenviar-a-ata-reprovada) (RF41)
- [UC96 – Consultar a ata da reunião](Caso-Uso-UC96-Consultar-a-ata-da-reunião) (RF42)
- [UC97 – Consultar as atas para responder](Caso-Uso-UC97-Consultar-as-atas-para-responder) (RF42)

### Votação em Reunião

- [UC98 – Abrir votação](Caso-Uso-UC98-Abrir-votação) (RF43)
- [UC99 – Votar Sim ou Não](Caso-Uso-UC99-Votar-Sim-ou-Não) (RF44)
- [UC100 – Abster-se, com justificativa opcional](Caso-Uso-UC100-Abster-se-com-justificativa-opcional) (RF44)
- [UC101 – Encerrar votação](Caso-Uso-UC101-Encerrar-votação) (RF45)
- [UC102 – Consultar as votações da reunião](Caso-Uso-UC102-Consultar-as-votações-da-reunião) (RF46)
- [UC103 – Acompanhar a contagem ao vivo](Caso-Uso-UC103-Acompanhar-a-contagem-ao-vivo) (RF46)
- [UC104 – Consultar o resultado da votação](Caso-Uso-UC104-Consultar-o-resultado-da-votação) (RF46)

### Relatório Individual

- [UC105 – Consultar o meu relatório de reuniões](Caso-Uso-UC105-Consultar-o-meu-relatório-de-reuniões) (RF47)
- [UC106 – Filtrar o relatório por período](Caso-Uso-UC106-Filtrar-o-relatório-por-período) (RF47)
- [UC107 – Escolher as datas do período](Caso-Uso-UC107-Escolher-as-datas-do-período) (RF47)
- [UC108 – Filtrar o relatório por comissão](Caso-Uso-UC108-Filtrar-o-relatório-por-comissão) (RF47)

### Manual de Utilização

- [UC109 – Consultar os tópicos por perfil](Caso-Uso-UC109-Consultar-os-tópicos-por-perfil) (RF48)
- [UC110 – Buscar um tópico](Caso-Uso-UC110-Buscar-um-tópico) (RF48)
- [UC111 – Abrir um tópico e os relacionados](Caso-Uso-UC111-Abrir-um-tópico-e-os-relacionados) (RF48)

Voltar para [Documentação](Documentação).
