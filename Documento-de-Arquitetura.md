Histórico de revisões

<h1></h1>
<table>
<tbody>
<tr>
<td>
<p>Data</p>
</td>
<td>
<p>Vers&atilde;o </p>
</td>
<td>
<p>Descri&ccedil;&atilde;o</p>
</td>
<td>
<p>Autor</p>
</td>
</tr>
<tr>
<td>
<p>01/09/16</p>
</td>
<td>
<p>1.0</p>
</td>
<td>
<p>Adicionando introdu&ccedil;&atilde;o, representa&ccedil;&atilde;o da arquitetura e metas e descri&ccedil;&atilde;o da arquitetura</p>
</td>
<td>
<p>Andr&eacute;</p>
</td>
</tr>
<tr>
<td>
<p>03/09/16</p>
</td>
<td>
<p>1.1</p>
</td>
<td>
<p> Criando Vis&atilde;o de casos de uso e vis&atilde;o l&oacute;gica</p>
</td>
<td>
<p>Gabriel,</p>
<p>Andr&eacute;,</p>
<p>Guilherme</p>
</td>
</tr>
<tr>
<td>
<p>03/09/16</p>
</td>
<td>
<p>1.2</p>
</td>
<td>
<p>Revisando vis&atilde;o l&oacute;gica</p>
</td>
<td>
<p>Andr&eacute;</p>
</td>
</tr>
<tr>
<td>
<p>04/09/16</p>
</td>
<td>
<p>1.3</p>
</td>
<td>
<p>Atualizando casos de uso e vis&atilde;o l&oacute;gica</p>
</td>
<td>
<p>Andr&eacute;, Weyler</p>
</td>
</tr>
</tbody>
</table>

***

#Sumário

[1 Introdução](#1-introdução)

>[1.1 Finalidade](#11-finalidade)

>[1.2 Escopo](#12-escopo)

[2.Representação da Arquitetura](#2-representação-da-arquitetura)

>[2.1 Model](#21-model)

>[2.2 View](#22-view)

>[2.3 Controller](#23-controller)

>[2.4 Requester](#24-requester)

>[2.5 Requester](#25-requester)

[3 Metas e restrições de arquitetura](#3-metas-e-restrições-de-arquitetura)

[4 Visão de Casos de Uso](#4-visão-de-casos-de-uso)

>[4.1 Atores](#41-atores)

>>[4.1.1 Cidadão Brasileiro](#411-cidadão-brasileiro)

>>[4.1.2 API Cidade democrática](#412-api-cidade-democrática)

>>[4.2 Casos de Uso](#42-casos-de-uso)

>>[4.2.1 Visualizar propostas](#421-visualizar-propostas)

>>[4.2.2 Visualizar tags](#422-visualizar-tags)

>>[4.2.3 Visualizar usuários](#423-visualizar-usuários)

>>[4.2.4 Acompanhar uma proposta](#424-acompanhar-uma-proposta)

>>[4.2.5 Compartilhar proposta](#425-compartilhar-proposta)

>>[4.2.6 Gerar relatório](#426-gerar-relatório)

>>[4.2.7 Acompanhar por localidade](#427-acompanhar-por-localidade)

[5 Visão Lógica](#5-visão-lógica)

>[5.1 Diagrama de pacotes](#51-diagrama-de-pacotes)

>[5.2 Diagrama de classes](#51-diagrama-de-classes)

[6 Visão do Sistema](#6-visão-lógica)

***

#1 Introdução
##1.1 Finalidade 

Este documento apresentará uma visão geral da Arquitetura que será implementada no aplicativo por meio de diagramas e textos. A construção da arquitetura do software será guiada por este documento.

##1.2 Escopo

O aplicativo Android Cidade Democrática terá sua arquitetura totalmente baseada neste documento. O padrão arquitetural apresentado neste documento deve ser seguido em código, prevenindo, assim, inconsistências durante o desenvolvimento.

#2 Representação da Arquitetura

O modelo de arquitetura adotado será o MVC (Model-View-Controller). Este modelo propõe a modularização do projeto em três componentes: _Model_, _View_ e _Controller_, o que melhora a manutenibilidade, qualidade e entendimento do código. Será contida também uma camada Requester.

##2.1 Model

A _model_ define a estrutura dos dados que serão usados no sistema. Serve de modelo para os dados que serão instanciados, manipulados e persistidos.

##2.2 View

A _view_ é a camada de visão, e é a camada com a qual o usuário interage. Os inputs passados à _view_ pelo usuário são transmitidos à _controller_, que cuida das regras de negócio.

##2.3 Controller

A _controller_ é a ponte entre a _view_ e a _model_. Essa camada é responsável por preencher a _view_ com as informações da _model_, como também tratar os inputs que vêm da _view_ e executar as devidas ações.

##2.4 Requester

A _requester_ é a camada responsável por obter os dados da fonte, não importando a sua origem (Bando de Dados, API, etc.).

##2.5 Persistence

A persistence é a camada responsável por receber e manter os dados fornecidos pela requester.


![arquitetura](https://github.com/GPP-MDS-2016/ImagensDaWiki/blob/master/arquiteturav2.png)


#3 Metas e restrições de arquitetura

As restrições de arquitetura do produto são:

* Será um aplicativo Android, utilizando a API 16.
* A linguagem de programação utilizada será Java, JDK 7.
* Será necessária conexão com Internet.

#4 Visão de Casos de Uso
##4.1 Atores
###4.1.1 Cidadão Brasileiro

Este ator representa o usuário base do aplicativo que poderá utilizar todas as funcionalidades disponibilizadas pela aplicação.

###4.1.2 API Cidade democrática

Ator secundário que corresponde a uma interface de comunicação entre a aplicação Cidade democrática web e a aplicação Cidade Democrática mobile.

##4.2 Casos de Uso

Foram priorizados três casos de uso para serem implementados e entregues na primeira Release. Estes foram selecionados com a intenção de disponibilizar ao usuário um pacote de funcionalidades significativas e coerentes na primeira entrega.

Segue uma breve descrição para os casos de uso priorizados.

###4.2.1 Visualizar propostas

Este Caso de Uso é definido como a funcionalidade na qual o usuário do aplicativo poderá ver todas as propostas presentes no Cidade Democrática, podendo também filtrar por propostas mais relevantes, propostas da localização atual do usuário e propostas por uma localização definida.

###4.2.2 Visualizar tags

Este Caso de Uso é definido como a funcionalidade na qual o usuário poderá procurar e visualizar as tags presentes no Cidade Democrática, podendo também filtrar por tags mais relevantes, tags da localização atual do usuário e tags por uma localização definida.

###4.2.3 Visualizar usuários

Este Caso de Uso é definido como a funcionalidade na qual o usuário do aplicativo poderá ver todos os cidadãos cadastrados no Cidade Democrática, podendo também filtrar por usuários mais relevantes, usuários da localização atual do usuário e usuários por uma localização definida.

###4.2.4 Acompanhar uma proposta

Este Caso de Uso é definido como a funcionalidade na qual o usuário do aplicativo poderá acompanhar o processo de andamento de uma proposta específica do Cidade Democrática.

###4.2.5 Compartilhar proposta

Este Caso de Uso é definido como a funcionalidade na qual o usuário do aplicativo poderá compartilhar uma proposta específica em redes sociais como _Facebook_ e _Twitter_.

###4.2.6 Gerar relatório

Este Caso de Uso é definido como a funcionalidade na qual o usuário do aplicativo poderá gerar um relatório a respeito de alguma das informações disponíveis para visualização (tags, usuários e propostas) em forma de gráfico.

###4.2.7 Acompanhar por localidade
Este Caso de Uso é definido como a funcionalidade na qual o usuario seleciona uma localidade para acompanhar, recebendo assim notificações quando uma proposta for criada, ou sofrer interações, naquela localidade. Ele também pode filtrar o acompanhamento por tags na localidade, e assim receberá notificações quando uma proposta daquela região com aquela tag for criada ou sofrer interações.

##4.2  Diagrama de Caso de Uso

![caso de uso](https://github.com/GPP-MDS-2016/ImagensDaWiki/blob/master/caso_de_uso_v02.png)

#5 Visão Lógica
##5.1 Diagrama de pacotes
![visa logica](https://github.com/GPP-MDS-2016/ImagensDaWiki/blob/master/visao_logica.png)

O modelo MVC utilizado no projeto é evidente dentro do pacote com.mdsgpp.cidadedemocratica, onde se encontram os pacotes de model, view, controller, requester e persistence.

O pacote model conterá as classes que possuem os modelos das entidades que serão representadas na aplicação. 

O pacote view conterá as classes fragment, que são a representação em código de um conjunto de elementos visuais do Android.

No pacote controller, encontram-se as classes Activity, que definem as regras de negócio do aplicativo, fazem a ligação dos dados com a tela e tratam os inputs do usuário. 

No pacote requester estão as classes responsáveis pela sincronização dos dados que serão utilizados na aplicação, seja a sua origem uma API, um banco de dados, ou qualquer outro tipo de fonte de dados.

No pacote persistence estão as classes que persistem os dados que serão usados, podendo ser tanto na memória quanto em arquivo, conforme for necessário. As classes requester serão responsáveis pelo fornecimento dos dados ao persistence.

No pacote res encontram-se os elementos de visualização, textos de interface e outros recursos utilizados pela aplicação.

No pacote test encontram-se as classes cujo objetivo é realizar os testes unitários, o que garante a o funcionamento de cada módulo e facilita a manutenabilidade do código.

No pacote androidTest encontram-se os teste automatizados de interação de usuário da aplicação.

##5.1 Diagrama de classes

Versão 01 do diagrama de classes:

![v01 Diagrama de Classe](https://github.com/GPP-MDS-2016/ImagensDaWiki/blob/master/diagrama_de_classe_v02.png)

#6 Visão de Sistema

A visão geral do sistema representada na imagem abaixo ilustra a estratégia utilizada para propor uma evolução adaptada as tecnologias atuais. A partir da já existente aplicação do [Cidade Democrática](https://www.cidadedemocratica.org.br) que fora desenvolvida utilizando rails v3.2.19 com armazenamento de informações em um banco de dados mysql, foi desenvolvida uma _Application Programming Interface_(API) para possibilitar uma evolução que não dependa da versão do rails citada que conta com alguns módulos atualmente inutilizados dificultando a evolução do mesmo. Essa API foi desenvolvida utilizando o framework NodeJS v5.10.1 permitindo a rápida criação de endpoints que possam ser consumidos por aplicações clientes como Android, iOS , Web ou até mesmo Windows Phone. O aplicativo android cuja a arquitetura foi citada nas sessões anteriores está sendo desenvolvido consumindo os dados através dessa api criada. 
![SystemOveriew](https://github.com/GPP-MDS-2016/ImagensDaWiki/blob/master/SystemOveriew.png)