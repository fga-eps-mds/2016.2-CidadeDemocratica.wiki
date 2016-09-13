Histórico de Revisão

| Data       | Versão | Modificação | Autor         |
|------------|--------|-------------|---------------|
| 28/08/2016 | 0.1    | Criação     | Luís Resende  |

***

#Sumário
1. Introdução
2. Definições e siglas
3. Ferramentas
4. Processo de medição
5. Conjunto de métricas
6. Data da medição
7. Referências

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
| Mezuro        | Uma plataforma web livre para avaliação colaborativa de código fonte.                     | Realizar o processo de medição do código fonte         | 3.1    | http://mezuro.org                    |
| Google Sheets | Uma plataforma Google  gratuita que permite criar, editar e colaborar na mesma planilha.  | Armazenar as métricas derivadas do processo de medição | -      | https://www.google.com/sheets/about/ |
| Checkstyle | Uma ferramenta de desenvolvimento, voltada a linguagem Java, para verificar um padrão de codificação.  | Automatizar o processo de verificação de código Java. | 7.1.1 | http://checkstyle.sourceforge.net |


Calabash - Testes de aceitação / 
JaCoCo - Testes unitários (cobertura)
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
.tg .tg-baqh{text-align:center;vertical-align:top}
.tg .tg-yw4l{vertical-align:top}
</style>
<table class="tg">
  <tr>
    <th class="tg-baqh">Sigla</th>
    <th class="tg-yw4l">Métrica</th>
    <th class="tg-yw4l">Descrição</th>
    <th class="tg-baqh">Intervalos</th>
    <th class="tg-baqh">Rótulo</th>
    <th class="tg-yw4l">Melhorias Sugeridas</th>
  </tr>
  <tr>
    <td class="tg-baqh">ACC</td>
    <td class="tg-yw4l"> <i>Afferent Connections per Class</i> </td>
    <td class="tg-yw4l">É uma métrica de acoplamento, representa a <br>quantidade de classes usada pela classe medida. <br>Um valor alto revela que a classe possui muitas dependências.</td>
    <td class="tg-baqh">[0, 2[<br>[2, 7[<br>[7, 15[<br>[15, ∞[</td>
    <td class="tg-baqh">Excelente <br>Bom <br>Regular <br>Preocupante</td>
    <td class="tg-yw4l">A classe possui muitas dependências. <br>Tente seguir o princípio de responsabilidade única. <br>Talvez seja necessário reduzir quantidade de dependências da classe.</td>
  </tr>
  <tr>
    <td class="tg-baqh">ACCM</td>
    <td class="tg-yw4l"><i>Average Cyclomatic Complexity per Method</i></td>
    <td class="tg-yw4l">É uma métrica de complexidade, representa a <br>média da complexidade ciclomática dos métodos.<br>Um valor alto revela que os métodos estão sobrecarregados </td>
    <td class="tg-baqh">[0, 3[<br>[3, 5[<br>[5, 7[<br>[7, ∞[</td>
    <td class="tg-baqh">Excelente <br>Bom <br>Regular <br>Preocupante</td>
    <td class="tg-yw4l">Os métodos estão muito “pesados”.<br>Tente quebrá-los em métodos menores e menos<br>complexos. Evite longos “switches”, ou vários<br>laços aninhados no mesmo método.</td>
  </tr>
  <tr>
    <td class="tg-baqh">AMLOC</td>
    <td class="tg-yw4l"><i>Average Method Lines Of Code</i></td>
    <td class="tg-yw4l">É uma métrica de tamanho, e mede o tamanho <br>dos métodos em termos de linhas de código.<br>Um valor alto revela que os métodos estão muito extensos.</td>
    <td class="tg-baqh">[0, 8[<br>[8, 19[<br>[19, 37[<br>[37, ∞[</td>
    <td class="tg-baqh">Excelente <br>Bom <br>Regular <br>Preocupante</td>
    <td class="tg-yw4l">Os métodos estão muito longos. Tente quebrá-los<br>em métodos menores, cada um no seu nível de<br>abstração. Forte candidato a novo método é o<br>código em maior aninhamento.</td>
  </tr>
  <tr>
    <td class="tg-baqh">ANPM</td>
    <td class="tg-yw4l"><i>Average Number of Parameters per<br>Method</i></td>
    <td class="tg-yw4l">É uma métrica fan-in, e mede o número de parâmetros por método. <br><br>Um valor alto revela que os métodos estão recebendo muitos parâmetros.</td>
    <td class="tg-baqh">[0, 2[<br>[2, 3[<br>[3, 5[<br>[5, ∞[</td>
    <td class="tg-baqh">Excelente <br>Bom <br>Regular <br>Preocupante</td>
    <td class="tg-yw4l">Os métodos estão recebendo muitos parâmetros.<br>Conjuntos de parâmetros parecidos sugerem a<br>criação de uma classe contendo esses dados,<br>e transferência dos métodos para essa classe.</td>
  </tr>
  <tr>
    <td class="tg-baqh">DIT</td>
    <td class="tg-yw4l"><i>Depth of Inheritance Tree</i></td>
    <td class="tg-yw4l">É uma métrica de herança, representa a profundidade na<br>árvore de herança. <br>Um valor alto revela que a herança pode estar sendo usada em excesso</td>
    <td class="tg-baqh">[0, 2[<br>[2, 4[<br>[4, 6[<br>[6, ∞[</td>
    <td class="tg-baqh">Excelente <br>Bom <br>Regular <br>Preocupante</td>
    <td class="tg-yw4l">Talvez o mecanismo de herança esteja sendo<br>utilizado em demasia.<br>Sempre que fizer sentido, prefira composição à<br>herança.</td>
  </tr>
  <tr>
    <td class="tg-baqh">NOM</td>
    <td class="tg-yw4l"><i>Number Of Methods</i></td>
    <td class="tg-yw4l">É uma métrica de tamanho, representa o número de <br>métodos de uma classe. Um valor alto revela que <br>a classe possui métodos em excesso que podem dificultar sua interpretação.</td>
    <td class="tg-baqh">[0, 10[<br>[10, 17[<br>[17, 27[<br>[27, ∞[</td>
    <td class="tg-baqh">Excelente <br>Bom <br>Regular <br>Preocupante</td>
    <td class="tg-yw4l">Muitos métodos em uma só classe a torna mais<br>difícil de entender. Talvez o princípio da<br>responsabilidade única esteja sendo violado.<br>Talvez alguns métodos não sejam necessários.</td>
  </tr>
  <tr>
    <td class="tg-baqh">NPA</td>
    <td class="tg-yw4l"><i>Number of Public Attributes</i></td>
    <td class="tg-yw4l">É uma métrica de encapsulamento, representa o <br>número de atributos públicos de uma classe/módulo.<br>Um valor alto revela que o encapsulamento pode estar sendo ferido.</td>
    <td class="tg-baqh">[0, 1[<br>[1, 2[<br>[2, 3[<br>[3, ∞[</td>
    <td class="tg-baqh">Excelente <br>Bom <br>Regular <br>Preocupante</td>
    <td class="tg-yw4l">Em linguagens orientadas a objetos, atributos<br>públicos são uma aberração e devem ser evitados<br>ao máximo. Esconda os atributos e forneça<br>métodos para controlar o acesso a eles.</td>
  </tr>
  <tr>
    <td class="tg-baqh">SC</td>
    <td class="tg-yw4l"><i>Structural Complexity</i></td>
    <td class="tg-yw4l">É uma métrica de coesão e acoplamento, representa <br>a complexidade estrutural.Um valor alto revela que <br>tem muitas classes dependendo dela, portanto é mais difícil modificá-<br>la</td>
    <td class="tg-baqh">[0, 12[<br>[12, 28[<br>[28, 51[<br>[51, ∞[</td>
    <td class="tg-baqh">Excelente <br>Bom <br>Regular <br>Preocupante</td>
    <td class="tg-yw4l">Complexidade estrutural é um fator de risco.<br>Verifique se a classe pode ser dividida em<br>classes menores e mais coesas. Classes frutos<br>dessa divisão tendem a ser menos acopladas.</td>
  </tr>
</table>

***

#6. Data da medição

| Fase       | Iteração   | Data       |
|------------|------------|------------|
| Elaboração | Iteração 3 | 20/09/2016 |

***

#7. Referências

MOREIRA, G. S. P. **EARLY-FIX: Um Framework para Predição de Manutenção Corretiva de Software utilizando Métricas de Produto**. Tese de Mestrado – Instituto Tecnológico de Aeronáutica. São José dos Campos, 2011.

ABPMP, ASSOCIATION OF BUSINESS PROCESS MANAGEMENT PROFESSIONALS. **Guia de Gerenciamento de Processos de Negócio Corpo Comum de Conhecimento**. Versão 3.0. 2013.

ISO, INTERNATIONAL STANDART ORGANIZATION. ISO/IEC 25010: **SYSTEMS and software engineering - Systems and software Quality Requirements and Evaluation (SQuaRE) - System and software quality models**. 2011.

FILHO, C. M. O.. **Kalibro: interpretação de métricas de código fonte**. São Paulo, 2013

***