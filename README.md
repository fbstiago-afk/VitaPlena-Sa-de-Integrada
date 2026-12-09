# VitaPlena Saúde Integrada | Projeto de BI

Projeto de portfólio para uma rede clínica **fictícia** com três unidades. A fonte local é `VitaPlena_Base_BI_2025_2026.xlsx`; ela não é publicada neste repositório porque inclui nomes de pacientes, ainda que sintéticos. O repositório guarda decisões, tema e, nas próximas etapas, o projeto Power BI em PBIP/PBIR/TMDL.

## Estado atual

- Descoberta e auditoria inicial concluídas em 09/12/2026.
- A base contém 59.889 agendamentos, 360 linhas de capacidade, 216 linhas de metas e cinco dimensões.
- O modelo PBIP ainda não foi criado. A definição de métricas e tratamento de datas futuras vem antes da implementação.

## Arquivos

- [Arquitetura e escopo](docs/arquitetura.md)
- [Auditoria da base](docs/auditoria-dados.md)
- [Skills e dependências](docs/skills.md)
- [Tema Power BI](gemini-code-1796854752837.json)

## Fonte local

Mantenha a planilha na pasta do projeto para desenvolvimento local. Ao criar o PBIP, use um parâmetro Power Query para o caminho da fonte. Não grave um caminho absoluto de máquina no modelo versionado. Para publicar ou compartilhar o relatório, substitua a planilha por uma fonte controlada e documente a atualização e o acesso.
