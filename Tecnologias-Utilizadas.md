Tecnologias Utilizadas
=========================

## Histórico de versões

|Data|Versão|Descrição|Responsável|
|:--:|:----:|:--------|:----------|
|18/03/2016|0.1.0|Versão Inicial|[Ramon Silva Sales](https://github.com/ramonsales)|
|19/03/2016|0.1.1|Descrição das tecnologias|[Gabriel Viana](https://github.com/gabrielxyzviana)|
|20/03/2016|0.1.2|Correções acerca da integração|[Ramon Silva Sales](https://github.com/ramonsales)|
|20/03/2016|0.1.3|Revisão de texto|[Gabriel Viana](https://github.com/gabrielxyzviana)|

***

## Sumário

1. [Descrição das Tecnologias](#1-descrição-das-tecnologias)
2. [Integração das Tecnologias](#2-integração-das-tecnologias)
***

## 1. Descrição das Tecnologias
### 1.1. ReactJS

Criado pela equipe do Facebook e Instagram, o ReactJS é uma biblioteca utilizada para criar componentes de interface.

![ReactJS](http://www.marcdias.com.br/wp-content/uploads/2016/07/reactjs.png)

O ReactJS funciona como um gerenciador da camada de visualização, onde é possível criar e reutilizar componentes, diminuindo assim a complexidade e facilitando o desenvolvimento das funcionalidades e do algoritmo. O ReactJS utiliza a técnica de Desenvolvimento Dirigido a Componentes(CDD - component driven development).

Sua principal função é a renderização dos componentes, diferentemente do AngularJS, que é feito para resolver vários problemas ao mesmo tempo. Isso faz com que o ReactJS se torne mais fácil de mexer e que possua melhor performance.

### 1.2. MeteorJS

Uma solução full-stack em JavaScript, ou seja, trabalha tanto com front-end quanto com back-end, logo, uma aplicação pode ser completamente desenvolvida utilizando o MeteorJS.

![MeteorJS](http://blog.thesecretlab.nl/wp-content/uploads/2015/07/meteor-logo.png)

O MeteorJS utiliza NodeJS e MongoDB no gerenciamento do banco de dados. O MeteorJS possui a seguinte filosofia: Simplicidade é sinônimo de produtividade(Simplicity Equals Productivity), isso por que o MeteorJS não necessita de tantas configurações ou extensões extras para executar suas tarefas, pois ele mesmo compila e exporta extensões de outros formatos para se adaptarem à ele.

### 1.3. MongoDB

O MongoDB se trata de um banco de dados orientado à documentos, os dados e documentos são autocontidos e autodescritivos.

![MongoDB](https://webassets.mongodb.com/_com_assets/cms/MongoDB-Logo-5c3a7405a85675366beb3a5ec4c032348c390b3f142f5e6dddf1d78e2df5cb5c.png)

Algumas das principais características desse tipo de banco de dados são a de que todas as informações importantes são contidas em um único documento, o banco é livre de esquemas, possui identificadores únicos universais (UUID), é possível consultar documentos com métodos de filtragem e agrupamento.

O MongoDB lida com documentos numa abordagem bidimensional, as tabelas possuem linhas e colunas.

## 2. Integração das Tecnologias

![imagem de integração das tecnologias](http://i.imgur.com/DXMPq5W.png)

Para que a aplicação funcione adequadamente, é necessário que haja comunicação entre as tecnologias utilizadas no projeto e cada uma é responsável por uma etapa deste processo.

* MongoDB: O MongoDB garantirá a persistência e o fornecimento de dados quando necessário ao MeteorJS.

* MeteorJS: O MeteorJS ficará responsável por toda a lógica da aplicação, atuando fortemente no lado do servidor.

* ReactJS: O ReactJS possuirá a função de alimentar-se das rotas providas pelo MeteorJS com o intuito de gerar a interface de usuário.

* Redux: O Redux é responsável por emitir as atualizações do state em resposta à ações.






