Folha inferior usada para os detalhes, para o motivo de recusa e de bloqueio e para a escolha do novo dono.

**Camada:** Aplicativo (componente). **Arquivo:** [components/admin/AdminUi.tsx](https://github.com/Vitor-Guerra495/SpotMeet/blob/main/SpotMeetApp/src/components/admin/AdminUi.tsx#L72).

## Atributos ou valores mantidos pela unidade

Sem atributos de instância declarados. No aplicativo, parâmetros e propriedades são entradas, não colunas do banco.

## Métodos ou funções declarados

### `AdminSheet`
Folha inferior usada para os detalhes, para o motivo de recusa e de bloqueio e para a escolha do novo dono. Visibilidade: público.

#### Entrada
- `{ title, visible, onClose, onBack, disabled, children, footer }: { title: string; visible: boolean; onClose: () => void; onBack?: () => void; disabled?: boolean; children: React.ReactNode; footer?: React.ReactNode }` (título, visibilidade, ações de fechar/voltar, bloqueio e conteúdo/rodapé da janela administrativa)

#### Retorno
- `React.JSX.Element`: conteúdo renderizado.

Voltar para [Diagrama de Classes](Diagrama-de-Classes).
