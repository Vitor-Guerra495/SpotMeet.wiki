# Requisitos Funcionais

Descrevem funcionalidades do sistema. Os requisitos funcionais do Incremento 3 continuam a numeração dos incrementos anteriores, a partir do RF37.

## Ata de Reunião

### RF37 – Escrever e Salvar Rascunho da Ata
O sistema deve permitir ao presidente da comissão, depois que a reunião terminar, escrever a ata em três partes (assuntos tratados, decisões tomadas e observações) e salvá-la como rascunho, visível só para ele até o envio. Consulte o [RF37](RF37) para mais detalhes. Casos de uso: [UC88](Caso-Uso-UC88-Escrever-a-ata-da-reunião), [UC89](Caso-Uso-UC89-Editar-o-rascunho-da-ata).

### RF38 – Enviar Ata para Aprovação
O sistema deve permitir ao presidente da comissão enviar a ata para a aprovação das pessoas que registraram entrada na reunião, avisando cada uma por e-mail; a partir do envio, a presença da reunião não pode mais ser corrigida. Consulte o [RF38](RF38) para mais detalhes. Casos de uso: [UC90](Caso-Uso-UC90-Enviar-a-ata-para-aprovação).

### RF39 – Aprovar ou Reprovar Ata
O sistema deve permitir a cada pessoa que registrou entrada na reunião, exceto quem escreveu a ata, aprová-la ou reprová-la uma vez em cada rodada de aprovação, com motivo obrigatório na reprovação. Consulte o [RF39](RF39) para mais detalhes. Casos de uso: [UC91](Caso-Uso-UC91-Aprovar-a-ata), [UC92](Caso-Uso-UC92-Reprovar-a-ata-com-motivo).

### RF40 – Encerrar Aprovação da Ata
O sistema deve permitir ao presidente da comissão acompanhar as respostas e encerrar a aprovação da ata, que fica aprovada quando as aprovações superam as reprovações e reprovada no empate, na maioria contra ou sem respostas, avisando os presentes do resultado por e-mail. Consulte o [RF40](RF40) para mais detalhes. Casos de uso: [UC93](Caso-Uso-UC93-Acompanhar-as-respostas-da-ata), [UC94](Caso-Uso-UC94-Encerrar-a-aprovação-da-ata).

### RF41 – Corrigir e Reenviar Ata
O sistema deve permitir ao presidente da comissão corrigir a ata reprovada, com os motivos de cada reprovação à vista, e reenviá-la para uma nova rodada de aprovação, em que a contagem recomeça. Consulte o [RF41](RF41) para mais detalhes. Casos de uso: [UC95](Caso-Uso-UC95-Corrigir-e-reenviar-a-ata-reprovada).

### RF42 – Consultar Ata
O sistema deve permitir aos integrantes da comissão e aos líderes da organização consultar a situação da ata de uma reunião e, depois do envio, o seu conteúdo, com presentes e ausentes, e ao usuário consultar as atas que ainda precisa aprovar ou reprovar. Consulte o [RF42](RF42) para mais detalhes. Casos de uso: [UC96](Caso-Uso-UC96-Consultar-a-ata-da-reunião), [UC97](Caso-Uso-UC97-Consultar-as-atas-para-responder).

## Votação em Reunião

### RF43 – Abrir Votação
O sistema deve permitir ao presidente da comissão abrir, durante uma reunião em andamento, uma votação com uma pergunta e uma descrição opcional, para ser respondida pelas pessoas que registraram entrada na reunião. Consulte o [RF43](RF43) para mais detalhes. Casos de uso: [UC98](Caso-Uso-UC98-Abrir-votação).

### RF44 – Votar
O sistema deve permitir a quem registrou entrada na reunião votar Sim, Não ou Abstenção numa votação aberta, uma única vez e sem troca, com justificativa opcional na abstenção. Consulte o [RF44](RF44) para mais detalhes. Casos de uso: [UC99](Caso-Uso-UC99-Votar-Sim-ou-Não), [UC100](Caso-Uso-UC100-Abster-se-com-justificativa-opcional).

### RF45 – Encerrar Votação
O sistema deve permitir ao presidente da comissão encerrar uma votação aberta; a votação também se encerra sozinha quando a reunião termina. Consulte o [RF45](RF45) para mais detalhes. Casos de uso: [UC101](Caso-Uso-UC101-Encerrar-votação).

### RF46 – Consultar Resultado da Votação
O sistema deve permitir aos integrantes da comissão e aos líderes da organização consultar as votações da reunião: enquanto a votação está aberta, o presidente acompanha a contagem e quem votou e os demais veem o próprio voto; depois do encerramento, todos veem o resultado e o voto de cada pessoa. Consulte o [RF46](RF46) para mais detalhes. Casos de uso: [UC102](Caso-Uso-UC102-Consultar-as-votações-da-reunião), [UC103](Caso-Uso-UC103-Acompanhar-a-contagem-ao-vivo), [UC104](Caso-Uso-UC104-Consultar-o-resultado-da-votação).

## Relatório Individual

### RF47 – Consultar Meu Relatório de Reuniões
O sistema deve permitir ao usuário consultar o seu relatório de reuniões: as reuniões em que registrou entrada, com a entrada, a saída e o tempo em cada uma e os totais de reuniões, horas e comissões, filtrando por período e por comissão. Consulte o [RF47](RF47) para mais detalhes. Casos de uso: [UC105](Caso-Uso-UC105-Consultar-o-meu-relatório-de-reuniões), [UC106](Caso-Uso-UC106-Filtrar-o-relatório-por-período), [UC107](Caso-Uso-UC107-Escolher-as-datas-do-período), [UC108](Caso-Uso-UC108-Filtrar-o-relatório-por-comissão).

## Manual de Utilização

### RF48 – Consultar a Ajuda
O sistema deve permitir ao usuário consultar no aplicativo o manual de utilização do SpotMeet, organizado por perfil, com busca por palavra e uma página por tópico com o passo a passo e os tópicos relacionados. Consulte o [RF48](RF48) para mais detalhes. Casos de uso: [UC109](Caso-Uso-UC109-Consultar-os-tópicos-por-perfil), [UC110](Caso-Uso-UC110-Buscar-um-tópico), [UC111](Caso-Uso-UC111-Abrir-um-tópico-e-os-relacionados).

# Requisitos Não Funcionais

Descrevem propriedades do sistema. Valem para todo o sistema na versão do Incremento 3; o RNF14 (atualização para o Expo SDK 58) é o requisito de manutenção do Incremento 3. Cada requisito tem a descrição para o usuário, a descrição completa com a métrica e a forma de verificação.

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

As escritas que podem ser disputadas são serializadas no banco: a criação e a edição de organizações e de comissões bloqueiam a tabela de organizações durante a transação (`LOCK TABLE organizations`, isolamento `READ_COMMITTED`); a designação do presidente bloqueia a organização (`findByIdForUpdate`); senha, códigos e foto usam o bloqueio da linha do usuário (`findByEmailForUpdate`); resposta ao convite, entrada, saída e correção de presença bloqueiam a linha do participante (`findForUpdate`). Restrições de unicidade do banco (`uq_committee_member`, `uq_committee_org_name`, `uq_meeting_participant`, entre outras) impedem duplicidades que escapem da verificação.

Verificação: enviar duas respostas simultâneas ao mesmo convite de reunião e duas designações simultâneas de presidente e confirmar que sobra uma única linha de participante e um único presidente por comissão.

## RNF09 – Usabilidade
O aplicativo deve apresentar todos os textos em português, conferir os campos exigidos pela operação antes de enviar os dados ao servidor, exibir mensagens de erro compreensíveis, mostrar quanto do limite de caracteres já foi usado nos textos longos e respeitar o botão voltar do Android em todas as telas. Rascunhos podem ser parciais quando o requisito permitir; um rascunho de ata completamente vazio deve ser recusado antes do envio.

Os textos do aplicativo e as mensagens de erro do servidor são apresentados em português, sem códigos técnicos. Os formulários validam os campos obrigatórios, os formatos e os limites antes de enviar os dados, usando react-hook-form ou validação local do componente. O erro aparece junto do campo ou no aviso do formulário. No rascunho da ata, basta preencher um dos três campos; quando todos estão vazios ou contêm somente espaços, o aplicativo avisa e não envia a requisição. As ações que apagam dados ou afetam outras pessoas (exclusão de organização e de comissão, remoção de vínculo, cancelamento de reunião, geração da lista de presença, reinício e reset do sistema) pedem confirmação antes de executar.

Os textos longos (motivos de recusa, de cancelamento, de reprovação da ata e da moderação, pauta, ata, descrições, biografia, justificativas, título da reunião e pergunta da votação) mostram embaixo do campo o contador "usados/limite" (FormField com showCount), que fica vermelho ao chegar ao limite. O botão voltar do Android fecha primeiro o que está mais por dentro (folha, janela, página interna como Membros, Solicitações, Comissões, Convites e Pendências, ou a escolha de datas do relatório); na raiz de uma aba que não é a primeira, volta para a primeira aba; na raiz da primeira aba, o aplicativo vai para o segundo plano. Os avisos de sucesso e de erro aparecem no topo, somem sozinhos em 3,5 segundos e deixam o toque passar para o que está atrás deles.

Verificação: enviar cada formulário com os campos obrigatórios vazios ou com formato inválido e confirmar, no registro de rede, que a operação não foi enviada e que o aviso aparece; tentar salvar uma ata com os três campos vazios ou somente espaços e depois com apenas um campo preenchido, confirmando bloqueio no primeiro caso e envio no segundo; acionar cada ação com confirmação e escolher "Cancelar", confirmando que nada é alterado; digitar num campo longo até o limite e conferir o contador; num Android, abrir cada página interna e cada folha e tocar no botão voltar do aparelho, conferindo que volta um nível por vez; com um aviso na tela, tocar na seta de voltar que fica embaixo dele.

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

O aplicativo usa o Expo SDK 58: pacote `expo` 58.0.21 (fixado em `~58.0.21` no `SpotMeetApp/package.json`), React Native 0.88.1, React 19.3.0 e TypeScript 6.0.3. Os demais pacotes `expo-*` estão na linha 58, nas versões indicadas pelo `npx expo install`. A atualização não mudou os mínimos de plataforma do RNF01 (Android 7.0 e iOS 16.4). A métrica é a ausência de divergências: nenhuma dependência fora da versão esperada pelo SDK 58 e nenhum erro de tipo.

Verificação: na pasta `SpotMeetApp`, `npm ls expo react-native react` deve listar `expo@58.0.21`, `react-native@0.88.1` e `react@19.3.0`; `npx expo config --type public` deve mostrar `sdkVersion: '58.0.0'`; `npx expo-doctor` deve terminar sem problemas; e `npx tsc --noEmit`, sem erros. No aparelho Android, as informações do aplicativo instalado devem mostrar a versão 1.2.0 (campo `version` do `app.json`), definida depois da migração para o SDK 58. Executado em 31/10/2026, depois da migração: `expo-doctor` com 20 de 20 verificações sem problema e `tsc --noEmit` sem erros; em 07/11/2026, `npm ls` e `expo config` com os valores acima.

Voltar para [Documentação](Documentação).
