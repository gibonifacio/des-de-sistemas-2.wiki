### Diagrama de sequência do caso de uso principal do sistema.

***



![WhatsApp Image 2023-05-08 at 21 44 50](https://user-images.githubusercontent.com/111436426/236966179-d3bbd0cd-5a31-4723-a1ee-5a21a2b7b995.jpeg)


### Padrões GRASP 

Quatro padrões GRASP que são utilizados:

***

O primeiro é o de Especialista que sugere que a responsabilidade seja atribuída à classe que possui as informações necessárias para cumprir a tarefa, e a classe que possui essa é a :telaAvaliacao,  pois ele possui todas as informação que são necessárias para a criação dessas novas instancias O segundo é o de Acoplamento Baixo, que sugere que as classes e objetos sejam projetados com um acoplamento mínimo, ou seja, com poucas dependências entre si, onde Avaliadora cria a instância Avaliação, fazendo com o que telaAvaliação, não se comunique com a Avaliação. Junto com isso a instância Avaliadora é fruto do terceiro padrão GRASP controlador, onde a responsabilidade de coordenar e gerenciar o fluxo de informações de objetos é atribuída a uma classe especifica que é a Avaliadora, onde ela é utilizada como uma mediadora entre a Avaliação e a telaAvaliação. O quarto padrão GRASP utilizado é o Criador que traz a responsabilidade de criar novas instancias que também são associadas a classe Avaliadora pois ela tem como função criar a própria classe avaliação no projeto.



