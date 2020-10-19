## Estrutura Básica da Função

_Exemplo:_

```
function ImprimirMensagens() {
    echo "Olá!";
    echo "Até a próxima!<br>";
}

ImprimirMensagens();
```

## Escopo da Função
* As variáveis criadas dentro da função não podem ser acessadas fora da mesma.
* Variáveis criadas dentro da função tem seu escopo próprio.

_Exemplo:_

```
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

```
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

## Argumentos e Retorno
* Podem ser passados variáveis como argumentos das funções
* Utiliza-se a palavra `return` para retornar valores na execução da função.

_Exemplo:_

```
$x = 4;
$y = 5;

function soma($a, $b) {
    $soma = $a + $b;
    return $soma;
}
echo soma($x,$y);  // 9
``` 

## Passando Argumentos por Referência
* Variáveis passadas por referências podem ser alteradas dentro da função.
* Para passar uma variável por referência utilize o simbolo `&` antes da variável.

_Exemplo:_

```
$variavel = 1;

function trocarValordeVerdade(&$a, $novovalor) {
    $a = $novovalor;
}

trocarValordeVerdade($variavel, 5);
echo $variavel; // 5
```

## Argumentos Variáveis
* Para passar vários argumentos utiliza-se três pontos `...` antes do nome da variável.
* Os argumentos passados são incluídos em uma array.
* Uma Array pode ser passada como argumento.

_Exemplo:_

```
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

## Argumentos com valor Padrão

_Exemplo:_

```
function saudacao($nome = 'Senhor(a)', $sobrenome = 'Cliente') {
    return "Bem Vindo, $nome $sobrenome!<br>";

}

echo saudacao();         //Bem Vindo, Senhor(a) Cliente!
echo saudacao('Sr', 'Professor');  ////Bem Vindo, Sr Professor!

```

## Declarando Tipos nos Argumentos

_Exemplo:_

```
//Definindo tipos de parametros como inteiros
function somar(int $a, int $b) {
    echo "somando $a + $b = ";
    return $a + $b;
}

echo somar(1, 2) . '<br>';   // somando 1 + 2 = 3
echo somar(1.7, 2.5) . '<br>';  // somando 1 + 2 = 3
echo somar(1, '4dois') . '<br>'; // somando 1 + 4 = 5
```

## Declarando Tipo de Retorno

_Exemplo:_

```
//define o retorno como inteiro
function somar($a, $b): int {
    return $a + $b;    
}

echo somar(1, 2) ;  // 3
echo somar(1.7, 2.5) ; // 4
echo somar(1, '4dois') ; //5
```

## Funções Anônimas
* Funções Anônimas são definidas sem nome.
* A função Anônima é atribuída a uma variável.

_Exemplo:_

```
//Função Anonima
$soma = function ($a, $b) {
    return $a + $b;
};

echo $soma(1, 2); // 3
```

## Funções Anônimas como Parâmetro
_Exemplo:_

```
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





[VOLTAR](.)
