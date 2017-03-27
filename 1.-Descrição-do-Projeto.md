Descrição do Projeto
=================================

## Histórico de versões

|Data|Versão|Descrição|Responsável|
|:--:|:----:|:--------|:----------|
|18/03/2016|0.1.0|Versão Inicial|[Matheus de Oliveira](https://github.com/MFire30)|
|19/03/2016|0.1.1|Glossário; Pequenas correções|[Matheus de Oliveira](https://github.com/MFire30)|

***

## Sumário

1. <a href="#intro">Introdução</a>
1. <a href="#glossario">Glossário</a>
1. <a href="#visao_geral">Visão Geral</a>
1. <a href="#perfis_usuario">Perfis de Usuário</a>
1. <a href="#funcionalidades">Funcionalidades</a>
***

<a name="intro"></a>
## 1. Introdução

Existem diversas técnicas e métodos para reforçar o conteúdo absorvido em sala de aula tais como o uso de _flash cards_, criação de perguntas, resumos, quizzes, dentre outros. Além disso, a tecnologia hoje permite que esses possam ser aplicados e forma mais rápida e em qualquer lugar, principalmente em dispositivos móveis como o _smartphone_.

Com isso em pauta, o projeto busca criar mais uma ferramenta que possa facilitar a revisão do conteúdo aprendido, com o foco no curso de Engenharia de Software da Universidade de Brasília, Campus Gama.

<a name="glossario"></a>
## 2. Glossário

* **ES:** Engenharia de Software.
* **UnB:** Universidade de Brasília, Brasil.
* **FGA:** Faculdade do Gama, um dos campus da Universidade de Brasília.

<a name="visao_geral"></a>
## 3. Visão Geral
A ferramenta que será desenvolvida em volta de quizzes, jogos de perguntas e seleção de respostas, que estarão diretamente ligadas às matérias que o curso de ES oferece. Há a possibilidade de variações, modos de jogos, nos quizzes, mas ainda necessitando que as perguntas sejam respondidas.

A ideia é que qualquer estudante de ES possa, em seu tempo livre, utilizar a ferramenta, escolher a matéria, escolher o conteúdo específico e então responder uma série de perguntas. Ao final do quiz, será apresentado uma pontuação que representa o desempenho do estudante em relação ao conteúdo escolhido. Além disso, a ferramenta irá prover outras formas de manter o estudante motivado a melhorar seu conhecimento a cerca de um conteúdo específico, como a utilização de um _ranking_.

<a name="perfis_usuario"></a>
## 4. Perfis de Usuário

A ferramenta se destina a um público mais específico:

* **Estudantes de graduação de ES da FGA:**
    São estudantes que cursam o curso de Engenharia de Software na Faculdade do Gama, UnB.

<a name="funcionalidades"></a>
## 5. Funcionalidades

Nessa seção, serão descritas as funcionalidades da ferramenta em alto-nível. O foco dessa seção não é descrever o design das funcionalidades.

* **Gerenciar conta**: O usuário poderá criar uma conta, utilizando no mínimo os campos: Email, senha e apelido. Após a criação da conta, o usuário poderá participar do _ranking_ e terá ferramentas para editar e remover sua conta do sistema.

* **Listagem de quizzes disponíveis**: O usuário poderá navegar entre os diversos quizzes disponíveis na ferramenta. Esses quizzes estarão dispostos e organizado em níveis, inicialmente escolhendo a disciplina e por fim o conteúdo. Escolhendo o último nível, o usuário será encaminhado para o quiz desejado.

* **Responder um quiz**: O usuário após escolher o quiz poderá respondê-lo. Diversas questões irão ser apresentadas ao usuário e essas deverão ser respondidas de acordo, utilizando da múltipla escolha para respondê-las. Ao final, será apresentado a pontuação que representa o desempenho do usuário em relação ao conteúdo do quiz. Essa pontuação poderá ser publicada no _ranking_ caso o usuário deseje e possua uma conta.

* **_Ranking_**: O usuário poderá visualizar o desempenho de outros usuários e o próprio em algum conteúdo de alguma disciplina. Essa listagem de desempenhos estará disponível em forma de _ranking_. 
