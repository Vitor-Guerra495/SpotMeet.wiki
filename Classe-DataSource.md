Pool de conexões com o PostgreSQL; usado para validar a conexão, renovar o pool e consultar o banco.

**Camada:** Biblioteca. **Arquivo:** `biblioteca (HikariCP via Spring Boot), configurada por spring.datasource.*`.

Classe ou interface de biblioteca externa. Não é implementada pelo SpotMeet e não possui atributos internos mantidos pelo projeto.

São documentadas abaixo somente as operações utilizadas nos fluxos. Quando a ficha não enumera uma operação, a assinatura deve ser consultada na API da biblioteca, não atribuída a uma classe do projeto.

### `getConnection`
Abre uma conexão com o banco para executar a consulta solicitada. Visibilidade: público.

#### Entrada
Nenhuma.

#### Retorno
- `Connection`: Conexão aberta com o banco de dados.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
