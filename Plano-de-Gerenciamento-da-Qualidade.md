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

| Sigla | Métrica                                  | Descrição                                                                                                                                                                       |             Intervalos            |                Rótulo                | Melhorias Sugeridas                                                                                                                                             |
|:-----:|------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:---------------------------------:|:------------------------------------:|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|
|  ACC  | Afferent Connections per Class           | É uma métrica de acoplamento, representa a  quantidade de classes usada pela classe medida.  Um valor alto revela que a classe possui muitas dependências.                      |   [0, 2[ [2, 7[ [7, 15[ [15, ∞[   | Excelente  Bom  Regular  Preocupante | A classe possui muitas dependências.  Tente seguir o princípio de responsabilidade única.  Talvez seja necessário reduzir quantidade de dependências da classe. |
|  ACCM | Average Cyclomatic Complexity per Method | É uma métrica de complexidade, representa a  média da complexidade ciclomática dos métodos. Um valor alto revela que os métodos estão sobrecarregados                           |    [0, 3[ [3, 5[ [5, 7[ [7, ∞[    | Excelente  Bom  Regular  Preocupante |                                                                                                                                                                 |
| AMLOC | Average Method Lines Of Code             | É uma métrica de tamanho, e mede o tamanho  dos métodos em termos de linhas de código. Um valor alto revela que os métodos estão muito extensos.                                |  [0, 8[ [8, 19[ [19, 37[ [37, ∞[  | Excelente  Bom  Regular  Preocupante |                                                                                                                                                                 |
|  ANPM | Average Number of Parameters per Method  | É uma métrica fan-in, e mede o número de parâmetros por método.   Um valor alto revela que os métodos estão recebendo muitos parâmetros.                                        |    [0, 2[ [2, 3[ [3, 5[ [5, ∞[    | Excelente  Bom  Regular  Preocupante |                                                                                                                                                                 |
|  DIT  | Depth of Inheritance Tree                | É uma métrica de herança, representa a profundidade na árvore de herança.  Um valor alto revela que a herança pode estar sendo usada em excesso                                 |    [0, 2[ [2, 4[ [4, 6[ [6, ∞[    | Excelente  Bom  Regular  Preocupante |                                                                                                                                                                 |
|  NOM  | Number Of Methods                        | É uma métrica de tamanho, representa o número de  métodos de uma classe. Um valor alto revela que  a classe possui métodos em excesso que podem dificultar sua interpretação.   | [0, 10[ [10, 17[ [17, 27[ [27, ∞[ | Excelente  Bom  Regular  Preocupante |                                                                                                                                                                 |
|  NPA  | Number of Public Attributes              | É uma métrica de encapsulamento, representa o  número de atributos públicos de uma classe/módulo. Um valor alto revela que o encapsulamento pode estar sendo ferido.            |    [0, 1[ [1, 2[ [2, 3[ [3, ∞[    | Excelente  Bom  Regular  Preocupante |                                                                                                                                                                 |
|   SC  | Structural Complexity                    | É uma métrica de coesão e acoplamento, representa  a complexidade estrutural.Um valor alto revela que  tem muitas classes dependendo dela, portanto é mais difícil modificá- la | [0, 12[ [12, 28[ [28, 51[ [51, ∞[ | Excelente  Bom  Regular  Preocupante |                                                                                                                                                                 |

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

***