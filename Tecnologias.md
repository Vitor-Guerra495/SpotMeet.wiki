O servidor do SpotMeet foi escrito em Java 21 com o Spring Boot 3.3.5, e o aplicativo em TypeScript com o React Native e o Expo SDK 58, para ser executado em celulares Android e iOS. O banco de dados é o PostgreSQL 18.

No Incremento 3, o aplicativo foi atualizado para o Expo SDK 58 (RNF14), com o pacote `expo` 58.0.21, o React Native 0.88.1, o React 19.3.0 e o TypeScript 6.0.3. Os demais pacotes `expo-*` estão na linha 58. Os mínimos de plataforma continuam Android 7.0 (API 24) e iOS 16.4.

# Licenças

As principais tecnologias de desenvolvimento são gratuitas e de código aberto: Java 21 (OpenJDK, GPLv2 com Classpath Exception), Spring Boot 3.3.5 (Apache 2.0), PostgreSQL 18 (PostgreSQL License), React Native 0.88.1 (MIT), Expo SDK 58 (MIT), JJWT 0.12.6 (Apache 2.0) e react-hook-form 7.90.0 (MIT). Os fluxos usados não exigem assinatura paga. O envio de e-mail usa uma conta gratuita do Gmail, e o acesso nativo pelo Google depende de conta Google e Google Play Services; são serviços externos opcionais, não apresentados como software de código aberto.

# Versões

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
| Aplicativo | Expo SDK | 58 (pacote expo 58.0.21) | Ferramentas de desenvolvimento, Expo Go e geração do APK |
| Aplicativo | React Native | 0.88.1 | Interface nativa |
| Aplicativo | React | 19.3.0 | Componentes |
| Aplicativo | TypeScript | 6.0.3 | Tipagem |
| Aplicativo | React Navigation | 7 (native 7.3.16, native-stack 7.18.8, bottom-tabs 7.18.16) | Navegação por pilha e por abas |
| Aplicativo | react-hook-form | 7.90.0 | Controle e validação dos formulários |
| Aplicativo | @react-native-vector-icons/ionicons | 13.1.5 | Ícones |
| Aplicativo | expo-local-authentication | 58.0.2 | Biometria opcional |
| Aplicativo | expo-secure-store | 58.0.2 | Guarda protegida da sessão, quando a biometria é ativada |
| Aplicativo | expo-image-picker e expo-image-manipulator | 58.0.10 e 58.0.16 | Escolha e preparo da foto de perfil |
| Aplicativo | @react-native-google-signin/google-signin | ^17.0.0 | Escolha nativa da conta Google no APK Android e obtenção do ID token |
| Aplicativo | @react-native-community/datetimepicker | 9.2.1 | Seletores nativos de data e hora das reuniões |
| Aplicativo | expo-document-picker | 58.0.4 | Escolha do anexo da pauta |
| Aplicativo | expo-file-system | 58.0.13 | Leitura, gravação e cache de fotos e anexos |
| Aplicativo | expo-sharing | 58.0.21 | Abertura do anexo baixado em outro aplicativo |
| Aplicativo | @react-native-async-storage/async-storage | 2.2.0 | Preferências locais e último endereço do servidor |
| Aplicativo | expo-network | 58.0.4 | Informações da rede para descobrir o servidor local |
| Aplicativo | expo-application e expo-constants | 58.1.2 e 58.0.14 | Identificação da versão instalada e configuração do aplicativo |
| Aplicativo | expo-splash-screen | 58.0.12 | Tela de abertura nativa |

O Expo permite executar o aplicativo em aparelhos reais pelo Expo Go, sem publicação nas lojas, e gerar o APK do Android. Isso não significa que todas as funções estejam disponíveis no Expo Go: o login com Google exige o módulo nativo no APK Android e um cliente Android do Google Cloud com o mesmo pacote e a assinatura SHA-1 da chave que assinou esse APK. Não está disponível no iOS nem no Expo Go; nesses ambientes, o acesso continua por e-mail e senha. O botão "Abrir no SpotMeet" dos e-mails também depende do aplicativo instalado com o esquema spotmeet. Os mínimos exigidos pelo Expo SDK 58 são Android 7.0 (API 24) e iOS 16.4; o ambiente de desenvolvimento exige Node.js 22.13 ou superior.

Voltar para a [Home](Home).
