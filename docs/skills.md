# Skills carregadas e aplicação na VitaPlena

Atualizado em 09/12/2026. As dez skills listadas pelo usuário foram localizadas como arquivos `SKILL.md` dentro de ZIPs na pasta do projeto e instaladas em `C:\Users\Tiago\.codex\skills`. As instruções foram lidas e comparadas com as tabelas e campos disponíveis. As cinco skills base de engenharia também foram analisadas.

## Skills por página

| Página/área | Skills principais | Problema e proposta visual | Limite da fonte atual |
| --- | --- | --- | --- |
| 00 Home | healthcare, executive alerts | Entrada e navegação sem KPIs decorativos; botões nativos e marca | As imagens são referência visual, não fonte de métricas |
| 01 Executive Intelligence | engineering, executive alerts, evidence-linked AI, smart legend | Saúde do negócio: cards/KPIs nativos, linha temporal, ranking por unidade e 3–5 alertas DAX com indicador, valor, meta, período e caminho de investigação | Insights serão regras DAX com evidência; não são IA conversacional |
| 02 Agenda & No-Show | healthcare, capacity scheduling, scenario motion, smart legend | Reduzir faltas e ociosidade: matriz dia × turno, calendário, combinado de volume/taxa, tabela de profissionais e What-if com probabilidade de preenchimento e margem | Não há intervalos por sala, bloqueios, feriados ou trilha de reagendamento; capacidade é mensal por profissional |
| 03 Rentabilidade & DRE | financial Sankey, healthcare, engineering | Explicar destino do faturamento: waterfall nativo como reconciliação primária, matriz DRE e dispersão receita × margem; Sankey só após validar visual e balanço dos nós | Fato é por atendimento, sem razão contábil ou lançamentos; custo fixo é rateio agregado |
| 04 Convênios & Glosas | revenue cycle, evidence-linked AI, smart legend | Comparar glosa, prazo e margem: barras, matriz de pagador e Pareto se houver motivos | Não há títulos, vencimentos, eventos de glosa/recuperação ou pagamentos parciais; sem aging nem saldo histórico de contas a receber |
| 05 Especialistas & Experiência | healthcare, capacity scheduling, executive alerts | Investigar carga, espera e NPS: matriz, tendência e dispersão com aviso explícito de correlação | Há nota NPS e tempos em atendimento; sem escala de pesquisa documentada ou amostra clínica validada |
| 06 VitaPlena Club | healthcare, revenue cycle | Página somente se assinaturas estiverem na base: MRR/cohort/retensão | A fonte não tem contrato, vigência, cancelamento nem mensalidade. Não inferir assinantes de consultas |
| 07 Decision Intelligence Lab | scenario motion, adaptive budgeting (conceito), capacity, revenue cycle | Cenários separados do realizado, parâmetros limitados, base/delta e premissas em tooltip | Simular apenas faltas, glosas ou margem com bases elegíveis comprovadas. Alteração de repasse, DSO e crescimento Club requer dados e premissas adicionais |

## Páginas auxiliares

Usar filtros avançados em painel oculto acionado por botão; detalhes por unidade, profissional, procedimento, pagador e no-show via drill-through; metodologia, central de ajuda e tooltips. O resumo de filtros pode usar título nativo dinâmico ou HTML Content apenas após testar suporte e acessibilidade. Botões devem ser nativos; não presumir que HTML execute ações ou controle outros visuais.

## Técnicas transversais

- **Engineering CI/CD:** PBIP, TMDL, PBIR, estrela, versionamento Git, BPA/PBI Inspector se disponíveis, consultas DAX e CI planejada. Os exemplos de Rui Romano são referências comunitárias; verificar licença/versão e não tratá-los como documentação oficial.
- **Smart legend:** dimensão de categoria confirmada, tokens de cor fixos, Button Slicer e formatação suportada pela versão do Desktop. Validar interação no Desktop.
- **Evidence-linked AI:** catálogo de métricas e evidências nos alertas DAX. Só chamar IA de funcional se houver serviço real, identidade/RLS, auditoria e avaliação; nenhum chatbot está incluído nesta fase.
- **App/Actionable BI:** fase 2. PBIP de leitura não fornece writeback; qualquer app exige licença, backend transacional, autorização por registro e trilha auditável.
- **Visuals:** começar por nativos. HTML/SVG para composição pontual, Deneb para formas que agreguem valor e cujo layout possa ser testado. Evitar duplicar visualização em card HTML quando card nativo atende.

## Segurança e governança

A base declara dados fictícios, mas contém nomes de pacientes, profissionais e pacientes ligados a eventos. O XLSX permanece ignorado pelo Git público. No relatório compartilhado, minimizar atributos identificáveis, usar agregação e testar RLS por perfil; não enviar detalhes de pacientes a IA externa. A política LGPD e a supressão de grupos pequenos precisam ser definidas pelo responsável.

## Pendências de negócio antes do desenvolvimento visual

1. Confirmar corte de dados: auditoria de 09/12/2026 achou 1.973 atendimentos futuros, inclusive 1.547 como realizados. Não chamar essas linhas de realizado histórico.
2. Fixar a taxa de no-show: faltas/(realizados + faltas), excluindo cancelamentos e agendamentos futuros; comparar com meta de 10% somente após validação.
3. Confirmar se a ocupação será calculada por duração de atendimento sobre horas de capacidade. Slots disponíveis e capacidade diária por sala não existem.
4. Distinguir faturamento, glosa, recebido, margem de contribuição e resultado após custo fixo. A margem atual não é lucro líquido.
5. Definir se `Data_Recebimento` é observada ou simulada e o corte de caixa; não declarar DSO/aging com a estrutura atual.
6. Definir população e escala válida do NPS e se `NPS_Nota` se refere a pesquisas respondidas.

## Skills instaladas

As dez skills individuais são: `powerbi-engineering-cicd`, `powerbi-native-smart-legend`, `fabric-apps-actionable-bi`, `powerbi-evidence-linked-ai`, `powerbi-scenario-motion-analytics`, `powerbi-healthcare-intelligence`, `powerbi-capacity-scheduling-intelligence`, `powerbi-revenue-cycle-intelligence`, `powerbi-financial-sankey-dre` e `powerbi-executive-smart-alerts`.

O arquivo colado também lista outras nove técnicas. Elas não foram fornecidas como skills individuais nesta solicitação; permanecem referências de capacidade e não instruções carregadas. Se houver pacotes com esses nomes, podem ser integrados quando aplicáveis.
