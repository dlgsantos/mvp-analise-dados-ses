# MVP — Análise de Dados e Boas Práticas (PUC-Rio)

Saída líquida em planos VGBL e PGBL: análise exploratória e preparação dos dados do SES/SUSEP para classificação mensal por empresa

Aluno: Danilo Leandro Gomes dos Santos

## Conteúdo

| Caminho | Descrição |
|---|---|
| `MVP_Analise_Dados_SES.ipynb` | Notebook do MVP (relatório, código, resultados e decisões) |
| `dados/` | Quatro CSVs originais da Base de Dados do SES (SUSEP), sem alteração: `Ses_Contrib_Benef.csv`, `Ses_vgbl_resgates.csv`, `ses_pgbl_resgates.csv` e `Ses_cias.csv` |

## Dependências

Python 3 com pandas, NumPy, Matplotlib, seaborn e scikit-learn, todos já disponíveis no Google Colab. As versões usadas aparecem na seção 3 do notebook.

## Como executar

Abra o notebook no Google Colab e execute todas as células em ordem:
[https://colab.research.google.com/github/dlgsantos/mvp-analise-dados-ses/blob/main/MVP_Analise_Dados_SES.ipynb](https://colab.research.google.com/drive/1JTLxDToV9NATc4EHci6efHXgu0bho-1q?usp=sharing)

Os dados são lidos pelo endereço *raw* deste repositório; não é necessário fazer upload de arquivos nem usar credenciais.

## Fonte dos dados

SUSEP — Sistema de Estatísticas da SUSEP (SES), Base de Dados do SES (`BaseCompleta.zip`), versão gerada em 14/12/2026, com dados até 10/2026: https://www2.susep.gov.br/menuestatistica/ses/principal.aspx. Dados públicos, usados para fins acadêmicos com indicação da fonte.
