Histórico de Revisão

| Data       | Versão | Modificação | Autor         |
|------------|--------|-------------|---------------|
| 11/09/2016 | 0.1    | Criação     | Marco William   |

***

#Sumário

[1. Problema](#1-problema)

[2. Necessidades](#2-necessidades)

[3. Características](#3-características)

[4. Casos de Uso](#4-casos-de-uso)

[5. Matriz de Rastreabilidade](#5-matriz-de-rastreabilidade)

>[5.1 Matriz Necessidades x Características](#51-matriz-necessidades-x-características)

>[5.2 Matriz Características x Casos de Uso](#52-matriz-características-x-casos-de-uso)

>[5.3 Diagrama de rastreabilidade](#53-diagrama-de-rastreabilidade)

***

#1 Problema
| ID  | Problema                                                  | Afeta                             | O impacto desse problema é                     | Uma solução ideal permitiria                                                     |
|-----|-----------------------------------------------------------|-----------------------------------|------------------------------------------------|----------------------------------------------------------------------------------|
| P01 | Sintetizar os dados coletados pelo Cidade Democrática web | Cidadãos, políticos, organizações | A difícil visualização de alto nível dos dados | Melhor aproveitamento dos dados, apresentando-os de forma organizada e relevante |

#2 Necessidades

| ID  | Necessidade                                                            | Solução atual                                                                    | Solução proposta                                                   |
|-----|------------------------------------------------------------------------|----------------------------------------------------------------------------------|--------------------------------------------------------------------|
| N01 | Estar por dentro das atualizações e criações de propostas, usuários e demais conteúdos. | Acompanhar o site diariamente                                                    | Receber notificações ao acompanhar determinado conteúdo              |
| N02 | Interpretação dos dados gerados pelo sistema                           | Geração de um relatório em formato de planilha                                   | Interpretar os dados através de planilhas e gráficos               |
| N03 | Aumentar o alcance dos conteúdos                                       | Divulgação através de páginas do Cidade Democrática em redes sociais   | Usuário poder compartilhar informações a qualquer momento

#3 Características

| ID  | Característica                                                                                                                     |
|-----|------------------------------------------------------------------------------------------------------------------------------------|
| C01 | O sistema deve disponibilizar em forma de listas as principais informações do sistema, sendo filtradas por relevância e localidade |
| C02 | O sistema deve permitir o compartilhamento de informações por redes sociais                                                        |
| C03 | O sistema deve permitir o acompanhamento  de propostas e localidades através de notificações                                       |
| C04 | O sistema deve gerar gráficos com as principais informações do sistema    

#4 Casos de uso 

| ID   | Caso de Uso           |
|------|-----------------------|
| UC01 | Visualizar Propostas  |
| UC02 | Visualizar Usuários   |
| UC03 | Visualizar Tags       |
| UC04 | Acompanhar Localidade |
| UC05 | Acompanhar Proposta   |
| UC06 | Compartilhar Proposta |
| UC07 | Gerar Relatório       |

#5 Matriz de Rastreabilidade
##5.1 Matriz Necessidades x Características

| C\N | N01 | N02 | N03 |
|:---:|:---:|:---:|:---:|
| C01 |  X  |     |     |
| C02 |     |     |  X  |
| C03 |  X  |     |     |
| C04 |     |  X  |     |

##5.2 Matriz Características x Casos de Uso

| UC\C | C01 | C02 | C03 | C04 |
|:----:|:---:|:---:|:---:|:---:|
| UC01 |  X  |     |     |     |
| UC02 |  X  |     |     |     |
| UC03 |  X  |     |     |     |
| UC04 |     |     | X   |     |
| UC05 |     |     | X   |     |
| UC06 |     | X   |     |     |
| UC07 |     |     |     | X   |

##5.3 Diagrama de rastreabilidade

![Matriz de rastreabilidade](https://github.com/GPP-MDS-2016/ImagensDaWiki/blob/master/Rastreabilidade%20de%20Requisitos-2.png)