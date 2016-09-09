Histórico de Revisão

| Data       | Versão | Modificação | Autor         |
|------------|--------|-------------|---------------|
| 01/08/2016 | 0.1    | Criação     |Marco William  |
| 01/09/2016 | 0.2    | Git |Marco William   |
| 08/09/2016 | 0.3    | Navegabilidade |Pedro Sales   |

***

#Sumário 

[1 Introdução](#1-introdução)

[2 Ferramentas utilizadas](#2-ferramentas-utilizadas)

>[2.1 Git](#21-git)
 
>>[2.1.1 Rotinas e padrões](#211-rotinas-e-padrões)

>>[2.1.2 Política de merge request](#212-política-de-merge-request)

>>[2.1.3 Finalização da branch](#213-finalização-da-branch)

***

#1 Introdução

Este documento descreve o plano de gerenciamento de configuração de mudanças e tem como objetivo deixar todos os integrantes do projeto por dentro de como ocorrerão as configurações de ambiente, as rotinas e padrões de nomenclatura realizadas durante as mudanças do mesmo.

#2Ferramentas utilizadas
##2.1 Git

###2.1.1 Rotinas e padrões

Um fork deve ser realizado do repositório principal, sendo que apenas os integrantes de GPP terão acesso ao principal. No fork realizado, um remote tem que ser criado chamado "upstream" que apontará para o repositório principal.

```git
$ git remote add upstream https://github.com/fga-gpp-mds/2016.2-CidadeDemocratica
```

Sempre que algum desenvolvedor for começar a trabalhar em um caso de uso deve-se seguir os seguintes passos:

```git
1. $ git checkout master
2. $ git fetch upstream
3. $ git merge upstream/master
4. $ git checkout -b "nome_do_caso_de_uso"
```

Os commits devem englobar modificações pequenas porém significativas e devem seguir o seguinte padrão de mensagem:

```git
1. $ git commit -m "UCX - mensagem da alteração"
```

###2.1.2 Políticas de merge request

Após realizar todas as modificações necessárias e o caso de uso estiver com no mínimo 30% de cobertura, o desenvolvedor deve ir na interface do Github e solicitar o merge request. A integração contínua será responsável por verificar se o merge request possui 30% de cobertura validando ou invalidando a solicitação.

A equipe de GPP é reponsável por baixar o código do request testar localmente, refatorar e realizar o merge com o repositório principal.

###2.1.3 Finalização da branch

Após o merge request ser aceito a branch pode ser apagada do fork, para isso basta seguir os seguintes comandos:

Para deletar localmente:

```git
1. $ git branch -d nome_da_branch
```

Para deletar remoto:

```git
1. $ git push origin --delete <nome_da_branch>
```

Após realizar esses dois passos a branch será deletada tanto do repositório local quanto do remoto.