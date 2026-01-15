Com o intuito de avaliar melhor a eficácia do modelo e a contribuição do método TOPSIS para a melhora da performance da carteira, além de buscar uma análise mais conclusiva quanto à consistência da carteira em performar melhor do que o índice de referência do mercado, foram realizadas mais _backtests_ para 4 variações do modelo de valuation trabalhado até então. Além do modelo DFC-TOPSIS com Entropia, foram criados:

- FCD-TOPSIS, sem o Método da Entropia, em que foram atribuídos o mesmo peso para todos os critérios;
- TOPSIS com Entropia, em que as ações são ordenadas não mais pela margem de segurança, mas pelo $CC$ calculado pelo TOPSIS;
- TOPSIS, sem Entropia, em que atribuiu o mesmo peso para todos os critérios e as ações são ordenadas pelo $CC$;
- FCD, sem TOPSIS, em que as ações são ordenadas pela sua margem de segurança, sem haver um ajuste do valor de mercado intríseco calculado pelo método FCD.

O _backtest_ do modelo FCD foi utilizado como um grupo de controle para avaliar a contribuição da adição do TOPSIS aos modelos de _valuation_, observando seu impacto na performance da carteira e na consistência em superar os retornos do Ibovespa ao longo do tempo. Os resultados da simulação constam na [Tabela 10](#table10) e no [Gráfico 5](#graphic5). Vale ressaltar que a métrica $S$ da [Tabela 10](#table10) se refere ao índice Sharpe (SHARPE, 1994), uma medida de desempenho que relaciona o prêmio do risco e o próprio risco de um ativo e informa o quanto de rentabilidade adicional – isto é, além da rentabilidade livre de risco –, por unidade de risco incorrido para obtê-la, cujo cálculo é dado por:

<span id="eq4-1">

$$
\begin{array}{lr}
    S = \frac{R_i-R_f}{\sigma_i} & \text{(4.1)}
\end{array}
$$

</span>

Onde:

- $R_i$ é o retorno acumulado do ativo ao longo do período – neste caso, de 2016 a 2023
- $R_f$ é o retorno do ativo livre de risco – que foi dada pela taxa Selic acumulada no período (92,69%)
- $\sigma_i$ é o desvio-padrão dos retornos do ativo ao longo do período.

<table id="table10" style="text-align:center">
    <caption style="text-align:center;"><strong>Tabela 10 – Retornos das carteiras dos modelos de backtest</strong></caption>
    <thead>
        <tr>
            <th style="text-align:center">Ano</th>
            <th style="text-align:center">FCD</th>
            <th style="text-align:center">FCD-TOPSIS Entropia</th>
            <th style="text-align:center">FCD-TOPSIS</th>
            <th style="text-align:center">TOPSIS Entropia</th>
            <th style="text-align:center">TOPSIS</th>
            <th style="text-align:center">Ibovespa</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>2016</td>
            <td>45,89%</td>
            <td>30,92%</td>
            <td>27,15%</td>
            <td>76,66%</td>
            <td>31,33%</td>
            <td>38,91%</td>
        </tr>
        <tr>
            <td>2017</td>
            <td>27,59%</td>
            <td>27,75%</td>
            <td>28,99%</td>
            <td>79,90%</td>
            <td>66,40%</td>
            <td>26,84%</td>
        </tr>
        <tr>
            <td>2018</td>
            <td>5,59%</td>
            <td>9,00%</td>
            <td>11,50%</td>
            <td>18,21%</td>
            <td>-5,64%</td>
            <td>15,04%</td>
        </tr>
        <tr>
            <td>2019</td>
            <td>67,56%</td>
            <td>62,63%</td>
            <td>64,58%</td>
            <td>35,20%</td>
            <td>60,59%</td>
            <td>31,58%</td>
        </tr>
        <tr>
            <td>2020</td>
            <td>2,41%</td>
            <td>16,74%</td>
            <td>12,04%</td>
            <td>18,62%</td>
            <td>31,94%</td>
            <td>2,93%</td>
        </tr>
        <tr>
            <td>2021</td>
            <td>26,63%</td>
            <td>21,47%</td>
            <td>31,98%</td>
            <td>6,98%</td>
            <td>0,86%</td>
            <td>-11,92%</td>
        </tr>
        <tr>
            <td>2022</td>
            <td>-6,01%</td>
            <td>-6,52%</td>
            <td>1,12%</td>
            <td>-25,08%</td>
            <td>-23,57%</td>
            <td>4,68%</td>
        </tr>
        <tr>
            <td>2023</td>
            <td>22,52%</td>
            <td>13,41%</td>
            <td>16,41%</td>
            <td>6,48%</td>
            <td>22,28%</td>
            <td>22,26%</td>
        </tr>
    </tbody>
    <tfoot>
        <tr>
            <th style="text-align:center"><em>R</em></th>
            <th style="text-align:center">391,77%</th>
            <th style="text-align:center">345,70%</th>
            <th style="text-align:center">423,89%</th>
            <th style="text-align:center">414,10%</th>
            <th style="text-align:center">311,85%</th>
            <th style="text-align:center">209,43%</th>
        </tr>
        <tr>
            <th style="text-decoration:overline;text-align:center;"><em>R</em></th>
            <th style="text-align:center">22,03%</th>
            <th style="text-align:center">20,54%</th>
            <th style="text-align:center">23,00%</th>
            <th style="text-align:center">22,71%</th>
            <th style="text-align:center">19,36%</th>
            <th style="text-align:center">15,17%</th>
        </tr>
        <tr>
            <th style="text-align:center"><em>&beta;</em></th>
            <th style="text-align:center">0,89</th>
            <th style="text-align:center">0,63</th>
            <th style="text-align:center">0,46</th>
            <th style="text-align:center">1,49</th>
            <th style="text-align:center">1,15</th>
            <th style="text-align:center">1,00</th>
        </tr>
        <tr>
            <th style="text-align:center"><em>S</em></th>
            <th style="text-align:center">13,20</th>
            <th style="text-align:center">13,41</th>
            <th style="text-align:center">18,28</th>
            <th style="text-align:center">9,58</th>
            <th style="text-align:center">7,45</th>
            <th style="text-align:center">7,38</th>
        </tr>
        <tr>
            <td style="text-align:center" colspan="7">Fonte: Elaboração própria</td>
        </tr>
    </tfoot>
</table>

|<span id="graphic5">Gráfico 5</span> – Retornos dos modelos vs Retornos do Ibovespa|
|:---:|
|![Gráfico 5](https://cdn.jsdelivr.net/gh/rodrigo-cl-porto/Valuation-DFC-TOPSIS-Entropia/docs/assets/graphic5.png)|
|Fonte: Elaboração própria|

Pelos resultados obtidos, é possível ver que o modelo TOPSIS Entropia foi o que mais teve êxito em superar o Ibovespa, batendo o seu retorno em 6 dos 8 anos do período simulado, o que indicou ser o modelo mais adequado para o investidor que vise ganhos acima do mercado consistentes. Infelizmente, o mesmo não pôde ser concluído para o modelo FCD-TOPSIS Entropia, originalmente proposto, que só superou o Ibovespa em metade dos anos, o que não foi o suficiente para concluir se ele é eficaz em bater os retornos do mercado com consistência no longo prazo. O mesmo resultado inconclusivo foi encontrado para o FCD-TOPSIS, sem o método da Entropia. Curiosamente, os modelos que utilizaram os métodos separadamente (apenas o FCD ou o apenas o TOPSIS), obtiveram uma eficácia maior do que quando os dois foram empregados conjuntamente, superando o mercado em 5 dos 8 anos. Porém, essa pequena diferença não possibilitou concluir se estes modelos mais simples são mais eficazes no longo prazo do que os que aplicam ambos.

No entanto, apesar dos resultados inconclusivos quanto à eficácia de alguns modelos, foi possível verificar que todos os modelos de _valuation_ testados para o período de 2016 a 2023 obtiveram rendimentos total e médio maiores do que os do Ibovespa, com 3 deles sendo menos sensíveis às variações do mercado ($\beta \lt 1$). Do menos rentável para o mais rentável, temos TOPSIS, FCD, FCD-TOPSIS Entropia, TOPSIS Entropia e FCD-TOPSIS. Ou seja, dos modelos que empregaram o TOPSIS, 3 deles conseguiram superar o _backtest_ de controle FCD, com 2 deles tendo um $\beta$ menor do que o grupo de controle.

Já ao analisar o índice Sharpe, viu-se que todos os _backtests_ obtiveram um desempenho melhor na relação risco-retorno do que o Ibovespa, sendo o FCD-TOPSIS o que mais obteve rentabilidade excessiva por unidade de risco ($S=18,28$), o que era esperado já que foi o que obteve a maior rentabilidade com o menor . Além disso, o FCD-TOPSIS e FCD-TOPSIS Entropia obtiveram melhor desempenho do que as duas ferramentas de avaliação separadamente, o que pode indicar uma relevante constribuição do TOPSIS em otimizar o binômio risco-retorno quando aplicado em conjunto com o FCD.

O TOPSIS Entropia, apesar de ter sido o modelo mais eficaz, foi o segundo mais rentável e o mais arriscado de todos ($\beta=1,49$), além de ter sido o segundo menos eficiente ($S=9,58$), indicando um possível custo de compensação ao querer buscar a carteira que bate com consistência os ganhos do mercado anualmente. E comparando este modelo com o TOPSIS, e o modelo FCD-TOPSIS Entropia com FCD-TOPSIS, não foi possível chegar uma conclusão sobre a contribuição da definição dos pesos dos critérios pelo método da Entropia para a rentabilidade ou eficiência da carteira. Pois, ao aplicar a Entropia no TOPSIS, há um ganho de 3,35 pontos percentuais na rentabilidade média anual e 2,13 unidades de rentabilidade por unidade de risco no $S$; entretanto, há uma perda de 2,46 pontos percentuais na rentabilidade média anual e de 4,87 no $S$ quando a Entropia é aplicada ao FCD-TOPSIS. Já quanto ao risco, viu-se que, em ambos os casos, a Entropia acabou tornando as carteiras mais arriscadas. Essas comparações feitas aos pares de modelos com e sem Entropia indicam que considerar apenas o valor informacional dos indicadores fundamentalistas das empresas por setor não garente que a eficiência da carteira se eleve.