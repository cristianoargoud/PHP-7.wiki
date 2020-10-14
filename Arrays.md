## O que e uma array?
* Array é uma estrutura que a partir de uma única variável você consegue acessar vários valores.
* Uma array armazena um conjunto de elementos, estes elementos podem ser de tipos diferentes: String, Float, Boolean, Inteiro, Objetos ou Array dentro de outro Array.

## Declaração de uma Array Indexado.

_Exemplo:_

```
$lista = array(1, 2, 3.4, "texto");
var_dump($lista); //  array(4) { [0]=> int(1)    [1]=> int(2)    [2]=> float(3.4)    [3]=> string(5) "texto" } 
echo '<br>';
print_r($lista); //   Array ( [0] => 1     [1] => 2     [2] => 3.4    [3] => texto ) 
```

## Inspecionando Array pelos Indices:
* Os elementos de uma Array são inspecionados pelos uso de `[ ]` e o índice entre eles `[0]`.
* Indices em Array iniciam do Zero `0`.

_Exemplo:_

```
$lista = array(1, 2, 3.4, "texto");
$lista[0] = 1234;  //Alterando o valor da Array
print_r($lista); // Array ( [0] => 1234    [1] => 2    [2] => 3.4    [3] => texto )
echo '<br>' . $lista[0]; // 1234
echo '<br>' . $lista[1]; // 2
echo '<br>' . $lista[2]; // 3.4
echo '<br>' . $lista[3]; // Texto
echo '<br>' . $lista[4]; // NULL  (Este índice não existe retornando Nulo) 
```


[VOLTAR](.)