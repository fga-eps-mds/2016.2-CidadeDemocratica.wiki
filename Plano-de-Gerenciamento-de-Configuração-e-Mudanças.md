Histórico de Revisão

| Data       | Versão | Modificação | Autor         |
|------------|--------|-------------|---------------|
| 01/08/2016 | 0.1    | Criação     |Marco William  |
| 01/09/2016 | 0.2    | Git |Marco William   |
| 08/09/2016 | 0.3    | Navegabilidade |Pedro Sales   |
| 21/09/2016 | 0.4    | Integração contínua | Thiago Bernardes   |

***

#Sumário 

[1 Introdução](#1-introdução)

[2 Controle de versão](#2-controle-de-versão)

>[2.1 Git](#21-git)
 
>>[2.1.1 Rotinas e padrões](#211-rotinas-e-padrões)

>>[2.1.2 Política de merge request](#212-política-de-merge-request)

>>[2.1.3 Finalização da branch](#213-finalização-da-branch)

[3 Integração Contínua](#3-integração-contínua) 

>[3.1 CircleCI](#41-circleci)

***

#1 Introdução

Este documento descreve o plano de gerenciamento de configuração de mudanças e tem como objetivo deixar todos os integrantes do projeto por dentro de como ocorrerão as configurações de ambiente, as rotinas e padrões de nomenclatura realizadas durante as mudanças do mesmo.

#2 Controle de Versão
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

#3 Integração contínua
##3.1 CircleCI

CircleCI foi a ferramenta de integração contínua decidida por ser utilizada. Sua configuração é feita através de um arquivo .yml na pasta raiz do projeto.
As builds geradas pela ferramenta podem ser acessadas neste [link](https://circleci.com/gh/fga-gpp-mds/2016.2-CidadeDemocratica/tree/master).

```yml
#Install android build tools, platforms
#Supported versions here https://circleci.com/docs/android
dependencies:
  pre:
    - echo y | android update sdk --no-ui --all --filter tools,platform-tools,build-tools-23.0.3,android-23

  override:
    - ANDROID_HOME=/usr/local/android-sdk-linux ./gradlew dependencies

test:
  pre:
        # start the emulator
      - emulator -avd circleci-android22 -no-audio -no-window:
          background: true
          parallel: true
        # wait for it to have booted
      - circle-android wait-for-boot

  override:
    #run unit tests
    - ./gradlew test
    #run code coverage
    - ./gradlew jacocoTestReport
    # run instrumentation tests against the emulator.
    - ./gradlew connectedCheck
    # copy the build outputs to artifacts
    - cp -r ./app/build/outputs $CIRCLE_ARTIFACTS/
    # copy the test results to the test results directory.
    - cp -r ./app/build/reports/* $CIRCLE_TEST_REPORTS/

    # install dc++ to run specific bash scripts.
    - sudo apt-get install dc

    # grant permission to this file.
    - chmod +x ./CheckCoverageGoal.sh

    # run code coverage goal and break build if not attended.
    - ./CheckCoverageGoal.sh

  post:
    # send coverage report to codecov.
    - bash <(curl -s https://codecov.io/bash)


deployment:
    # if have a updated branch called production deploy the app to google play store.
  production:
    branch: production
    commands:
      - ./gradlew assembleRelease
      - ./gradlew publishFreeRelease
        -Dorg.gradle.project.track=production

    # if have a updated branch called beta deploy the app to google play alpha testers.
  beta:
    branch: beta
    commands:
      - ./gradlew assembleRelease
      - ./gradlew publishFreeRelease
        -Dorg.gradle.project.track=alpha
```
###3.1.1 Script para checar se atingiu cobertura 

```shell
#!/bin/bash

coverageExpected="30.0"

coverageResult=$(grep -oE '[0-9.]+%' ./app/build/reports/jacoco/jacocoTestFreeDebugUnitTestReport/html/index.html | head -n1)
coverageResult="${coverageResult//%}"

echo "Coverage expected $coverageExpected. Coverage Result $coverageResult "

# If the coverage requirements was satisfied
if ! echo "$coverageResult $coverageExpected -p" | dc | grep > /dev/null ^-; then
    echo "Coverage goal was satisfied"
		exit 0
	else
    echo "Error: Coverage goal was not satisfied"
		exit 1
fi

```
###3.1.2 Task gradle para subir para google play beta ou production
Antes de configurar a task, voce deve adiquirir o serviceAccountEmail e o jsonFile como descrito no 
[Tutorial de Deploy Automatico na Google Play PDF](https://github.com/GPP-MDS-2016/ImagensDaWiki/raw/master/tutorial_deploy_automático_google_play.pdf)

o ${track} foi configurado como uma variavel de ambiente do gradle no script do circle ci, para especificar se é uma build de produção que vai para a play store ou uma build de testes que vai para emails selecionados. 

```groovy
play {
    track = "${track}"
    serviceAccountEmail = 'example@mail'
    jsonFile = file('/path/to/uknonwnfile.json') //renomeie o file com a extensao .json
}
```

Basicamente, o CircleCI gera a build do produto, rodando os testes unitários e de aceitação, checa se atingiu o limite aceitável de cobertura de testes, comunica a ferramenta de cobertura de teste enviando a cobertura atual do software. 

No caso das branchs production e beta ao criar uma branch com o nome production ou com nome beta ele também envia para deploy no respectivo contexto.
