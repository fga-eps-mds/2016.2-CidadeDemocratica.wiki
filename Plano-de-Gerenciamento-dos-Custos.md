Histórico de Revisão

| Data       | Versão | Modificação | Autor         |
|------------|--------|-------------|---------------|
| 08/09/2016 | 0.1    | Criação     |Matheus Godinho  |
| 08/09/2016 | 0.2    | Revisão     |Marco William   |


***

#Sumário 

[1. Objetivo](#1-objetivo)

[2. Ferramentas Utilizadas](#2-ferramentas-utilizadas)

[3. Método de gerenciamento dos custos](#3-método-de-gerenciamento-dos-custos)

>[3.1 Estimar os custos](#31-estimar-os-custos)

>>[3.1.1 Recursos Humanos](#311-recursos-humanos)

>>>[3.1.1.1 Integrantes](#3111-integrantes)

>>>[3.1.1.2 Custo médio por aluno/hora](#3112-custo-médio-por-aluno/hora)

>>>[3.1.1.3 Custo total do projeto (CTP)](#3113-custo-total-do-projeto-(ctp))

>>>[3.1.1.4 Custo total de Recursos Humanos](#3114-custo-total-de-recursos-humanos)

>>[3.1.2 Equipamentos e Serviços](#312-equipamentos-e-serviços)

>[3.2 Determinar o orçamento](#3-2-determinar-o-orçamento)

>[3.3 Monitorar os custos](#33-monitorar-os-custos)

>[3.4 Controlar os custos](#34-controlar-os-custos)



#1. Objetivo
Apresentar como serão abordados os elementos necessários para o gerenciamento de custos de um projeto através de uma adaptação do sugerido pelo PMBOK, que neste projeto o gerenciamento está associado  a estimativa de custos, determinar um orçamento e o controle de custos. Serão abordadas as técnicas e ferramentas utilizadas para garantir a gerência dos custos e também as metodologias que foram seguidas.

#2. Ferramentas Utilizadas
* Gantter
* Google Drive

#3 Método de gerenciamento dos custos
Para realizar o controle será executada a metodologia sugerida no PMBOK para o melhor controle, que é baseada no processo com as seguintes atividades:
* **Estimar os custos:** evidenciar os custos dos recursos necessários para executar as atividades do projeto.
* **Determinar o orçamento:** determinar os custos estimados das atividades para estabelecer uma linha inicial do custo do projeto.
* **Controlar os custos:** monitorar o status do projeto para entender a situação do projeto e as medidas necessárias.

##3.1 Estimar os custos

Estimar os Custos tem como objetivo desenvolver uma estimativa dos custos dos recursos necessários para executar as atividades do projeto. Então para determinar esse valor, deverá ser identificado o custo de todos os equipamentos, recursos, salários e outros recursos que possam agregar valor ao projeto.

###3.1.1 Recursos Humanos

####3.1.1.1 Integrantes

Deverá ser calculado o custo do trabalho de todos os integrantes, considerando-os como iguais profissionais/alunos, Engenheiros de Software. O tamanho do time é constituído por **9 integrantes**, sendo 4 estudantes da disciplina de MDS e 5 estudantes da disciplina de GPP.

####3.1.1.2 Custo médio por aluno/hora

De acordo com o Relatório de Gestão [1] do ano de 2015 da Universidade de Brasília , o custo anual de um aluno de Engenharia da FGA no ano de 2015 foi de R$ 11.020,00. Considerando que o curso de graduação em Engenharia de Software possui 240 créditos previstos em um período de 5 anos, e que cada crédito corresponde à 15 horas/aula. Chegamos ao total de 3600 horas para a realização do curso em 5 anos, totalizando assim, **720 horas anuais**. Dessa forma, dividindo-se o custo anual de um aluno pelo número de horas anuais, chegamos ao custo por hora de um aluno de Engenharia de Software, que resulta em, aproximadamente, **R$ 15,30 /h**.

####3.1.1.3 Custo total do projeto (CTP)
Para realizar o cálculo do tempo total do projeto, irá se considerar a separação do desenvolvimento do projeto em releases e interações, após isso estimar o custo de cada uma das iterações dentro das releases através das estimativas em horas, em seguida, realizar o calculo através do valor médio do integrante com o tempo de projeto.

####3.1.1.4 Custo total de Recursos Humanos

Assim, o Custo Total de Recursos Humanos do Projeto é:

CTRH = CTP x Número de integrantes


###3.1.2 Equipamentos e Serviços

Para realizar o calculo de equipamentos e serviços no projeto deverá ser avaliado e somado os custos de cada um dos tópicos apresentados abaixo:
* Custo com Aparatos Tecnológicos
* Custo com Internet
* Custo com Energia Elétrica
* Custo com Hospedagem do Projeto

#3.2 Determinar o orçamento

Determinar o orçamento agrega os custos estimados das atividades para estabelecer uma linha de base. Foi utilizada a técnica PERT (Program Evaluation and Review Techinique) para estabelecer a duração de todas as atividades, e com base na duração foi calculado o custo de uma atividade multiplicando o valor em horas da atividade pelo custo de trabalho de um estudante por hora.

#3.3 Monitorar os custos
Tem como objetivo acompanhar o status do projeto para atualizar o orçamento e gerenciar alterações na linha de base dos custos. Neste projeto será analisado o valor agregado e suas métricas:

* **BCWS (Budgeted Cost of Work Scheduled)**: é o custo que foi planejado para as atividades a serem entregues até determinado momento do projeto.	

* **ACWP (Actual Cost of Work Performed)**: é o custo verdadeiro das atividades que já foram realizadas até determinado momento do projeto.

* **BCWP (Budgeted Cost for Work Performed)**: é o valor agregado, ou seja o valor que de fato foi realizado em um período.
**BCWP = BCWS * (% de conclusão das atividades)**

* **CV (Cost Variance)**: é uma medida de desempenho em termos de custo. Um valor maior que zero indica que o projeto tem um bom desempenho

* **CPI  (Cost Performance Index)**: é o índice responsável pelo desempenho dos custos do projeto. É dado pela formula:  **CPI = BCWP / ACWP**.

Para análise deste índice é necessário observar o comportamento do seu valor, sendo que se **CPI > 1** foi gasto um valor menor do que o planejado, se **CPI = 1** foi gasto o mesmo que o planejado e se **CPI < 1** foi gasto mais do que o planejado.

#3.4 Controlar os custos

Deverá ser avaliado o comportamento do CPI, e de acordo com esse comportamento tomar as seguintes atitudes apresentadas:

CPI > 1
* Avaliar alteração para aumentar o escopo dentro prazo.
* Avaliar reinvestir o orçamento restante.

CPI < 1
* Avaliar alteração para diminuir o escopo dentro prazo.
* Avaliar a priorização do escopo restante.
* Avaliar alteração para aumentar o orçamento.
