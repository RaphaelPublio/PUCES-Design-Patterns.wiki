# Exercício Behavioral
**1.** Cliente/servidor P2P: recebemos comandos de busca, lista vizinhos, upload e execução de scripts através de mensagens. Criem esse ponto de entrada que recebe uma mensagem e decide o que fazer baseado no corpo da mensagem. Exemplo de mensagens (não vale usar REST porque estamos falando de conexões RPC conectadas diretamente usando sockets entre os clientes):

`{ command: ‘search’, keywords: ‘music mp3’, destination: ‘100.22.11.25:8888’ }`

`{ command: ‘upload’, filename: ‘music.mp3’, content: [byte array] }`

`{ command: ‘execute’, script: ‘music.sh’}`

`{ command: ‘neighbors’, depth: 2, destination: ‘90.12.50.21:8975’}`

Cada cliente/servidor P2P tem uma lista de vizinhos conhecidos, quando recebe esse comando de neighbors ele lista os seus vizinhos e devolve como resultado do comando. O atributo `depth` nos diz com que profundidade precisamos listar nossos vizinhos. Por exemplo, para `depth: 1`, somente nosso nó lista os vizinhos. Contudo, se temos `depth: 2 `nós vamos listar nossos vizinhos e nossos vizinhos vão listar seus respectivos vizinhos. E assim por diante.

Precisamos ainda de um mecanismo de auditoria para logar quando, quais, de onde vieram e o conteúdo da mensagem desses comandos.

**Resposta.**

Eu utilizaria o Chain of Responsibility, pois ele permite que seja passado pedidos por uma corrente de handlers. Ao receber um pedido, cada handler decide se processa o pedido ou passa adiante para o próximo handler na corrente. Como o nosso programa vai processar vários pedidos utilizamos esse padrão, pois os pedidos são de diferentes tipos, mas os exatos tipos de pedidos e suas sequências são desconhecidas.

O mais importante desse padrão é que ele permite que você ligue vários handlers em uma corrente e, ao receber um pedido, pergunta para cada handler se ele pode ou não o processar. Dessa forma todos os handlers tem a chance de processar o pedido.

Como nós precisamos ainda de um mecanismo de auditoria para logar quando, quais, de onde vieram e o conteúdo da mensagem desses comandos, para esse caso eu utilizaria o método Observer, pois ele permite que você defina um mecanismo de assinatura para notificar múltiplos objetos sobre quaisquer eventos que aconteçam com o objeto que eles estão observando, ou seja, com esse método podemos saber de onde vieram e o conteúdo das mensagens desse comando.

Acredito que nesse caso também podemos utilizar o Mediator, pois ele é um padrão de projeto usado frequentemente quando deseja-se encapsular como os objetos interagem, ou seja, a comunicação entre os objetos é estabelecida através do Mediator, ele pode alterar o comportamento da aplicação (programa). O padrão promove o fraco acoplamento ao evitar que objetos se referiram uns aos outros explicitamente.

**Chain of Responsibility:**

**Vantagens**
 
* Você pode controlar a ordem de tratamento dos pedidos.
* Princípio de responsabilidade única: Você pode desacoplar classes que invocam operações de classes que realizam operações.
* Princípio aberto/fechado: Você pode introduzir novos handlers na aplicação sem quebrar o código cliente existente

**Desvantagens**
 
* Alguns pedidos podem acabar sem tratamento.

**Observer:**

**Vantagens**
 
* Princípio aberto/fechado: Você pode introduzir novas classes assinantes sem ter que mudar o código da publicadora (e vice versa se existe uma interface publicadora).
* Você pode estabelecer relações entre objetos durante a execução.

**Desvantagens**  
* Assinantes são notificados em ordem aleatória


**Mediator:**

**Vantagens**
 
* Diminuí consideravelmente o acoplamento (entre os Colegas) e consequentemente aumenta o reuso.
* Ocorre a eliminação de relacionamentos muitos para muitos (N para N)
* A política de comunicações fica centralizada no Mediator, logo, podemos alterar essa política sem precisar alterar os Colegas.

**Desvantagens**
  
* Em termos práticos a tendência do padrão Mediator é tornar-se complexo.A troca de complexidade, inicialmente na interação e, após a aplicação do padrão, a complexidade passa a ficar no Mediator o que dificulta a manutenção.


