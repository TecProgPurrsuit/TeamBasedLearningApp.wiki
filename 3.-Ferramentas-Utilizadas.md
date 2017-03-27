## Histórico de versões

|Data|Versão|Descrição|Responsavel|
|:--:|:----:|:--------|:----------|
|17/03/2017|0.1.0|Ferramentas de comunicação, versionamento, integração contínua, distribuição de tarefas e gerenciamento de requisitos|[Thiago](https://github.com/Thiagotrfm)|
|17/03/2017|0.1.1|Ferramentas de edição de texto, análise estática de código e automatização de Deploy| [Indiara](https://github.com/inddiara)|
|18/03/2017|0.1.2|Sumário| [Thiago](https://github.com/Thiagotrfm)|

## Sumário

1. <a href="#Comunicacao">Comunicação</a>
1. <a href="#Versionamento">Sistema de versionamento</a>
1. <a href="#Requisitos">Gerenciamento de Requisitos / Distribuição de tarefas</a>
1. <a href="#Integracao">Integração Contínua</a>
1. <a href="#Editor">Editor de Texto</a>
1. <a href="#Analise">Análise Estática de Código</a>
1. <a href="#Automatizacao">Automatização de Deploy</a>
***

Ferramentas Utilizadas
=======================

<a name="Comunicacao"></a>
## 1. Comunicação

![Telegram](http://www.uniaodeciclistas.org.br/wp-content/uploads/2016/02/Telegram-logo.jpg)

O Telegram é um mensageiro multiplataforma que, diferente do Whatsapp, permite uma conexão em desktop independente do uso de um smartphone. Além disso, está presente (oficialmente) em quase todos principais sistemas operacionais populares, o que acaba facilitando a integração e o acesso ao aplicativo. Ficando atrás apenas do Whatsapp em popularidade dentro do grupo, ele foi escolhido como nosso principal canal de comunicação.



<a name="Versionamento"></a>
## 2. Sistema de Controle de Versão

![Github](https://s-media-cache-ak0.pinimg.com/736x/2c/b6/70/2cb670b6ddd8922a1c1b2fee4f6f758c.jpg)

Para o controle de versões será utilizada a ferramenta GitHub. Ele oferece um design de fácil entendimento e, além disso, é bem popular entre os membros do grupo. As ferramentas integradas com ele também serão de grande utilidade para o grupo, como o ZenHub, Travis, entre outros.



<a name="Requisitos"></a>
## 3. Gerenciamento de Requisitos / Distribuição de tarefas

![Zenhub](https://learningcentergauss.edublogs.org/files/2016/04/logo-ZenHub-2ekayf1-450x182.png)

Com a integração com o GitHub, o ZenHub será a ferramenta para controle de requisitos utilizado no nosso projeto. Ele oferece um quadro inspirado em KanBan para o gerenciamento do andamento do projeto, possibilita a criação de épicos, pontuação de histórias,  acompanhamento do burning down, cálculo  do velocity da equipe, entre outras funcionalidades.

<a name="Integracao"></a>
## 4. Integração Contínua

![Travis CI](https://cdn.travis-ci.com/images/logos/TravisCI-Full-Color-45e242791b7752b745a7ae53f265acd4.png)

Para fazer o controle da aceitação de pull requests, onde serão analisados os pontos determinados (como testes), elegemos o Travis. Ele tem integração com o GitHub e, após a análise, é feito o merge do(s) código(s). 


<a name="Editor"></a>
## 5. Editor de Texto

![Atom](http://www.prototypingwithframer.com/wp-content/uploads/2015/07/atom-logo.jpg)

A ferramenta designada para edição de texto foi o Atom, e essa escolha se dá pelo fato de a equipe já possuir grande familiaridade com esse editor. Além disso, o Atom permite que seja feita uma configuração personalizável para que a folha de estilo seja respeitada durante a escrita do código-fonte. 

<a name="Analise"></a>
## 6. Análise Estática de Código

![CodeClimate](http://2015.midwestphp.org/img/logos/code-climate-logo.png)

Visando a automatização de tarefas referentes à revisão de código por meio de análise estática, optou-se por utilizar o Code Climate. Nessa vertente, a ferramenta dispõe de recursos de análise de complexidade de código, cobertura de testes, duplicação, más práticas, dentre outros com base na métrica indicadora de qualidade GPA.

<a name="Automatizacao"></a>
## 7. Automatização de Deploy

![Heroku](https://camo.githubusercontent.com/0114f89fa7abb867b1ce24bbcb83594bace70ac5/687474703a2f2f692e696d6775722e636f6d2f304962665275522e6a7067)

Para que o ambiente esteja pronto para receber a aplicação, o Heroku foi escolhido para realizar automatização de Deploy. Essa ferramenta se enquadra numa categoria de serviços em nuvem conhecida como Plataforma como Serviço (PaaS). Dessa forma, o provedor fica responsável por possíveis manutenções, upgrades e/ou atualizações do serviço. 