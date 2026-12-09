# VitaPlena Saúde Integrada | Projeto de BI

Projeto de portfólio para uma rede clínica **fictícia** com três unidades. Abra [VitaPlena.pbip](VitaPlena.pbip) no Power BI Desktop. O relatório usa PBIR, o modelo usa TMDL e a fonte local é `VitaPlena_Base_BI_2025_2026_v2_Auditada.xlsx`.

## Estado atual

- O relatório tem oito páginas principais e quatro auxiliares. A data de corte oficial é 09/12/2026.
- O modelo usa 59.889 agendamentos, 24.471 eventos de glosa, capacidade e metas por competência.
- A atualização local e os indicadores principais foram verificados por consultas DAX. Consulte a auditoria para os limites da verificação visual.

## Arquivos

- [Arquitetura e escopo](docs/arquitetura.md)
- [Auditoria da base](docs/auditoria-dados.md)
- [Skills e dependências](docs/skills.md)
- [Tema Power BI](gemini-code-1796854752837.json)
- [Governança dos dados](docs/GOVERNANCA_DADOS.md)
- [Changelog da auditoria](CHANGELOG_AUDITORIA.md)

## Fonte local

Mantenha a planilha v2 na pasta do projeto e selecione **Atualizar** no Desktop. Em outra máquina, ajuste o parâmetro Power Query `CaminhoFonte` para o local da planilha. A planilha e o cache do Desktop ficam fora do Git. Os perfis RLS por unidade precisam de atribuições no Power BI Service após a publicação.
