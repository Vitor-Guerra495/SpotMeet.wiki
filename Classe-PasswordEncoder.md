BCryptPasswordEncoder com custo 12: encode e matches de senhas e dos códigos de seis dígitos.

**Camada:** Biblioteca. **Arquivo:** `biblioteca Spring Security (bean configurado em config/SecurityConfig.java)`.

Classe ou interface de biblioteca externa. Não é implementada pelo SpotMeet e não possui atributos internos mantidos pelo projeto.

São documentadas abaixo somente as operações utilizadas nos fluxos. Quando a ficha não enumera uma operação, a assinatura deve ser consultada na API da biblioteca, não atribuída a uma classe do projeto.

### `encode`
Calcula o hash do valor recebido. Visibilidade: público.

#### Entrada
- `rawPassword: CharSequence` (senha ou código em texto recebido para codificação ou comparação)

#### Retorno
- `String`: Texto codificado pela implementação configurada de PasswordEncoder.

### `matches`
Confere o valor recebido contra o hash. Visibilidade: público.

#### Entrada
- `rawPassword: CharSequence` (senha ou código em texto recebido para codificação ou comparação)
- `encodedPassword: String` (hash BCrypt usado na comparação)

#### Retorno
- `boolean`: True quando a implementação configurada confirma a correspondência entre texto e valor codificado.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
