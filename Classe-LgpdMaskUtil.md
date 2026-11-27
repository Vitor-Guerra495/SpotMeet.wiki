Mascara e-mails (maskEmail) e remove senhas, segredos e tokens de textos (sanitizeDetails) nos relatórios.

**Camada:** API (segurança). **Arquivo:** [security/LgpdMaskUtil.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/security/LgpdMaskUtil.java#L7).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

### `LgpdMaskUtil`
Inicializa a instância com os argumentos declarados. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `LgpdMaskUtil`: Instância de `LgpdMaskUtil` inicializada com as entradas indicadas nesta linha.

### `maskEmail`
Oculta parte do endereço de e-mail antes da exibição nos relatórios administrativos. Visibilidade: público, estático.

#### Entrada
- `email: String` (e-mail a mostrar com parte dos caracteres ocultos na consulta administrativa)

#### Retorno
- `String`: E-mail parcialmente mascarado; marcador de não informado para null ou texto em branco.

### `maskCnpj`
Oculta parte dos dígitos do CNPJ antes da exibição administrativa. Visibilidade: público, estático.

#### Entrada
- `cnpj: String` (CNPJ da organização, quando informado)

#### Retorno
- `String`: CNPJ mascarado, preservando apenas trechos permitidos; marcador de não cadastrado para ausência e máscara genérica para formato inválido.

### `sanitizeDetails`
Mascara dados pessoais identificados nos detalhes da auditoria antes de devolvê-los ao aplicativo. Visibilidade: público, estático.

#### Entrada
- `text: String` (detalhe do evento de auditoria antes de mascarar dados pessoais para a consulta administrativa)

#### Retorno
- `String`: Texto com atribuições de senha/segredo/token e valores Bearer protegidos; texto vazio para entrada null.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
