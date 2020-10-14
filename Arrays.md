## O que e uma array?
* Array é uma estrutura que a partir de uma única variável você consegue acessar vários valores.
* Uma array armazena um conjunto de elementos, estes elementos podem ser de tipos diferentes: String, Float, Boolean, Inteiro, Objetos ou Array dentro de outro Array.

## Declaração de uma Array Indexado.

_Exemplo:_

```
$lista = array(1, 2, 3.4, "texto");
var_dump($lista); //  array(4) { [0]=> int(1)    [1]=> int(2)    [2]=> float(3.4)    [3]=> string(5) "texto" } 
print_r($lista);  //   Array ( [0] => 1     [1] => 2     [2] => 3.4    [3] => texto ) 
```

## Inspecionando Array pelos Indices:
* Os elementos de uma Array são inspecionados pelos uso de `[ ]` e o índice entre eles `[0]`.
* Indices em Array iniciam do Zero `0`.

_Exemplo:_

```
$lista = array(1, 2, 3.4, "texto");
$lista[0] = 1234;  //Alterando o valor da Array
print_r($lista); // Array ( [0] => 1234    [1] => 2    [2] => 3.4    [3] => texto )
echo $lista[0]; // 1234
echo $lista[1]; // 2
echo $lista[2]; // 3.4
echo $lista[3]; // Texto
echo $lista[4]; // NULL  (Este índice não existe retornando Nulo) 
```

## Arrays como Mapa:
* Para criar arrays como Mapa se utiliza o padrão `Chave => Valor` e uma virgula `,`  para separar os elementos.

_Exemplo:_

```
$dados = array(
    "idade" => 25,
    "cor" => "verde",
    "peso" => 49.8
);
print_r($dados); // Array ( [idade] => 25    [cor] => verde     [peso] => 49.8 ) 
```

## Inspecionando Array pelas chaves:

_Exemplo:_

```
echo $dados["idade"];
echo $dados["cor"];
echo $dados["peso"];
```

## Mesclando Arrays Indexadas com Arrays de Mapa:
* Dica: Não é aconselhável utilizar este método pois ele torna o código muito confuso!!!

_Exemplo:_

```
$lista = array(
    "a",
    "cinco" => "b",
    "c",
    8 => "d",
    "e",
    6 => "f",
    "g",
    8 => "h"
);
print_r($lista); // Array ( [0] => a
                 //         [cinco] => b 
                 //         [1] => c 
                 //         [8] => h 
                 //         [9] => e 
                 //         [6] => f 
                 //         [10] => g 
                 //       )
```


[VOLTAR](.)