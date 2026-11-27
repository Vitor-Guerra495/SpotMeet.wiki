Codificador de senhas e códigos, com custo 12, definido como bean em SecurityConfig.

**Camada:** Biblioteca. **Arquivo:** `biblioteca Spring Security (bean configurado em config/SecurityConfig.java)`.

Classe ou interface de biblioteca externa. Não é implementada pelo SpotMeet e não possui atributos internos mantidos pelo projeto.

São documentadas abaixo somente as operações utilizadas nos fluxos. Quando a ficha não enumera uma operação, a assinatura deve ser consultada na API da biblioteca, não atribuída a uma classe do projeto.

### `encode`
Calcula o hash do valor recebido. Visibilidade: público.

#### Entrada
- `rawPassword: CharSequence` (senha ou código em texto recebido para codificação ou comparação)

#### Retorno
- `String`: Hash BCrypt do texto recebido, incluindo o salt usado na codificação.

### `matches`
Confere o valor recebido contra o hash. Visibilidade: público.

#### Entrada
- `rawPassword: CharSequence` (senha ou código em texto recebido para codificação ou comparação)
- `encodedPassword: String` (hash BCrypt usado na comparação)

#### Retorno
- `boolean`: True quando o texto recebido corresponde ao hash BCrypt; false quando não corresponde.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
