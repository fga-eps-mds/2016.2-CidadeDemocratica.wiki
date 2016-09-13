Histórico de Revisão

| Data       | Versão | Modificação | Autor         |
|------------|--------|-------------|---------------|
|04/09/2016 |0.1 | Iniciação das especificações de caso de teste| Guilherme Sant'Ana |
|08/09/2016 |0.5 | Desenvolvimento das especificações de caso de teste| Guilherme Sant'Ana |
|13/09/2016 |0.5 | Formatação e documentação| Pedro Sales |
***

## Sumário

[1. Visualizar Propostas](#1-uc01---visualizar-propostas)

>[1.1 TC01 - Visualizar propostas](#11-tc01---visualizar-propostas)

>[1.2 TC02 - Ordenar propostas por relevância](#12-tc02---ordenar-propostas-por-relevância)

>[1.3 TC03 - Filtrar propostas de acordo com tag](#13-tc03---filtrar-propostas-de-acordo-com-tag)

>[1.4 TC04 - Ordenar propostas de acordo com a localização especificada pelo cidadão](#14-tc04---ordenar-propostas-de-acordo-com-a-localização-especificada-pelo-cidadão)

>[1.5 TC05 - Visualizar propostas com o localização do usuário](#15-tc05---visualizar-propostas-com-o-localização-do-usuário)

[2. UC02 - Visualizar Tags](#2-uc02--vsualizar-tags)

>[2.1 TC01 - Visualizar Tags](#21-tc01---visualizar-tags)

>[2.2 TC02 - Visualizar Tags por localização](#22-tc02---visualizar-tags-por-localização)

>[2.3 TC03 - Visualizar Tags por localização sugerida pelo cidadão](#23-tc03---visualizar-tags-por-localização-sugerida-pelo-cidadão)

>[2.4 TC04 - Visualizar Tags por relevância](#24-tc04---visualizar-tags-por-relevância)

[3. UC03 - Visualizar Usuários](#3-uc03---visualizar-usuários)

>[3.1 TC01 - Visualizar Usuários](#31-tc01---visualizar-usuários)

>[3.2 TC02 - Visualizar Usuários da região do cidadão](#32-tc02---visualizar-usuários-da-região-do-cidadão)

>[3.3 TC03 - Visualizar Usuários por relevância](#33-tc03---visualizar-usuários-por-relevância)

>[3.4 TC04 - Visualizar Usuários usuários por uma localização sugerida pelo cidadão](#34-tc04---visualizar-usuários- por-uma-localização-sugerida-pelo-cidadão) 

>[3.5 TC05 - Visualizar perfil do Usuário](#35-tc05---visualizar-perfil-do-usuário)

>[3.6 TC06 - Visualizar propostas do usuário](#36-tc06---visualizar-propostas-do-usuário)


## 1. UC01 - Visualizar Propostas

### 1.1 TC01 - Visualizar propostas

|**Caso de Teste**|TC01 - Visualizar propostas|
|---|---||
|**Descrição**|O presente documento de caso de teste possui a função de assegurar que o sistema executará a função de mostrar propostas corretamente.|
|**Pré-condições**| O cidadão seleciona propostas.|
|**Pós-condições**| Uma lista com todas as propostas é apresentada para o cidadão. |
|**Dados Necessários**| As informações de cada proposta tais como: título da proposta, conteúdo da proposta, nome do usuário criador da proposta, localização, tags, fotos, comentários, outros usuários que seguem a proposta, usuários que apoiam a proposta e a data de criação da proposta. |

### 1.2 TC02 - Ordenar propostas por relevância

|**Caso de Teste**|TC02 - Ordenar propostas por relevância |
|---|---||
|**Descrição**|O presente documento de caso de teste possui a função de assegurar que o sistema executará a função de ordenar as propostas de acordo com sua relevância corretamente. |
|**Pré-condições**| O cidadão seleciona relevância na lista propostas. |
|**Pós-condições**| Uma lista com todas as propostas ordenadas de forma ascendente é apresentada para o cidadão. |
|**Dados Necessários**| As informações de cada proposta tais como: título da proposta, conteúdo da proposta, nome do usuário criador da proposta, localização, tags, fotos, comentários, outros usuários que seguem a proposta, usuários que apoiam a proposta e a data de criação da proposta. |

### 1.3 TC03 - Filtrar propostas de acordo com tag

|**Caso de Teste**|TC03 - Filtrar propostas de acordo com tag |
|---|---||
|**Descrição**|O presente documento de caso de teste possui a função de assegurar que o sistema executará a função de filtrar as propostas de acordo com o tag especificado pelo usuário corretamente. |
|**Pré-condições**| O cidadão seleciona a tag presente nas propostas que deseja visualizar.|
|**Pós-condições**|Uma lista das propostas com a tag selecionada é apresentada para o cidadão. |
|**Dados Necessários**| As informações de cada proposta tais como: título da proposta, conteúdo da proposta, nome do usuário criador da proposta, localização, tags, fotos, comentários, outros usuários que seguem a proposta, usuários que apoiam a proposta e a data de criação da proposta. |

### 1.4 TC04 - Ordenar propostas de acordo com a localização especificada pelo cidadão

|**Caso de Teste**|TC04 - Ordenar propostas de acordo com a localização especificada pelo cidadão |
|---|---||
|**Descrição**|O presente documento de caso de teste possui a função de assegurar que o sistema executará a função de mostrar propostas corretamente. |
|**Pré-condições**| O cidadão seleciona a localização das propostas que deseja visualizar.|
|**Pós-condições**| Uma lista com as propostas da região selecionada pelo cidadão é apresentada. |
|**Dados Necessários**| As informações de cada proposta tais como: título da proposta, conteúdo da proposta, nome do usuário criador da proposta, localização, tags, fotos, comentários, outros usuários que seguem a proposta, usuários que apoiam a proposta e a data de criação da proposta. |

### 1.5 TC05 - Visualizar propostas com o localização do usuário

|**Caso de Teste**|TC05 - Visualizar propostas com o localização do usuário |
|---|---||
|**Descrição**|O presente documento de caso de teste possui a função de assegurar que o sistema executará a função de mostrar propostas de acordo com a localização do cidadão.|
|**Pré-condições**| O cidadão seleciona propostas e seleciona que deseja visualizar as propostas da sua região|
|**Pós-condições**| Uma lista com todas as propostas da localização do cidadão é apresentada. |
|**Dados Necessários**| As informações de cada proposta tais como: título da proposta, conteúdo da proposta, nome do usuário criador da proposta, localização, tags, fotos, comentários, outros usuários que seguem a proposta, usuários que apoiam a proposta e a data de criação da proposta. |

## 2. UC02 - Visualizar Tags

### 2.1 TC01 - Visualizar Tags

|**Caso de Teste**|TC01 - Visualizar Tags|
|---|---||
|**Descrição**|O presente documento de caso de teste possui a função de assegurar que o sistema executará a função de mostrar tags corretamente.|
|**Pré-condições**| O cidadão seleciona tags no sistema.|
|**Pós-condições**| Uma lista com todas as tags do site Cidade Democrática é apresentada para o cidadão. |
|**Dados Necessários**| As informações de cada tag tais como: nome da tag, número de vezes que a tag foi utilizada. |

### 2.2 TC02 - Visualizar Tags por localização

|**Caso de Teste**|TC02 - Visualizar Tags por localização |
|---|---||
|**Descrição**|O presente documento de caso de teste possui a função de assegurar que o sistema executará a função de mostrar tags de acordo com uma região corretamente.|
|**Pré-condições**| O cidadão seleciona tags e o filtro de região.|
|**Pós-condições**| Uma lista com todas as tags da região do cidadão é apresentada. |
|**Dados Necessários**| As informações de cada tag tais como: nome da tag, número de vezes que a tag foi utulizada |

### 2.3 TC03 - Visualizar Tags por localização sugerida pelo cidadão

|**Caso de Teste**|TC03 - Visualizar Tags por localização sugerida pelo cidadão |
|---|---||
|**Descrição**|O presente documento de caso de teste possui a função de assegurar que o sistema executará a função de mostrar tags de acordo com uma região sugerida pelo cidadão corretamente.|
|**Pré-condições**| O cidadão seleciona tags e a região que deseja pesquisar tags. |
|**Pós-condições**| Uma lista com todas as tags da região sugerida pelo cidadão é apresentada . |
|**Dados Necessários**| As informações de cada tag tais como: nome da tag, número de vezes que a tag foi utilizada. |

### 2.4 TC04 - Visualizar Tags por relevância

|**Caso de Teste**|TC04 - Visualizar Tags por relevância |
|---|---||
|**Descrição**|O presente documento de caso de teste possui a função de assegurar que o sistema executará a função de mostrar tags ordenadas por relevância corretamente. |
|**Pré-condições**| O cidadão seleciona tags e o filtro relevância. |
|**Pós-condições**| Uma lista com todas as tags ordenadas por relevância é apresentada ao cidadão. |
|**Dados Necessários**| As informações de cada tag tais como: nome da tag, número de vezes que a tag foi utilizada. |

## 3. UC03 - Visualizar Usuários

### 3.1 TC01 - Visualizar Usuários

|**Caso de Teste**|TC01 - Visualizar Usuários |
|---|---||
|**Descrição**|O presente documento de caso de teste possui a função de assegurar que o sistema executará a função de mostrar os usuários do site Cidade Democrática. |
|**Pré-condições**| O cidadão seleciona usuários no sistema. |
|**Pós-condições**| Uma lista com todos os usuários ordenadas é apresentada ao cidadão. |
|**Dados Necessários**| As informações de cada usuário tais como: nome do usuário, número de propostas, foto do usuário e 5 tags mais utilizadas pelo usuário. |

### 3.2 TC02 - Visualizar Usuários da região do cidadão

|**Caso de Teste**|TC02 - Visualizar Usuários da região do cidadão |
|---|---||
|**Descrição**|O presente documento de caso de teste possui a função de assegurar que o sistema executará a função de mostrar os usuários do site Cidade Democrática que estão na região do cidadão. |
|**Pré-condições**| O cidadão seleciona usuários no sistema e filtra os usuário por usuários que estão na região do cidadão |
|**Pós-condições**| Uma lista com todos os usuários ordenadas. |
|**Dados Necessários**|As informações de cada usuário tais como: localização do usuário. |

### 3.3 TC03 - Visualizar Usuários por relevância

|**Caso de Teste**|TC03 - Visualizar Usuários por relevância |
|---|---||
|**Descrição**|O presente documento de caso de teste possui a função de assegurar que o sistema executará a função de mostrar uma lista com os usuários do site Cidade Democrática ordenado por relevância. |
|**Pré-condições**| O cidadão seleciona usuários no sistema e seleciona ordenar usuários por relevância |
|**Pós-condições**| Uma lista com todos os usuários ordenadas por relevância é apresentada ao cidadão. |
|**Dados Necessários**|As informações de cada usuário tais como:  relevância da tag. |

### 3.4 TC04 - Visualizar Usuários por uma localização sugerida pelo cidadão 

|**Caso de Teste**|TC04 - Visualizar Usuários usuários por uma localização sugerida pelo cidadão |
|---|---||
|**Descrição**|O presente documento de caso de teste possui a função de assegurar que o sistema executará a função de mostrar uma lista com os usuários do site Cidade Democrática que residem na localização sugerida pelo cidadão. |
|**Pré-condições**| O cidadão seleciona usuários no sistema e seleciona filtrar os usuários pela região indicada. |
|**Pós-condições**| Uma lista com todos os usuários  da região selecionada pelo cidadão é apresentada. |
|**Dados Necessários**|As informações de cada usuário tais como:  localização. |

### 3.5 TC05 - Visualizar perfil do Usuário

|**Caso de Teste**|TC05 - Visualizar perfil do Usuário |
|---|---||
|**Descrição**|O presente documento de caso de teste possui a função de assegurar que o sistema executará a função de mostrar um perfil de usuário. |
|**Pré-condições**| O cidadão seleciona usuários no sistema e seleciona um dos usuários na lista . |
|**Pós-condições**| O sistema apresenta o perfil do usuário contendo nome, foto, 5 tags mais usadas e número de propostas selecionadas são apresentadas |
|**Dados Necessários**| As informações de cada usuário tais como:  nome, foto, 5 tags mais usadas e número de propostas. |

### 3.6 TC06 - Visualizar propostas do usuário

|**Caso de Teste**|TC06 - Visualizar propostas do usuário |
|---|---||
|**Descrição**|O presente documento de caso de teste possui a função de assegurar que o sistema executará a função de mostrar as propostas de um usuário. |
|**Pré-condições**|- O cidadão seleciona usuários no sistema<br>- O cidadão seleciona um dos usuários na lista<br>           - O cidadão seleciona o número de propostas no perfil do usuário |
|**Pós-condições**| Uma lista com todas as propostas do usuário é apresentada ao cidadão. |
|**Dados Necessários**| Os títulos das propostas do usuário. |