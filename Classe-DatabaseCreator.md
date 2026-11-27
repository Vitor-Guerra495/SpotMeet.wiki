Cria o banco de dados configurado quando ele não existe, antes de o pool de conexões ser aberto.

**Camada:** API (configuração). **Arquivo:** [config/DatabaseCreator.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/config/DatabaseCreator.java#L16).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

### `DatabaseCreator`
Inicializa a instância com os argumentos declarados. Visibilidade: privado.

#### Entrada
Nenhuma.

#### Retorno
- `DatabaseCreator`: Instância de `DatabaseCreator` inicializada com as entradas indicadas nesta linha.

### `createIfMissing`
Conecta ao PostgreSQL e cria o banco configurado somente quando ele ainda não existe. Visibilidade: público, estático.

#### Entrada
- `env: Environment` (propriedades do ambiente usadas para obter a configuração do banco)

#### Retorno
- `void`: sem valor de retorno.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
