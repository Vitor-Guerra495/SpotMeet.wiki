O sistema segue a arquitetura cliente-servidor. O aplicativo é responsável pela interface, pela validação preliminar dos campos e pelo estado da sessão. Toda regra de negócio, validação definitiva e autorização fica no servidor, que expõe uma API REST em JSON. A Figura 1 mostra a comunicação entre as camadas e a Figura 2 mostra onde cada parte é executada.

**Figura 1 – Comunicação entre as camadas do software**

![Comunicação entre as camadas do software](imagens/Arquitetura_Camadas.png)

Fonte: próprio autor

O aplicativo (`SpotMeetApp/src`) é organizado em:

- **Telas** (`screens/`): uma por área do sistema (`AuthScreen`, `OrganizationScreen`, `MeetingsScreen`, `SettingsScreen` e as telas de `screens/admin/`).
- **Componentes** (`components/`): formulários, avisos, painéis e folhas reutilizados pelas telas.
- **Contextos e hooks** (`context/`, `hooks/`): sessão, tema, biometria, foto de perfil, atualização automática das telas e leitura com cancelamento.
- **Utilitários e configuração** (`utils/`, `config/`): validações, leitura das respostas da API e descoberta do endereço do servidor.

O servidor (`backend/src/main/java/com/spotmeet/backend`) é organizado em camadas:

- **Filtro de segurança** (`security/JwtAuthFilter`): valida o token JWT de cada requisição e carrega a conta.
- **Controller** (`controller/`): recebe as requisições HTTP. É implementado com o Spring Web (Spring MVC), por meio de classes anotadas com `@RestController`; o Jackson converte os objetos em JSON e o Tomcat embutido atende as requisições.
- **Service** (`service/`): aplica as regras de negócio e as verificações de permissão.
- **Repository** (`repository/`): acessa o banco de dados com Spring Data JPA e Hibernate.
- **Model** (`model/`): entidades JPA que representam as tabelas.
- **DTO** (`dto/`): objetos de entrada e saída da API, validados com Bean Validation.
- **Exceções** (`exception/GlobalExceptionHandler`): converte as exceções em respostas HTTP com mensagem em JSON.

A autenticação é feita por token JWT enviado no cabeçalho `Authorization` de cada requisição, sem sessão no servidor. No acesso pelo Google (RF02), o aplicativo obtém o ID token no Android e o servidor confere a identidade antes de emitir a sessão JWT do SpotMeet. O servidor envia e-mails por SMTP para os códigos da conta, os avisos de alteração de senha e e-mail, as decisões de acesso e moderação, os convites de organização e comissão, os convites, alterações, cancelamentos e recusas de reuniões e os avisos da ata (para aprovar, aprovada e reprovada); o envio é assíncrono, agendado para depois do commit da transação, e a resposta HTTP não espera o SMTP.

**Figura 2 – Diagrama de implantação**

![Diagrama de implantação](imagens/Arquitetura_Implantacao.png)

Fonte: próprio autor

# Tecnologias e versões

A tabela reúne as principais tecnologias e bibliotecas usadas no projeto, com as versões de referência das dependências.

| Camada | Tecnologia | Versão | Uso |
|---|---|---|---|
| Servidor | Java (OpenJDK) | 21 | Linguagem |
| Servidor | Spring Boot | 3.3.5 | Base do projeto |
| Servidor | Spring Web (Spring MVC) | 6.1.14 | Criação da API REST (`@RestController`) |
| Servidor | Tomcat embutido | 10.1.31 | Servidor HTTP |
| Servidor | Spring Data JPA | 3.3.5 | Repositórios |
| Servidor | Hibernate | 6.5.3.Final | Mapeamento objeto-relacional |
| Servidor | Spring Security | 6.3.4 | Autenticação, autorização e BCrypt |
| Servidor | JJWT | 0.12.6 | Geração e validação do token JWT |
| Servidor | Hibernate Validator | 8.0.1.Final | Validação dos DTOs (Bean Validation) |
| Servidor | Jakarta Mail (Spring Mail, implementação Angus) | 2.0.3 | Envio de e-mails por SMTP |
| Servidor | Spring Boot Actuator | 3.3.5 | Saúde e identificação do servidor |
| Servidor | Driver PostgreSQL (JDBC) | 42.7.4 | Conexão com o banco |
| Servidor | Maven (Maven Wrapper) | 3.9.16 | Compilação e execução |
| Banco | PostgreSQL | 18.6 | Armazenamento dos dados |
| Aplicativo | Expo SDK | 58 (pacote expo 58.1.0) | Ferramentas de desenvolvimento, Expo Go e geração do APK |
| Aplicativo | React Native | 0.88.1 | Interface nativa |
| Aplicativo | React | 19.3.0 | Componentes |
| Aplicativo | TypeScript | 6.0.3 | Tipagem |
| Aplicativo | React Navigation | 7 (native 7.3.16, native-stack 7.18.8, bottom-tabs 7.18.16) | Navegação por pilha e por abas |
| Aplicativo | react-hook-form | 7.90.0 | Controle e validação dos formulários |
| Aplicativo | @react-native-vector-icons/ionicons | 13.1.5 | Ícones |
| Aplicativo | expo-local-authentication | 58.0.3 | Biometria opcional |
| Aplicativo | expo-secure-store | 58.0.3 | Guarda protegida da sessão, quando a biometria é ativada |
| Aplicativo | expo-image-picker e expo-image-manipulator | 58.0.10 e 58.0.16 | Escolha e preparo da foto de perfil |
| Aplicativo | @react-native-google-signin/google-signin | ^17.0.0 | Escolha nativa da conta Google no APK Android e obtenção do ID token |
| Aplicativo | @react-native-community/datetimepicker | 9.2.1 | Seletores nativos de data e hora das reuniões |
| Aplicativo | expo-document-picker | 58.0.5 | Escolha do anexo da pauta |
| Aplicativo | expo-file-system | 58.0.15 | Leitura, gravação e cache de fotos e anexos |
| Aplicativo | expo-sharing | 58.0.24 | Abertura do anexo baixado e dos PDFs em outro aplicativo |
| Aplicativo | expo-print | 58.0.9 | Geração do PDF das votações da reunião e do manual |
| Aplicativo | @react-native-async-storage/async-storage | 2.2.0 | Preferências locais e último endereço do servidor |
| Aplicativo | expo-network | 58.0.6 | Informações da rede para descobrir o servidor local |
| Aplicativo | expo-application e expo-constants | 58.1.2 e 58.0.16 | Identificação da versão instalada e configuração do aplicativo |
| Aplicativo | expo-splash-screen | 58.0.15 | Tela de abertura nativa |

O Expo permite executar o aplicativo em aparelhos reais pelo Expo Go, sem publicação nas lojas, e gerar o APK do Android. Isso não significa que todas as funções estejam disponíveis no Expo Go: o login com Google exige o módulo nativo no APK Android e um cliente Android do Google Cloud com o mesmo pacote e a assinatura SHA-1 da chave que assinou esse APK. Não está disponível no iOS nem no Expo Go; nesses ambientes, o acesso continua por e-mail e senha. O botão "Abrir no SpotMeet" dos e-mails também depende do aplicativo instalado com o esquema spotmeet. Os mínimos exigidos pelo Expo SDK 58 são Android 7.0 (API 24) e iOS 16.4; o ambiente de desenvolvimento exige Node.js 22.13 ou superior.

Para mais informações sobre as tecnologias e as licenças, consulte [Tecnologias](Tecnologias).

Voltar para a [Home](Home).
