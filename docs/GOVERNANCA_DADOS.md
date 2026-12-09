# Governança VitaPlena

A fonte local é VitaPlena_Base_BI_2025_2026_v2_Auditada.xlsx, configurada em CaminhoFonte. O parâmetro Data_Corte_Oficial é lido da aba pParametros. A dimensão de pacientes e o identificador de paciente ficam fora do modelo.

Ocupação efetiva divide realizados por slots até o corte. Ocupação agendada inclui faltas no numerador. Utilização divide minutos realizados pelas horas disponíveis até o corte convertidas em minutos. Capacidade e metas têm grão mensal. No-show usa faltas sobre realizados mais faltas. NPS inclui notas de 0 a 10 e exibe a contagem de respostas.

Aging é uma fotografia no corte. Recebíveis representam o principal. O resultado operacional deduz custo fixo rateado e proporcional. A meta de faturamento e o custo fixo ficam vazios em recortes incompatíveis com o grão mensal ou com o rateio. O Club mostra atendimentos classificados como assinatura. A fonte não permite calcular MRR, churn ou retenção contratual.

O simulador combina redução em pontos percentuais, conversão das vagas e margem média por atendimento. As faltas evitáveis são arredondadas para baixo e limitadas ao volume de faltas. Os alertas de no-show, ocupação e glosa aplicam regras DAX. A taxa de glosa no alerta usa somente o faturamento elegível de convênios do recorte.

Os perfis `Unidade_Cambui`, `Unidade_Jardins` e `Unidade_Ribeirao` filtram a dimensão de unidades. A atribuição de pessoas e grupos deve ser feita no ambiente de publicação. Os três perfis foram testados no motor local.

Páginas e skills estão mapeadas em skills.md. A organização do PBIP segue a separação de relatório e modelo demonstrada em [Rui Romano](https://github.com/RuiRomano/pbip-demo).
