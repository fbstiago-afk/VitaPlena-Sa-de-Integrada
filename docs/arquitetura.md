# Arquitetura e escopo

## Decisão de produto

O primeiro painel deve responder, nesta ordem: margem real por unidade, especialidade e fonte pagadora; perda de capacidade por no-show; glosas e prazo de recebimento; experiência do paciente. Simulações e recursos avançados dependem de métricas validadas.

## Grãos e relações propostas

| Tabela | Grão | Papel |
| --- | --- | --- |
| fAtendimentos | Um agendamento identificado por ID_Atendimento | Evento operacional e financeiro |
| fCapacidade_Agenda | Mês × unidade × profissional | Capacidade e custo fixo alocado |
| fMetas | Mês × unidade × especialidade | Metas |
| dUnidades | Uma unidade | Filtro comum |
| dProfissionais | Um profissional | Filtro de atendimentos e capacidade |
| dProcedimentos | Um procedimento | Especialidade e categoria de receita dos atendimentos |
| dConvenios | Uma fonte pagadora | Modalidade e condições comerciais |
| dPacientes | Um paciente | Perfil e aquisição; acesso restrito ao detalhe |
| dCalendario | Um dia contínuo | Análises temporais |
| dEspecialidades | Uma especialidade | Dimensão conformada para comparar atendimentos, capacidade e metas |

Relações previstas: dimensões filtram fatos em direção única, com chaves únicas no lado da dimensão. `dCalendario[Data]` relaciona-se ativamente a `fAtendimentos[Data_Atendimento]` e às competências mensais de capacidade e metas. `Data_Agendamento` e `Data_Recebimento` precisam de relações inativas ou medidas com tratamento explícito. Não juntar as três fatos diretamente. A dimensão `dEspecialidades` deve ser derivada dos valores consistentes das fontes e ligada às três fatos.

## Definições a fechar antes dos visuais

1. **Corte temporal:** separar histórico observado de dados futuros presentes na planilha. Usar 09/12/2026 como corte desta auditoria; no relatório, parametrizar a data de referência ou definir uma data fixa de publicação.
2. **No-show:** confirmar denominador. Candidato operacional: `No-Show / (Realizado + No-Show)`, excluindo cancelamentos; mostrar também cancelamentos separadamente.
3. **Ocupação:** verificar se `Slots_Disponiveis` e agendamentos têm a mesma unidade de capacidade. Ocupação de horas deve usar `Duracao_Real_Min / (Horas_Disponiveis × 60)` para realizados, com aviso de que faltas e cancelamentos não consomem duração real.
4. **Margem de contribuição:** somar `Margem_Contribuicao` apenas em realizados; corresponde a recebido menos insumos e repasse. Não chamar de lucro líquido ou EBITDA.
5. **Resultado após fixos:** custo fixo alocado de `fCapacidade_Agenda` é mensal e deve ser somado uma única vez por linha de capacidade; não multiplicar em cruzamento com atendimentos.
6. **Glosa:** distinguir valor glosado de taxa de glosa, e definir se o denominador é faturado elegível de convênio ou todo faturamento.
7. **NPS:** a base fornece `NPS_Nota`; validar elegibilidade e calcular promotores, neutros e detratores apenas em respostas existentes.

## Fases

1. **Fundação:** qualidade, métricas, estrela, tema e PBIP versionado.
2. **Experiência analítica:** executivo, agenda/no-show, financeiro e experiência, com legenda interativa, calendário e mapa de calor quando viáveis.
3. **Cenários e insights:** simular redução de faltas e melhoria de margem com hipóteses auditáveis; cada insight deve apontar a medida e o recorte que o sustentam.
4. **Operação ampliada:** planos de ação, assistente contextual e recursos Fabric, sujeitos a licença, segurança e integração.

## Critérios mínimos de aceite da fase 1

- PBIP abre no Power BI Desktop sem reparo.
- Tabelas têm grão, tipos e relacionamentos validados; chaves órfãs e duplicadas são monitoradas.
- Medidas reconciliam com a planilha para um mês, uma unidade e o consolidado.
- Histórico exclui datas posteriores ao corte escolhido.
- Nenhum dado de paciente é versionado no Git público.
