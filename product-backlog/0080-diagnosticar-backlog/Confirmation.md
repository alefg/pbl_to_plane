# Acceptance Criteria

O product owner deve poder:
- Rodar `/pbl-diagnose` e receber um resumo de saúde (total, concluídos, prontos, em refinamento, brutos).
- Ver os 5 anti-padrões da skill, cada um com causa provável e itens afetados, ou a mensagem "sem problemas".
- Ver a consistência arquivos ↔ Plane: divergências de estado, título, descrição e ordem, e pares ausentes.
- Escolher, item a item, a ação para cada problema (refinar, dividir, excluir, reconciliar o Plane a partir dos arquivos, ou pular).
- Encontrar o relatório exportado em `docs/diagnosticos/AAAA-MM-DD.md`.

O sistema deve:
- Comparar com o Plane por uma única chamada `workitem list` filtrada por `external_source="pbl"`.
- Ignorar campos só do Plane (responsável, datas, prioridade) e não tratá-los como divergência.
- Não alterar backlog nem Plane sem confirmação. A única escrita sem pedir é o relatório exportado.
- Nomear o relatório pela data e acrescentar `-2`, `-3`... em execuções repetidas no mesmo dia.
- Se o `.env` não existir ou faltar `PBL_PLANE_PROJECT_ID`, informar que não conseguiu acessar o Plane, pedir as informações que faltam e, enquanto isso, marcar a consistência como "não verificada".
- Se o MCP do Plane estiver indisponível, ou se `PBL_PLANE=false`, completar os 5 anti-padrões e registrar no relatório o motivo da não verificação.
- Gerar o relatório "sem problemas" quando o backlog estiver vazio ou só tiver itens concluídos.
