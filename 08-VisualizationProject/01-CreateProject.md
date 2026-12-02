# **Prática de construção de projetos de visualização de dados**

Um projeto de visualização de dados deve ser compreendido como um processo de investigação, análise e comunicação, cujo objetivo é transformar dados disponíveis em conhecimento relevante para a tomada de decisão.

A construção de gráficos não deve ser o ponto de partida do projeto, mas uma consequência da compreensão dos dados, do contexto do negócio, das perguntas formuladas e das evidências encontradas durante o processo analítico.

Propomos uma metodologia estruturada em **oito etapas**, que pode ser utilizada tanto em projetos acadêmicos quanto em projetos corporativos, integrando conceitos de análise exploratória de dados, tarefas analíticas, percepção visual e Storytelling com Dados.

## **Visão geral da metodologia**

![alt text](images/08-01-01.png)

O processo é iterativo: descobertas realizadas durante a análise podem exigir a revisão das variáveis, das perguntas e das fontes de dados.

As oito etapas podem ser organizadas em quatro grandes dimensões:

| Dimensão         | Etapas | Objetivo                                      |
| ---------------- | ------ | --------------------------------------------- |
| Compreensão      | 1 e 2  | Conhecer os dados e seu potencial             |
| Contextualização | 3 e 4  | Relacionar os dados aos problemas do negócio  |
| Investigação     | 5 e 6  | Produzir evidências e representações visuais  |
| Comunicação      | 7 e 8  | Transformar evidências em conhecimento e ação |

Para demonstrar a aplicação prática da metodologia, utilizarei como exemplo o cenário de distribuição das equipes de limpeza e segurança entre as estações do Metrô, considerando o volume de passageiros e os indicadores operacionais.

## **Etapa 1 — Compreensão das fontes de dados**

*Data Understanding*

### **Objetivo**

Conhecer a origem, a estrutura, a abrangência, a qualidade e as limitações dos dados disponíveis antes de iniciar qualquer investigação analítica.

Nesta etapa, o profissional deve compreender não apenas quais dados estão disponíveis, mas também como foram produzidos e o que efetivamente representam.

### **Atividades práticas**

- Identificar as fontes de dados disponíveis.
- Compreender o processo de geração e coleta dos dados.
- Identificar o período de abrangência.
- Identificar a granularidade dos registros.
- Verificar a existência de dados ausentes, duplicados ou inconsistentes.
- Identificar relacionamentos entre diferentes fontes.
- Avaliar a confiabilidade e a representatividade dos dados.
- Identificar restrições de acesso, privacidade e utilização.

### **Instrumento de trabalho: inventário de fontes de dados**

| Fonte de dados         | Conteúdo                            | Granularidade | Periodicidade | Origem               |
| ---------------------- | ----------------------------------- | ------------- | ------------- | -------------------- |
| Demanda operacional    | Volume de passageiros               | Estação       | Diária        | Sistema operacional  |
| Recursos humanos       | Funcionários de limpeza e segurança | Estação       | Mensal        | Sistema de RH        |
| Pesquisa de satisfação | Indicadores de satisfação           | Estação       | Trimestral    | Pesquisa de opinião  |
| Cadastro de estações   | Identificação, localização e linha  | Estação       | Sob demanda   | Cadastro corporativo |

*Exemplo ilustrativo de inventário, não necessariamente correspondente às fontes reais do Metrô.*

### **Perguntas orientadoras**

- O que cada registro representa?
- Os dados representam a realidade atual do negócio?
- As fontes utilizam os mesmos critérios de identificação?
- Os períodos de observação são compatíveis?
- Existem informações importantes que não estão disponíveis?
- Os dados são reais, estimados ou simulados?

### **Entregável**

Documento de inventário das fontes de dados, acompanhado de um diagnóstico preliminar de qualidade e limitações.

**Critério de conclusão:** compreender o que os dados representam e estabelecer até que ponto são confiáveis para a análise.

## **Etapa 2 — Identificação e mapeamento das variáveis**

*Data Mapping*

### **Objetivo**

Identificar as variáveis relevantes, compreender suas características e estabelecer seu potencial de utilização no processo analítico.

Nem todas as variáveis disponíveis possuem a mesma importância para um determinado problema. A seleção deve considerar tanto suas propriedades estatísticas quanto seu significado para o negócio.

![alt text](images/08-01-02.png)

### **Atividades práticas**

- Classificar as variáveis quanto à sua natureza: quantitativa, qualitativa, temporal, espacial ou relacional.
- Identificar dimensões e medidas.
- Identificar unidades de medida e escalas.
- Avaliar cardinalidade e distribuição.
- Identificar possíveis relacionamentos entre variáveis.
- Identificar variáveis que podem ser calculadas a partir das existentes.
- Identificar variáveis necessárias, mas indisponíveis.

### **Instrumento de trabalho: dicionário de dados analítico**

| Variável                    | Classificação         | Papel analítico | Aplicação                           |
| --------------------------- | --------------------- | --------------- | ----------------------------------- |
| Estação                     | Qualitativa nominal   | Dimensão        | Identificação e agrupamento         |
| Linha                       | Qualitativa nominal   | Dimensão        | Segmentação                         |
| Passageiros/dia             | Quantitativa discreta | Medida          | Avaliação da demanda                |
| Funcionários de limpeza     | Quantitativa discreta | Medida          | Avaliação de recursos               |
| Funcionários de segurança   | Quantitativa discreta | Medida          | Avaliação de recursos               |
| Índice de satisfação        | Quantitativa          | Indicador       | Avaliação da percepção dos usuários |
| Passageiros por funcionário | Quantitativa derivada | Indicador       | Avaliação da carga operacional      |
| Efetivo proposto            | Quantitativa derivada | Medida          | Simulação de cenários               |
| Variação do efetivo         | Quantitativa derivada | Medida          | Avaliação da redistribuição         |

### **Entregável**

Dicionário de dados analítico contendo a descrição, classificação, relevância e possíveis aplicações das variáveis.

**Critério de conclusão:** identificar quais variáveis podem contribuir para a compreensão do problema e quais relações podem ser investigadas.

## **Etapa 3 — Aproximação da realidade do negócio**

*Business Understanding*

### **Objetivo**

Compreender o ambiente no qual os dados estão inseridos, identificando os processos, objetivos, problemas, necessidades e restrições do negócio.

Esta etapa é fundamental porque uma análise pode ser matematicamente correta e, ao mesmo tempo, operacionalmente inadequada.

Por exemplo, distribuir funcionários exclusivamente com base no volume de passageiros pode parecer uma solução racional, mas desconsiderar o tamanho das estações, seus horários de funcionamento, suas instalações e suas necessidades mínimas de atendimento.

### **Atividades práticas**

- Compreender o modelo de negócio e seus processos.
- Identificar os principais stakeholders.
- Identificar os objetivos estratégicos e operacionais.
- Compreender os indicadores utilizados pelo negócio.
- Identificar problemas, oportunidades e restrições.
- Identificar as decisões que poderão ser influenciadas pelo projeto.
- Validar interpretações com especialistas do domínio.

### **Instrumento de trabalho: matriz de contexto do negócio**

| Elemento              | Exemplo aplicado ao Metrô                              |
| --------------------- | ------------------------------------------------------ |
| Contexto              | Operação de uma rede de transporte metroviário         |
| Problema              | Possível desequilíbrio na distribuição de funcionários |
| Objetivo estratégico  | Melhorar a qualidade dos serviços                      |
| Objetivo operacional  | Distribuir melhor os recursos disponíveis              |
| Stakeholders          | Gestores operacionais, passageiros e funcionários      |
| Indicadores           | Demanda, efetivo, satisfação e carga operacional       |
| Restrição financeira  | Manutenção do efetivo total                            |
| Restrição operacional | Quantidade mínima de funcionários por estação          |
| Decisão esperada      | Avaliar a necessidade de redistribuição das equipes    |

### **A interseção entre dados e negócio**

![alt text](images/08-01-03.png)

O projeto encontra seu maior potencial na interseção entre aquilo que o negócio precisa conhecer e aquilo que os dados permitem investigar.

### **Entregável**

Documento de contextualização do negócio, contendo os objetivos, problemas, restrições e decisões esperadas.

**Critério de conclusão:** compreender por que o projeto é necessário e qual valor poderá gerar.

## **Etapa 4 — Identificação das perguntas de negócio**

*Business Questions and Hypothesis Formulation*

### **Objetivo**

Transformar necessidades, problemas e oportunidades do negócio em perguntas que possam ser investigadas por meio dos dados disponíveis.

Uma boa pergunta analítica deve ser relevante para o negócio, objetiva, investigável, associada a evidências e, preferencialmente, capaz de orientar uma decisão.

### **Classificação das perguntas**

| Natureza     | Pergunta fundamental      | Exemplo                                                   |
| ------------ | ------------------------- | --------------------------------------------------------- |
| Descritiva   | O que está acontecendo?   | Quantos funcionários existem em cada estação?             |
| Comparativa  | Quais são as diferenças?  | Quais estações possuem maior efetivo?                     |
| Diagnóstica  | Por que está acontecendo? | Quais fatores podem explicar as diferenças de satisfação? |
| Exploratória | Quais padrões existem?    | Existe relação entre demanda e satisfação?                |
| Preditiva    | O que poderá acontecer?   | Como a demanda poderá evoluir?                            |
| Prescritiva  | O que deveria ser feito?  | Como redistribuir os funcionários?                        |
| Avaliativa   | A intervenção funcionou?  | A redistribuição melhorou os serviços?                    |

### **Relacionamento entre perguntas e dados disponíveis**

| Pergunta de negócio                               | Variáveis necessárias             | Tarefa analítica       | Viabilidade                       |
| ------------------------------------------------- | --------------------------------- | ---------------------- | --------------------------------- |
| Quais estações recebem mais passageiros?          | Estação e passageiros             | Comparação             | Alta                              |
| Como estão distribuídos os funcionários?          | Estação e efetivo                 | Distribuição           | Alta                              |
| Existe proporcionalidade entre demanda e efetivo? | Passageiros e efetivo             | Relação                | Alta                              |
| Existem estações com carga operacional atípica?   | Passageiros por funcionário       | Anomalia               | Alta                              |
| Existe relação entre efetivo e satisfação?        | Efetivo e satisfação              | Relação                | Alta para associação              |
| Como redistribuir os funcionários?                | Demanda e efetivo                 | Comparação e simulação | Condicional                       |
| A redistribuição melhoraria a satisfação?         | Histórico e dados pós-intervenção | Avaliação              | Insuficiente sem dados adicionais |

É importante reconhecer que nem todas as perguntas relevantes podem ser respondidas com os dados disponíveis.

### **Priorização das perguntas**

![alt text](images/08-01-04.png)

As perguntas podem ser priorizadas segundo dois critérios fundamentais: relevância para o negócio e viabilidade analítica.

### **Entregável**

Catálogo priorizado de perguntas de negócio, associado às variáveis necessárias, hipóteses e tarefas analíticas.

**Critério de conclusão:** estabelecer claramente o que será investigado, por qual motivo e com quais dados.

## **Etapa 5 — Investigação e análise aprofundada dos dados**

*Exploratory Data Analysis — EDA*

### **Objetivo**

Investigar como os dados podem responder às perguntas formuladas, utilizando técnicas estatísticas, transformações, cálculos, segmentações e análises exploratórias.

Nesta etapa, os dados deixam de ser apenas registros e passam a constituir evidências.

### **Atividades práticas**

- Realizar a limpeza e preparação dos dados.
- Padronizar unidades e escalas.
- Tratar valores ausentes e duplicidades.
- Realizar agrupamentos e agregações.
- Calcular medidas estatísticas.
- Construir indicadores derivados.
- Investigar relações entre variáveis.
- Identificar padrões, tendências, clusters e outliers.
- Simular cenários alternativos.
- Validar hipóteses, resultados e premissas.

### **Relacionamento entre tarefas analíticas e técnicas**

| Tarefa analítica | Objetivo                            | Técnicas aplicáveis                      |
| ---------------- | ----------------------------------- | ---------------------------------------- |
| Comparação       | Identificar diferenças              | Diferença absoluta, percentual e ranking |
| Evolução         | Identificar mudanças temporais      | Taxa de crescimento e médias móveis      |
| Distribuição     | Compreender a dispersão             | Média, mediana, quartis e desvio padrão  |
| Relação          | Investigar associações              | Correlação e regressão                   |
| Composição       | Compreender a participação no todo  | Proporções e percentuais                 |
| Localização      | Identificar padrões espaciais       | Agregação geográfica e densidade         |
| Hierarquia       | Investigar níveis de organização    | Agregações hierárquicas                  |
| Fluxo            | Compreender movimentações           | Origem, destino e volume                 |
| Anomalia         | Identificar comportamentos atípicos | IQR, Z-score e análise de desvios        |

### **Exemplo de aplicação prática**

**Pergunta de negócio:** como distribuir as equipes de limpeza e segurança proporcionalmente ao volume de passageiros?

Inicialmente, deve-se calcular um indicador de carga operacional:

\\[ C_i=\frac{P_i}{F_i} \\]

Onde:

| Símbolo   | Significado                  |
| --------- | ---------------------------- |
| \\(C_i\\) | Carga operacional da estação |
| \\(P_i\\) | Volume diário de passageiros |
| \\(F_i\\) | Quantidade de funcionários   |

Em seguida, pode-se construir um cenário de distribuição proporcional dos recursos disponíveis.

**Efetivo de limpeza proposto:**

\\[ L_i^{\ast}=\frac{P_i}{P\_{\text{total}}}\times 1330 \\]

**Efetivo de segurança proposto:**

\\[ S_i^{\ast}=\frac{P_i}{P\_{\text{total}}}\times 1184 \\]

**Efetivo total proposto:**

\\[ F_i^{\ast}=L_i^{\ast}+S_i^{\ast} \\]

**Variação do efetivo:**

\\[ \Delta F_i=F_i^{\ast}-(L_i+S_i) \\]

O resultado permite identificar estações que receberiam ou cederiam funcionários segundo o critério de proporcionalidade adotado.

### **Comparação entre cenário atual e proposto**

![alt text](images/08-01-05.png)

### **Validação dos resultados**

Antes de considerar a análise concluída, é necessário verificar se:

- O efetivo total foi preservado após os arredondamentos.
- As estações compartilhadas, como a Sé, foram tratadas corretamente.
- As linhas de totalização foram excluídas das agregações indevidas.
- Os limites operacionais mínimos foram respeitados.
- As premissas utilizadas são coerentes com o negócio.
- As conclusões não confundem correlação com causalidade.

A distribuição proporcional representa um cenário de referência, não necessariamente uma distribuição ótima. Para caracterizá-la como ótima, seria necessário estabelecer uma função objetivo, restrições operacionais e critérios de otimização.

### **Entregável**

Base de dados tratada, memória de cálculo, indicadores derivados, resultados analíticos e documentação das premissas e limitações.

**Critério de conclusão:** possuir evidências suficientes e verificáveis para responder às perguntas selecionadas.

## **Etapa 6 — Seleção e construção das representações visuais**

*Visual Encoding and Design*

### **Objetivo**

Identificar a representação visual mais adequada para comunicar cada resultado analítico, considerando a natureza dos dados, a tarefa analítica, a capacidade perceptiva humana e o público-alvo.

A seleção de um gráfico deve ser orientada pela informação que se pretende comunicar, e não simplesmente pelas funcionalidades da ferramenta disponível.

### **Matriz de seleção de representações visuais**

| Tarefa analítica        | Representações recomendadas                   | Aplicação                          |
| ----------------------- | --------------------------------------------- | ---------------------------------- |
| Comparação              | Barras, dot plot, dumbbell                    | Comparar estações                  |
| Evolução                | Linhas, áreas, slope chart para dois momentos | Avaliar mudanças temporais         |
| Distribuição            | Histograma, boxplot, violin plot              | Investigar dispersão               |
| Relação                 | Scatter plot, bubble chart                    | Identificar associações            |
| Composição              | Barras empilhadas, treemap                    | Demonstrar participação no todo    |
| Localização             | Mapas coropléticos e mapas de símbolos        | Identificar padrões geográficos    |
| Hierarquia              | Treemap, dendrograma, sunburst                | Representar níveis organizacionais |
| Fluxo                   | Sankey, mapas de fluxo                        | Representar movimentações          |
| Anomalia                | Boxplot, scatter plot, heatmap                | Evidenciar desvios                 |
| Multidimensionalidade   | Coordenadas paralelas, matrizes de dispersão  | Investigar múltiplas variáveis     |
| Comparação entre grupos | Small multiples, gráficos facetados           | Comparar segmentos                 |

### **Uma mesma resposta pode ter diferentes representações**

![alt text](images/08-01-06.png)

Considere a necessidade de comparar o efetivo atual e o efetivo proposto de quatro estações, utilizando os mesmos dados ilustrativos da etapa anterior.

Todas as representações anteriores utilizam os mesmos dados, mas estimulam diferentes processos de percepção e interpretação.

### **Critérios para avaliação de uma visualização**

| Critério          | Questão de avaliação                                             |
| ----------------- | ---------------------------------------------------------------- |
| Adequação         | O gráfico responde à pergunta formulada?                         |
| Precisão          | As grandezas estão representadas corretamente?                   |
| Clareza           | A mensagem pode ser compreendida rapidamente?                    |
| Integridade       | As escalas e proporções evitam distorções?                       |
| Carga cognitiva   | Existem elementos desnecessários?                                |
| Acessibilidade    | A visualização pode ser interpretada por pessoas com daltonismo? |
| Hierarquia visual | A informação mais importante recebe destaque?                    |
| Contextualização  | Existem referências, unidades e comparações adequadas?           |
| Consistência      | As cores e convenções são mantidas entre gráficos?               |

### **Visualização exploratória versus explanatória**

Um conceito especialmente importante nesta etapa é a distinção entre visualizações utilizadas para descobrir informações e visualizações utilizadas para comunicar descobertas.

| Aspecto                   | Exploratória                  | Explanatória                         |
| ------------------------- | ----------------------------- | ------------------------------------ |
| Objetivo                  | Descobrir informações         | Comunicar descobertas                |
| Público                   | Analistas                     | Stakeholders                         |
| Quantidade de informações | Potencialmente elevada        | Selecionada                          |
| Interatividade            | Frequentemente elevada        | Conforme a necessidade               |
| Narrativa                 | Ainda em construção           | Definida                             |
| Foco                      | Investigação                  | Comunicação                          |
| Pergunta central          | O que os dados podem revelar? | O que o público precisa compreender? |

### **Entregável**

Conjunto de visualizações selecionadas, acompanhado das justificativas técnicas para sua utilização.

**Critério de conclusão:** cada representação visual deve comunicar de forma clara e precisa a resposta à pergunta que motivou sua construção.

## **Etapa 7 — Construção do Storytelling com Dados**

*Data Storytelling*

### **Objetivo**

Transformar os resultados analíticos e suas representações visuais em uma narrativa coerente, capaz de conduzir o público da compreensão do contexto até uma possível decisão.

O desafio deixa de ser simplesmente apresentar informações e passa a ser organizar essas informações de maneira que produzam significado.

### **Estrutura narrativa recomendada**

![alt text](images/08-01-07.png)

Arco narrativo conceitual: introdução do contexto, desenvolvimento do problema, descoberta central, solução e encaminhamento para uma ação.

| Elemento narrativo | Finalidade                           | Exemplo                                                     |
| ------------------ | ------------------------------------ | ----------------------------------------------------------- |
| Contexto           | Situar o público                     | A rede metroviária atende estações com demandas distintas   |
| Problema           | Estabelecer a necessidade da análise | A distribuição dos recursos pode não acompanhar a demanda   |
| Evidências         | Demonstrar os resultados             | Algumas estações possuem cargas operacionais distintas      |
| Descoberta         | Apresentar o principal insight       | Existe oportunidade de avaliar a redistribuição das equipes |
| Solução            | Apresentar uma alternativa           | Simular a distribuição proporcional dos funcionários        |
| Ação               | Orientar a decisão                   | Validar o cenário e executar um projeto-piloto              |

### **A técnica da Big Idea**

Conforme a abordagem de Cole Nussbaumer Knaflic em *Storytelling with Data*, a compreensão do contexto, a definição da mensagem central, o planejamento da narrativa e a técnica da Three-Minute Story ajudam a organizar a comunicação dos resultados.


A Big Idea deve expressar a mensagem central da apresentação, incluindo sua relevância para o público.

**Exemplo de Big Idea:**

> A redistribuição das equipes de limpeza e segurança, considerando a demanda e as restrições operacionais de cada estação, pode melhorar o equilíbrio da carga de trabalho sem aumentar o efetivo total.

### **A técnica da Three-Minute Story**

O profissional deve ser capaz de apresentar o projeto, suas descobertas e sua recomendação em aproximadamente três minutos, sem depender de detalhes técnicos ou de uma sequência extensa de gráficos.

| Tempo sugerido   | Conteúdo                                |
| ---------------- | --------------------------------------- |
| 0–30 segundos    | Contextualização do negócio             |
| 30–60 segundos   | Apresentação do problema                |
| 60–120 segundos  | Principais evidências e descobertas     |
| 120–150 segundos | Proposta de solução                     |
| 150–180 segundos | Benefícios esperados e ação recomendada |

A divisão de tempo acima é uma sugestão didática de aplicação, e não uma regra estabelecida pela autora.

### **A construção do storyboard**

O storyboard permite organizar previamente a sequência das informações, estabelecendo a função de cada visualização dentro da narrativa.

![alt text](images/08-01-08.png)


### **Entregável**

Big Idea, Three-Minute Story, storyboard e sequência narrativa das visualizações.

**Critério de conclusão:** a sequência das informações deve construir um raciocínio compreensível, no qual cada descoberta contribua para a mensagem central.

## **Etapa 8 — Estratégia de apresentação formal**

*Presentation and Decision-Making*

### **Objetivo**

Definir a melhor estratégia para apresentar os resultados, considerando o perfil da audiência, o ambiente de apresentação, o tempo disponível e a decisão que se pretende apoiar.

### **Identificação do perfil da audiência**

| Público            | Interesse predominante                 | Estratégia de comunicação              |
| ------------------ | -------------------------------------- | -------------------------------------- |
| Executivo          | Resultados, benefícios e decisões      | Comunicação objetiva e síntese         |
| Gestor operacional | Impactos, recursos e execução          | Comparações e recomendações            |
| Técnico            | Métodos, cálculos e confiabilidade     | Detalhamento metodológico              |
| Acadêmico          | Fundamentação e processo investigativo | Argumentação e evidências              |
| Público geral      | Significado e impactos                 | Linguagem acessível e contextualização |

### **Seleção da estratégia de apresentação**

| Estratégia              | Característica                                             | Quando utilizar                  |
| ----------------------- | ---------------------------------------------------------- | -------------------------------- |
| Dedutiva                | Apresenta primeiro a conclusão e depois as evidências      | Reuniões executivas              |
| Indutiva                | Apresenta evidências e conduz à conclusão                  | Apresentações acadêmicas         |
| Problema–solução        | Apresenta o problema, suas consequências e uma alternativa | Projetos de melhoria             |
| Antes–depois            | Compara a situação inicial com um novo cenário             | Projetos de transformação        |
| Comparação de cenários  | Apresenta diferentes alternativas                          | Planejamento e tomada de decisão |
| Exploração interativa   | Permite que a audiência investigue os resultados           | Workshops e dashboards           |
| Narrativa investigativa | Reconstrói o caminho das descobertas                       | Apresentações analíticas         |

### **Estrutura sugerida para uma apresentação formal**

Considerando uma apresentação acadêmica ou corporativa de aproximadamente 20 minutos:

| Slide | Conteúdo                           | Tempo      |
| ----- | ---------------------------------- | ---------- |
| 1     | Título e objetivo do projeto       | 1 min      |
| 2     | Contextualização do negócio        | 2 min      |
| 3     | Caracterização das fontes de dados | 1 min      |
| 4     | Identificação do problema          | 2 min      |
| 5     | Perguntas de negócio               | 1 min      |
| 6     | Metodologia de análise             | 2 min      |
| 7     | Diagnóstico da situação atual      | 2 min      |
| 8     | Principais descobertas             | 3 min      |
| 9     | Proposta de solução                | 2 min      |
| 10    | Comparação entre cenários          | 2 min      |
| 11    | Limitações e recomendações         | 1 min      |
| 12    | Conclusão e chamada para ação      | 1 min      |
|       | **Total**                          | **20 min** |

### **Transformação de títulos descritivos em títulos narrativos**

Um recurso importante consiste em substituir títulos que apenas identificam os dados por títulos que comunicam a conclusão da análise.

| Título descritivo           | Título narrativo                                                     |
| --------------------------- | -------------------------------------------------------------------- |
| Passageiros por estação     | A demanda apresenta diferenças significativas entre as estações      |
| Funcionários por estação    | A distribuição das equipes não acompanha integralmente a demanda     |
| Passageiros por funcionário | Algumas estações apresentam maior carga operacional                  |
| Distribuição proposta       | A redistribuição proporcional permite equilibrar a carga operacional |
| Comparação dos cenários     | O cenário proposto mantém o efetivo total                            |
| Conclusão                   | A redistribuição deve ser validada por meio de um projeto-piloto     |

Esses títulos são exemplos de mensagens possíveis e devem ser utilizados somente quando sustentados pelos resultados da análise.

### **Entregável**

Apresentação formal, roteiro de comunicação, recomendações e proposta de encaminhamento das decisões.

**Critério de conclusão:** o público deve compreender o problema, reconhecer as evidências, interpretar os resultados e identificar as próximas ações.

## **10. Matriz de rastreabilidade do projeto**

Um dos instrumentos mais importantes que Propomos para esta metodologia é a **matriz de rastreabilidade analítica**.

Sua finalidade é estabelecer uma conexão explícita entre a necessidade do negócio, a pergunta formulada, as variáveis disponíveis, a técnica analítica, a representação visual, o insight produzido e a decisão esperada.

| Pergunta de negócio                  | Variáveis                   | Técnica analítica      | Visualização       | Insight investigado         | Decisão                   |
| ------------------------------------ | --------------------------- | ---------------------- | ------------------ | --------------------------- | ------------------------- |
| Onde está concentrada a demanda?     | Estação e passageiros       | Ranking                | Barras ordenadas   | Concentração de passageiros | Priorizar estações        |
| Como os recursos estão distribuídos? | Estação e efetivo           | Comparação             | Barras agrupadas   | Diferenças de alocação      | Revisar distribuição      |
| Existe equilíbrio operacional?       | Passageiros e efetivo       | Razão e dispersão      | Scatter plot       | Desproporcionalidade        | Investigar desequilíbrios |
| Quais estações apresentam desvios?   | Passageiros por funcionário | Análise de anomalias   | Boxplot            | Carga operacional atípica   | Investigar casos críticos |
| Como redistribuir os recursos?       | Demanda e efetivo           | Simulação proporcional | Dumbbell           | Diferenças entre cenários   | Avaliar transferências    |
| Qual o impacto sobre o efetivo?      | Efetivo atual e proposto    | Diferença absoluta     | Barras divergentes | Necessidade de realocação   | Planejar mudanças         |

Essa matriz evita que sejam produzidos gráficos sem propósito analítico, perguntas sem sustentação nos dados ou recomendações sem evidências.

Ela também funciona como um instrumento de documentação e avaliação acadêmica.

## **11. Framework de execução e acompanhamento**

A tabela abaixo consolida as etapas, atividades e entregáveis da metodologia.

| Etapa              | Pergunta fundamental             | Entregável                   |
| ------------------ | -------------------------------- | ---------------------------- |
| 1. Fontes de dados | O que temos disponível?          | Inventário de dados          |
| 2. Variáveis       | O que os dados representam?      | Dicionário analítico         |
| 3. Negócio         | Por que isso é importante?       | Contextualização do negócio  |
| 4. Perguntas       | O que precisamos descobrir?      | Catálogo de perguntas        |
| 5. Análise         | O que os dados demonstram?       | Evidências e resultados      |
| 6. Visualização    | Como representar os resultados?  | Portfólio de visualizações   |
| 7. Storytelling    | Qual história precisamos contar? | Storyboard e narrativa       |
| 8. Apresentação    | Qual decisão queremos apoiar?    | Apresentação e recomendações |

### **Checklist interativo de execução do projeto**

1. Compreensão das fontes de dados
- [ ] Inventariar as fontes de dados
- [ ] Avaliar qualidade e granularidade
- [ ] Documentar limitações

2. Mapeamento das variáveis
- [ ] Elaborar o dicionário de dados
- [ ] Classificar as variáveis
- [ ] Identificar indicadores derivados

3. Compreensão do negócio
- [ ] Identificar objetivos e stakeholders
- [ ] Compreender processos e restrições
- [ ] Definir decisões esperadas

4. Perguntas de negócio
- [ ] Formular perguntas analíticas
- [ ] Avaliar viabilidade e relevância
- [ ] Priorizar perguntas

5. Investigação analítica
- [ ] Preparar os dados
- [ ] Executar análises e cálculos
- [ ] Validar resultados e premissas

6. Representação visual
- [ ] Selecionar os gráficos
- [ ] Construir as visualizações
- [ ] Validar clareza e acessibilidade

7. Storytelling com Dados
- [ ] Definir a Big Idea
- [ ] Construir a Three-Minute Story
- [ ] Elaborar o storyboard

8. Apresentação formal
- [ ] Definir a estratégia de comunicação
- [ ] Preparar a apresentação
- [ ] Validar recomendações e próximas ações

## **14. Síntese conceitual**

A metodologia pode ser sintetizada em uma cadeia de transformação progressiva:

O princípio fundamental da metodologia é que **um projeto de visualização de dados não começa com a escolha de um gráfico e não termina com a sua apresentação.**

Ele começa com a compreensão dos dados e da realidade do negócio, desenvolve-se por meio de perguntas e investigações analíticas, materializa-se em representações visuais e se concretiza quando o conhecimento produzido contribui para uma decisão fundamentada.

O gráfico é um instrumento. A compreensão é o resultado intelectual. A tomada de decisão é a finalidade do processo.