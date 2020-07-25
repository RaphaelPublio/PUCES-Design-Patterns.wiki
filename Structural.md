# Exercício Structural
**1.** Precisamos construir uma solução de transformação de objetos em tags HTML. Lembre-se que todas as tags HTML são consideradas elementos e que todo elemento pode possuir um conteúdo ou uma lista de outros elementos. Nosso desafio é conseguir organizar esses elementos em objetos.

Por exemplo, conseguir criar um span com negrito e itálico com uma chamada do tipo: `negrito(italico(span(“meu texto estiloso!”))) Ou negrito().addElement(italico).addElement(span().addContent(“meu texto estiloso!”)) `

E que a chamada negrito`(italico(span(“meu texto estiloso!”))).toHTML()`nos retorne a `String: <b><i><span>meu texto estiloso!</span></i></b>`

Considere que atributos em HTML possuem sempre o conteúdo em formato String. Por exemplo: `negrito(italico(span(“meu texto estiloso!”).addAttribute(“class”, “banana”))).toHTML()` nos retorne a `String: <b><i><span class=”banana”>meu texto estiloso!</span></i></b>`

Que padrões de projeto vocês conseguem usar aqui?

Limite-se aos elementos: a, p, span, italico, negrito. Comecem por fazer os exemplos funcionares, depois tentem criar o a e p para avaliar o quanto é dificil adicionar coisas na arquitetura de vocês.

**Resposta.**

Eu poderia utilizar o Decorator, pois ele permite que você acople novos comportamentos para objetos ao colocá-los dentro de invólucros de objetos que contém os comportamentos. Porém eu posso utilizar o adapter também, mas o Adapter muda a interface de um objeto existente, enquanto o Decorator melhora um objeto sem mudar sua interface. Além disso, o Decorator suporta composição recursiva, o que não seria possível quando utilizamos o Adapter.

Mas nesse caso eu vou utilizar o Composite, pois os padrões Composite  e Decorador podem ser visto como similares, uma vez que ambos usam o princípio de recursividade. O decorator pode ser visto como uma versão simplificada do padrão Composite, porém o Decorator apenas adiciona responsabilidades adicionais e não é usado para agregar objetos.

A intenção do padrão Composite é compor objetos em estruturas de árvore para representar hierarquia.

Por exemplo, em interfaces gráficas, um elemento gráfico pode ser formado pela composição de vários outros elementos. Uma página de internet pode conter um ou mais ícones, além de caixas de texto e vários outros elementos. Considerando que uma determinada hierarquia de classes indica um Elemento Gráfico, porém a superclasse comum à todas classes que representam elementos gráficos atômicos. Nesse caso, a "página" pode ser representada tanto como uma classe que contém zero ou mais elementos gráficos.

**Composite:**

**Vantagens**

* Você pode trabalhar com estruturas de árvore complexas mais convenientemente: utilize o polimorfismo e a recursão a seu favor.
* Princípio aberto/fechado. Você pode introduzir novos tipos de elemento na aplicação sem quebrar o código existente, o que agora funciona com a árvore de objetos.

**Desvantagens**
* Pode ser difícil providenciar uma interface comum para classes cuja funcionalidade difere muito. Em certos cenários, você precisaria generalizar muito a interface componente, fazendo dela uma interface de difícil compreensão.

**Decorator:**

**Vantagens**

* Você pode estender o comportamento de um objeto sem fazer um nova subclasse.
* Você pode adicionar ou remover responsabilidades de um objeto no momento da execução.
* Você pode combinar diversos comportamentos ao envolver o objeto com múltiplos decoradores.
* Princípio de responsabilidade única. Você pode dividir uma classe monolítica que implementa muitas possíveis variantes de um comportamento em diversas classes menores.

**Desvantagens**

* É difícil remover um invólucro de uma pilha de invólucros.
* É difícil implementar um decorador de tal maneira que seu comportamento não dependa da ordem da pilha de decoradores.
* A configuração inicial do código de camadas pode ficar bastante feia



