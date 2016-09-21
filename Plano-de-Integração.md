Histórico de Revisão

| Data       | Versão | Modificação | Autor         |
|------------|--------|-------------|---------------|
| 19/09/2016 | 1.0    | Versão inicial    | Matheus Godinho |


***

#Sumário
[1 Objetivo](#1-objetivo)

[2 Variáveis do projeto](#2-variáveis-do-projeto)

[3 Controle e Monitoramento das variáveis](#3-controle-e-monitoramento-das-variáveis)

[4 Planos de Gerenciamento](#9-planos-de-gerenciamento)


#1. Objetivo
Este plano tem como o objetivo deixar explícito as relações existentes entre todas as variáveis que serão observadas no projetos, que foram definidas detalhadamente em cada um dos seus respectivos planos, trazendo uma visão prática de como deverá ser abordada a tomada de decisões em todas as iterações do projeto, de acordo com a leitura e entendimento do controle e monitoramento do comportamento de cada uma destas e como será refletido no projeto.

#2. Variáveis do projeto
A lista a seguir evidência as variáveis que serão levantados e observadas ao longo de todas as fases do projeto de acordo com cada uma das áreas de conhecimento abordadas no projeto e sua gerência.

1. **SPI -** índice que determina o status dos prazos do projeto.
1. **CPI -** índice que determina o status dos custos do projeto.
1. **SV -** valor absoluto da relação entre prazo agregado e planejado.
1. **CV -** valor absoluto da relação entre custo agregado e planejado.
1. **Entregas de cronograma -** atividades ordenadas cronologicamente no projeto.
1. **Doc. de Visão -** possui a definição do escopo abordado no projeto.
1. **Rastreabilidade de requisitos -** possui a relação entre as necessidades e as funcionalidades do projeto.
1. **Aquisições -** possui a definição dos materiais a serem adquiridos no projeto.
1. **Métricas de Qualidade -** possui a definição da qualidade do código e produto gerado no projeto.

#3. Controle e Monitoramento das variáveis
Este tópico evidência como deverão ser tratados as ações de acordo com a correlação das variáveis do projeto, mostrando como visualizar um status do projeto como um todo e como refletir mudanças ao longo de todo o planejamento.

**SPI vs CPI ou SV vs CV -** estes dois índices ou seus valores absolutos mostrarão de uma forma abrangente o comportamento de custos e prazos do projeto, sendo a forma mais simples de mensurar o atraso ou adiantamento do projeto, como também o cumprimento do orçamento.
* Custos abaixo e prazo abaixo: será necessário aumentar o tempo de trabalho dentro do projeto para alinhar as expectativas do planejamento e alcançar o objetivo.
* Custos abaixo e prazo acima ou normal: houve um erro de planejamento de custos, sendo pessimista em relação as entregas, poderá ser planejado novamente ou viabilizar um aumento de escopo.
* Custos acima ou normal e prazo abaixo: houve um erro de planejamento de custos, sendo otimista em relação as entregas, poderá ser planejado novamente ou viabilizar uma diminuição de escopo.
* Custos acima ou normal e prazo acima ou normal: o projeto está de acordo com o planejado ou melhor do que o planejado, caso esteja melhor, poderá ser planejado novamente ou viabilizar uma diminuição de escopo.

**Cronograma vs Escopo -** estes dois ítens estão diretamente relacionados, qualquer alteração em um destes, seja em respostas a outros eventos, pedidos do cliente, necessidades emergenciais do projeto, ou natureza da disciplina, será necessária uma avaliação no outro para atentar ao atual planejamento do projeto, onde o cronograma deverá englobar todo o escopo e o escopo deverá respeitar os limites do cronograma.

**Escopo vs Rastreabilidade -** a rastreabilidade dos requisitos do projeto deverá associar as necessidades do cliente com as funcionalidades presentes no sistema, sendo que caso ocorra uma mudança do escopo do projeto, deverá ser evidenciado a resposta dessa mudança nesta rastreabilidade, para alinhar com o cliente um possível não cumprimento de uma necessidade ou a regularidade ainda com a mudança.

**Aquisições vs Custos -** a necessidade de uma nova aquisição deverá responder ao orçamento do projeto, sendo viabilizada ou não de acordo com a disponibilidade do mesmo. Caso ocorra e seja validade uma nova aquisição os custos do projeto deverão ser atualizados.

**Métricas de qualidade -** devido a natureza da disciplinas, o levantamento de métricas será realizado somente uma vez, não sendo possível rastrear os seus impactos ao longo do projeto.