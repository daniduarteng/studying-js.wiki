Instruções condicionais são usadas quando queremos tomar decisões com base em alguma validação, abaixo algumas palavras reservadas que utilizamos para fazer essas validações:

* if é um controle para tomar decisões fundamentadas em alguma validação

**Exemplo**: 

> const x = 3;

> const y = 7;

> if(x === 3) {
>      y = 3;
> }

_as condições dentro do parênteses após o if, sempre retorna um valor booleano (true ou false)_

* else acontece somente a validação do if for falsa

**Exemplo**:

> if(3 === 4){
>   return 'É igual';
> } else {
>   return 'É diferente';
> }

o retorno dessa condicional será: 'É diferente', pois a condição do if resultou em um valor falso

* else if é usado quando queremos testar mais de 3 condições

**Exemplo**:

> if (x === y) {

>  return 'É igual';

> else if(x > y) {

>  return 'X é maior de Y';

> else {

>  return 'X não é igual e nem maior que Y';

> }