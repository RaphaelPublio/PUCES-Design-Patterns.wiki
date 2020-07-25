# Exercício Creational 

**1.** Nosso pedaço de software é uma classe de configuração para acesso de banco de dados (host, porta, usuário, senha, nome do banco de dados). Temos diferentes tipos de fontes para essa configuração (variáveis de ambiente, arquivo usando uma convenção de nome, mensageria para se atualizar em tempo real com servidores de configuração). Sua missão é criar essa estrutura de leitura e configuração. A parte de leitura de mensageria de uma fila pode ser mockada, mas o processamento da mensagem não a mensagem deve ser uma string que será processada e interpretada para gerar a configuração.

**Obs:** o resultado dessa configuração é um POJO / JSON / Record / struct com os dados de (host, porta, usuário, senha, nome do banco de dados).

**2.** Garanta que a configuração que você fez no exercício anterior seja uma única instância para que não seja necessário ficar recriando e lendo a configuração a cada chamada.

**3.** A criação de uma conexão com banco de dados depende de três passos na devida ordem: uma configuração (advinda de diferentes fontes), um teste de conexão (ping no host), e da conexão em si. Crie uma estrutura que possibilite essas chamadas mockando o ping e a conexão de em si. A conexão deve ser um objeto que possua um método/ funcao chamado execute que receba uma string SQL e retorne uma lista de objetos / mapas / records.

Além disso, criar conexão com um banco de dados é uma tarefa custosa, então precisamos criar um pedaço de software que possa reutilizar uma conexão assim que ela não for mais necessária.

**Resposta.**

Nos **Pontos 1 e 3** eu utilizaria o Pattern Singleton, pois ele faz com que uma classe só possa ter uma instância e um ponto único de acesso a ela. Para garantir que uma classe só poderá ter uma instância, o seu construtor padrão é restringido com o modificador Private, o que determina que apenas a própria classe possa se instanciar, em seguida, disponibilizar um único método estático que retorna a única instância da classe.
É importante utilizar esse modelo, pois o recurso do banco de dados não aceita conexões infinitas e que a conexão com o banco de dados deverá ser fechada após sua utilização, ou seja, quando usamos o singleton e se a conexão com o banco não for fechada por alguma classe, o próximo acesso retornará erro uma vez que tentará abrir uma conexão já existente.

**Singleton:**

**Vantagens**

* Você pode ter certeza de que uma classe só terá uma única instância.
* Você ganha um ponto de acesso global para aquela instância.
* O objeto singleton é inicializado somente quando for pedido pela primeira vez.

**Desvantagens**

* Viola o princípio de responsabilidade única. O padrão resolve dois problemas de uma só vez.
* O padrão requer tratamento especial em um ambiente multithreaded para que múltiplas threads não possam criar um objeto singleton várias vezes.
* Pode ser difícil realizar testes unitários do código cliente do Singleton porque muitos frameworks de teste dependem de herança quando produzem objetos simulados. Já que o construtor da classe singleton é privado e sobrescrever métodos estáticos é impossível na maioria das linguagens, você terá que pensar em uma maneira criativa de simular o singleton. Ou apenas não escreva os testes.

Já no **Ponto 2** eu utilizaria o Factory Method, pois ele fornece uma interface para criar objetos em uma superclasse, ou seja, ele permite que as subclasses alterem o tipo de objetos que serão criados.
O interessante de utilizar esse modelo é quando precisamos economizar recursos do sistema reutilizando objetos existentes em vez de recriá-los.
Como estamos trabalhando com conexão de banco de dados, o lugar mais óbvio e conveniente onde esse código deve ficar é no construtor da classe cujos objetos estamos tentando reutilizar. No entanto, um construtor deve sempre retornar novos objetos por definição. Não pode retornar instâncias existentes. Neste caso precisamos ter um método regular capaz de criar novos objetos e reutilizar os existentes.

**Factory Method:**

**Vantagens** 
* Você evita acoplamentos firmes entre o criador e os produtos concretos.
* Princípio de responsabilidade única. Você pode mover o código de criação do produto para um único local do programa, facilitando a manutenção do código.
* Princípio aberto/fechado. Você pode introduzir novos tipos de produtos no programa sem quebrar o código cliente existente.

**Desvantagens** 
* O código pode se tornar mais complicado, pois você precisa introduzir muitas subclasses novas para implementar o padrão. O melhor cenário é quando você está introduzindo o padrão em uma hierarquia existente de classes criadoras


