## O que e uma array?
* Array é uma estrutura que a partir de uma única variável você consegue acessar vários valores.
* Uma array armazena um conjunto de elementos, estes elementos podem ser de tipos diferentes: String, Float, Boolean, Inteiro, Objetos ou Array dentro de outro Array.

## Formas de declarar uma Array.
* Existem duas formas de declarar uma array, usando parenteses `( )` ou usando conchetes `[ ]`:

_Exemplo:_

```
$exemplo1 = Array (0, 1, 2);  //Exemplo utilizando Parenteses 
$exemplo2 = [0, 1, 2];        //Exemplo utilizando conchetes
```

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

* Para adicionar um novo item no array:

_Exemplo:_

```
$lista[] = 'i';  //Adicionando um valor como índice
$lista['vinte'] = 'j';  //Adicionando um valor como chave
print_r($lista); // Array ( [0] => a
                 //         [cinco] => b 
                 //         [1] => c 
                 //         [8] => h 
                 //         [9] => e 
                 //         [6] => f 
                 //         [10] => g 
                 //         [11] => i    //Adicionado por índice
                 //         [vinte] => j //Adicionado por Chave
                 //       )

```

## Operação de Soma com Arrays:
* Em caso de conflito o Array mais a esquerda tem preferência;

_Exemplo:_

```
$dados1 = [
    "nome" => "Jose",
    "idade" => 28
];

$dados2 = [
    "naturalidade" => "Fortaleza",
    "endereço" => "Rua A"
];

$dadosCompletos = $dados1 + $dados2;
print_r($dadosCompletos);  //Array (   [nome] = Jose 
                           //          [idade] => 28
                           //          [naturalidade] => Fortaleza
                           //          [endereço] => Rua A 
                           //      )
```

## Interpolação de Arrays:
* Utiliza-se chaves `{ }` para interpolação de array.
* As chaves podem ficar antes do simbolo de dolar `$` ou após.

_Exemplo:_

```
$MinhaArray = [
    "nome" => "Jose",
    "idade" => 28
    "naturalidade" => "Fortaleza",
    "endereço" => "Rua A"
];
$indice = array_rand($MinhaArray);  //Array_rand() retorna um índice randomicamente da array
echo "$indice = $dadosCompletos[$indice]"; // Naturalidade = Fortaleza
// Chaves antes do dolar
echo "{$MinhaArray['idade']}";  //28
// Chaves após o dolar
echo " ${MinhaArray['idade']}";  //28
```

## Removendo um elemento da Array:
* Para remover um elemento da array utiliza-se a função unset():

_Exemplo:_

```
$MinhaArray = [
    "nome" => "Jose",
    "idade" => 28
    "naturalidade" => "Fortaleza",
];
unset($MinhaArray["nome"]); //Removendo um elemento pela chave
print_r($MinhaArray); //Array (   [idade] => 28
                      //          [naturalidade] => Fortaleza
                      //      )
unset($dadosCompletos); //Libera o array inteiro
```

## Realizando Merge em Array de índices:

_Exemplo:_

```
$impares = [1, 3, 5, 7, 9];
$pares = [0, 2, 4, 6, 8];
$decimais = array_merge($pares, $impares);
//A array $decimais não estará ordenada
print_r($decimais);    //Array ( [0] => 0 [1] => 2 [2] => 4 [3] => 6 [4] => 8 [5] => 1 [6] => 3 [7] => 5 [8] => 7 [9] => 9 )
//Para ordenar a array utiliza-se a função sort().
sort($decimais); 
print_r($decimais);    //Array ( [0] => 0 [1] => 1 [2] => 2 [3] => 3 [4] => 4 [5] => 5 [6] => 6 [7] => 7 [8] => 8 [9] => 9 )
```


## Arrays Multidimensionais:
* Definindo arrays Multidimensionais:

_Exemplo:_

```
$dados = [
    [
        "nome" => "Roberto",
        "idade" => 26,
        "naturalidade" => "São Paulo"
    ],
    [
        "nome" => "Maria",
        "idade" => 25,
        "naturalidade" => "Bahia"
    ],
];
print_r($dados); // Array ( 
                 //            [0] => Array ( 
                 //                           [nome] => Roberto 
                 //                           [idade] => 26 
                 //                           [naturalidade] => São Paulo ) 
                 //            [1] => Array ( 
                 //                          [nome] => Maria 
                 //                           [idade] => 25 
                 //                           [naturalidade] => Bahia ) 
                 //       )
```

* Acessando elementos de uma Array Multidimensional:

_Exemplo:_

```
echo $dados[0]['idade']; // 26
echo $dados[1]['idade']; // 25
```

* Adicionando elementos em uma Array Multidimensional:

_Exemplo:_

```
$dados[] = [
    "nome" => "Florinda",
    "idade" => 30,
    "naturalidade" => "Cidade do México"
];
echo $dados[2]['idade']; //30
```

* Adicionando novos atributos a Array Multidimensional:

_Exemplo:_

```
$dados[2]["vizinho"] = "Chaves";
print_r($dados[2]);  //Array ( [nome] => Florinda 
                     //        [idade] => 30 
                     //        [naturalidade] => Cidade do México
                     //        [vizinho] => Chaves )
```

* Removendo elementos de uma Array Multidimensional:
   * Elementos removidos de uma array de índice não são reordenados.
_Exemplo:_

```
unset($dados[1]); 
print_r($dados);  // Array ( [0] => Array ( [nome] => Roberto 
                  //                        [idade] => 26 
                  //                        [naturalidade] => São Paulo ) 
                  //         [2] => Array ( [nome] => Florinda 
                  //                        [idade] => 30 
                  //                        [naturalidade] => Cidade do México 
                  //                        [vizinho] => Chaves )
                  //       ) 
```

## Arrays Constantes
* Arrays constantes não podem ter seus valores alterados.

_Exemplo:_

```
//Arrays de Indices
const FRUTAS = array('Laranja', 'Abacaxi');
echo FRUTAS[0]; // Laranja

//Arrays de Chaves
const CARROS = ["Fiat" => "Uno", "Ford" => "Fiesta"];
echo CARROS["Fiat"]; // Uno

//Utilizando o define() para criação
define('CIDADES', array('Belo Horizonte', 'Recife'));
echo CIDADES[1]; //Recife
```



[VOLTAR](.)