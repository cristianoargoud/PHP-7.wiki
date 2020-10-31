# Índice

[1. Declaração de Variáveis](#declara%C3%A7%C3%A3o-de-vari%C3%A1veis)

[2. Atribuições de Variáveis](#atribui%C3%A7%C3%B5es-de-vari%C3%A1veis) 

[3. Interpolação de Variáveis](#interpola%C3%A7%C3%A3o-de-vari%C3%A1veis) 

[4. Variáveis Variáveis](#vari%C3%A1veis-vari%C3%A1veis)

[5. Variáveis por Referência](#vari%C3%A1veis-por-refer%C3%AAncia)

[![Voltar](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Voltar.png)](./#php-fundamentos)

***

## Declaração de Variáveis

As variáveis do PHP iniciam com o simbolo de dolar `$`.

_Exemplo:_

```php
<?php
   $numeroA = 13;
   echo var_dump($numeroA);   // int(13)
```

## Para verificar se uma variável está setada utiliza-se a função `isset()`.

_Exemplo:_

```php
<?php
   $a = 3;
   $b = 16;
   $soma = $a + $b;
   echo isset($soma); // 1 
```

## Para remover o valor de uma variável utiliza-se a função `unset()`.

_Exemplo:_

```php
<?php
   $a = 3;
   $b = 16;
   $soma = $a + $b;
   unset($soma);
   var_dump($soma);  //NULL 
```


## Variáveis em PHP são fracamente tipadas, desta forma o valor e o tipo pode ser modificado a qualquer momento.

_Exemplo:_

```php
<?php
   $variavel = 10;
   $variavel = "Agora sou uma string!";
   echo '<br>' . $variavel; // Agora sou uma string!
```

## Os nomes das Variáveis seguem algumas regras são elas:
* São sensíveis à letra, ou seja, $Valor é diferente de $valor.
* Um nome de variável válido deve iniciar com um sublinhado OU uma letra, nunca deve ser iniciado com um número ou caractere especial.
* Seguindo as regras acima, são válidos caracteres de a-z, números e caracteres das tabelas ASCII de 128 a 255.

_Exemplo:_

```php
<?php
   // Nomes de variável
   $var = 'valida';
   $var2 = 'valida';
   $VAR3 = 'valida';
   $_var_4 = 'valida';
   $vâr5 = 'valida'; // evitar!
   // $6var = 'invalida';
   // $%var7 = 'invalida';
   // $var8% = 'invalida';
```

## O PHP possui algumas variáveis pré-definidas são elas:

Para maiores informações acessar o link [Variáveis pré-definidas](https://www.php.net/manual/pt_BR/reserved.variables.php) no manual do PHP.

| Variável | Descrição |
| ---- | ---- |
| Superglobais | Superglobais são variáveis nativas que estão sempre disponíveis em todos escopos
| $GLOBALS | Referencia todas variáveis disponíveis no escopo global
| $_SERVER | Informação do servidor e ambiente de execução
| $_GET | HTTP GET variáveis
| $_POST | HTTP POST variables
| $_FILES | HTTP File Upload variáveis
| $_REQUEST | Variáveis de requisição HTTP
| $_SESSION | Variáveis de sessão
| $_ENV | Environment variables
| $_COOKIE | HTTP Cookies
| $php_errormsg | A mensagem de erro anterior
| $HTTP_RAW_POST_DATA | Informação não-tratada do POST
| $http_response_header | Cabeçalhos de resposta HTTP
| $argc | O número de argumentos passados para o script
| $argv | Array de argumentos passados para o script

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Atribuições de Variáveis:
Para `atribuir` um valor a uma variável utiliza-se o simbolo igual `=`.

* Atribuição Simples: `$numero = 10;`

Para `subtrair` um valor a uma variável utiliza-se o simbolo menos `-`.

* Atribuição de Subtração :
    * (Binária): `$numero = $numero - 3;`
    * (Unária pós fixada):  `$numero--;`  //$numero = $numero - 1
    * (Unária pré fixada):  `--$numero;`  //$numero = $numero - 1
    * (Subtrativa):  `$numero -= 5;`  //$numero = $numero - 5


Para `somar` um valor a uma variável utiliza-se o simbolo mais `+`.

* Atribuição de Adição :
    * (Binária): `$numero = $numero + 1.5;`
    * (Unária pós fixada):  `$numero++;`  //$numero = $numero + 1
    * (Unária pré fixada):  `++$numero;`  //$numero = $numero + 1 
    * (Aditiva):  `$numero += 5;` //$numero = $numero + 5 

Para `multiplicar` um valor de uma variável utiliza-se o simbolo asterisco `*`.

* Atribuição de Multiplicação :
    * (Binária): `$numero = $numero * 2;`
    * (Multiplicativa):  `$numero *= 5;` //$numero = $numero * 5 

Para `dividir` um valor de uma variável utiliza-se o simbolo `/`.

* Atribuição de Divisão :
    * (Binária): `$numero = $numero / 2;`
    * (Divisiva) `$numero /= 5;` //$numero = $numero / 5; 

Para atribuir por `Módulo` utiliza-se o simbolo `%=`.

* (Módulo): `$numero %= 6;`  //4

Para atribuir por `Potência` utiliza-se o simbolo `**=`.

* (Potência): `$numero **= 4;`  //256

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Atribuir um valor padrão caso a variável não seja setada

* Atribuição padrão: `$valor = $variavelInexistente ?? 'valor default';`

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Interpolação de Variáveis:
Para interpolar uma variável utiliza-se as aspas duplas `"`.
No valor das variáveis é aconselhável utilizar chaves `{ }`.

_Exemplo 1:_

```php
<?php
   $numero = 10;
   echo "A sua nota é: $numero";    //A sua nota é: 10
```

_Exemplo 2:_

```php
<?php
   $objeto = 'caneta';
   echo "<br>Eu tenho 5 $objetos";   //Eu tenho 5
   echo "<br>Eu tenho 5 {$objeto}s.";  //Eu tenho 5 canetas
   echo "<br>Eu tinha 5 { $objeto}s mas perdi 3 {$objeto }s";  //Eu tinha 5 { caneta}s mas perdi 3 canetas
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Variáveis Variáveis:
As vezes, é conveniente possuir variáveis com nomes variáveis. Isto é, o nome de uma variável que pode ser definido e utilizado dinamicamente. Uma variável normal é definida com uma instrução como:


_Exemplo 1:_

```php
<?php

$a = 'valorA';
$$a = 'valorAA';
echo "$a {$$a} ${$a} $valorA"; //valorA valorAA valorAA

echo '<br>';
$epa = 'opa';
$opa = 'vish';
$vish = 'eita!!!!';
echo "$epa {$$epa} {$$$epa}"; //opa vish eita!!!
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Variáveis por Referência:
Valores por referência aproveitam o mesmo espaço reservado de uma variável já existente: 

_Exemplo 1:_

```php
<?php
$variavel = 'valor inicial';

// Atribuição por Valor
$variavelValor = $variavel;
echo $variavelValor;  //valor inicial
$variavelValor = 'novo valor';
echo $variavel;  // valor inicial
echo $variavelValor;  //novo valor

// Atribuição por Referência
$variavelReferencia = &$variavel;
$variavelReferencia = 'mesma referencia';

echo $variavel;  // mesma referencia
echo $variavelReferencia; //mesma referencia
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

[![Voltar](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Voltar.png)](./#php-fundamentos)
