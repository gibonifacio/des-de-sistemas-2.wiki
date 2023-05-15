### Elabore uma visão de alto nível do sistema do projeto, utilizando o diagrama de componentes.

![image](https://github.com/gibonifacio/des-de-sistemas-2/assets/111436426/299ad00f-da1e-40a2-858c-8f627416f970)


### Descreva o motivo de um componente estar conectado a outro.


**SGBD:**

_**GerenciadorUsuário:**_ _Armazena dados do usuário_

_**GerenciadorAvaliação:**_ _Armazena dados da avalição do restaurante feita pelo usuário_

_**GerenciadorRestaurante:**_ _Armazena dados do restaurante_


**GerenciadorUsuário:**

_**ConsoleUsuário:**_ _ter acesso a interface própria do usuário que gera comandos para criação usuários e navegação no site._


**GerenciadorAvaliação:**

_**ConsoleAvaliação:**_ _ter acesso a interface da avaliação que gera comandos para criar novas avaliações e visualizar avaliações já criadas._


**GerenciadorRestaurante:**

_**ConsoleRestaurante:**_ _ter acesso a interface própria do restaurante que gera comandos para cadastrar os restaurantes e navegação no site._

