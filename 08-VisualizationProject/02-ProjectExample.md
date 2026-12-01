# **Projeto de Visualização de Dados: Análise e Redistribuição de Funcionários do Metrô de São Paulo**

Estudo de caso acadêmico | Linhas Azul e Vermelha | Base simulada 2026

## **Fonte de dados e contexto de negócio**

O projeto utiliza a planilha **[Operacional Simulado 2026](../anexos/Operacional%20Simulado%202026.csv)**, que apresenta dados de movimentação de passageiros e quantitativos de funcionários das áreas de Limpeza e Segurança nas estações das linhas Azul e Vermelha do Metrô de São Paulo.

O objetivo é avaliar se a distribuição dos funcionários é proporcional à demanda de passageiros e identificar oportunidades para melhorar a alocação das equipes.

A planilha é uma **base simulada para fins didáticos**. Portanto, seus resultados não devem ser interpretados como diagnósticos oficiais da operação do Metrô.

Panorama geral da base de dados

Estações distintas

# **38**

Passageiros/dia

# **2.328.000**

Funcionários de Limpeza

# **1.330**

Funcionários de Segurança

# **1.184**

**Efetivo operacional total**

## **2.514**

### **Problema de negócio**

Uma estação que recebe muitos passageiros, mas dispõe de poucos funcionários, pode apresentar maior pressão sobre as equipes, maiores dificuldades de manutenção e riscos de deterioração na qualidade do serviço.

Por outro lado, estações com menor demanda e um efetivo relativamente elevado podem representar oportunidades de realocação.

O desafio consiste em **reduzir as diferenças de carga de passageiros por funcionário sem aumentar o efetivo total disponível**.

## **Perguntas analíticas**

**Pergunta 1 — Diagnóstico:** Quais são as estações que apresentam maior desequilíbrio entre o volume de passageiros transportados e a quantidade de funcionários disponíveis?

**Pergunta 2 — Proposição:** Como redistribuir os funcionários de Limpeza e Segurança para obter uma alocação proporcional à demanda de passageiros, mantendo o efetivo total existente?

Para tornar as visualizações mais objetivas, o estudo apresenta as cinco estações de maior movimentação de cada linha. A redistribuição, entretanto, é calculada sobre todas as 38 estações, evitando distorções causadas pela análise de apenas parte da rede.

A estação **Sé**, compartilhada pelas duas linhas, aparece em ambas as visualizações, mas seus passageiros e funcionários são contabilizados uma única vez nos totais e na redistribuição global.

## **Resposta à pergunta 1 — Identificação dos desequilíbrios**

### **Metodologia**

A medida utilizada é a **quantidade de passageiros por funcionário**:

$$
[I_i=\frac{P_i}{L_i+S_i}]
$$


$$
x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}
$$

Onde:

$$(P_i): passageiros por dia na estação.$$
$$(L_i): funcionários de Limpeza.$$
$$(S_i): funcionários de Segurança.$$
$$(I_i): carga diária de passageiros por funcionário.$$

A média global é:
$$
[ I\_{\text{médio}}=\frac{2.328.000}{2.514}\approx 926 ]
$$
Um indicador acima de 926 representa maior carga relativa por funcionário em comparação com a média da rede simulada.

### **Visualização 1 — Passageiros por funcionário**

Gráfico comparativo de passageiros por funcionário nas linhas Azul e Vermelha

![alt text](images/08-02-01.png)



### **Resultados encontrados**

| Linha    | Estação              | Passageiros/dia | Funcionários | Passageiros/func. |
| -------- | -------------------- | --------------- | ------------ | ----------------- |
| Vermelha | Sé\*                 | 405.000         | 93           | 4.355             |
| Vermelha | Tatuapé              | 150.000         | 97           | 1.546             |
| Vermelha | Barra Funda          | 120.000         | 56           | 2.143             |
| Vermelha | Brás                 | 100.000         | 70           | 1.429             |
| Vermelha | Corinthians-Itaquera | 100.000         | 96           | 1.042             |
| Azul     | Sé\*                 | 405.000         | 93           | 4.355             |
| Azul     | Luz                  | 100.000         | 76           | 1.316             |
| Azul     | Santa Cruz           | 75.000          | 87           | 862               |
| Azul     | Jabaquara            | 70.000          | 55           | 1.273             |
| Azul     | Santana              | 60.000          | 88           | 682               |

\* A Sé aparece em ambas as linhas, mas os valores apresentados são da estação inteira, sem duplicação no cálculo global. Para selecionar as cinco estações de cada linha, metade de sua demanda foi atribuída a cada linha. Empates foram resolvidos por ordem alfabética.

### **Interpretação da primeira resposta**

A estação **Sé apresenta o maior desequilíbrio relativo** entre as estações selecionadas, com aproximadamente 4,7 vezes a média de passageiros por funcionário.

Na Linha Vermelha, a Barra Funda também merece atenção, apresentando 2.143 passageiros por funcionário. Na Linha Azul, a Luz apresenta 1.316 passageiros por funcionário.

Santa Cruz e Santana ficam abaixo da referência global, indicando menor carga proporcional. Isso não significa necessariamente que tenham equipes excedentes, pois a demanda de passageiros não é o único fator de dimensionamento.

**Justificativa da visualização:** o gráfico de barras horizontais permite comparar estações com nomes extensos, identificar diferenças de magnitude e visualizar rapidamente quais ultrapassam a média. A linha de referência facilita o reconhecimento das maiores pressões operacionais.

## **Resposta à pergunta 2 — Redistribuição proporcional**

### **Metodologia**

A proposta utiliza a participação percentual de cada estação na demanda global para calcular o efetivo teórico de cada atividade.

Para Limpeza:
$$
[ L_i^{*}=\frac{P_i}{P\_{\text{total}}}\times 1.330 ]
$$

Para Segurança:

$$[ S_i^{*}=\frac{P_i}{P\_{\text{total}}}\times 1.184 ]
$$
O efetivo proposto é:
$$
[ F_i^{*}=L_i^{*}+S_i^{*} ]
$$
E a variação de funcionários é:
$$
[ \Delta F_i=F_i^{*}-(L_i+S_i) ]
$$
O cálculo é aplicado às 38 estações. As vagas são arredondadas pelo método dos maiores restos, conservando exatamente os totais de 1.330 funcionários de Limpeza e 1.184 de Segurança.

### **Visualização 2 — Efetivo atual versus proposto**

Gráfico de redistribuição dos funcionários nas linhas Azul e Vermelha

![alt text](images/08-02-02.png)

Existem outras formas de visualização do mesmo cenário que podem ser consultadas em:

[Gráfico de barras limpeza e seguranca](images/08-02-03.png)

[Small multiples linha azul limpeza e seguranca](images/08-02-04.png)

[Small multiples linha Vermelha limpeza e seguranca](images/08-02-05.png)

[Dispersão funcionarios linha azul](images/08-02-06.png)

[Dispersão funcionarios linha vermelha](images/08-02-07.png)

[Heatmap de redistribuicao do metrô](images/08-02-08.png)

[Dumbbell atual vs sugerido para o metrô](images/08-02-09.png)

[Barras divergentes linha azul](images/08-02-10.png)

[Barras divergentes linha vermelha](images/08-02-11.png)

[Slopechart linha azul](images/08-02-12.png)

[Slopechart linha vermelha](images/08-02-13.png)

### **Resultados da redistribuição**

| Linha    | Estação              | Atual | Proposto | Variação |
| -------- | -------------------- | ----- | -------- | -------- |
| Vermelha | Sé\*                 | 93    | 437      | +344     |
| Vermelha | Tatuapé              | 97    | 162      | +65      |
| Vermelha | Barra Funda          | 56    | 130      | +74      |
| Vermelha | Brás                 | 70    | 108      | +38      |
| Vermelha | Corinthians-Itaquera | 96    | 108      | +12      |
| Azul     | Sé\*                 | 93    | 437      | +344     |
| Azul     | Luz                  | 76    | 108      | +32      |
| Azul     | Santa Cruz           | 87    | 81       | -6       |
| Azul     | Jabaquara            | 55    | 76       | +21      |
| Azul     | Santana              | 88    | 64       | -24      |

\* A Sé é uma única estação e recebe apenas uma alocação de 437 funcionários. Seu registro é repetido para comparação visual, não para somatório.

### **Interpretação da segunda resposta**

A distribuição proporcional aponta uma necessidade teórica de ampliar significativamente as equipes da Sé, passando de 93 para 437 funcionários. Barra Funda e Tatuapé também receberiam reforços.

Em contrapartida, o modelo propõe reduções em Santa Cruz e Santana, pois essas estações possuem menos passageiros por funcionário em relação à distribuição proporcional.

O aspecto fundamental é que **não são criadas novas vagas**: todas as alterações são compensadas por reduções e aumentos calculados no conjunto completo das estações.

**Justificativa da visualização:** o gráfico de barras agrupadas permite comparar diretamente o cenário atual e a proposta para cada estação. Os números de variação indicam onde o modelo prevê reforços ou reduções de equipes.

### **Limitações do modelo**

Este é um **cenário teórico de proporcionalidade**, e não uma redistribuição operacional pronta para execução. A necessidade real de funcionários depende de fatores adicionais, como horários de pico, tamanho das estações, quantidade de acessos, turnos, requisitos mínimos de segurança, áreas de limpeza e complexidade operacional.

Por isso, o aumento expressivo calculado para a Sé deve ser interpretado como evidência do desequilíbrio da base simulada, não como uma quantidade comprovadamente necessária de funcionários.

## **Conclusão do projeto**

As duas visualizações respondem a questões complementares do processo de tomada de decisão.

A primeira é **diagnóstica**: identifica onde existe maior carga de passageiros em relação ao efetivo disponível.

A segunda é **prescritiva, em caráter exploratório**: demonstra como seria possível distribuir os mesmos recursos segundo um critério matemático uniforme.

O projeto também evidencia a diferença entre uma solução matematicamente equilibrada e uma solução operacionalmente viável. A primeira pode ser construída a partir dos dados disponíveis; a segunda exige considerar restrições de negócio e segurança.
