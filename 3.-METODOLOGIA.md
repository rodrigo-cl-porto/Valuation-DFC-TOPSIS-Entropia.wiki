A metodologia adotada para este trabalho envolve as etapas do processo do CRISP-DM (CHAPMAN _et al._, 2000), um dos comumente empregados em projetos de Ciência de Dados por considerar um projeto de _Data Mining_ com um ciclo de vida flexível, havendo possibilidades de idas e voltas entre as fases para constante revisão e aprimoramento dos objetivos, do escopo, dos procedimentos e do modelo adotado antes da sua implementação. Além disso, como indicado pela Figura 1, considera-se que o projeto não se finaliza completamente após a sua implementação, podendo sempre haver projetos subsequentes, mais aperfeiçoados e mais direcionada a atender os objetivos do negócio por se basear nas lições aprendidas dos ciclos antecessores.

|<span id="figure1">Figura 1</span> – Fases do modelo CRISP-DM|
|:---:|
|![Figura 1](https://cdn.jsdelivr.net/gh/rodrigo-cl-porto/Valuation-DFC-TOPSIS-Entropia/docs/assets/figure1.png)|
|Fonte: CHAPMAN, 2000|

Como apresentado pela [Figura 1](#figure1), o CRISP-DM é constituído por seis fases, os quais serão explicadas a seguir, junto com os detalhamentos deste trabalho.

# COMPREENSÃO DO NEGÓCIO

Como descrito por Chapman _et al_. (2000), a etapa inicial concentra-se na definição dos objetivos e requisitos do projeto a partir de uma perspectiva de negócios a fim de definir o processo de mineração de dados e as técnicas de modelagem necessárias para o cumprimento desses objetivos.

Como uma adaptação desta fase inicial do CRISP-DM ao escopo do presente estudo, a “perspectiva de negócio” a ser considerada seria a análise de investimento em ações no Brasil. No nicho dos investimentos, sabe-se que a decisão de investir em um ativo é fundamentada em três pilares: segurança, rentabilidade e liquidez (ANBIMA, 2023).

Rentabilidade está relacionado ao retorno auferido pelo ativo.

Segurança, ao encontro da expectativa esperada de retorno. Quanto menor for a volatilidade de um ativo, menos arriscado ele é.

A liquidez, por sua vez, se refere à facilidade com que um ativo pode ser transformar em dinheiro, sem resultar em prejuízo na sua liquidação.

Apesar da rentabilidade de um ativo ser considerado por muitos o aspecto mais importante, a negligência aos outros dois poderá acarretar em frustrações e prejuízos aos investidores, ainda mais quando a avaliação do tripé de um ativo não corresponde bem ao perfil do investidor ou à necessidade de alocação da quantia investida. Geralmente é com base nesse tripé que os investidores tomam suas decisões, para atender a suas expectativas e objetivos, dentro da sua tolerância ao risco (ANBIMA, 2023).

Uma qualidade notável do clássico tripé é o fato de sempre haver um _trade-off_ quando há uma preferência para um ou dois dos objetivos. Isto é, nunca será possível encontrar um investimento que seja, ao mesmo tempo, altamente rentável, livre de risco e cujo valor (principal mais os juros) possa ser resgatado a qualquer instante por qualquer quantia sem realizar prejuízo. Uma forma bem didática de ilustrar esse custo de compensação é representar o tripé por meio de um triângulo (Figura 2): quanto mais nos aproximarmos de um dos seus vértices, mais nos afastamos dos outros dois.

|<span id="figure2">Figura 2</span> – Tripé do investidor|
|:---:|
|![Figura 2](https://cdn.jsdelivr.net/gh/rodrigo-cl-porto/Valuation-DFC-TOPSIS-Entropia/docs/assets/figure2.png)|
|Fonte: Elaboração própria|

Porém, nada impede de um investidor inserir outros objetivos para a escolha de ações, tais como a eficiência financeira e operacional dos negócios, a sua sustentabilidade, a preocupação da empresa com questões ambientais e sociais, ter boa governança corporativa e bom relacionamento com os _stakeholders_ etc.

Como objetivos para a escolha de uma ação, foi adotado uma postura conservadora, assumindo que o tomador de decisão seja um investidor mais preocupado em não correr tanto risco no mercado do que em auferir grandes retornos em períodos de curto e médio prazo, porque visa aproveitar grandes movimentações no longo e no longuíssimo prazo.

A partir desta premissa, foi elaborado a [Tabela 5](#table5), que reúne os valores e objetivos pretendidos pela avaliação das ações disponíveis no mercado.

<table id="table5">
    <caption style="text-align:center;"><strong>Tabela 5 – Objetivos e valores do investidor conservador</strong></caption>
    <thead>
        <tr>
            <th style="text-align:center">OBJETIVOS</th>
            <th style="text-align:center">VALORES</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td style="text-align:center">Liquidez</td>
            <td>
                <ul>
                    <li>Ter o poder de comprar e vender as ações sem precisar se preocupar em ter que comprá-las caras demais ou vendê-las baratas demais só para conseguir comprar ou vender.</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td style="text-align:center">Rentabilidade</td>
            <td>
                <ul>
                    <li>Adquirir ações de boas empresas que estejam subprecificadas e vendê-las quando estiverem sobreprecificadas;</li>
                    <li>Comprar ações de empresas que tenham alta eficiência financeira, alto <em>payout</em> e que seja boa pagadora de dividendos;</li>
                    <li>Buscar por empresas que apresentaram lucros líquidos crescentes nos últimos anos.</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td style="text-align:center">Segurança</td>
            <td>
                <ul>
                    <li>Investir em empresas sólidas e que possuam bons fundamentos para não haver preocupações constantes, surpresas desagradáveis e futuros arrependimentos;</li>
                    <li>Preferir aproveitar grandes movimentações no longo prazo a correr o risco de perdas significativas do patrimônio no curto prazo</li>
                    <li>Não concentrar demais a carteira a ponto de não diluir o risco específico suficientemente bem, porém tampouco diversificá-lo demais para não elevar o custo de oportunidade e pulverizar o seu potencial de rentabilidade</li>
                    <li>Uma vez ciente de que os investimentos em ações foram boas, aceita-se perdas momentâneas no curto e no médio prazo.</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td style="text-align:center">Endividamento</td>
            <td>
                <ul>
                    <li>Investir em empresas que possuam uma dívida saudável e controlada;</li>
                    <li>Investir em empresas que tenham caixa e disponibilidades suficientes para cobrir seu passivo circulante;</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td style="text-align:center">Sustentabilidade</td>
            <td>
                <ul>
                    <li>Preferir empresas com fundamentos sólidos e boa saúde financeira do que empresas rentáveis, porém altamente alavancadas;</li>
                </ul>
            </td>
        </tr>
    </tbody>
    <tfoot>
        <tr>
            <td style="text-align:center" colspan="2">Fonte: Elaboração própria</td>
        </tr>
    </tfoot>
</table>

# COMPREENSÃO DOS DADOS

Após a análise do contexto de negócio, procura-se identificar os conjuntos de dados necessários para atender aos objetivos estabelecidos, determinar em quais fontes esses dados estão disponíveis para a sua coleta inicial (CHAPMAN _et al_., 2000).

A [Tabela 6](#table6) resume as principais informações consideradas necessárias para o processo de _valuation_ proposto neste trabalho e as fontes das quais elas foram obtidas. Como optou-se por formular um modelo de FCD com fluxos de caixas reais, era necessário obter as taxas de inflação – tendo arbitrado o IPCA como o indicador dessa variável macroeconômica – para serem descontadas das taxas nominais. Por conta disso, não foram consideradas a aplicação das tributações na avaliação das rentabilidades das carteiras selecionadas ou sobre a Selic, uma vez que a base de cálculo do IR é a rentabilidade nominal, e não a real.

<table id="table6">
    <caption style="text-align:center;"><strong>Tabela 6 – Conjunto de dados utilizados</strong></caption>
    <thead>
        <tr>
            <th style="text-align:center">Dado</th>
            <th style="text-align:center">Fonte</th>
            <th style="text-align:center">Descrição</th>
            <th style="text-align:center">Período</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>IPCA – Mensal SGS</td>
            <td>Percentuais mensais da inflação.</td>
            <td>Últimos 30 anos a partir do ano de referência (intervalo de tempo arbitrado pelo autor).</td>
            <td>Liquidez</td>
        </tr>
        <tr>
            <td>IPCA – Anual</td>
            <td>ISGS</td>
            <td>Percentuais anuais da inflação (calculados a partir das variações mensais do IPCA)</td>
            <td>Últimos 30 anos a partir do ano de referência (intervalo de tempo arbitrado pelo autor).</td>
        </tr>
        <tr>
            <td>Ibovespa</td>
            <td>Ipeadata</td>
            <td>Retornos mensais reais da carteira teórica do Ibovespa (calculados descontando as variações mensais do IPCA).</td>
            <td>Últimos 30 anos a partir do ano de referência (intervalo de tempo arbitrado pelo autor).</td>
        </tr>
        <tr>
            <td>PIB</td>
            <td>Ipeadata</td>
            <td>Retornos anuais reais do PIB brasileiro (obtidos diretamente da fonte)</td>
            <td>Últimos 100 anos a partir do ano de referência (intervalo de tempo arbitrado pelo autor).</td>
        </tr>
        <tr>
            <td>Taxa Selic</td>
            <td>SGS</td>
            <td>Taxas mensais reais da Selic no ano de referência. (Calculados retirando as inflações mensais da Taxa Selic nominal).</td>
            <td>Os 12 meses do ano de referência (intervalo de tempo arbitrado pelo autor).</td>
        </tr>
        <tr>
            <td>Balanços Patrimoniais (BPs)</td>
            <td>Sistemas CVM</td>
            <td>Obtidos das Demonstrações Financeiras Padronizadas (DFP) do Portal de Dados Abertos da CVM.</td>
            <td>Últimos 5 anos a partir do ano de referência (intervalo de tempo arbitrado pelo autor).</td>
        </tr>
        <tr>
            <td>Demonstrações de Fluxo de Caixa (DFCs)</td>
            <td>Sistemas CVM</td>
            <td>Obtidos das DFPs do Portal de Dados Abertos da CVM.</td>
            <td>Últimos 5 anos a partir do ano de referência (intervalo de tempo arbitrado pelo autor).</td>
        </tr>
        <tr>
            <td>Demonstrações de Resultado de Exercício (DRE)</td>
            <td>Sistemas CVM</td>
            <td>Obtidos das DFPs do Portal de Dados Abertos da CVM.</td>
            <td>Últimos 5 anos a partir do ano de referência (intervalo de tempo arbitrado pelo autor).</td>
        </tr>
        <tr>
            <td>Cotações e retornos históricos das ações</td>
            <td>Yahoo! Finance</td>
            <td>Retornos percentuais mensais das ações baseados nas variações das cotações entre o último dia de um mês e o do seu anterior.</td>
            <td>Últimos 5 anos a partir do ano de referência (intervalo de tempo arbitrado pelo autor).</td>
        </tr>
        <tr>
            <td>Lista das empresas cadastradas na CVM</td>
            <td>Sistemas CVM</td>
            <td>Obtida dos Formulários de Referência (FRE) do Portal de Dados Abertos da CVM.</td>
            <td>Últimos 5 anos a partir do ano de referência (intervalo de tempo arbitrado pelo autor).</td>
        </tr>
        <tr>
            <td>Capital social as empresas</td>
            <td>Sistemas CVM</td>
            <td>Obtida dos FREs do Portal de Dados Abertos da CVM.</td>
            <td>Últimos 5 anos a partir do ano de referência (intervalo de tempo arbitrado pelo autor).</td>
        </tr>
        <tr>
            <td>Lista das instituições financeiras</td>
            <td>IFData</td>
            <td>Informações sobre as instituições financeiras independentes e conglomerados prudenciais que compõem os relatórios disponíveis no IFData.</td>
            <td>Dados de dezembro do ano de referência.</td>
        </tr>
        <tr>
            <td>Indicadores de endividamento das instituições financeiras</td>
            <td>IFData</td>
            <td>Índice de Basileia e de Imobilização das instituições financeiras independentes e conglomerados prudenciais.</td>
            <td>Dados de dezembro do de referência.</td>
        </tr>
        <tr>
            <td>Indicadores fundamentalistas</td>
            <td>Demonstrativos contábeis das empresas (BPs, DREs e DFCs)</td>
            <td>Calculados a partir dos demonstrativos contábeis das empresas negociadas na <abbr title="Brasil, Bolsa e Balcão">B3</abbr>.</td>
            <td>Dados de dezembro do de referência.</td>
        </tr>
    </tbody>
    <tfoot>
        <tr>
            <td style="text-align:center" colspan="4">Fonte: Elaboração própria</td>
        </tr>
    </tfoot>
</table>

Com os dados adquiridos, busca-se uma compreensão aprofundada para extrair os primeiros _insights_ e formular hipóteses sobre os potenciais informações e conhecimentos a serem extraídos do conjunto de dados. Além disso, realiza-se uma avaliação criteriosa, identificando possíveis problemas de qualidade dos dados, como dados faltantes, _outliers_, escalas inadequadas e medidas inconsistentes, corrigindo-os na fase subsequente do projeto.

Dentre as principais inconsistências percebidas ao extrair as informações descritas na [Tabela 6](#table6) estava a ausência de ajuste dos preços de fechamento das cotações hisóricas das ações. Inicialmente, as cotações estavam sendo extraídas dos dados da <abbr title="Brasil, Bolsa e Balcão">B3</abbr> a fim de calcular os retornos mensais históricos das ações, os quais serão necessários para calcular os seus $\beta_i$ e, por conseguinte, o custo de capital próprio $r_E$. No entanto, ao calculá-los, percebeu-se que as cotações de fechamento das ações não estavam devidamente ajustadas segundo fatos societários que acarretam na mudança do preço teórico da ação, tais como desdobramentos, agrupamentos, subscrições, bonificações e distribuição de dividendos, o que resultava em distorções nos seus retornos.

Por exemplo, uma ação que estava sendo negociado por R$ 100,00 e sofresse um desdobramento 1:2 (1 ação se divide em 2) deve ter os seu preço de fechamento teórico ajustado para R$ 50,00. Portanto, caso no dia logo após esse desdobramento o seu preço feche por R$ 52,00, a variação daquele dia deve ser de $\frac{52}{50}-1=4\text{\%}$. No entanto, como os fechamentos da <abbr title="Brasil, Bolsa e Balcão">B3</abbr> não estavam ajustados, a mesma ação teria o retorno daquele dia calculado como $\frac{52}{100}-1 = -48\text{\%}$, o que é incorreto. Por conta disso, viu-se que as séries históricas fornecidas pela <abbr title="Brasil, Bolsa e Balcão">B3</abbr> não seriam adequadas e necessitou-se de uma outra fonte de dados que fornecesse os preços de fechamento ajustados para o cálculo adequado dos retornos, sendo a melhor opção encontrada o Yahoo! Finance. Apenas por questão de conveniência, apenas os tickers cujas cotações históricas foram encontradas no Yahoo! Finance para mais da metade do período histórico considerado comporam a amostra para a proposta do modelo de _valuation_.

Uma outra inconsistência percebida foi a existência de incorreções nos valores dos capitais sociais das empresas nos FREs disponibilizados pela CVM, cujos valores não correspondiam ao seu valor de mercado negociado no último dia do ano. Também foi visto que a quantidade de ações para alguns tickers se diferia da quantidade de papéis que de fato compunham o seu capital social em alguns anos, mesmo não havendo fatos sociais que justificassem essa divergência (agrupamentos, desdobramentos, bonificações, subscrições etc.). Houve até mesmo registros em que constavam uma quantidade nula de papéis, tanto para ações ordinárias quanto para as preferenciais, mesmo quando constava um capital social não nulo. Apesar da ocorrência de inconsisências na quantidade de papéis ter sido rara, foi arbitrado que os valores de capitais sociais a serem consideradas seria o seu próprio valor de mercado, resultado do produto entre o preço de fechamento ajustado do último dia do ano e o número de ações. No caso de a quantidade de ações estiver zerada mesmo quando o capital social não fosse nulo, então utilizava-se o próprio capital social constado na FRE, uma vez que não seria possível calcular o seu valor de mercado.

Uma terceira relevante inconsistência deparada ao longo da criação do processo de extração dos dados foi a diferença na estruturação das contas patrimoniais nos BPs da CVM, entre os bancos e o restante das empresas. Enquanto os BPs das empresas geralmente separam os ativos e os passivos em circulantes e não circulantes, os BPs dos bancos não possuem essa separação, o que dificultou a distinção entre as contas de curto e longo prazo e impossibilitou o cálculo de um dos indicadores fundamentalistas necessários para a etapa do TOPSIS, o Índice de Liquidez Corrente (ILC), que teve de ser substituída pelo Índice de Liquidez Geral (ILG) para a análise reservada do setor bancário. Por causa dessa e de outras peculiaridades a serem tratadas para a análise de bancos, arbitrou-se por separar os bancos do restante do setor financeiro (holdings, seguradoras, corretoras, intermediadoras imobiliárias etc.), tratando o setor bancário como um setor a parte por si só.

# PREPARAÇÃO DOS DADOS

A fase de preparação de dados abrange todas as atividades para construir o conjunto final de dados que será alimentado pela(s) técnica(s) de modelagens adotadas para o projeto (CHAPMAN _et al_., 2000).

É nessa fase em que os processos de <abbr title="Extract, Transform & Load">ETL</abbr> mais se destacam, os quais envolvem justamente a extração dos dados brutos a partir das fontes escolhidas na fase anterior, seguidas pelos seu tratamento para a confecção e consolidação dos dados finais, os quais serão armazenados e carregados para dentro dos modelos.

As atividades de tratamento e pré-processamento dos dados envolve a seleção de tabelas, registros e atributos relevantes para o projeto; formatação e reajuste dos dados; exclusão de informações desnecessárias; normalização para escalas adequadas; tratamento de _outliers_, nulos, dados faltantes etc.; tipificação dos dados (definir se um dado é do tipo texto, número, monetário, data, lógico, binário etc.); obtenção de novas informações a partir de ferramentas estatísticas ou da combinação dos dados originais, como cálculo entre colunas, adição de uma coluna a partir de dados existentes, junção ou concatenação de duas ou mais tabelas etc.

O processo <abbr title="Extract, Transform & Load">ETL</abbr> escolhido para esta fase se baseou nas seguintes regras de tratamento:

- Dados categóricos faltantes foram preenchidos pela moda;
- Dados quantitativos faltantes foram preenchidos pela mediana e pela média na presença ou na ausência de _outliers_ nos atributos, respectivamente.
- Empresas que apresentarem valor de mercado intrínseco não positivo foram desconsideradas para as avaliações intríseca e comparativa.
- Para empresas que eram negociadas no mercado em mais de um tipo de ação (ordinária e preferencial), foi selecionada apenas a ação com o maior volume de negociações para a sua análise.
- Conversão das taxas nominais para reais por meio do desconto do IPCA anual ou mensal, dependendo da periodicidade da taxa.
- A normalização dos dados não foi necessária nesta fase, uma vez que o TOPSIS já realiza essa tarefa como uma das etapas do seu modelo.
- Para a realização do TOPSIS, alguns indicadores tiveram que ser modificados segundo a sua função de desejabilidade $U(C)$ para que fossem adequadamente aplicados ao método multicritério (por exemplo, multiplicar o critério por um fator de -1 caso o seu aumento representasse um valor indesejável ao tomador de decisão), como estão melhor explicados na [Tabela 7](#table7).

<table id="table7">
    <caption style="text-align:center;"><strong>Tabela 7 – Indicadores fundamentalistas utilizadas no TOPSIS</strong></caption>
    <thead>
        <tr>
            <th style="text-align:center">Critério</th>
            <th style="text-align:center">Descrição</th>
            <th style="text-align:center"><em>U(C)</em></th>
            <th style="text-align:center">Justificativa</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td style="text-align:center">Volume de negociação</td>
            <td>Total do volume de negociação referente a uma ação no mês atual</td>
            <td style="text-align:center">O próprio indicador</td>
            <td>Quanto maior o volume de negocioções de um papel, mais líquidez ele possui, diminuindo o risco de o investidor ter que vender mais barato apenas para se livrar do papel ou de ter que comprar mais caro apenas para conseguir assumir posição.</td>
        </tr>
        <tr>
            <td style="text-align:center">Dividend Yield (DY)</td>
            <td>Somatório dos dividendos por ação distribuídos nos últimos 12 meses dividido pelo preço da ação, ou total de dividendos distribuídos dividido pelo valor de mercado da empresa.</td>
            <td style="text-align:center">O próprio indicador.</td>
            <td>Não houve necessidade de modificação, já que quanto maior o DY, melhor é o indicativo de uma boa empresa pagadora de dividendos.</td>
        </tr>
        <tr>
            <td style="text-align:center">P/L</td>
            <td>Razão entre valor de mercado da empresa e o total de lucros auferidos nos últimos 12 meses.</td>
            <td style="text-align:center">L/P.</td>
            <td>P/L é desejável quanto menor ele for, desde que positivo. Caso contrário, ele passa a ser indesejável. Para tornar a sua função de desejabilidade monótona, arbitrou-se usar o seu inverso, isto é, o L/P, que é melhor quando maior for e vice-versa.</td>
        </tr>
        <tr>
            <td style="text-align:center">P/VP</td>
            <td>Razão entre o valor de mercado da empresa e o seu patrimônio líquido</td>
            <td style="text-align:center">VP/P</td>
            <td>Justificativa análoga a do P/L.</td>
        </tr>
        <tr>
            <td style="text-align:center">DL/PL</td>
            <td>Razão entre a dívida líquida e o patrimônio líquido.</td>
            <td style="text-align:center">-DL/PL</td>
            <td>Quanto menor o DL/PL menor é a alavancagem da empresa e, portanto, menor é a percepção de risco dos acionistas.</td>
        </tr>
        <tr>
            <td style="text-align:center">DL/EBIT</td>
            <td>Razão entre a dívida líquida e o EBIT.</td>
            <td style="text-align:center">-DL/EBIT</td>
            <td>Como o DL/EBIT pode ser interpretado como sendo a quantidade de anos que uma empresa levará para quitar toda a sua dívida líquida a partir do seu resultado operacional. Portanto, quanto menor o seu valor, melhor.</td>
        </tr>
        <tr>
            <td style="text-align:center">Índice de Basileia</td>
            <td>Razão entre o Patrimônio de Referência da instituição financeira e o Ativos Ponderados pelo Risco.</td>
            <td style="text-align:center">O próprio indicador</td>
            <td>Esse indicador mede o nível de solvência de um banco e representa a relação entre o capital próprio e as captações. Quanto maior esse índice, menor é a alvancagem do banco.</td>
        </tr>
        <tr>
            <td style="text-align:center">Índice de Imobilização</td>
            <td>Percentual dos ativos do banco que se encontram imobilizados.</td>
            <td style="text-align:center">-(Índice de Imobilização)</td>
            <td>Quanto menor esse índice, menor é a quantidade de ativos imobilizados no banco e, portanto, maior é a sua liquidez para honrar seus compromissos.</td>
        </tr>
        <tr>
            <td style="text-align:center">Índice de Liquidez Corrente (ILC)</td>
            <td>Razão entre ativo circulantes e passivo circulante.</td>
            <td style="text-align:center">O próprio indicador</td>
            <td>Quanto maior esse indicador, melhor é a liquidez que uma empresa tem para honrar suas obrigações de curto prazo.</td>
        </tr>
        <tr>
            <td style="text-align:center">Índice de Liquidez Geral (ILG)</td>
            <td>Razão entre o total de ativos e o total capital de terceiros</td>
            <td style="text-align:center">O próprio indicador</td>
            <td>Quanto maior esse indicador, maior é a capacidade de a empresa pagar todo o seu capital de terceiros com seus ativos liquidáveis.</td>
        </tr>
        <tr>
            <td style="text-align:center">Margem Líquida</td>
            <td>Razão entre o lucro líquido (LL) e a receita líquida (RL).</td>
            <td style="text-align:center">O próprio indicador</td>
            <td>Quanto maior a margem líquida, maior é a eficiência operacional da empresa.</td>
        </tr>
        <tr>
            <td style="text-align:center">Retorno sobre o Capital Próprio (ROE)</td>
            <td>Razão entre o lucro líquido dos últimos 12 meses e o patrimômio líquido da empresa</td>
            <td style="text-align:center">O próprio indicador</td>
            <td>Quanto maior o ROE, maior é a eficiência da empresa na aplicação de seus próprios recursos.</td>
        </tr>
        <tr>
            <td style="text-align:center">Média da variação dos lucros</td>
            <td>Média da variação dos lucros líquidos da empresa nos útlimos 5 anos a partir do ano de referência.</td>
            <td style="text-align:center">O próprio indicador</td>
            <td>Quanto maior a média, maior foi o crescimentos dos lucros da empresa, o que indica um maior potencial de retorno dos lucros futuros.</td>
        </tr>
    </tbody>
    <tfoot>
        <tr>
            <td style="text-align:center" colspan="4">Fonte: Elaboração própria</td>
        </tr>
    </tfoot>
</table>

Ainda quanto aos indicadores, vale salientar que para alguns deles a função $U(C)$ teve que ser redefinida por partes ([Tabela 8](#table8)) a fim de evitar a ocorrência de valores espúrios, como, por exemplo, a margem líquida de uma empresa apresentar valor positivo por conta da divisão entre lucro e receita negativos, o que daria uma falsa impressão de que a empresa teria uma boa eficiência operacional.

Para contornar esse problema, arbitrou-se que a função $U(C)$ de um indicador espúrio sempre seria um número negativo, cujo valor seria o resultado da multiplicação do módulo do indicador por um impacto $I_j \lt -1$. A motivação disso é dada pela necessidade de evitar a possibilidade de que empresas diferentes acabem por receber um valor parecido para o mesmo indicador.

Para exemplificar, consideremos 3 empresas, A, B e C, em que a empresa A possui R$ 10 milhões de patrimônio, porém com um lucro líquido de -R$ 1 milhão nos últimos 12 meses (isto é, um prejuízo de R$ 1 milhão); a empresa B possui um lucro líquido de R$ 1 milhão, porém com um PL de -R$ 10 milhões; enquanto a empresa C possui os mesmos valores, porém ambos negativos. Caso o ROE fosse calculado para estas empresas, A e B teriam um ROE de -10%, enquanto C teria ROE de +10%, o que é incongruente com a verdadeira desejabilidade do investidor. Caso a ordem de preferência entre essas três empresas fosse formada exclusivamente pelos dados de lucro e patrimônio líquidos anteriormente fornecidos, concordar-se-ia que $A \succ B \succ C$. A empresa A seria preferível a B pois seria menos pior investir em uma empresa que teve prejuízo, mas possui alguma reserva de riqueza para se financiar, do que em uma empresa com lucro porém com a mesma quantia em saldo devedor no patrimônio líquido. E a empresa B seria preferível a C, pois, se fosse para investir em duas empresas com o mesmo saldo devedor em patrimônio líquido, menos pior seria investir em uma empresa lucrativa do que a com prejuízos. Portanto, cabe ao tomador de decisão estimar o quão pior seria escolher entre um ou outro em cada um dos cenários para melhor adequar as funções $U(C)$ às suas necessidades.

Neste trabalho, ainda tomando o caso do ROE como exemplo, arbitrou-se que, caso PL > 0, a sua desejabilidade seria calculado normalmente, isto é, $U(\text{ROE}) = \text{ROE}$; caso PL &lt; 0 e LL &gt; 0, $U(\text{ROE}) = -3|\text{ROE}|$, porque considerou que seria 3 vezes pior investir numa empresa com PL &lt; 0 e LL &gt; 0 do que em uma cujos PL e LL seriam os mesmos mas com LL &lt; 0 e PL &gt; 0. Já para quando ambas as métricas fossem negativas, o impacto foi arbitrado como $I_j = -5$, ou seja, seria 5 vezes pior para o tomador de decisão investir em uma empresa com PL e LL negativos do que em uma empresa com os mesmos valores absolutos de PL e LL, mas com a primeira sendo positiva e a segunda, negativa.

A função utilidade dos indicadores P/L e P/VP não necessitaram ser definidas por partes, uma vez que o preço de uma ação (ou valor de mercado da empresa) nunca seria negativo, não havendo portanto preocupação sobre a ocorrência de valores espúrios para esses indicadores.

<table id="table8">
    <caption style="text-align:center;"><strong>Tabela 8 – Definição por parte da função</strong></caption>
    <thead>
        <tr>
            <th style="text-align:center">Critério</th>
            <th style="text-align:center"><em>U(C)</em></th>
            <th style="text-align:center">Justificativa</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td style="text-align:center">DL/PL</td>
            <td>Se PL > 0, então: -DL/PL<br>Se DL < 0, então: -3|DL/PL|<br>Caso contrário: -5|DL/PL|</td>
            <td>Em relação ao pior cenário não espúrio, em que DL > 0 e PL > 0, foi considerado 3 vezes pior investir em empresa com PL &lt; 0 porém com DL < 0, e 5 vezes pior em uma com PL < 0 e DL &gt; 0.</td>
        </tr>
        <tr>
            <td style="text-align:center">DL/EBIT</td>
            <td>Se EBIT > 0, então: -DL/EBIT<br>Se DL < 0, então: -3|DL/EBIT|<br>Caso contrário: -5|DL/EBIT|</td>
            <td>Em relação ao pior cenário não espúrio, em que DL > 0 e EBIT > 0, foi considerado 3 vezes pior investir em empresa com EBIT &lt; 0 porém com DL < 0, e 5 vezes pior em uma com EBIT < 0 e DL &gt; 0</td>
        </tr>
        <tr>
            <td style="text-align:center">ROE</td>
            <td>Se PL > 0, então: LL / PL<br>Se LL > 0, então: -3|LL / PL|<br>Caso contrário:-5|LL/PL|</td>
            <td>Em relação ao pior cenário não espúrio, em que LL &lt; 0 e PL &gt; 0, foi considerado 3 vezes pior investir em empresa com PL &lt; 0 porém com LL &gt; 0, e 5 vezes pior em uma com ambos negativos</td>
        </tr>
        <tr>
            <td style="text-align:center">Margem Líquida</td>
            <td>Se RL > 0, então: LL/RL<br>Se LL > 0, então: -3|LL/RL|<br>Caso contrário: -5|LL/RL|</td>
            <td>Em relação ao pior cenário não espúrio, em que LL &lt; 0 e RL &gt; 0, foi considerado 3 vezes pior investir em empresa com RL < 0 porém com LL < 0, e 5 vezes pior em uma com ambos negativos.</td>
        </tr>
    </tbody>
    <tfoot>
        <tr>
            <td style="text-align:center" colspan="4">Fonte: Elaboração própria</td>
        </tr>
    </tfoot>
</table>

Por fim, quanto ao indicador da média da variação dos lucros, empregou-se a média aritmética em vez da geométrica devido à ocorrência de média negativa para os retornos de algumas empresas, o que impossibilitou o seu devido uso.

# MODELAGEM

Nesta fase, diversas técnicas de modelagem são selecionadas e aplicadas e seus parâmetros são calibrados para valores ótimos. Normalmente, existem diversas técnicas para o mesmo tipo de problema de mineração de dados e algumas possuem requisitos específicos quanto aos tipos e à formatação dos dados. Portanto, muitas vezes é necessário voltar à fase de preparação dos dados (CHAPMAN _et al_., 2000).

A técnica empregada no projeto proposto neste trabalho é inspirada no trabalho de Lima _et al_. (2012), em que os autores realizaram a avaliação de 3 MPEs com um modelo de FCD seguido de um ajuste com um método multicritério executado pelo _software_ Macbeth.

Inspirado nisso, o modelo de _valuation_ apresentado neste trabalho propõe a classificação das ações das empresas brasileiras negociadas na <abbr title="Brasil, Bolsa e Balcão">B3</abbr>, por meio da estimação de um valor intrínseco inicial pelo método de FCD, o qual será ajustado pelo coeficiente de similaridade ($CC$) calculado pelo TOPSIS. O valor intrínseco ajustado será então utilizado para calcular a sua margem de segurança, que representa o seu potencial de valorização (ou desvalorização, caso negativo), com o qual será feita a ordenação decrescente das ações por cada setor ao fim do processo.

Os dados financeiros das empresas e seus indicadores e múltiplos fundamentalistas foram obtidos automaticamente de várias fontes – como foi apresentado na [Tabela 6](#table6) – com o auxílio do Power Query, uma aplicação presente no Microsoft Excel e no Power BI voltado para criação e edição de processos <abbr title="Extract, Transform & Load">ETL</abbr>.

Para o método do FCD, inicialmente, adotou-se o cálculo das FCFF com o intuito de considerar a alavancagem das empresas para o cálculo do valor intrínseco da ação. Portanto, a taxa de desconto inicialmente adotada foi o WACC, cujo cálculo do custo de capital próprio $r_E$ considerou como fator de risco de mercado o _bottom-up_ beta.

A taxa livre de risco $R_f$ foi dada como sendo a média geométrica dos retornos reais da taxa Selic no ano de referência (12 meses), enquanto o retorno médio do mercado $E[R_m]$ será dada pela média dos retornos reais do mercado brasileiro nos últimos 30 anos. A justificativa para isso se deve à compreensão de que a taxa Selic se trata de uma taxa de curto prazo, cujas variações futuras são altamente dependentes das variações passadas, não sendo portanto relevante considerar um intervalo de tempo maior do que 1 ano para o cálculo do seu valor esperado para o próximo ano. Enquanto os retornos de mercado são compreendidos como sendo de longo prazo, sendo necessário uma ampla série histórica que preferencialmente abranja vários ciclos de mercado para uma boa estimativa do seu valor esperado.

O índice inicialmente adotado para o cálculo do retorno de mercado esperado foi o IBrA, uma vez que este visa avaliar o desempenho médio das cotações de todos os ativos negociados na <abbr title="Brasil, Bolsa e Balcão">B3</abbr>, desde que atendam a critérios mínimos de liquidez e presença em pregão (<abbr title="Brasil, Bolsa e Balcão">B3</abbr>, 2023), sendo, portanto, um melhor representante da carteira de mercado brasileira se comparado com outros índices. No entanto, como no ano da confecção deste trabalho viu-se que o IBrA não apresentava nenhuma série histórica que fosse suficientemente longa para os propósitos deste trabalho, adotou-se como seu substituto o Ibovespa.

Entretanto, ao longo da confecção da modelagem, viu-se uma grande dificuldade em calcular apropriadamente o valor do capital de terceiros $D$ para várias empresas, principalmente das financeiras. O valor de foi inicialmente calculado como sendo o somatório das contas dos empréstimos, financiamentos recebidos e demais passivos financeiros, circulantes e não circulantes, constados nos seus respectivos BPs. Porém, ao aplicar essa fórmula, quase todas as empresas financeiras apresentaram fatores de alavancagem $\frac{D}{E}$ extremamente elevados quando comparados com algumas não financeiras, o que distorcia bastante os seus _bottom-up_ betas e, consequentemente, as suas taxas de desconto. Tais distorções também foram percebidas para algumas empresas não financeiras.

Devido a isso, houve um impedimento de calcular adequadamente os valores de $r_D$, $r_E$, _bottom-up_ beta, e as proporções de estrutura de capital $\frac{E}{E+D}$ e $\frac{D}{E+D}$, todas necessárias para o cálculo adequado do WACC. Portanto, devido a esta limitação, adotou-se o cálculo dos FCFEs no lugar dos FCFFs a fim de calcular os fluxos de caixa aos acionistas sem precisar levar em consideração o capital de terceiros das empresas. Os FCFEs foram calculados pela equação (2.8), onde as parcelas FCO, FCI e FCF correspondem, respectivamente, às contas de Caixa Líquido - Atividades Operacionais \[6.01\], Caixa Líquido - Atividades de Investimento \[6.02\] e Caixa Líquido - Atividades de Financiamento \[6.03\], constados nas suas respectivas DFCs. Como a conta \[6.01\] já considerava, além do Caixa Gerado nas Operações \[6.01.01\], as Variações nos Ativos e Passivos \[6.01.02\], não viu-se necessidade do cálculo da variação da necessidade de capital de giro ($\Delta NCG$) das empresas, com o receio de estar-se contabilizando a variação dos ativos e passivos duas vezes.

Além da substituição dos FCFFs pelos FCFEs, o modelo passou a se restringir a calcular a taxa de desconto como sendo apenas o custo do capital próprio $r_E$ da empresa, conforme a fórmula apresentada na equação (2.13). Portanto, o risco sistemático do mercado de uma ação passou a ser não mais o _bottom-up_ beta, mas sim o $\beta_{\text{setor}}$ calculado pela equação (2.12). Como arbitrou-se nesse trabalho que os bancos comporiam um setor próprio, à parte do setor financeiro, então o $\beta_{\text{setor}}$ calculado para os bancos refere-se exclusivamente ao beta do segmento bancário; enquanto o $\beta_{\text{setor}}$ das demais empresas financeiras refer-se apenas ao beta do setor financeiro, excluindo-se os bancos.

Para a projeção dos FCFEs no horizonte de projeção, considerou-se as DFCs dos últimos 5 anos a partir da data de referência para realizar uma projeção para os próximos 3 anos. Como cálculo para a projeção dos FCFEs, empregou-se a seguinte regra: caso os FCFEs não apresentassem algum _outlier_ no horizonte histórico, então os FCFEs projetados corresponderiam à média dos FCFEs históricos; caso contrário, corresponderiam à mediana. Essa regra foi arbitrada depois de serem observadas algumas distorções nos FCFE projetados ao empregar regressão linear – utilizando os anos da série histórica como variável independente e os FCFEs históricos como a dependente –, em que os FCFEs projetados eram demasiadamente superesetimados ou demasiadamente subestimados quando comparados ao horizonte histórico.

Por fim, para calcular o valor terminal do fluxo de caixa na perpetuidade, considerou-se como taxa de crescimento na perpetuidade $g$ a média geométrica das variações do PIB dos últimos 100 anos, ou seja, considerou-se que o crescimento perpétuo esperado de todas as empresas analisadas seguiriam ao do PIB brasileiro no último século. Esse intervalo de tempo foi arbitrado para a série histórica do PIB uma vez que o fator $g$ se trata de uma taxa de longuíssimo prazo.

Dada às algumas inconsistências encontradas nas quantidades de ações de cada uma das empresas nos registros de capital social da CVM, não havia garantia de que o cálculo do $VIA$ pela [equação 2.7](#eq2-7) fosse adequada para todas as empresas. Por conta disso, a margem de segurança $MS$ foi calculada diretamente da comparação entre o $VIM$ e o valor atual de mercado $VM$ da empresa por meio da seguinte modificação feita da [equação 2.2](#eq2-2).

<span id="eq3-1">

$$
\begin{array}{lr}
    MS = \frac{VIM-VM}{VM} 100\text{\%} & \text{(3.1)}
\end{array}
$$

</span>

Dado o que foi explicado, o cálculo do valor intrínseco de mercado inicial $VIM_0$ das empresas foi feita pela seguinte equação:

<span id="eq3-2">

$$
\begin{array}{lr}
    VIM_0 = \sum_{t=1}^{3}{\frac{FCFE_t}{(1+r_E)^t}} + \frac{FCFE_3(1+g)}{(1+r_E)^3(r_E-g)} & \text{(3.2)}
\end{array}
$$

</span>

Após a obtenção do $VIM_0$, os indicadores fundamentalistas constados na [Tabela 7](#table7) foram calculados a partir das demonstrações contábeis das empresas obtidas na CVM. Devido à grande diferença de volume do capital de terceiros entre as empresas bancárias e as demais empresas, utilizou-se os Índice de Basileia e de Imobilização como medidas de endividamento dos bancos no lugar do DL/PL e DL/EBIT. Além disso, como comentado anteriormente, uma vez que os balanços patrimoniais da CVM não separam os ativos e os passivos dos bancos em circulante e não circulante, não foi possível calcular os seus ILCs, sendo necessário substituí-lo pelo indicador ILG como indicador de liquidez das financeiras.

Para a aplicação do modelo TOPSIS, é ideal que fique a cargo do tomador de decisão quais os pesos serão atribuídos a cada um dos indicadores fundamentalistas que configurarão nos critérios da tomada de decisão, de modo que reflitam o seu perfil de investimento. Como não era possível definir qual os melhores pesos para cada indicador – tarefa que exige a consulta de opinião de especialistas na área de investimentos –, decidiu-se que estes seriam definidos pelo método da Entropia, explicado no referencial teórico.

Após o cálculo dos indicadores e de seus pesos, o TOPSIS se encarrega de calcular o coeficiente de similaridade $CC$ para cada uma das ações a fim de obter um fator de ágio $f_A$ – que se trata simplesmente de uma normalização Min-Máx do $CC$–, cujo propósito é reescalar o intervalo da sua imagem de \[0,1\] para \[-1,1\].

<span id="eq3-3">

$$
\begin{array}{lr}
    f_A = (2 \cdot CC - 1) \cdot 100 \text{\%} & \text{(3.3)}
\end{array}
$$

</span>

Dessa forma, o $VIM_0$ foi ajustado por meio de um ágio (ou deságio) da avaliação comparativa conduzida pelo TOPSIS, obtendo o valor intrínseco final da ação como sendo:

<span id="eq3-4">

$$
\begin{array}{lr}
    VIM = VIM_0 (1+f_A) = 2 \cdot VIM_0 \cdot CC & \text{(3.4)}
\end{array}
$$

</span>

Com os $VIM$s obtidos, uma margem de segurança $MS$ é calculada e as ações são ordenadas em ordem decrescente de $MS$. A [Figura 3](#figure3) apresenta resumidamente o fluxograma do processo <abbr title="Extract, Transform & Load">ETL</abbr> aplicado.

|<span id="figure3">Figura 3</span> – Fluxograma <abbr title="Extract, Transform & Load">ETL</abbr> da proposta de _valuation_|
|:---:|
|![Figura 3](https://cdn.jsdelivr.net/gh/rodrigo-cl-porto/Valuation-DFC-TOPSIS-Entropia/docs/assets/figure3.png)|
|Fonte: Elaboração própria|

Após o cálculo das margens seguranças após a aplicação do TOPSIS, viu-se que as mesmas apresentavam valores super ou sobre valorizados para algumas ações, havendo empresas com $VIM$s avaliados em centenas de vezes o seu valor de mercado ou correspondendo a milésimos de seu valor de mercado. As margens de segurança foram calculadas também para logo após a avaliação intrínseca do DFC e viu-se que a partir dali já havia essas distorções.

A mais provável causa dessas distorções se deve ao cálculo não adequado dos FCFEs das empresas (que não refletem a sua real expectativa de crescimento no curto, médio, longo e longuíssimo prazo, a atual maturidade econômica etc.) ou da sua taxa de desconto $r_E$ (que não reflete adequadamente os seus riscos operacionais, financeiros, setoriais etc.) ou de ambas. Para corrigir isso, seria necessário uma avaliação minuciosa sobre o perfil de risco de cada uma das empresas consideradas no modelo, o que acaba por se tornar inviável para este trabalho, uma vez que se trata de uma amostra com dezenas ou centenas de empresas, dependendo do ano de referência da _valuation_.

Ainda, houve algumas empresas avaliadas com $VIM$ negativo, as quais pode ser explicadas por terem parcelas relevantes de FCFE negativos ao longo do seu período histórico considerado, o que acabou por terem parcelas relevantes de FCFEs negativos no seu horizonte de projeção, que quando trazidas ao valor presente resultou em um $VIM$ negativo. Tais empresas foram descartadas da amostra e, portanto, não foram consideradas para a avaliação comparativa com TOPSIS.

Porém, apesar das distorções das margens de segurança, acredita-se que estas não comprometeriam seriamente os resultados da _valuation_, uma vez que o objetivo do cálculo das $MS$s não é calcular com precisão o real potencial de valorização das ações, mas sim para simplesmente ordenar as ações por ordem descrescente de $MS$. Além disso, nem todas as ações consideradas comporão a carteria selecionada do ano da avaliação, somente as que tiveram maiores classificações após a aplicação do modelo proposto de _valuation_.

# AVALIAÇÃO

O propósito desta fase consiste em validar os resultados do modelo construído antes de avançar para a sua implementação, realizando uma avaliação minuciosa e revisando as etapas executadas para garantir que ele atenda de maneira eficaz aos objetivos de negócios estabelecidos. Ao final desta etapa, uma decisão será tomada em relação à utilização dos resultados da mineração de dados (CHAPMAN et al., 2000).

Para avaliar os potenciais de valorização fornecidas pelo modelo de _valuation_, buscou-se rodar _backtests_ que comparassem os retornos de uma carteira selecionada com os retornos históricos do mercado (Ibovespa). Para tanto, foram conduzidos _backtests_ que aplicavam a proposta de _valuation_ deste trabalho como critério de ordenação das ações, selecionando as ações com os maiores potenciais de valorização de cada setor para compor a carteira selecionada para o ano que vem.

O período histórico considerado foi o de 2016 a 2023 (8 anos), assumindo que a carteira selecionada está sendo formada no dia 31 de dezembro do ano anterior ao ano de referência da carteira. Por exemplo, a carteira selecionada a ser performada ao longo de 2019 foi formada pelo investidor no último dia de 2018. Arbitrou-se que a carteira selecionada seria composta por 20 ações, por considerar-se ser a quantidade suficiente para diluir os riscos específicos das ações, buscando haver uma quantidade igual de ações para cada setor, com a distribuição mais diluída possível. Por exemplo, caso sobrasse 11 setores a serem considerados, buscar-se-ia compor um portifólio com 9 setores com 2 ações cada e 2 setores com apenas uma ação cada, somando as 20.

Assumiu-se ainda que a proporção de capital a ser aplicada para cada uma das ações fossem iguais entre si, ou seja, se houvesse R$ 20.000,00 para serem investidos numa carteira de 20 ações, seriam aplicadas R$ 1.000,00 em cada ação. Por conta disso, a rentabilidade de uma carteira pode ser calculada simplesmente pela média aritmética dos retornos de cada uma das ações que a compõem.

Ao final de cada ano do _backtest_, foram aplicadas as seguintes regras:

- Para as ações da carteira selecionada do ano anterior que não estivessem presentes na carteira selecionada do ano atual, considerou-se que elas teriam a posição zerada (venda total) e o dinheiro da sua venda seria completamente reinvestido;
- Ações novas que surgem na carteira de um ano para o outro são compradas para compor a carteira atual.;
- A carteira seria rebalanceada em todos os anos, somente no dia 31 de dezembro, de modo que o capital investido fosse equiibrado para todos os papéis.

Na [Tabela 9](#table9) constam os resultados das carteiras selecionadas dadas pelo modelo de _valuation_ proposto. O gráfico consta a comparação entre os retornos das carteiras selecionadas e o do Ibovespa.

<table id="table9" style="text-align:center">
    <caption style="text-align:center;"><strong>Tabela 9 – Carteiras Selecionadas (2016 – 2023)</strong></caption>
    <thead>
        <tr>
            <th colspan="2" style="text-align:center">2016</th>
            <th colspan="2" style="text-align:center">2017</th>
            <th colspan="2" style="text-align:center">2018</th>
            <th colspan="2" style="text-align:center">2019</th>
            <th colspan="2" style="text-align:center">2020</th>
            <th colspan="2" style="text-align:center">2021</th>
            <th colspan="2" style="text-align:center">2022</th>
            <th colspan="2" style="text-align:center">2023</th>
        </tr>
        <tr>
            <th>Ticker</th><th>Retorno</th>
            <th>Ticker</th><th>Retorno</th>
            <th>Ticker</th><th>Retorno</th>
            <th>Ticker</th><th>Retorno</th>
            <th>Ticker</th><th>Retorno</th>
            <th>Ticker</th><th>Retorno</th>
            <th>Ticker</th><th>Retorno</th>
            <th>Ticker</th><th>Retorno</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>CSNA3</td><td>171,25%</td>
            <td>IGTI3</td><td>294,12%</td>
            <td>EMAE4</td><td>100,77%</td>
            <td>POSI3</td><td>354,91%</td>
            <td>LUXM4</td><td>146,12%</td>
            <td>PATI3</td><td>217,84%</td>
            <td>AALR3</td><td>46,14%</td>
            <td>BBAS3</td><td>59,49%</td>
        </tr>
        <tr>
            <td>FLRY3</td><td>122,81%</td>
            <td>MTSA4</td><td>59,58%</td>
            <td>BALM4</td><td>58,75%</td>
            <td>CSAN3</td><td>107,92%</td>
            <td>EMAE4</td><td>104,20%</td>
            <td>PTNT3</td><td>167,01%</td>
            <td>CPFE3</td><td>24,58%</td>
            <td>VIVA3</td><td>52,70%</td>
        </tr>
        <tr>
            <td>USIM3</td><td>105,47%</td>
            <td>GSHP3</td><td>43,11%</td>
            <td>SLCE3</td><td>56,96%</td>
            <td>EMAE4</td><td>102,13%</td>
            <td>VALE3</td><td>64,07%</td>
            <td>UNIP3</td><td>111,04%</td>
            <td>MOAR3</td><td>22,43%</td>
            <td>VBBR3</td><td>46,37%</td>
        </tr>
        <tr>
            <td>LUPA3</td><td>94,69%</td>
            <td>PSSA3</td><td>35,06%</td>
            <td>BBAS3</td><td>46,10%</td>
            <td>WIZC3</td><td>101,43%</td>
            <td>MRFG3</td><td>45,68%</td>
            <td>SLCE3</td><td>64,04%</td>
            <td>BRAP4</td><td>18,98%</td>
            <td>AZUL4</td><td>45,41%</td>
        </tr>
        <tr>
            <td>LPSB3</td><td>73,80%</td>
            <td>CYRE3</td><td>28,72%</td>
            <td>OFSA3</td><td>40,42%</td>
            <td>PINE4</td><td>90,05%</td>
            <td>TOTS3</td><td>33,48%</td>
            <td>LUXM4</td><td>28,13%</td>
            <td>ITUB4</td><td>18,71%</td>
            <td>VIVT3</td><td>39,35%</td>
        </tr>
        <tr>
            <td>EQTL3</td><td>58,88%</td>
            <td>ODPV3</td><td>26,27%</td>
            <td>BBDC4</td><td>25,60%</td>
            <td>MRFG3</td><td>82,42%</td>
            <td>SHUL4</td><td>33,27%</td>
            <td>CSAN3</td><td>14,25%</td>
            <td>SLCE3</td><td>14,59%</td>
            <td>PTNT4</td><td>36,00%</td>
        </tr>
        <tr>
            <td>MULT3</td><td>56,26%</td>
            <td>JOPA4</td><td>25,50%</td>
            <td>GOAU4</td><td>19,86%</td>
            <td>ECOR3</td><td>73,77%</td>
            <td>MOAR3</td><td>32,35%</td>
            <td>CGRA4</td><td>7,03%</td>
            <td>SOND3</td><td>14,45%</td>
            <td>ITUB4</td><td>35,88%</td>
        </tr>
        <tr>
            <td>BMKS3</td><td>35,20%</td>
            <td>EQTL3</td><td>20,68%</td>
            <td>EQTL3</td><td>13,57%</td>
            <td>CCRO3</td><td>69,46%</td>
            <td>CGRA4</td><td>18,24%</td>
            <td>BEEF3</td><td>3,63%</td>
            <td>GOAU4</td><td>13,47%</td>
            <td>CSNA3</td><td>35,12%</td>
        </tr>
        <tr>
            <td>FRAS3</td><td>13,68%</td>
            <td>BMKS3</td><td>19,77%</td>
            <td>MOAR3</td><td>11,45%</td>
            <td>PTNT4</td><td>57,14%</td>
            <td>PNVL3</td><td>11,04%</td>
            <td>EMAE4</td><td>0,78%</td>
            <td>CMIG4</td><td>10,47%</td>
            <td>CSAN3</td><td>13,08%</td>
        </tr>
        <tr>
            <td>MOAR3</td><td>13,13%</td>
            <td>MULT3</td><td>19,40%</td>
            <td>BRAP4</td><td>10,34%</td>
            <td>EQTL3</td><td>52,83%</td>
            <td>CSAN3</td><td>8,85%</td>
            <td>TOTS3</td><td>-0,14%</td>
            <td>GGBR4</td><td>7,74%</td>
            <td>BBDC4</td><td>12,81%</td>
        </tr>
        <tr>
            <td>KEPL3</td><td>11,11%</td>
            <td>TKNO4</td><td>16,63%</td>
            <td>MSPA3</td><td>2,13%</td>
            <td>GEPA3</td><td>44,58%</td>
            <td>PTNT4</td><td>8,69%</td>
            <td>WIZC3</td><td>-0,25%</td>
            <td>PTNT4</td><td>-0,32%</td>
            <td>MRFG3</td><td>12,13%</td>
        </tr>
        <tr>
            <td>FESA4</td><td>9,92%</td>
            <td>RDNI3</td><td>12,84%</td>
            <td>JOPA3</td><td>-8,00%</td>
            <td>OFSA3</td><td>27,60%</td>
            <td>EQTL3</td><td>1,62%</td>
            <td>EQTL3</td><td>-2,37%</td>
            <td>TOTS3</td><td>-3,46%</td>
            <td>CRIV4</td><td>11,46%</td>
        </tr>
        <tr>
            <td>MRFG3</td><td>4,09%</td>
            <td>POSI3</td><td>11,47%</td>
            <td>MTSA4</td><td>-8,30%</td>
            <td>ODPV3</td><td>22,69%</td>
            <td>GEPA4</td><td>-7,91%</td>
            <td>VALE3</td><td>-9,95%</td>
            <td>TAEE4</td><td>-3,96%</td>
            <td>MTSA4</td><td>4,97%</td>
        </tr>
        <tr>
            <td>OSXB3</td><td>0,00%</td>
            <td>EGIE3</td><td>1,46%</td>
            <td>PTNT4</td><td>-10,00%</td>
            <td>AGRO3</td><td>21,84%</td>
            <td>JBSS3</td><td>-8,29%</td>
            <td>JOPA3</td><td>-17,71%</td>
            <td>BRSR3</td><td>-9,62%</td>
            <td>WIZC3</td><td>3,42%</td>
        </tr>
        <tr>
            <td>NEMO3</td><td>0,00%</td>
            <td>NEMO3</td><td>0,00%</td>
            <td>GEPA3</td><td>-15,12%</td>
            <td>ABEV3</td><td>21,39%</td>
            <td>ODPV3</td><td>-13,75%</td>
            <td>BALM4</td><td>-18,85%</td>
            <td>RAPT4</td><td>-23,98%</td>
            <td>NEMO3</td><td>0,00%</td>
        </tr>
        <tr>
            <td>ENAT3</td><td>-8,58%</td>
            <td>TCSA3</td><td>-4,01%</td>
            <td>CGRA4</td><td>-17,42%</td>
            <td>BBAS3</td><td>13,62%</td>
            <td>PCAR3</td><td>-15,56%</td>
            <td>BBDC4</td><td>-22,14%</td>
            <td>VBBR3</td><td>-26,34%</td>
            <td>JOPA3</td><td>-6,67%</td>
        </tr>
        <tr>
            <td>ATMP3</td><td>-21,67%</td>
            <td>SUZB3</td><td>-6,60%</td>
            <td>POSI3</td><td>-27,97%</td>
            <td>BBDC4</td><td>12,30%</td>
            <td>BBSE3</td><td>-21,41%</td>
            <td>GEPA4</td><td>-24,36%</td>
            <td>AZUL4</td><td>-54,75%</td>
            <td>EMAE4</td><td>-13,22%</td>
        </tr>
        <tr>
            <td>SLED4</td><td>-24,75%</td>
            <td>BEEF3</td><td>-12,35%</td>
            <td>UGPA3</td><td>-29,07%</td>
            <td>UNIP3</td><td>11,38%</td>
            <td>BBAS3</td><td>-26,54%</td>
            <td>BBAS3</td><td>-25,64%</td>
            <td>MRFG3</td><td>-60,58%</td>
            <td>POSI3</td><td>-25,88%</td>
        </tr>
        <tr>
            <td>WLMM4</td><td>-48,00%</td>
            <td>JBSS3</td><td>-13,95%</td>
            <td>PINE4</td><td>-36,86%</td>
            <td>CIEL3</td><td>-5,85%</td>
            <td>POMO4</td><td>-36,22%</td>
            <td>BBSE3</td><td>-29,53%</td>
            <td>BRFS3</td><td>-61,38%</td>
            <td>BEEF3</td><td>-42,36%</td>
        </tr>
        <tr>
            <td>IGTI3</td><td>-49,00%</td>
            <td>CSNA3</td><td>-22,76%</td>
            <td>BEEF3</td><td>-53,15%</td>
            <td>EMBR3</td><td>-8,99%</td>
            <td>WIZC3</td><td>-43,06%</td>
            <td>FLRY3</td><td>-33,42%</td>
            <td>OIBR3</td><td>-77,63%</td>
            <td>AALR3</td><td>-51,85%</td>
        </tr>
    </tbody>
    <tfoot>
        <tr>
            <th>Média</th><th>30,92%</th>
            <th>Média</th><th>27,75%</th>
            <th>Média</th><th>9,00%</th>
            <th>Média</th><th>62,63%</th>
            <th>Média</th><th>16,74%</th>
            <th>Média</th><th>21,47%</th>
            <th>Média</th><th>-6,52%</th>
            <th>Média</th><th>13,41%</th>
        </tr>
        <tr>
            <td style="text-align:center" colspan="16">Fonte: Elaboração própria</td>
        </tr>
    </tfoot>
</table>

Ao final da realização do _backtest_, comparou-se os retornos das carteiras selecionadas pelo método FCD-TOPSIS Entropia com os retornos do Ibovespa a fim de verificar se ela conseguia superar a carteira de mercado brasileira com consistência ao longo do período considerado ([Gráfico 4](#graphic4)).

|<span id="graphic4">Gráfico 4</span> – Retornos das Carteiras Selecionadas vs Retornos do Ibovespa|
|:---:|
|![Gráfico 4](https://cdn.jsdelivr.net/gh/rodrigo-cl-porto/Valuation-DFC-TOPSIS-Entropia/docs/assets/figure4.png)|
|Fonte: Elaboração própria|

Pelos resultados do [Gráfico 4](#graphic4), viu-se que as carteiras selecionadas superam o Ibovespa em metade dos anos do período analisado, não sendo portanto possível chegar a uma conclusão sobre a contribuição do método TOPSIS quanto à consistência em superar o principal índice de mercado brasileiro no longo prazo. Contudo, ao se comparar os retornos total e médio ao longo dos anos entre as carteiras selecionadas (345,70% e 20,54% a.a., respectivamente) e o Ibovespa (209,43% e 15,17% a.a., respectivamente), é possível verificar que as rentabilidades da primeira superam as da última. Tais retornos foram calculados segundo as [Equações 3.5](#eq3-5) e [3.6](#eq3-6), respectivamente. Como as rentabilidades totais + 1 foram positivas para ambas as carteiras, foi possível comparar os seus retornos médios pela média geométrica no lugar da aritmética.

<span id="eq3-5">

$$
\begin{array}{lr}
    \text{Retorno Total} = R = \prod_{i=1}^{8}{(1+R_i)} - 1 & \text{(3.5)}
\end{array}
$$

</span>

<span id="eq3-6">

$$
\begin{array}{lr}
    \overline{R} = \sqrt[8]{\prod_{i=1}^{8}{(1+R_i)}} - 1 & \text{(3.6)}
\end{array}
$$

</span>

Além disso, ainda se baseando nos retornos anuais, é possível verificar que o beta das carteiras selecionadas foi de 0,63, ou seja, o método FCD-TOPSIS Entropia se mostrou menos sensível às variações de mercado, indicando ser uma carteira de investimentos em ações segura.

# IMPLANTAÇÃO

A criação do modelo geralmente não marca o término do projeto, mas sim constitui apenas uma parte dele, podendo haver sempre oportunidades de iniciar um novo ciclo. Conforme explicado por Chapman _et al_. (2000), a fase de implementação varia bastante em complexidade, podendo ser tão simples quanto gerar um relatório ou tão elaborada quanto estabelecer um processo de mineração de dados replicável em toda uma empresa. Geralmente, a implementação não é conduzida pelo cientista ou analista de dados.

Embora a implementação não constitua um dos focos primordiais do presente trabalho, o modelo de _valuation_ foi publicado no perfil GitHub do autor, localizado no repositório [Valuation-DFC-TOPSIS-Entropy](https://github.com/rodrigo-cl-porto/valuation_dfc_topsis_entropia). Isso proporcionará aos interessados a oportunidade de testar, avaliar, criticar, aprimorar e utilizar o modelo para fins pessoais ou profissionais, ampliando assim a colaboração e a transparência no desenvolvimento e na aplicação dessa ferramenta.