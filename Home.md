# AVALIAÇÃO DE SOCIEDADES ANÔNIMAS BRASILEIRAS: Uma proposta de _valuation_ com Fluxo de Caixa Descontado e ordenação por <abbr title="Technique for Order of Preference by Similarity to Ideal Solution">TOPSIS</abbr>

Trabalho de Conclusão de Curso apresentado ao Corpo Docente do Departamento de Engenharia de Produção da Escola de Engenharia da Universidade Federal Fluminense, como parte dos requisitos necessários à obtenção do título de Engenheiro de Produção.

- **UNIVERSIDADE FEDERAL FLUMINENSE**
- **ESCOLA DE ENGENHARIA**
- **Autor**: Rodrigo Celso de Lima Porto
- **Orientador**: Prof. Dr. Gilson Brito Alves Lima
- **Coorientador**: Prof. Dr. Ricardo Bordeaux Rego
- Aprovado em 25 de junho de 2024
- Niterói - RJ

## RESUMO

Este trabalho tem como objetivo apresentar um método automatizado para avaliar empresas brasileiras listadas na <abbr title="Brasil, Bolsa e Balcão">B3</abbr> com base na análise de seus balanços patrimoniais, demonstrações de resultados e demonstrações de fluxo de caixa. O processo de avaliação é dividido em duas etapas. Primeiramente, adota-se uma abordagem intrínseca, utilizando o método de Fluxo de Caixa Descontado (FCD) para calcular o valor intrínseco inicial das ações. Em seguida, recorre-se a uma abordagem comparativa, na qual empresas pertencentes ao mesmo setor são ordenadas através do método multicritério <abbr title="Technique for Order of Preference by Similarity to Ideal Solution">TOPSIS</abbr>, utilizando indicadores fundamentalistas como critérios do modelo. O <abbr title="Technique for Order of Preference by Similarity to Ideal Solution">TOPSIS</abbr>, por sua vez, determina um coeficiente de similaridade para cada empresa, que serve como subsídio para o cálculo do prêmio ou desconto em relação ao valor intrínseco original. Esse cálculo resulta no valor intrínseco ajustado, que por sua vez é utilizado para estimar o potencial de valorização ou desvalorização das ações, também conhecido por margem de segurança, a qual será usada para selecionar as ações com as maiores margens em cada setor para compor a carteira a ser performada no ano. Após simular a performance das carteiras selecionadas pelo método proposto, para o período de 2016 a 2023, observou-se que elas rentabilizaram mais do que o índice de mercado brasileiro, o Ibovespa.

**Palavras-chave**: Valuation, Fluxo de Caixa Descontado, <abbr title="Technique for Order of Preference by Similarity to Ideal Solution">TOPSIS</abbr>, <abbr title="Extract, Transform & Load">ETL</abbr>.

## ABSTRACT

This study aims to present an automated method to evaluate Brazilian companies listed on B3 based on the analysis of their balance sheets, income statements and cash flow statements. The evaluation process is divided into two stages. Firstly, an intrinsic approach is adopted, using the Discounted Cash Flow (DCF) method to calculate the initial intrinsic value of the shares. Next, a comparative approach is used, in which companies belonging to the same sector are ordered using the <abbr title="Technique for Order of Preference by Similarity to Ideal Solution">TOPSIS</abbr> multi-criteria method, using fundamental indicators as model criteria. <abbr title="Technique for Order of Preference by Similarity to Ideal Solution">TOPSIS</abbr>, in turn, determines a similarity coefficient for each company, which serves as a subsidy for calculating the premium or discount in relation to the original intrinsic value. This calculation results in the adjusted intrinsic value, which in turn is used to estimate the potential for appreciation or devaluation of shares, also known as margin of safety, which will be used to select shares with the highest margins in each sector to compose the portfolio to be performed in the year. After simulating the performance of the portfolios selected by the proposed method, for the period from 2016 to 2023, it was observed that they generated more profitability than the Brazilian market index, the Ibovespa.

**Keywords**: Valuation, Discounted Cash Flow, <abbr title="Technique for Order of Preference by Similarity to Ideal Solution">TOPSIS</abbr>, <abbr title="Extract, Transform & Load">ETL</abbr>

## LISTA DE ABREVIATURAS E SIGLAS

- <span id="ahp">**AHP**</span>: *Analytic Hierarchy Process* (Processo de Hierarquia Analítica)
- <span id="b3">**B3**</span>: Brasil, Bolsa e Balcão
- <span id="bp">**BP**</span>: Balanço Patrimonial
- <span id="capm">**CAPM**</span>: *Capital Asset Pricing Model* (Modelo de Precificação de Ativos Financeiros)
- <span id="capex">**CAPEX**</span>: *Capital Expenditures* (Investimentos em Capital)
- <span id="cc">**CC**</span>: *Closeness Coeficient* (Coeficiente de Similaridade)
- <span id="cmpc">**CMPC**</span>: Custo Médio Ponderado de Capital
- <span id="cofins">**COFINS**</span>: Contribuição para o Financiamento da Seguridade Social
- <span id="crisp-dm">**CRISP-DM**</span>: *Cross Industry Standard Process for Data Mining* (Processo Padrão Interindústrias para Mineração de Dados)
- <span id="cssl">**CSSL**</span>: Contribuição Social Sobre o Lucro
- <span id="cvm">**CVM**</span>: Comissão de Valores Mobiliários
- <span id="dfc">**DFC**</span>: Demonstrativo de Fluxo de Caixa
- <span id="dl-pl">**DL/PL**</span>: Dívida Líquida sobre Patrimômio Líquido
- <span id="dre">**DRE**</span>: Demonstrativo de Resultado do Exercício
- <span id="dy">**DY**</span>: *Dividend Yield* (Rendimento de Dividendos)
- <span id="ebit">**EBIT**</span>: *Earnings Before Interests and Taxes* (Lucro Antes de Juros e Impostos)
- <span id="ebitda">**EBITDA**</span>: *Earnings Before Interests, Taxes, Depreciation and Amortization* (Lucro Antes de Juros, Impostos, Depreciações e Amortizações)
- <span id="esg">**ESG**</span>: *Environmental, Social & Governance* (Meio Ambiente, Social e Governança Corporativa)
- <span id="etl">**ETL**</span>: *Extract, Transform & Load* (Extração, Transformação e Carregamento)
- <span id="eua">**EUA**</span>: Estados Unidos da América
- <span id="fcd">**FCD**</span>: Fluxo de Caixa Descontado
- <span id="fcf">**FCF**</span>: Fluxo de Caixa dos Financiamentos
- <span id="fcfe">**FCFE**</span>: *Free Cash Flow to Equity* (Fluxo de Caixa Livre para os Acionistas)
- <span id="fcff">**FCFF**</span>: *Free Cash Flow to Firm* (Fluxo de Caixa Livre para a Empresa)
- <span id="fci">**FCI**</span>: Fluxo de Caixa dos Investimentos
- <span id="fco">**FCO**</span>: Fluxo de Caixa Operacional
- <span id="fre">**FRE**</span>: Formulário de Referência
- <span id="hme">**HME**</span>: Hipótese do Mercado Eficiente
- <span id="ibra">**IBrA**</span>: Índice Brasil Amplo
- <span id="icms">**ICMS**</span>: Imposto sobre Circulação de Mercadorias e Serviços
- <span id="ir">**IR**</span>: Imposto de Renda
- <span id="iot">**IoT**</span>: *Internet of Things* (Internet das Coisas)
- <span id="lair">**LAIR**</span>: Lucro Antes do Imposto de Renda
- <span id="ll">**LL**</span>: Lucro Líquido
- <span id="mcdm">**MCDM**</span>: *Multi-Criteria Decision-Making* (Método de Apoio à Decisão Multicritério)
- <span id="mpe">**MPE**</span>: Micro e Pequenas Empresas
- <span id="ms">**MS**</span>: Margem de Segurança
- <span id="nasdaq">**NASDAQ**</span>: *National Association of Securities Dealers Automated Quotations* (Cotações Automatizadas da Associação Nacional de Corretores de Valores Mobiliários)
- <span id="nis">**NIS**</span>: *Negative Ideal Solution* (Solução Ideal Negativa)
- <span id="nopat">**NOPAT**</span>: *Net Operating Profit After Tax* (Lucro Operacional Líquido Após Impostos)
- <span id="nyse">**NYSE**</span>: *New York Stock Exchange* (Bolsa de Valores de Nova York)
- <span id="pg">**PG**</span>: Progressão Geométrica
- <span id="pib">**PIB**</span>: Produto Interno Bruto
- <span id="pis1">**PIS**</span>: Programa de Integração Social
- <span id="pis2">**PIS**</span>: *Positive Ideal Solution* (Solução Ideal Positiva)
- <span id="pl">**PL**</span>: Patrimônio Líquido
- <span id="p-l">**P/L**</span>: Preço por Ação sobre Lucro por Ação
- <span id="p-vp">**P/VP**</span>: Preço por Ação sobre Valor Patrimonial por Ação
- <span id="rl">**RL**</span>: Receita Líquida
- <span id="roa">**ROA**</span>: *Return On Asset* (Retorno Sobre o Ativo)
- <span id="roe">**ROE**</span>: *Return On Equity* (Retorno Sobre o Patrimônio Líquido)
- <span id="selic">**Selic**</span>: Sistema Especial de Liquidação e Custódia
- <span id="topsis">**TOPSIS**</span>: *Technique for Order of Preference by Similarity to Ideal Solution* (Técnica para Ordem de Preferência por Similaridade com a Solução Ideal)
- <span id="wacc">**WACC**</span>: *Weighted Average Cost of Capital* (Custo Médio Ponderado de Capital)

## DEDICATÓRIA

À minha família, que me deu o apoio necessário para tornar este trabalho realidade.

## AGRADECIMENTOS

Agradeço, primeiramente, aos meus pais, que depositaram todos os seus esforços em mim, sem os quais não conseguiria ter chegado tão longe.

Agradeço ao Prof. Gilson Lima pela sua orientação com este trabalho e pelos insights sobre a sua elaboração. Também agradeço ao Prof. Ricardo Bordeaux pela sua orientação, pela sua disponibilidade para tirar minhas dúvidas e pelas recomendações bibliográficas sobre finanças e avaliação de econômica de empresas, os quais foram úteis para o desenvolvimento deste trabalho.

Agradeço também aos vários colegas e ao restante dos professores com quem me encontrei ao longo da minha jornada acadêmica na UFF.

## EPÍGRAFE

> _O sucesso em investimentos decorre não de acertar sempre, mas de errar com menos frequência do que os outros._

_Aswath Damodaran_

## LISTA DE FIGURAS

1. [Figura 1 – Fases do modelo CRISP-DM](3.-METODOLOGIA#figure1)
1. [Figura 2 – Tripé do investidor](3.-METODOLOGIA#figure2)
1. [Figura 3 – Fluxograma ETL da proposta de _valuation_](3.-METODOLOGIA#figure3)

## LISTA DE GRÁFICOS

1. [Gráfico 1 – Rentabilidades reais dos ativos no mercado dos EUA,1802-2012](1.-INTRODUÇÃO#graphic1)
1. [Gráfico 2 – Retornos reais máximos e mínimos das ações, renda fixa e tesouro ao longo dos anos](1.-INTRODUÇÃO#graphic2)
1. [Gráfico 3 – Desvio padrão dos retornos reais médios das ações, dos títulos de longo prazo e das letras em vários horizontes de investimento: dados históricos e hipótese do passeio aleatório, 1802-2012](1.-INTRODUÇÃO#graphic3)
1. [Gráfico 4 – Retornos das Carteiras Selecionadas vs Retornos do Ibovespa](3.-METODOLOGIA#graphic4)
1. [Gráfico 5 – Retornos dos modelos vs Retornos do Ibovespa](4.-ANÁLISE-E-DISCUSSÃO-DOS-RESULTADOS#graphic5)

## LISTA DE TABELAS

1. [Tabela 1 – Modelo de Balanço Patrimonial](2.-REFERENCIAL-TEÓRICO#table1)
1. [Tabela 2 – Modelo de DRE](2.-REFERENCIAL-TEÓRICO#table2)
1. [Tabela 3 – Modelo de DFC](2.-REFERENCIAL-TEÓRICO#table3)
1. [Tabela 4 – Cálculo do FCFE](2.-REFERENCIAL-TEÓRICO#table4)
1. [Tabela 5 – Objetivos e valores do investidor conservador](3.-METODOLOGIA#table5)
1. [Tabela 6 – Conjunto de dados utilizados](3.-METODOLOGIA#table6)
1. [Tabela 7 – Indicadores fundamentalistas utilizadas no <abbr title="Technique for Order of Preference by Similarity to Ideal Solution">TOPSIS</abbr>](3.-METODOLOGIA#table7)
1. [Tabela 8 – Definição por parte da função](3.-METODOLOGIA#table8)
1. [Tabela 9 – Carteiras Selecionadas (2016 - 2023)](3.-METODOLOGIA#table9)
1. [Tabela 10 – Retornos das carteiras dos modelos de backtest](4.-ANÁLISE-E-DISCUSSÃO-DOS-RESULTADOS#table10)