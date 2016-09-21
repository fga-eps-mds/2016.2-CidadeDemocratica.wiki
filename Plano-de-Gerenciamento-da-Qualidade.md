Histórico de Revisão

| Data       | Versão | Modificação | Autor         |
|------------|--------|-------------|---------------|
| 28/08/2016 | 0.1    | Criação     | Luís Resende  |
| 21/09/2016 | 0.2    | Atualização     | Thiago Bernardes  |

***

#Sumário
[1. Introdução](#1-introdução)

[2. Definições e siglas](#2-definições-e-siglas)

[3. Ferramentas](#3-ferramentas)

[4. Processo de medição](#4-processo-de-medição)

[5. Conjunto de métricas](#5-conjunto-de-métricas)

[6. Referências](#6-referências)

***

#1. Introdução

No que se refere a qualidade do projeto, é de extrema importância que se estruture e delimite as atividades e seus processos que terão como resultado melhorias nos requisitos do produto e do projeto. Segundo o PMBOK (2015, p.227), o foco do gerenciamento de qualidade está na condução do projeto, de forma que esse, satisfaça às necessidades para as quais foi idealizado. Assim, é necessário que se defina as políticas de qualidade, as responsabilidades e os objetivos.

A ISO (_International Organization for Standardization_) criou um conjunto de normas com o objetivo de definir padrões no que se refere a qualidade do produto, essas normas foram denominadas SQuaRE (2011). A SQuaRE define atributos de qualidade de um produto de software bem como seus respectivos sub atributos, ela veio para substituir a ISO 9126. Existem três modelos de qualidade: qualidade externa, qualidade interna e qualidade no uso. A qualidade no uso envolve aspectos de usabilidade, já a qualidade interna envolve aspectos como código, estrutura e design do software que influenciam de forma direta nos outros modelos de qualidade. (MOREIRA; 2011)    

Neste documento e no contexto do projeto **Cidade Democrática** , o gerenciamento da qualidade terá foco principal para a qualidade interna do produto que servirá de insumo para a prevenção de problemas. Serão definidos uma série de métricas de qualidade que serão utilizadas prever a qualidade do produto de software e o seu comportamento durante a operação. Assim, pode-se identificar previamente problemas na qualidade e definir ações corretivas de desenvolvimento (MOREIRA apud ISO, 2007).

***

#2. Definições e Siglas

**Atributo** - Uma propriedade mensurável, física ou abstrata, de uma entidade. Atributos podem ser internos ou externos (ISO 9126, 2001).

**Medição** - O uso de uma métrica para atribuir um valor (o qual pode ser um número ou uma categoria), obtido a partir de uma escala, a um atributo de uma entidade (ISO 9126, 2001).

**Métrica** - O método e a escala de medição definidos (ISO 9126, 2001).

**Indicador** - Indicador é uma representação de forma simples ou intuitiva de uma métrica ou medida para facilitar sua interpretação quando comparada a uma referência ou alvo (BPM CBOK, 2013).

***

#3. Ferramentas

| Ferramenta    | Descrição                                                                                 | Finalidade                                             | Versão | Fonte                                |
|---------------|-------------------------------------------------------------------------------------------|--------------------------------------------------------|--------|--------------------------------------|
| CODEBEAT ![Codebeat](https://pbs.twimg.com/profile_images/692315368602337280/_suDHMfV.png) | Uma plataforma web para avaliação,revisão e monitoramento de código fonte de aplicações mobile.                     | Realizar o processo de medição de métricas do código fonte         |  -       | https://codebeat.co/projects/github-com-fga-gpp-mds-2016-2-cidadedemocratica                   |
| Codacy ![Codacy](https://pbs.twimg.com/profile_images/531743109319651328/SyZuYA39_400x400.png) |  Ferramenta web para analise e monitoramento do estilo de código com suporte aos padrões JavaDocs | Automatizar o processo de analise de estilo de código. | -     | https://www.codacy.com/app/tmb0710/2016-2-Time08-CidadeDemocratica/dashboard?bid=3727420 |
| Jacoco ![Jacoco](http://cdn.liviutudor.com/wp-content/uploads/2016/02/Jacoco.png) |  Ferramente local para cobertura de código java | Automatizar a geração da cobertura de código que possa ser usado por outras ferramentas.  |  v0.7.7  | http://www.eclemma.org/jacoco/ |
| Codecov ![Codecov](https://pbs.twimg.com/profile_images/593478631629914112/XP93zhQI.png) |  Ferramenta web para monitorar cobertura de código | Automatizar o processo de monitoramento da cobertura de código. | -     | https://codecov.io/gh/fga-gpp-mds/2016.2-CidadeDemocratica |

***

#4. Processo de medição

O processo de medição da qualidade interna do projeto relacionada ao código seguirá as etapas representadas na figura abaixo.

![Processo de Gerenciamento de Qualidade](https://github.com/GPP-MDS-2016/ImagensDaWiki/blob/master/processoGerenciamentoQualidade.png)

***

#5. Conjunto de métricas

<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg .tg-s6z2{text-align:center}
.tg .tg-baqh{text-align:center;vertical-align:top}
.tg .tg-yw4l{vertical-align:top}
</style>
<table class="tg">
  <tr>
    <th class="tg-s6z2">Sigla</th>
    <th class="tg-031e">Métrica</th>
    <th class="tg-yw4l">Descrição<br></th>
    <th class="tg-baqh">Intervalos</th>
    <th class="tg-baqh">Rótulo</th>
    <th class="tg-yw4l">Melhorias Sugeridas</th>
  </tr>
  <tr>
    <td class="tg-baqh">ABC</td>
    <td class="tg-baqh">Assignment Branch Condition</td>
    <td class="tg-yw4l">É uma métrica de tamanho de um ponto de vista estrutural, representa a soma de alguns parâmetros, que é calculado pela contagem do número de atribuições, criação e as condições para cada método. Um valor alto revela um método com muitas responsabilidades, interferindo na manutenção e no teste do código.</td>
    <td class="tg-baqh">[0, 10[<br>[10, 20[<br>[20, 40[ <br>[40, 60[<br>[60, ∞[</td>
    <td class="tg-baqh">Excelente <br>Bom <br>Regular <br>Preocupante<br>Crítico</td>
    <td class="tg-yw4l">Embora essa métrica não seja entendida como uma medida de complexidade do código, podemos usar o ABC como um indicador de quanto trabalho real um trecho de código está realizando. Prefira métodos mais curtos que são mais facilmente compreendidos, mais reutilizáveis e mais testáveis do que métodos mais longos</td>
  </tr>
  <tr>
    <td class="tg-baqh">CC</td>
    <td class="tg-yw4l">Cyclomatic complexity</td>
    <td class="tg-yw4l">É uma métrica de complexidade, representa a média da complexidade ciclomática dos métodos, que é o número de caminhos linearmente independentes dentro dele. Um valor alto revela que os métodos estão sobrecarregados e são difíceis de compreender. </td>
    <td class="tg-baqh">[0, 10[<br> [10, 20[<br> [20, 35[<br> [35, 50[ <br>[50, ∞[</td>
    <td class="tg-baqh">Excelente <br>Bom <br>Regular<br>Preocupante<br>Crítico</td>
    <td class="tg-yw4l">Os métodos estão muito “pesados”.Tente quebrá-los em métodos menores e menoscomplexos. Evite longos “switches”, ou vários laços aninhados no mesmo método.</td>
  </tr>
  <tr>
    <td class="tg-baqh">ATY</td>
    <td class="tg-yw4l">Arity</td>
    <td class="tg-yw4l">É uma métrica de parâmetros de entrada, e mede o número de parâmetros por método. Um valor alto revela que os métodos estão recebendo muitos parâmetros.</td>
    <td class="tg-baqh">[0, 4[<br>[4, 5[<br>[5, 6[<br>[6, 7[<br>[7, ∞[</td>
    <td class="tg-baqh">Excelente <br>Bom <br>Regular <br>Preocupante<br>Crítico</td>
    <td class="tg-yw4l">Os métodos estão recebendo muitos parâmetros.Conjuntos de parâmetros parecidos sugerem acriação de uma classe contendo esses dados,e transferência dos métodos para essa classe.</td>
  </tr>
  <tr>
    <td class="tg-baqh">MBN</td>
    <td class="tg-yw4l">Maximum block nesting</td>
    <td class="tg-yw4l">É uma métrica de complexidade, mede o quão aninhada está o caminho mais profundo em uma única função. Um valor alto revela que a função está muito aninhada.</td>
    <td class="tg-baqh">[0, 3[<br>[3, 4[<br>[4, 5[<br>[5, 6[<br>[6, ∞[</td>
    <td class="tg-baqh">Excelente <br>Bom <br>Regular <br>Preocupante<br>Crítico</td>
    <td class="tg-yw4l">O método contém muitas estruturas de condição aninhadas. Procure reaver a lógica do algoritmo e quebrar o método em vários outros.</td>
  </tr>
  <tr>
    <td class="tg-baqh">CD</td>
    <td class="tg-yw4l">Code duplication</td>
    <td class="tg-yw4l">É uma métrica de duplicação de código, revela se alguma linha de código está duplicada em todo o projeto. Um alto valor revela que existe código duplicado.</td>
    <td class="tg-baqh">[0,1[<br>[1, ∞[</td>
    <td class="tg-baqh">Excelente<br>Crítico</td>
    <td class="tg-yw4l">O projeto possui linhas de código duplicadas. Procure reaver essas linhas de código para otimizar seu uso e utilize-se de padrões.</td>
  </tr>
  <tr>
    <td class="tg-baqh">TC</td>
    <td class="tg-yw4l">Total complexity</td>
    <td class="tg-yw4l">É uma métrica de complexidade, ela representa a atribuição agregada de todos os valores da métrica ABC de cada método. Um alto valor, revela que a complexidade como um todo do projeto está  comprometida. </td>
    <td class="tg-baqh">[0, 75[<br>[75, 150[<br>[150,250[<br>[250,350[<br>[350, ∞[</td>
    <td class="tg-baqh">Excelente <br>Bom <br>Regular <br>Preocupante<br>Crítico</td>
    <td class="tg-yw4l">O projeto está com alta complexidade. Procure fazer uma refatoração de nível superior e identifique as funções causadoras do alto indicador, para isso, verifique a métrica ABC das funções.</td>
  </tr>
  <tr>
    <td class="tg-baqh">NF</td>
    <td class="tg-yw4l">Number of functions</td>
    <td class="tg-yw4l">É uma métrica de tamanho, representa o número de métodos de uma classe. Um valor alto revela que a classe possui métodos em excesso que podem dificultar sua interpretação.</td>
    <td class="tg-baqh">[0, 15[<br>[15, 20[<br>[20, 30[<br>[30, 50[<br>[50, ∞[</td>
    <td class="tg-baqh">Excelente <br>Bom <br>Regular <br>Preocupante<br>Crítico</td>
    <td class="tg-yw4l">Muitos métodos em uma só classe a torna mais difícil de entender. Talvez o princípio da responsabilidade única esteja sendo violado.Talvez alguns métodos não sejam necessários.</td>
  </tr>
  <tr>
    <td class="tg-baqh">CC</td>
    <td class="tg-yw4l">Code Coverage</td>
    <td class="tg-yw4l">Métrica que representa o intervalo de classes de negócios que estão cobertas com testes.</td>
    <td class="tg-baqh">0-100</td>
    <td class="tg-baqh">Aceitável > 30 <br> Não Aceitável < 30 </td>
    <td class="tg-yw4l">A cobertura de código exigida na disciplina para a primeira release é > 30 e essa métrica será utilizada para monitorara e controlar a satisfação desse requisito</td>
  </tr>
  <tr>
    <td class="tg-baqh">JCS</td>
    <td class="tg-yw4l">Java Code Style</td>
    <td class="tg-yw4l">Métrica representa o número de instruções que estão fora do padrão java docs</td>
    <td class="tg-baqh">0-Infinito</td>
    <td class="tg-baqh">Aceitável < 30 <br> Não Aceitável > 30 </td>
    <td class="tg-yw4l">Métrica representa se o código escrito está conforme os padrões estabelecidos em http://javascript.crockford.com/javacodeconventions.pdf</td>
  </tr>
</table>

***

#5. Monitoramento e Controle

O monitoramento das métricas será realizado utilizando-se das ferramentas citadas na sessão 1, que facilitam o processo de medição calculando os indicadores e gerando relatórios da evolução da qualidade do código. Foram definidos os seguintes padrões de qualidades com faixas de intervalo que ditarão se o código está ou não com qualidade. Esse padrão será utilizada no controle da qualidade, tornando uma regra a aceitação apenas de pull requests que estão de acordo com o padrão abaixo:

| Métrica       | Padrão aceito |  Justificativa |
|---------------|---------------|-------------|
| Assignment Branch Condition    | Todas as classes a partir do rótulo REGULAR |  Nativamente o android já traz algumas estruturas complexas dificultando aceitação restrita apensa a classes com o rótulo acima do Regular em contra partida não é recomendável o crescimento de muitas estruturas complexas em cima de uma arquitetura já complexa. | 
| Cyclomatic Complexity  |  Todas as classes a partir do rótulo BOM           |   O software é um software livre e está sendo desenvolvido a partir de um software livre, a garantia de uma baixa complexidade ciclomática ajuda na manutenção e evolução do software com funções fáceis de entender e com poucas condições.    | 
| Arity  |  Todas as classes a partir do rótulo BOM           |   Ainda visando a manutenabilidade do software um função que possui muitos atributos em seu construtor dificulta a leitura do código, dificultando assim a manutenção e evolução do mesmo.   |  
| Maximum block nesting  |  Todas as classes a partir do rótulo BOM  |  A criação de métodos com muitos blocos aninhados dificultam a criação de testes a também a manutenção.  |  
| Code duplication  |  Todas as classes a partir do rótulo EXCELENTE  |  A duplicação de código significa que há possibilidade de criação de módulos generalizados para serem reutilizados, aumentando a produtividade do time e facilitando os testes. |  
| Total Complexity  |  Todas as classes a partir do rótulo REGULAR  | Esse indicador é baseado no Assignment Branch Condition mas no projeto como um todo, assim se todas as classes estiverem com o rótulo regular é um risco para facilmente abaixar aumentar a complexidade do projeto, sendo necessário abaixar a complexidade de algumas classes |   
| Number of functions  |  Todas as classes a partir do rótulo BOM  | Classes devem contar um nível moderado de métodos, um alto nível de métodos pode significar que a classe está pouco coesa sendo necessária uma refatoração estrutural. |   
| Code Coverage  |  Projeto com o rótulo Aceitável  | A cobertura de código exigida na disciplina para a primeira release é > 30 assim só serão aceitos pull requests se tiver mais de 30% de código. |  
| Java Code Style  |  Projeto com o rótulo Aceitável  | Só serão aceitos pull requests se tiver menos de 30 issues de estilo. Não permitindo o crescimento descontrolado de código fora dos padrões definidos |  

***


#6. Referências

MOREIRA, G. S. P. **EARLY-FIX: Um Framework para Predição de Manutenção Corretiva de Software utilizando Métricas de Produto**. Tese de Mestrado – Instituto Tecnológico de Aeronáutica. São José dos Campos, 2011.

ABPMP, ASSOCIATION OF BUSINESS PROCESS MANAGEMENT PROFESSIONALS. **Guia de Gerenciamento de Processos de Negócio Corpo Comum de Conhecimento**. Versão 3.0. 2013.

ISO, INTERNATIONAL STANDART ORGANIZATION. ISO/IEC 25010: **SYSTEMS and software engineering - Systems and software Quality Requirements and Evaluation (SQuaRE) - System and software quality models**. 2011.

FILHO, C. M. O.. **Kalibro: interpretação de métricas de código fonte**. São Paulo, 2013

***