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
- O motor local gerou o HTML do cabeçalho, dos alertas e do card, além do SVG de Sankey e da sparkline. A rodada seguinte de testes de interação está registrada abaixo.
- As oito páginas principais abriram no Desktop e exibiram seus títulos sem mensagens de erro de visual detectadas na árvore de acessibilidade. No Executivo, a inspeção da tela confirmou cabeçalho HTML, card com sparkline e alertas renderizados. Ajustes posteriores ampliaram o segmentador e substituíram espaço abaixo da tabela pelo ranking de margem.
- O teste do conjunto de dados para o Deneb retornou 18 combinações válidas de dia e turno. O gráfico usa escala semântica fixa em 10%. A interface omite combinações sem agendamentos elegíveis.

## Interações no Power BI Desktop

| Aba | Cliques verificados | Tooltip verificado | Drill-through |
| --- | --- | --- | --- |
| Home | Abriu Limites & Regras e voltou à Home | Página institucional, sem marca analítica | Sem origem de detalhe |
| Executive Intelligence | Abriu e recolheu os filtros | Janeiro/2025 mostrou faturamento e meta | A linha de Cambuí abriu o detalhe com 2.168 faltas |
| Agenda & No-Show | Abriu e recolheu os filtros | Janeiro/2025 mostrou 241 faltas, 1.927 elegíveis e 13% na série nativa | A investigação por unidade parte das tabelas que contêm a unidade |
| Rentabilidade & DRE | Abriu e recolheu os filtros | Janeiro/2025 mostrou R$ 311.501 de resultado operacional | A matriz mensal não é uma origem de detalhe por unidade |
| Convênios & Glosas | Abriu e recolheu os filtros | O hover na faixa acima de 90 dias abriu a página de evidência de recebíveis | A matriz por operadora não é uma origem de detalhe por unidade |
| Especialistas & Experiência | Abriu e recolheu os filtros | Janeiro/2025 mostrou espera de 12 minutos e NPS 82 | A matriz por especialista não é uma origem de detalhe por unidade |
| VitaPlena Club | Abriu e recolheu os filtros | Janeiro/2025 mostrou 389 realizados | Cambuí abriu o detalhe com 300 faltas e manteve Assinatura. O botão voltou ao Club |
| Decision Intelligence Lab | Abriu e recolheu os filtros. Selecionar 3 p.p. e 50% atualizou os cards para 1.581 faltas evitáveis e margem estimada de cerca de R$ 313 mil | Janeiro/2025 mostrou 241 faltas observadas | Sem origem de detalhe por unidade |

Corrigidos a ordem dos dias do calendário (`01` a `31`), o corte visual do Sankey, o tamanho dos rótulos dos tooltips, o retorno da investigação e a exposição de páginas auxiliares no navegador. O tooltip de faltas foi associado à série mensal, que exibe a página de evidência no Desktop. A matriz continua disponível para comparar dias. Os controles de cenário e modalidade usam listas suspensas nativas para expor os rótulos das opções.
