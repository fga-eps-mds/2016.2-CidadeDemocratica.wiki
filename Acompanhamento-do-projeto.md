Neste tópico será descrito como foram utilizados todas as ferramentas e métodos de acompanhamento do projeto e como foram tomadas as decisões baseadas em cima desses dados.

# Burndown

É um relatório de sprint onde é possível rastrear quanto trabalho resta em uma lista de pendências de sprint, entender a rapidez com que a equipe concluiu as tarefas dentro do período da sprint e prever quando a equipe atingirá as metas do sprint. 
Com o burndown é possível compreender o comportamento de desenvolvimento da equipe e como ela está trabalhando de acordo com o as tarefas que foram definidas, podendo observar se estão muito grandes ou em um tamanho ideal.

# Velocity

É um indicador levantado ao final de cada sprint que determina quanto de trabalho um equipe é capaz de entregar em um período, é levantado de acordo com a média dos pontos entregues em cada uma das sprints que já foram concluídas. 
O velocity é importante para auxiliar o planejamento de uma sprint que irá começar e também selecionar as US que serão selecionadas para garantir a capacidade de entrega do time para a sprint.

# Quadro de Conhecimentos

No quadro de conhecimento foram selecionadas capacidades abordadas como necessárias para o desenvolvimento do projeto, separando o conhecimento por membro do time e classificando de acordo com o nível de domínio do membro por tema, no momento final de cada uma das sprints.
Com o quadro de conhecimento é possível realizar uma melhor separação das tarefas entre os membros do time, sempre visando os mais capacitados para garantir uma melhor entrega, como também aqueles com um menor conhecimento dentro do tema abordado, para que possa realizar um pareamento e evoluir suas capacidades, assim desenvolvendo o conhecimento através de todos os membros ao longo do tempo.
É possível observar esses resultados de acordo com a evolução de cada um dos membros ao longo de todo o projeto e assim planeja-lo melhor, tanto para um melhor desenvolvimento do produto quanto da equipe.

# Quadro de Pareamento

No quadro de pareamento serão selecionados os membros com capacidades abordadas como necessárias para o desenvolvimento de determinadas tarefas, buscando o melhor desenvolvimento de uma tarefa, como também a troca de conhecimento entre os membros.
Foram utilizadas duas abordagens neste projeto: 
1. Selecionar as duplas previamente: onde de acordo com a capacidade necessária para desenvolver uma tarefa, selecionava-se os membros com maior e menor conhecimento para desenvolve-la de acordo com a disponibilidade.
2. Devido a problema de horários foi definida que a escolha de pareamento fosse livre durante a sprint para melhorar essa falta tempo dos membros e buscando evitar gargalos por esse motivo.

_Apesar de disponibilidade ter sido um problema, deixar a escolha livre acabou acarretando a não realização dos pareamentos e o time acabou se dispersando, sendo assim a primeira escolha foi mantida após a falha desta abordagem._

# Cobertura de Código

Representa a quantidade de código testado dentro do projeto, que evidencia uma segurança maior quanto ao atendimento da proposta de uma tarefa. O valor de cobertura foi utilizado avaliar a conclusão de entregas realizadas e assegurar que estão cumprindo o que foi proposto por critérios pré-definidos.

# Métricas

Foram utilizadas duas abordagens de coleta de métricas durante o projeto:

**1. Codebeat:**
Essa ferramenta foi a responsável por levantar métricas de qualidade estática de código, onde era verificado diversos parâmetros técnicos da utilização da linguagem de forma correta, boas práticas de escrita de código voltadas para o desempenho.


**2. Codacy:**
Essa ferramenta foi a responsável por levantar métricas também de qualidade estática de código, onde era verificado o estilo do código, sua compatibilidade, segurança e utilização de código. Buscando uma evolução de padronização e boas técnicas de escrita do código.


A resposta dessa ferramenta era uma lista de diversos erros encontrados e uma nota que resumia esses erros.
Em cima destas métricas era estudado ao começo de cada uma das sprints a capacidade de refatoração do projeto, buscando pontos onde era possível evoluir a qualidade do código gerado.
