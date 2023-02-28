# Cenário de negócio:
**1. O problema ou oportunidade percebida;**

A oportunidade do nosso negócio é que o usuário pode verificar avaliações sobre restaurantes (comida, atendimento, ambiente, localização, etc), assim, facilita a escolha do restaurante em que ele irá, e também, terá a possibilidade de avaliar o estabelecimento após sua experiência no local para ajudar outros usuários.

**2. A razão ou justificativa para esta demanda;**

A justificativa para essa demanda é garantir ao usuário uma melhor experiência com base nas avaliações positivas de outros usuários. Dessa forma, o usuário tem mais confiança de que ele terá uma boa experiência no restaurante em que ele for. Além de oferecer aos usuários a oportunidade de conhecer restaurantes novos, e aos proprietários dos estabelecimentos poderem divulgar seus restaurantes, disponibilizando o cardápio e fotos do local. 

**3. A descrição sucinta do produto de software que será produzido;**

Um Sistema que terá que realizar um cadastro para os usuários e proprietários dos estabelecimentos. O sistema mostrará um mapa com base na sua localização, com a possibilidade de escolher outras regiões, o nome dos restaurantes, os cardápios, as avaliações e fotos do local/comida. Com uma área para os usuários poderem fazer suas próprias avaliações, e outra área em que os usuários possam tirar dúvidas sobre o estabelecimento com os proprietários. 

**4. Identifique os clientes, usuários e demais envolvidos/impactados com o produto;**

Os clientes podem ser de qualquer faixa etária, desde que haja interesse em conhecer restaurantes ou verificar avaliações, já os proprietários dos restaurantes serão impactados com as avaliações dos usuários.  

**5. Identifique os principais critérios de qualidade para o produto.**

O sistema deve haver uma área de cadastro para que os usuários possam fazer avaliações, e quanto mais usuários fizerem avaliações irá garantir maior veracidade das avaliações. E também, caso houver uma foto fora dos padrões com conteúdo inadequado, o sistema passa por uma verificação para poder deletar a imagem 

# Modelo de caso de uso:

**1. Identificar casos de uso de negócio por ator(cumprir metas do usuário);**

![Captura de tela_20230227_225603](https://user-images.githubusercontent.com/111436426/221733063-514b3674-182b-44ed-a885-7bf9393d4c07.png)


**2. Descrever os casos de uso de forma resumida;**

_Cadastrar Restaurante:_ Na tela inicial do aplicativo, o usuário irá selecionar uma opção de menu, ao clicar ele terá acesso a algumas funções, uma delas será de registrar o restaurante, quando selecionada irá ter uma série de etapas, onde o proprietário do restaurante deverá, preencher uma ficha de informações pessoais, uma outra de informações sobre o restaurante, podendo adicionar fotos do local e o cardápio, e por fim o dono terá que esperar a aprovação da publicação do restaurante.

_Cadastrar Usuário:_ Na tela inicial do aplicativo, o usuário irá selecionar uma opção de menu para poder realizar seu cadastro, nela será apresentado um formulário para preencher informações pessoais, em que ele deve escolher um nome de usuário e senha.

_Realizar Login:_ Na tela inicial do aplicativo, o usuário irá selecionar uma opção de menu para poder realizar seu login, nela será pedido o nome de usuário e senha em que foi informado no momento do login.

_Procurar restaurante usando o Mapa:_ Um mapa da região com diversos restaurantes perto do usuário é apresentado, o usuário escolhe um restaurante e então são mostradas fotos do ambiente e comidas, logo em baixo as avaliações de outros usuários, e um botão que copia o endereço do restaurante para a área de transferência.

_Buscar Restaurante por Nome ou Endereço:_ Uma aba de pesquisa é apresentada ao usuário, a qual ele pode utilizar o endereço do restaurante ou procurar pelo nome do mesmo, assim aparecerá o restaurante que ele deseja pesquisar sobre ou avaliar, junto com recomendações relacionadas, no final é só ele selecionar o restaurante que ele procura.

_Realizar Avaliação:_ Após selecionar o restaurante, o usuário terá uma opção de dar sua nota, explicar o motivo dela contando sua experiência em relação a comida, ambiente, atendimento e localização, e até adicionar alguma foto no determinado restaurante.

_Tirar dúvidas:_ Na hora de selecionar o restaurante, terá uma aba em que será possível para os usuários realizarem perguntas para tirar dúvidas com os proprietários dos restaurante.

_Responder dúvidas:_ O perfil do restaurante será notificado de que há dúvidas a serem respondidas, então o proprietário será direcionado para aba de dúvidas em que ele poderá responder o que foi perguntado.


**3. Descrever 1 caso de uso crítico/mais importante do sistema de forma completa;**

![Captura de tela_20230227_224759](https://user-images.githubusercontent.com/111436426/221733107-c8b518a2-550d-44ac-957d-c1566e2e0a41.png)
![Captura de tela_20230227_224830](https://user-images.githubusercontent.com/111436426/221733111-0eac0843-db6d-458d-b25d-254e0a322a2f.png)
![Captura de tela_20230227_224844](https://user-images.githubusercontent.com/111436426/221733132-a637f326-100d-4603-806b-bf33bcd5aac9.png)
![Captura de tela_20230227_224854](https://user-images.githubusercontent.com/111436426/221733139-fd124991-89a0-4c9f-a002-6f848dcd9803.png)


**4. Desenvolver um diagrama de caso de uso UML para facilitar a visualização dos casos de uso listados no item 1.**

![Captura de tela_20230227_225629](https://user-images.githubusercontent.com/111436426/221733174-4d785ffa-fea4-439b-93b2-02389c2ccb8b.png)
