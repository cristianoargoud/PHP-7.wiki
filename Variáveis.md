## Declaração de Variáveis

As variáveis do PHP iniciam com o simbolo de dolar `$`.
Para atribuir um valor a uma variável utiliza-se o simbolo igual `=`.

_Exemplo:_

```
<?php
   $numeroA = 13;
   echo var_dump($numeroA);   // int(13)
```

## Para verificar se uma variável está setada utiliza-se a função `isset()`.

_Exemplo:_

```
<?php
   $a = 3;
   $b = 16;
   $soma = $a + $b;
   echo isset($soma); // 1 
```

## Para remover o valor de uma variável utiliza-se a função `unset()`.

_Exemplo:_

```
<?php
   $a = 3;
   $b = 16;
   $soma = $a + $b;
   unset($soma);
   var_dump($soma);  //NULL 
```


## Variáveis em PHP não são fracamente tipadas, desta forma o valor e o tipo pode ser modificado a qualquer momento.

_Exemplo:_

```
<?php
   $variavel = 10;
   $variavel = "Agora sou uma string!";
   echo '<br>' . $variavel; // Agora sou uma string!
```

// Nomes de variável
$var = 'valida';
$var2 = 'valida';
$VAR3 = 'valida';
$_var_4 = 'valida';
$vâr5 = 'valida'; // evitar!
// $6var = 'invalida';
// $%var7 = 'invalida';
// $var8% = 'invalida';

echo '<br>';
var_dump($_SERVER["HTTP_HOST"]);