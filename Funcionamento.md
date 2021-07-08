Aqui descreveremos o funcionamento básico do aplicativo. Você pode testar o fluxo básico clicando [aqui](https://balsamiq.cloud/srg8jgk/pe79yj1/r2278?f=N4IgUiBcCMA0IDkpxAYWfAMhkAhHAsjgFo4DSUA2gLoC%2BQA%3D), e irá aparecer as mesmas telas que descreveremos aqui, porém de forma interativa, onde você pode clicar nas opções e andar pelas telas.

## Tela de carregamento
Enquanto o aplicativo está carregando, é exibida uma tela com a logo do aplicativo para o usuário.  


<img src="https://github.com/eppica/Test-Drive/blob/main/assets/images-mock/TelaCarregamento.png" width="280px"/>


## Tela de conteúdo
Sendo a tela inicial do aplicativo, aqui temos listados todos os conteúdos da prova teórica, e o usuário pode escolher qualquer uma das opções para realizar um questionário, ou selecionar a opção **Simulado**, para realizar uma prova nos padrões do DETRAN. Nesta tela também existe um botão onde ele pode acessar o [Menu](#menu).  


<img src="https://github.com/eppica/Test-Drive/blob/main/assets/images-mock/TelaInicial.png" width="280px"/>


## Questionários e simulado
Clicando em uma das opções, há uma tela que exibe as configurações do teste para o usuário, onde ele deve clicar em **Começar** para iniciar o teste. Após isso, irá aparecer algum dos [Tipos de questão](#tipos-de-questão). As questões serão armazenadas em um banco de dados.  

<img src="https://github.com/eppica/Test-Drive/blob/main/assets/images-mock/QuestoesLegislacao.png" width="280px"/>

## Tipos de questão
Dentro dos questionários, o usuário pode encontrar três tipos de questões:
- Questões com pergunta e resposta em texto
- Questões com imagem como pergunta e texto como resposta
- Questões com texto como pergunta e imagem como respota


Em todas as telas de questões existem os botões **Anterior** e **Próximo**, para que o usuário possa navegar nas questões, exceto na primeira, onde o botão **Anterior** é inativo, e na última, onde o botão **Próximo** é substituido pelo **Finalizar**, e, clicando nesse botão, ele acessa o [Final do teste](#final-do-teste). 

<img src="https://github.com/eppica/Test-Drive/blob/main/assets/images-mock/ExemploQuestaoTexto.png" width="280px"/>
<img src="https://github.com/eppica/Test-Drive/blob/main/assets/images-mock/ExemploQuestaoImagem.png" width="280px"/>
<img src="https://github.com/eppica/Test-Drive/blob/main/assets/images-mock/ExemploQuestaoRespostaImagem.png" width="280px"/>  

Além disso, existe um botão para que o usuário saia do teste a qualquer momento.  
Este botão exibe um alerta, para confirmar se o usuário realmente deseja sair do teste. Ao confirmar, ele retorna à [Tela de Conteúdo](#tela-de-conteúdo).  
<img src="https://github.com/eppica/Test-Drive/blob/main/assets/images-mock/ExemploAlerta.png" width="280px"/>



## Final do teste
Ao finalizar o teste, são exibidos a quantidade de acertos e o tempo gasto naquele teste.  Já clicando em **Continuar**,  ele retorna à [Tela de conteúdo](#tela-de-conteúdo).  


<img src="https://github.com/eppica/Test-Drive/blob/main/assets/images-mock/TelaFinalQuestao.png" width="280px"/>  
<br>
Também existe um botão para que o usuário possa rever suas respostas e o gabarito.   
<br> 

<img src="https://github.com/eppica/Test-Drive/blob/main/assets/images-mock/ExemploQuestaoTextoRever.png" width="280px"/>
<img src="https://github.com/eppica/Test-Drive/blob/main/assets/images-mock/ExemploQuestaoImagemRever.png" width="280px"/>
<img src="https://github.com/eppica/Test-Drive/blob/main/assets/images-mock/ExemploQuestaoRespostaImagemRever.png" width="280px"/>  

Ao finalizar a revisão das respostas, ele retorna ao [Final do teste](#final-do-teste).

## Menu
Além do conteúdo principal, o usuário conta com um Menu, onde ele pode acessar as [Estatisticas](#estatísticas), as [Configurações](#configurações) e informações [Sobre](#sobre) o aplicativo. Nesta tela, o botão de menu é substituido por um ❌ para que o usuário retorne à [Tela de conteúdo](#tela-de-conteúdo).  
<img src="https://github.com/eppica/Test-Drive/blob/main/assets/images-mock/Menu.png" width="280px"/>

### Estatísticas
Aqui o usuário pode verificar sua frequência de estudos através de um gráfico diário e também seu percentual de acertos em cada conteúdo. Clicando na seta de voltar "**<**", ele retorna à [Tela de conteúdo](#tela-de-conteúdo).  

<img src="https://github.com/eppica/Test-Drive/blob/main/assets/images-mock/Perfil.png" width="280px"/>

### Configurações
Nas configurações o usuário pode configurar notificações para lembra-lo de estudar, e também o tempo e a quantidade de questoes de cada teste. Clicando na seta de voltar "**<**", ele retorna à [Tela de conteúdo](#tela-de-conteúdo).  

<img src="https://github.com/eppica/Test-Drive/blob/main/assets/images-mock/Configurações.png" width="280px"/>

### Sobre
Na tela sobre são exibidas informações a respeito do aplicativo. Como os desenvolvedores, a versão e agradecimentos. Clicando no ❌ ele retorna à [Tela de conteúdo](#tela-de-conteúdo).   


<img src="https://github.com/eppica/Test-Drive/blob/main/assets/images-mock/Sobre.png" width="280px"/>