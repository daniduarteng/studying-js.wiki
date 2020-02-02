No Javascript, existe 3 tipos de declarações que podemos fazer para armazenar valores são eles: var, let e const.

O tipo **var** é usado quando queremos uma variável global, que pode ser alterada a qualquer momento, sendo seu uso não recomendado, pois pode acabar sendo alterada em momentos inoportunos.

O recomendado quando você precisa de uma variável que é usar o **let**, que pode ser alterada sempre que necessário, porém seu escopo é local ou por bloco.

O tipo **const** é uma constante, ou seja é só criada uma vez, pode ser somente lida e diferente da var e let seu valor não pode ser alterado.

## Exemplos:

1. Como declaro uma variável chamada `myVar`, sem valor?

`let myVar;` _// usamos aqui let, pois queremos iniciar a variável sem valor e queremos alterar ela no futuro_

2. E agora, como atribuo o valor de 10 a variável myVar?

`myVar = 10;` _// podemos colocar qualquer valor a variável myVar, pode ser uma String, number, array, etc [(ver sessão tipo de dados)](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Guide/Values,_variables,_and_literals)_

3. Como crio uma variável chamada soma, que some os valores 15 e 8?

`const soma = 15 + 8;` _// aqui declaramos a variável soma como const, pois ela já inicia com um valor, no caso uma operação aritmética, que não irá ser alterada_