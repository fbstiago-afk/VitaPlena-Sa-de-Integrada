# Auditoria da migração v1 → v2

- A v2 reclassificou a agenda após 09/12/2026 e disponibilizou slots e metas proporcionais ao fechamento.
- A leitura independente do XLSX encontrou 46.191 realizados, 6.520 faltas e 69.790 slots. Ocupação efetiva de 66,19% e no-show de 12,37%.
- A mesma leitura totalizou R$ 51.953.694,71 faturados, R$ 1.251.214,63 em aberto e R$ 249.676,51 recuperados. As chaves de atendimentos e eventos de glosa não apresentaram duplicatas.
- O relatório usa visuais nativos para a maior parte das análises. Inclui filtros recolhíveis por bookmark, cabeçalho HTML, alertas DAX com cor por meta, card com sparkline SVG, Sankey reconciliado, mapa de calor em Deneb, dois tooltips e drill-through de faltas por unidade.
- O motor local do Power BI Desktop processou a atualização completa da v2. As consultas DAX reconciliaram 59.889 linhas, 46.191 realizados, no-show de 12,3693%, R$ 51.953.694,71 faturados, R$ 1.251.214,63 em aberto e R$ 249.676,51 recuperados. O faturamento e os realizados também fecharam nas três unidades.
- O cenário começa com margem incremental zero até selecionar conversão. O prazo médio ponderado do atendimento à liquidação retornou 9,50 dias. A interface exibe dias inteiros.
- Pela tabela executiva, o usuário pode fazer drill-through de uma unidade para a página oculta de investigação. A ação geral de investigar faltas abre a página Agenda.
- As consultas DAX com os três perfis RLS retornaram uma unidade por perfil, com 15.128, 15.843 e 15.220 realizados, respectivamente. Atribuições de usuários e grupos continuam dependentes do ambiente de publicação.
- Com redução de 3 p.p. e conversão de 50%, o cenário retornou 1.581 faltas evitáveis e R$ 312.796,11 de margem estimada. Um período sem dados retornou vazio em no-show e ocupação. O filtro de assinatura preservou o faturamento e retornou vazio para meta e custo fixo incompatíveis com esse recorte.
- Na rodada local, as consultas DAX de verificação ficaram entre 8 e 155 ms. Os tempos medem consultas isoladas e não o carregamento das páginas.
- O motor local gerou o HTML do cabeçalho, dos alertas e do card, além do SVG de Sankey e da sparkline. A inspeção ponta a ponta dos cliques de bookmark, hover de tooltip, drill-through e renderização dos visuais AppSource em todas as páginas permanece pendente.
- As oito páginas principais abriram no Desktop e exibiram seus títulos sem mensagens de erro de visual detectadas na árvore de acessibilidade. No Executivo, a inspeção da tela confirmou cabeçalho HTML, card com sparkline e alertas renderizados. Ajustes posteriores ampliaram o segmentador e substituíram espaço abaixo da tabela pelo ranking de margem.
- O teste do conjunto de dados para o Deneb retornou 18 combinações válidas de dia e turno. O gráfico usa escala semântica fixa em 10%. A interface omite combinações sem agendamentos elegíveis.
