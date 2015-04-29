#Projecto Android 

###Descrição do projecto:

Pretende-se a implementação da aplicação "Quem Quer Ser Milionário". O objectivo desta é que o utilizador responda acertadamente a quinze perguntas de cultura geral. Cada uma destas perguntas tem um valor monetário associado.

![](https://dl.dropboxusercontent.com/u/1025579/Capture.PNG)

As perguntas número 5, 10 e 15 representam patamares de segurança, o que significa que, quando o utilizador as alcança ganha automaticamente o valor que lhes está associado. Durante o jogo, cada jogador dispõe de três ajudas: o 50:50, a ajuda do público, a ajuda telefónica. 

* 50:50 -> O dispositivo elimina aleatoriamente duas respostas erradas, ficando apenas com a resposta certa e uma resposta errada;
* Ajuda do público -> Apresenta ao jogador a resposta certa, com 70% dos votos e as restantes com 10%.
* Ajuda telefónica -> Apresenta ao jogador a resposta correcta através de um Toast (tendo em conta que no simulador não existe a possibilidade de realizar chamadas telefónicas, a resposta deve ser apresentada através de um Toast, no entanto nada impede a realização desta funcionalidade em modo opcional);

As perguntas devem ser obtidas através de um pedido HTTP com o método GET para [http://54.187.166.51:81/questions](http://54.187.166.51:81/questions "http://54.187.166.51:81/questions") .
O conteúdo da resposta ao pedido supra está no formato [JSON](http://json.org/).

###Funcionalidades / Objectivos:
* Por cada jogo, o utilizador apenas pode utilizar uma ajuda de cada;
* Deve ser possível a partilha do resultado obtido pelo utilizador numa rede social(em modo online);
* A aplicação deve permitir o funcionamento em modo offline, isto é, é possível que o utilizador continue a jogar mesmo sem acesso à internet. A implementação desta funcionalidade implica que todas as perguntas obtidas através do pedido HTTP com o método GET devem ser armazenadas no dispositivo de forma persistente.
* Sempre que existir conectividade, a aplicação deve garantir a obtenção das perguntas, através de um pedido HTTP com o método GET, de x em x tempo, onde x é um parâmetro configuravel pelo utilizador.



###Funcionalidades Extra *(opcionais)*:

* Obtenção e armazenamento da foto do utilizador;
* Permitir a paragem do jogo,isto é, permitir que o utilizador guarde o seu percurso no jogo actual e que posteriormente o retome;

###Entrega:
* A entrega do projecto deve ser feita por email. 
 
* Neste email deve constar:
	*  O link do repositório onde se encontra o código. A entrega e feita recorrendo à tag "entrega final". 
	*  Um relatório que contenha o desenho da arquitectura da aplicação e respectiva justificação. Neste devem constar também os objectivos iniciais do projecto e quais os objectivos alcançados, indicando quais as dúvidas e dificuldades experienciadas durante a realização do projecto. 
