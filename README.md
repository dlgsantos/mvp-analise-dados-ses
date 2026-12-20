# MVP — Análise de Dados e Boas Práticas (PUC-Rio)

**Saída líquida em planos VGBL e PGBL: análise exploratória e preparação dos dados do SES/SUSEP para classificação mensal por empresa**

Aluno: Danilo Leandro Gomes dos Santos

O objetivo deste MVP é entender como a saída líquida (resgates superiores às contribuições no mês) se comporta nas empresas de previdência, comparando VGBL e PGBL. A análise também prepara a base para uma futura classificação da saída líquida no mês seguinte. Nenhum modelo é treinado nesta etapa.

## Conteúdo

| Caminho | Descrição |
|---|---|
| `MVP_Analise_Dados_SES.ipynb` | Notebook com a análise exploratória, os códigos, os resultados e as decisões de preparação dos dados. |
| `dados/` | Cópia dos quatro CSVs originais da SUSEP: `Ses_Contrib_Benef.csv`, `Ses_vgbl_resgates.csv`, `ses_pgbl_resgates.csv` e `Ses_cias.csv`. |

## Como executar

Abra o [notebook no Google Colab](https://colab.research.google.com/github/dlgsantos/mvp-analise-dados-ses/blob/main/MVP_Analise_Dados_SES.ipynb) e execute as células em ordem. O notebook usa Python 3, pandas, NumPy, Matplotlib, seaborn e scikit-learn. As versões utilizadas estão registradas na seção 3.

Os dados são carregados diretamente deste repositório e sua integridade é verificada antes da leitura. Não é necessário fazer upload dos CSVs ou utilizar credenciais.

## Fonte dos dados

[Sistema de Estatísticas da SUSEP (SES)](https://www2.susep.gov.br/menuestatistica/ses/principal.aspx), Base de Dados do SES (`BaseCompleta.zip`), versão de 14/12/2026, com dados até outubro de 2026.

A análise considera o período de janeiro de 2014 a outubro de 2026. Os arquivos foram preservados no repositório para que o trabalho possa ser reproduzido mesmo após as atualizações da base pela SUSEP. Os dados são públicos e foram utilizados para fins acadêmicos.
