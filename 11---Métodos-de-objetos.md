Como vimos no item 10, podemos adicionar métodos aos objetos além as propriedades.

Como objetos são representações do mundo real, podemos ver as propriedades como características e os métodos como ações que aquele objeto faz

Criando um objeto:

`let celular = { marca: 'Xiaomi', cor: 'Branca'};`

Adicionando mais propriedades ao objeto celular:

`celular.operadora = 'Claro';`

Se chamar celular, verá que operadora foi incluída no objeto:

`celular = { marca: 'Xiaomi', cor: 'Branca', operadora: 'Claro};`

Agora vamos adicionar funções/métodos ao celular:

`celular.ligar = function(){`

 `return 'Estou ligando';`

`}`

Para chamar a função ligar:

`celular.ligar()`

Seu retorno será:

_'Estou ligando'_

 