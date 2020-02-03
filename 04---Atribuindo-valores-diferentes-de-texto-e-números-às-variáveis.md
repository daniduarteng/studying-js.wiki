Como aprendemos podemos adicionar valores de texto (String) ou números(number, floats) às variáveis, porém também podemos adicionar valores booleanos(true, false), arrays, objetos, valores nulos e indefinidos.

Quando criamos uma variável assim:

`let myVar;` // _``seu valor inicial é indefinido ou undefined``_

***

Quando queremos atribuir valores de verdadeiro ou falso, usamos os booleanos true e false:

`myVar = true;` ou `myVar = false;`


***

Também podemos colocar listas nas variáveis com o array:

`const myList = ['banana', 'maçã', 'morango'];`



Se quisermos somente pegar um determinado valor da lista, fazemos assim:

`myList[0]` _// retorna o valor banana_

`myList[1]` _// retorna o valor maçã_


***

Agora se quisermos atribuir métodos, propriedades de alguma coisa, usamos o objeto:

`const person = { name: 'Daniela', age: 25, speak: myFunctionSpeak() }`