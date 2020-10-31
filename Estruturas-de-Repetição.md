# Índice

[1. Laço While](#la%C3%A7o-while)

[2. Laço Do While](#la%C3%A7o-do-while) 

[3. Continue e Break](#continue--e--break) 

[4. Laço For](#la%C3%A7o-for)

[5. Laço Foreach](#la%C3%A7o-foreach)

[![Voltar](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Voltar.png)](./#php-fundamentos)

***

## Laço `WHILE`
* Executa o laço enquanto a condição for "VERDADEIRA".

_Exemplo:_

```php
const VALOR_LIMITE = 5;
$contador = 0;

while($contador < VALOR_LIMITE) {
    echo "while $contador <br>";
    $contador++;
}
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Laço `DO WHILE`
* Executa as instruções antes da validação do laço.
* Ao final da instrução deve ser colocado o ponto e virgula `;`.

_Exemplo:_

```php
const VALOR_LIMITE = 15;
$contador = 0;

do {
    echo "do-while $contador <br>";
    $contador++;
} while($contador < VALOR_LIMITE);

```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## CONTINUE  e  BREAK
* A palavra `Continue` faz com que o laço salte para a validação e não execute mais nenhuma instrução.
* A palavra `Break` faz com que o laço While seja "FINALIZADO".

_Exemplo:_

```php
const VALOR_LIMITE = 5;
$contador = 0;

//Laço Infinito
while(true) {
    if ($contador === 3) {
        $contador++;
        continue;   //Pula para a validação do While
    }    
    echo "while(true) $contador <br>";
    $contador++;
    if($contador >= VALOR_LIMITE) break; // Cancela o While
}
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Laço FOR
* O laço `For` executa uma instrução de código enquanto a validação não for `Verdadeira`.
* O laço possui três parâmetros separados por ponto e virgula `;` são eles:  `Inicializador da variável ; Validação ; Incremento`.

### Laço for com 3 parâmetros (Inicializador, Validação e Incremento).

_Exemplo:_

```php
for($cont = 1; $cont <= 5; $cont++) {
    echo "$cont <br>";
}
```

### Laço for com 2 parâmetros (Validação e Incremento).

_Exemplo:_

```php
for(; $cont <= 10; $cont++) {
    echo "$cont <br>";
}
```

### Laço for com 1 parâmetro (Validação).

_Exemplo:_

```php
for(; $cont <= 15; ) {
    echo "$cont <br>";
    $cont++;
}
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Laço FOREACH.
* O laço é utilizado para percorrer todos os elementos de uma `Array`.

### Percorrendo o `Valor` da Array

_Exemplo:_

```php
$array = [
    1 => 'Domingo',
    'Segunda',
    'Terça',
    'Quarta',
    'Quinta',
    'Sexta',
    'Sábado'
];

foreach ($array as $valor) {
    echo "$valor <br>";
}
```

### Percorrendo a `Chave` e o `Valor` da Array

_Exemplo:_

```php
$array = [
    1 => 'Domingo',
    'Segunda',
    'Terça',
    'Quarta',
    'Quinta',
    'Sexta',
    'Sábado'
];

foreach ($array as $indice => $valor) {
    echo "$indice => $valor <br>";
}
```

### Percorrendo elementos de uma Matriz.

_Exemplo:_

```php
$matrix = [
    ['a', 'e', 'i', 'o', 'u'],
    ['b', 'c', 'd']
];

foreach ($matrix as $linha) {
    // echo "$linha <br>";
    foreach($linha as $letra) {
        echo "$letra ";
    }
    echo "<br>";
}
```

### Percorrendo elementos de uma `Array` e alterando os valores por `Referência`.

_Exemplo:_

```php
$numeros = [1, 2, 3, 4, 5];
//Atualiza os valores da Array pegando o endereço da variável
foreach ($numeros as &$dobrar) {
    $dobrar *= 2;
    echo "$dobrar <br>";
}
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

[![Voltar](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Voltar.png)](./#php-fundamentos)
