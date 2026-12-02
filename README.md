# Procurement Analytics | Inteligência de Compras

**Inteligência de preços, Spend Analysis e Market Intelligence aplicadas a dados reais de aquisições públicas brasileiras.**

![Power BI](https://img.shields.io/badge/Power_BI-Business_Intelligence-F2C811) ![Python](https://img.shields.io/badge/Python-Data_Validation-3776AB) ![DAX](https://img.shields.io/badge/DAX-Analytics-1E3A5F) ![Power Query](https://img.shields.io/badge/Power_Query-Data_Transformation-217346)

[Case executivo (PDF)](docs/case_executivo.pdf) · [Dashboard Power BI (.pbix)](power-bi/procurement_analytics.pbix) · [Relatório técnico (PDF)](docs/relatorio_tecnico.pdf) · [Notebook Python](notebook/validacao_indicadores.ipynb)

## 1. Sobre o projeto

Como transformar registros de compras em informações capazes de fundamentar negociações, avaliações de preços e estratégias de aquisição?

Este projeto independente demonstra uma abordagem de **Procurement Analytics** aplicada às aquisições públicas de papel A4 de 90 g/m² (CATMAT 204658), utilizando dados do Compras.gov.br e indicadores econômicos do IBGE.

O trabalho integra qualidade de dados, análise estatística, inteligência de gastos, inteligência de mercado e Business Intelligence, com foco na aplicação dessas competências em Compras Corporativas e Strategic Sourcing.

## 2. O projeto em números

| Indicador | Resultado |
| :--- | ---: |
| Registros elegíveis para comparação | **257** |
| Valor financeiro estimado | **R$ 25,67 milhões** |
| Volume analisado | **1.287.683 pacotes** |
| Fornecedores distintos por nome | **163** |
| Preço mediano por pacote | **R$ 24,84** |
| Registros acima do limite superior de Tukey | **18** |
| Indicadores reproduzidos em Python | **35/35** |
| Testes de consistência matemática no estudo | **771/771** |

Período das aquisições comparáveis: 2022–2026 (2026 parcial). Data de referência do estudo: 17/11/2026.

## 3. Principais descobertas e aplicações em Compras

### Qualidade de dados: comparabilidade antes do benchmarking

Menos da metade dos registros inicialmente considerados atendeu aos critérios de elegibilidade. A padronização das unidades de fornecimento e a avaliação das especificações foram fundamentais para construir referências de preços comparáveis.

**Aplicação:** melhorar a qualidade das bases de Compras e evitar comparações entre materiais ou unidades de fornecimento incompatíveis.

### Preços e volumes: o contexto muda a interpretação

Na análise agregada, a mediana da Dispensa foi aproximadamente 20% superior à do Pregão. Entretanto, ao segmentar as compras por quantidade, essa relação se inverteu nas três faixas analisadas.

| Faixa de quantidade | Pregão | Dispensa |
| :--- | ---: | ---: |
| Geral (sem segmentação) | R$ 23,00 | R$ 27,58 |
| Até 200 pacotes | R$ 30,95 | R$ 29,44 |
| 201 a 1.000 pacotes | R$ 26,25 | R$ 24,00 |
| Acima de 1.000 pacotes | R$ 20,90 | R$ 20,59 |

**Aplicação:** contextualizar benchmarks e propostas comerciais considerando volumes e condições de aquisição, sem atribuir causalidade à modalidade de contratação.

### Spend Analysis: priorização de fornecedores

A análise de Pareto mostrou que **13 dos 163 fornecedores (aproximadamente 8%) concentraram 80,05% do valor financeiro estimado**. O maior fornecedor representou 42,57% do total, associado a uma única aquisição de grande volume.

**Aplicação:** direcionar esforços de Strategic Sourcing e gestão de fornecedores, distinguindo concentração financeira de recorrência e dependência comercial.

### Monitoramento de preços: análise por exceção

O método de Tukey identificou 18 registros acima do limite superior de R$ 49,00 por pacote, aproximadamente 7% da base comparável.

**Aplicação:** priorizar investigações comerciais considerando especificações, volumes e condições de fornecimento. Um preço estatisticamente atípico não comprova sobrepreço ou irregularidade.

### Market Intelligence: referências externas para negociações

Entre 2022 e 2025, a mediana dos preços de aquisição cresceu 15,13%, enquanto a média anual do Índice de Preços ao Produtor (IPP) do segmento de fabricação de celulose, papel e produtos de papel apresentou redução de 0,98%.

**Aplicação:** complementar a avaliação de reajustes e a preparação de negociações com indicadores econômicos externos. A diferença entre as trajetórias não representa savings nem uma estimativa de sobrepreço.

## 4. Dashboard Power BI

O dashboard foi desenvolvido para permitir que profissionais de Compras explorem os indicadores por meio de filtros de período, modalidade e localização.

### Página 1 — Inteligência de preços

![Dashboard de análise de preços](images/dashboard_01.png)

### Página 2 — Spend Analysis e fornecedores

<details>
<summary>Visualizar dashboard de fornecedores</summary>

![Dashboard de fornecedores](images/dashboard_02.png)

</details>

### Página 3 — Investigação de preços atípicos

<details>
<summary>Visualizar dashboard de preços acima do limite de Tukey</summary>

![Dashboard de preços atípicos](images/dashboard_03.png)

</details>

[Baixar o modelo interativo Power BI](power-bi/procurement_analytics.pbix) — requer Power BI Desktop. As imagens acima são visualizações estáticas.

## 5. Metodologia e competências técnicas

| Etapa | Competências e ferramentas |
| :--- | :--- |
| Extração | APIs REST do Compras.gov.br e dados do IBGE |
| Qualidade e tratamento | Power Query, linguagem M, padronização e critérios de elegibilidade |
| Análise estatística | Mediana, quartis, dispersão, segmentação e método de Tukey |
| Inteligência de Compras | Benchmarking, Spend Analysis, Pareto e Market Intelligence |
| Modelagem e visualização | Power BI, DAX, HTML e CSS |
| Validação independente | Python, pandas, NumPy, Matplotlib e Seaborn |

O fluxo analítico parte da extração e do tratamento dos dados, passa pela construção e interpretação dos indicadores e termina com a visualização e a validação dos cálculos selecionados.

## 6. Validação independente em Python

Os cálculos selecionados foram reproduzidos em Python a partir da base comparável previamente tratada no Power BI.

- 35 de 35 indicadores apresentaram correspondência com os valores de referência.
- 771 de 771 testes de consistência matemática foram aprovados durante o estudo.
- A reprodução dos 35 indicadores foi confirmada novamente após a publicação da base no GitHub.

A validação também contribuiu para identificar uma inconsistência no cálculo DAX dos quartis: uma observação adicional com preço em branco retornada por `ALLSELECTED` alterava o limite de Tukey. A medida foi corrigida para desconsiderar preços em branco, restabelecendo a correspondência com o Python e preservando a metodologia estatística.

A validação não constitui auditoria integral da extração, do tratamento ou dos registros originais.

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/juliocesarsilva-valim/procurement-analytics/blob/main/notebook/validacao_indicadores.ipynb)

[Consultar notebook e resultados no GitHub](notebook/validacao_indicadores.ipynb)

## 7. Documentação e arquivos

| Material | Finalidade |
| :--- | :--- |
| [Case executivo](docs/case_executivo.pdf) | Síntese do projeto e principais descobertas para o público de negócios. |
| [Relatório técnico](docs/relatorio_tecnico.pdf) | Documentação detalhada das metodologias, resultados e limitações. |
| [Base completa](data/base_completa.csv) | Registros disponíveis, incluindo campos derivados do tratamento. |
| [Base comparável](data/base_comparavel.csv) | Registros elegíveis utilizados nas análises. |
| [Modelo Power BI](power-bi/procurement_analytics.pbix) | Modelo analítico, medidas DAX e dashboard interativo. |
| [Notebook Python](notebook/validacao_indicadores.ipynb) | Reprodução dos indicadores e testes de consistência. |

**Fontes públicas:** [Compras.gov.br — Dados Abertos](https://dadosabertos.compras.gov.br/) · [PNCP](https://pncp.gov.br/) · [IBGE/SIDRA — Tabela 6903](https://sidra.ibge.gov.br/tabela/6903).

## 8. Limitações e transparência

- O estudo possui caráter descritivo e não representa necessariamente todo o mercado brasileiro de papel.
- Os valores financeiros são estimativas calculadas a partir de quantidade e preço unitário, não pagamentos comprovados.
- As condições comerciais podem variar entre aquisições. Não foram comprovadas relações causais, irregularidades ou savings efetivamente realizados.
- A base completa publicada contém 566 registros, enquanto a documentação considera 565. A origem da diferença não foi investigada. A base comparável permanece com 257 registros e os principais indicadores conferidos coincidem com a documentação.
- Endereços de e-mail foram suprimidos dos CSVs publicados, sem alteração dos valores analíticos.

---

**Autor: Julio Silva** — Compras Corporativas | Procurement Analytics | Dados e Automação

[LinkedIn](https://www.linkedin.com/in/julio-silva-ab55a7145/)

O valor de Procurement Analytics não está limitado à redução de custos: está também na capacidade de reduzir incertezas, compreender condições comerciais e fundamentar decisões de Compras em evidências.
