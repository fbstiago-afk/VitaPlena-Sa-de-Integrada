# Auditoria inicial da planilha

> Não utilizar as métricas financeiras em visuais antes de escolher explicitamente o corte de data. Os totais abaixo descrevem a carga integral, incluindo registros futuros anômalos.

Fonte: `VitaPlena_Base_BI_2025_2026.xlsx`, lida sem alteração em 09/12/2026. Os dados foram declarados fictícios no material da empresa.

## Inventário

| Aba | Linhas de dados | Grão declarado |
| --- | ---: | --- |
| fAtendimentos | 59.889 | Agendamento |
| fCapacidade_Agenda | 360 | Mês × unidade × profissional |
| fMetas | 216 | Mês × unidade × especialidade |
| dUnidades | 3 | Unidade |
| dProfissionais | 15 | Profissional |
| dProcedimentos | 18 | Procedimento |
| dConvenios | 6 | Fonte pagadora |
| dPacientes | 1.200 | Paciente |

O dicionário ocupa uma aba adicional. O período de atendimento vai de 01/01/2025 a 31/12/2026. Capacidade e metas cobrem 24 meses.

## Checagens executadas

- `ID_Atendimento`: 59.889 valores distintos para 59.889 linhas.
- As cinco chaves externas de atendimentos não apresentam órfãos nas dimensões correspondentes.
- Chaves compostas de capacidade e metas são únicas nos respectivos grãos.
- Para todas as linhas, `Margem_Contribuicao = Valor_Recebido - Custo_Insumos - Valor_Repasse_Profissional`, com tolerância de R$ 0,02.
- O custo fixo alocado soma R$ 319.000 em cada um dos 24 meses, coerente com os valores declarados para as três unidades.

## Achados que afetam o modelo

1. **Futuro misturado ao histórico:** 1.973 agendamentos têm `Data_Atendimento` após 09/12/2026. Destes, 1.547 já constam como `Realizado`, com R$ 1.797.009,81 recebidos e R$ 639.143,87 de margem. Não tratar esses valores como realizado até a data da análise.
2. **No-show acima do teto declarado:** 6.760 faltas no período inteiro. Em 2025, são 3.273 faltas em 29.246 agendamentos (11,19%); em 2026, 3.487 em 30.643 (11,38%). Se o denominador excluir cancelamentos, as taxas são 12,30% e 12,51%. A meta é de no máximo 10%; a definição precisa ser fixada antes da comparação.
3. **Recebimento e atendimento têm datas distintas:** 2.757 linhas têm `Data_Recebimento` posterior a 09/12/2026. Indicadores de caixa exigem calendário pela data de recebimento e corte próprio.
4. **Margem não incorpora fixos:** o campo de margem subtrai insumos e repasse, mas não os R$ 319 mil mensais. Apresentar resultado após fixos em medida separada.

## Totais de reconciliação da base integral

47.738 realizados, 6.760 no-shows, 4.446 cancelamentos pelo paciente e 945 pela clínica. Nos realizados: faturado R$ 53.769.962,58; glosa R$ 465.697,55; recebido R$ 53.304.265,03; insumos R$ 11.015.251,08; repasses R$ 23.372.368,08; margem de contribuição R$ 18.916.645,87. Estes totais incluem datas futuras e servem apenas para reconciliação da carga integral.
