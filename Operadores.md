# Operadores Aritméticos

## Operações de Soma
* Para realizar operações de soma utiliza-se o operador `+`.

`Exemplo:`

```
echo 5 + 6.2;   //11.2
```

## Operações de Multiplicação
* Para realizar operações de multiplicação utiliza-se o operador `*`.

`Exemplo:`

```
echo 5 * 10;  //50
```


## Operações de Divisão
* Para realizar operações de divisão utiliza-se o operador `/`.

`Exemplo:`

```
echo 7 / 4;  //1.75
```

## Inteiro da Divisão

`Exemplo:`

```
echo intdiv(7, 4);  //1
```

## Arredondamento 

`Exemplo:`

```
echo round(7 / 4); //2
```

## Resto da Divisão 

`Exemplo:`

```
echo 7 % 4;  //3
```

## Valor Infinito 

`Exemplo:`

```
echo 7 / 0;  //INF
```

## Elevado na Potência 

`Exemplo:`

```
echo 4 ** 2;  //16
```

## Precedência dos Operadores 

`Exemplo:`

```
//  ()
//  **
//  /
//  *
//  %
//  +
//  -
```

# Operador de Concatenação
* Para concatenar valores utiliza-se o sinal de ponto `.`

_Exemplo:_

```
$Texto1 = "Meu";
$Texto2 =  "Concatenado";
echo $Texto1 . " Texto " . $Texto2;
```


# Operadores de Comparação
* Operadores de comparação sempre retornam um valor `boolean`.

## Operador de Igualdade `==`

_Exemplo:_

```
$a = 10;
$b = 20;
var_dump($a == $b); // bool(false)
```

## Operador de Igualdade  **Estrita**  `===`
* Este operador compara também os tipos de variáveis.

_Exemplo:_

```
$d = 10;
$e = "10";
var_dump($a === $b); // bool(false)
```


## Operadores de Diferença `!=`  ou `<>`

_Exemplo:_

```
$a = 10;
$b = 20;
var_dump($a != $b); // bool(true)
var_dump($a <> $b); // bool(true)
```

## Operador de Diferença  **Estrita**  `!==`
* Este operador compara também os tipos de variáveis.

_Exemplo:_

```
$d = 10;
$e = "10";
var_dump($a !== $b); // bool(true)
```


## Operador de comparação "Menor que"  `<`  

_Exemplo:_

```
$a = 10;
$b = 20;
var_dump($a < $b); // bool(true)
```

## Operador de comparação "Maior que"  `>`  

_Exemplo:_

```
$a = 10;
$b = 20;
var_dump($a > $b); // bool(false)
```

## Operador de comparação "Menor ou Igual"  `<=`  

_Exemplo:_

```
$a = 10;
$b = 20;
var_dump($a <= $b); // bool(true)
```

## Operador de comparação "Maior ou Igual"  `>=`  

_Exemplo:_

```
$a = 10;
$b = 20;
var_dump($a >= $b); // bool(false)
```

# Operadores Lógicos

## Operador lógico de "Negação"  `!=`
* O operador de negação inverte o valor lógico   

_Exemplo:_

```
var_dump(!true);  // bool(false)
```

# Operador Ternário
* O operador ternário é representado pelo simbolo de `?` para o "VERDADEIRO"  e `:` para "FALSE".   

_Exemplo:_

```
//Bloco IF/ELSE para exemplificar o operador ternário
$idade = 17;
if($idade >= 18) {
    $status = 'Maior de idade';
} else {
    $status = 'Menor de idade';
}

//Operador ternário
$status = $idade >= 18 ? 'Maior de idade' : 'Menor de idade';
echo "$status<br>";
```

# Tabela Verdade

## Operador lógico "E"  `&&`  `AND`

| A |  | B |  |  |
| ---- | ---- | ---- | ---- | ---- |
| V | && | V | = | V |
| V | && | F | = | F |
| F | && | V | = | F |
| F | && | F | = | F |


## Operador lógico "OU"  `||`  `OR`

| A |  | B |  |  |
| ---- | ---- | ---- | ---- | ---- |
| V | \|\| | V | = | V |
| V | \|\| | F | = | v |
| F | \|\| | V | = | v |
| F | \|\| | F | = | F |


## Operador lógico "(OU Exclusivo)"  `!=`  `XOR`

| A |  | B |  |  |
| ---- | ---- | ---- | ---- | ---- |
| V | != | V | = | F |
| V | != | F | = | v |
| F | != | V | = | v |
| F | != | F | = | F |



[VOLTAR](.)