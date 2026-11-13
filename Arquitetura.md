O sistema segue a arquitetura cliente-servidor. O aplicativo é responsável pela interface, pela validação preliminar dos campos e pelo estado da sessão. Toda regra de negócio, validação definitiva e autorização fica no servidor, que expõe uma API REST em JSON. A primeira figura mostra a comunicação entre as camadas e a segunda mostra onde cada parte é executada.

![Comunicação entre as camadas do software](imagens/Arquitetura_Camadas.png)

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

A autenticação é feita por token JWT enviado no cabeçalho `Authorization` de cada requisição, sem sessão no servidor. No acesso pelo Google (RF02), o aplicativo obtém o ID token no Android e o servidor confere a identidade antes de emitir a sessão JWT do SpotMeet. O servidor envia e-mails por SMTP para os códigos da conta, os avisos de alteração de senha e e-mail, as decisões de acesso e moderação, os convites de organização e comissão e os convites, alterações e cancelamentos de reuniões; o envio é assíncrono, agendado para depois do commit da transação, e a resposta HTTP não espera o SMTP.

![Diagrama de implantação](imagens/Arquitetura_Implantacao.png)

Para mais informações sobre as tecnologias utilizadas, consulte [Tecnologias](Tecnologias).
