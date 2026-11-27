Página pública dos e-mails que abre a reunião no aplicativo.

**Camada:** API (controller). **Arquivo:** [controller/MeetingLinkController.java](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/backend/src/main/java/com/spotmeet/backend/controller/MeetingLinkController.java#L15).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

### `open`
Recebe GET no caminho `/abrir/reuniao/{meetingId}` do controller, devolvendo a resposta HTTP ao aplicativo. Visibilidade: público.

#### Entrada
- `meetingId: Long` (identificador da reunião)

#### Retorno
- `ResponseEntity<String>`: HTTP 200 com página text/html que contém botão e script para abrir spotmeet://reunioes/{meetingId}; não é redirecionamento HTTP 3xx nem contém dados da reunião. Envia Cache-Control: no-store e X-Content-Type-Options: nosniff.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
