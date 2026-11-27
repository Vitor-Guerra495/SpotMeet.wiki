Gerenciador do Spring Security que executa o login (provedor configurado em SecurityConfig).

**Camada:** Biblioteca. **Arquivo:** `biblioteca Spring Security (bean configurado em config/SecurityConfig.java)`.

Classe ou interface de biblioteca externa. Não é implementada pelo SpotMeet e não possui atributos internos mantidos pelo projeto.

São documentadas abaixo somente as operações utilizadas nos fluxos. Quando a ficha não enumera uma operação, a assinatura deve ser consultada na API da biblioteca, não atribuída a uma classe do projeto.

### `authenticate`
Confere as credenciais e devolve a autenticação ou uma falha. Visibilidade: público.

#### Entrada
- `authentication: Authentication` (Identidade, credenciais e permissões da conta autenticada)

#### Retorno
- `Authentication`: Identidade, credenciais e permissões da conta autenticada.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
