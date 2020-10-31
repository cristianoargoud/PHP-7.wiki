# Índice

[1. Estrutura Básica da Função](#estrutura-b%C3%A1sica-da-fun%C3%A7%C3%A3o)

[2. Escopo da Função](#escopo-da-fun%C3%A7%C3%A3o) 

[3. Argumentos e Retorno](#argumentos-e-retorno) 

[4. Passando argumentos por referência](#passando-argumentos-por-refer%C3%AAncia)

[5. Argumentos Variáveis](#argumentos-vari%C3%A1veis)

[6. Argumentos com valor padrão](#argumentos-com-valor-padr%C3%A3o)

[7. Declarando tipos nos argumentos](#declarando-tipos-nos-argumentos)

[8. Declarando tipo de retorno](#declarando-tipo-de-retorno)

[9. Funções Anônimas](#fun%C3%A7%C3%B5es-an%C3%B4nimas)

[10. Funções Anônimas como Parâmetro](#fun%C3%A7%C3%B5es-an%C3%B4nimas-como-par%C3%A2metro)

[11. Parâmetro Callable na função Anônima](#par%C3%A2metro-callable-na-fun%C3%A7%C3%A3o-an%C3%B4nima)

[12. Parâmetro Closure na função Anônima](#par%C3%A2metro-closure-na-fun%C3%A7%C3%A3o-an%C3%B4nima)

[13. Função Recursiva](#fun%C3%A7%C3%A3o-recursiva)

[14. Retornando uma Função](#retornando-uma-fun%C3%A7%C3%A3o)

[![Voltar](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Voltar.png)](./#php-fundamentos)

***

## Estrutura Básica da Função

_Exemplo:_

```php
function ImprimirMensagens() {
    echo "Olá!";
    echo "Até a próxima!<br>";
}

ImprimirMensagens();
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Escopo da Função
* As variáveis criadas dentro da função não podem ser acessadas fora da mesma.
* Variáveis criadas dentro da função tem seu escopo próprio.

_Exemplo:_

```php
$variavel = 1;

function TrocaValor() {
    $variavel = 2;
    echo "Durante a função: $variavel <br>";  
} 

echo "Antes: $variavel <br>";  // 1
TrocaValor();
echo "Depois: $variavel <br>"; // 1
```

### Acessando variáveis fora Escopo da Função
* Para acessar Variáveis fora do escopo da função utilize a palavra `global`.

_Exemplo:_

```php
$variavel = 1;

function TrocaValordeVerdade() {
    global $variavel;   //Acessa a variavel de fora da função
    $variavel = 3;
    echo "Durante a função: $variavel <br>";
}

echo "Antes: $variavel <br>"; // 1
TrocaValordeVerdade();
echo "Depois: $variavel <br>"; // 3
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Argumentos e Retorno
* Podem ser passados variáveis como argumentos das funções
* Utiliza-se a palavra `return` para retornar valores na execução da função.

_Exemplo:_

```php
$x = 4;
$y = 5;

function soma($a, $b) {
    $soma = $a + $b;
    return $soma;
}
echo soma($x,$y);  // 9
``` 

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Passando Argumentos por Referência
* Variáveis passadas por referências podem ser alteradas dentro da função.
* Para passar uma variável por referência utilize o simbolo `&` antes da variável.

_Exemplo:_

```php
$variavel = 1;

function trocarValordeVerdade(&$a, $novovalor) {
    $a = $novovalor;
}

trocarValordeVerdade($variavel, 5);
echo $variavel; // 5
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Argumentos Variáveis
* Para passar vários argumentos utiliza-se três pontos `...` antes do nome da variável.
* Os argumentos passados são incluídos em uma array.
* Uma Array pode ser passada como argumento.

_Exemplo:_

```php
function SomaCompleta(...$numeros) {
    $soma = 0;
    foreach($numeros as $num) {
        $soma += $num;
    }
    return $soma;
}

echo SomaCompleta(1, 2, 3, 4, 5); //15

//Array passada como argumento
$array = [6 , 7, 8];
echo SomaCompleta(...$array);
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Argumentos com valor Padrão

_Exemplo:_

```php
function saudacao($nome = 'Senhor(a)', $sobrenome = 'Cliente') {
    return "Bem Vindo, $nome $sobrenome!<br>";

}

echo saudacao();         //Bem Vindo, Senhor(a) Cliente!
echo saudacao('Sr', 'Professor');  ////Bem Vindo, Sr Professor!
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Declarando Tipos nos Argumentos

_Exemplo:_

```php
//Definindo tipos de parametros como inteiros
function somar(int $a, int $b) {
    echo "somando $a + $b = ";
    return $a + $b;
}

echo somar(1, 2) . '<br>';   // somando 1 + 2 = 3
echo somar(1.7, 2.5) . '<br>';  // somando 1 + 2 = 3
echo somar(1, '4dois') . '<br>'; // somando 1 + 4 = 5
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Declarando Tipo de Retorno

_Exemplo:_

```php
//define o retorno como inteiro
function somar($a, $b): int {
    return $a + $b;    
}

echo somar(1, 2) ;  // 3
echo somar(1.7, 2.5) ; // 4
echo somar(1, '4dois') ; //5
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Funções Anônimas
* Funções Anônimas são definidas sem nome.
* A função Anônima é atribuída a uma variável.

_Exemplo:_

```php
//Função Anonima
$soma = function ($a, $b) {
    return $a + $b;
};

echo $soma(1, 2); // 3
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Funções Anônimas como Parâmetro
_Exemplo:_

```php
//Função Anonima
$soma = function ($a, $b) {
    return $a + $b;
};

//função passado por Parâmetro
function executar($a, $b, $op, $funcao) {
    $resultado = $funcao($a, $b);
    echo "$a $op $b = $resultado<br>";
}

executar(2, 3, '+', $soma ); // 2 + 3 = 5
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Parâmetro `Callable` na função Anônima
* Parâmetros definidos como `callable` aceitam tanto "Funções Anônimas" quanto "Funções Normais".

_Exemplo:_

```php
//função Anonima
$soma1 = function ($a, $b) {
    return $a + $b;
};
//função Comum
function soma2($a, $b) {
    return $a + $b;
}
//Passando o tipo Callable
function executar1($a, $b, $op, callable $funcao) {
    $resultado = $funcao($a, $b);
    echo "$a $op $b = $resultado<br>";
}

executar1(2, 3, '+', $soma1 ); // 2 + 3 = 5
executar1(4, 2, '+', soma2 );  // 4 + 2 = 8
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Parâmetro `Closure` na função Anônima
* Parâmetros definidos como `closure`  só aceitam  "Funções Anônimas".

_Exemplo:_

```php
//função Anonima
$soma1 = function ($a, $b) {
    return $a + $b;
};
//Passando o tipo Callable
function executar1($a, $b, $op, callable $funcao) {
    $resultado = $funcao($a, $b);
    echo "$a $op $b = $resultado<br>";
}

executar1(2, 3, '+', $soma1 ); // 2 + 3 = 5
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Função recursiva
* Funções recursiva devem sempre ter uma `Condição de Parada`.

_Exemplo:_

```php
//Chamada de função recursiva
function somaRecursivaUmAte($numero) {
    //Condicao de parada
    if($numero === 1) {
        return 1;
    } 
    return $numero + somaRecursivaUmAte($numero -1 );
}

echo somaRecursivaUmAte(10) ; // 55
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Retornando uma Função 
* Para se retornar uma função dentro de outra deve-se usar a palavra `use` para acessar as variáveis da função mais externa.
* Após a chamada da função principal deve-se passar os parâmetros da função de retorno `()()`.

_Exemplo:_

```php
function soma($a) {
    return function ($b) use ($a) {
        return $a + $b ;
    };
}
//Passando os dois parâmetros
echo soma(3)(3); // 6
```

### Retornando uma Função com chamada mais tardia
* Neste caso o retorno da função interna é chamada posteriormente em outra chamada

_Exemplo:_

```php
function soma($a) {
    return function ($b) use ($a) {
        return $a + $b ;
    };
}
//Passando $a e retornando a segunda função para a variável
$doisMais = soma(2);
echo '<br>' . $doisMais(10);
echo '<br>' . $doisMais(18);
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

[![Voltar](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Voltar.png)](./#php-fundamentos)