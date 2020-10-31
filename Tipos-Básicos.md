# Escopo

[1. Valores Literais](#valores-literais)

[2. Valores Inteiros](#valores-inteiros) 

[3. Valores Tipo Flutuante](#valores-tipo-flutuante) 

[4. Tipo String](#tipo-string)

[5. Concatenação](#concatena%C3%A7%C3%A3o)

[6. Tipo Booleano](#tipo-booleano)

[7. Conversões do Tipo Booleano](#convers%C3%B5es-do-tipo-booleano)

[![Voltar](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Voltar.png)](./#php-fundamentos)

***

## Valores Literais

No PHP é possível fazer operações diretamente nos valores.

_Exemplo:_

```php
  echo  1 + 2.3;
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Valores Inteiros

No PHP existe apenas um tipo de valor inteiro.

_Exemplo:_

```php
   echo  11;
   echo '<br>';
   //Comando que que inspeciona um valor no PHP
   var_dump(11);
   echo '<br>';
   //Constante com os valores Máximo e Mínimo para o tipo Inteiro
   echo PHP_INT_MAX, '<br>';
   echo PHP_INT_MIN, '<br>';
```

_Saída de Tela:_

```php
11
int(11)
2147483647
-2147483648
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Valores Tipo Flutuante

No PHP existe apenas um tipo de valor flutuante.

_Exemplo:_

```php
echo 1.1, '<br>';
var_dump(1.0);
echo '<br>';
echo PHP_FLOAT_MAX, '<br>';
echo PHP_FLOAT_MIN, '<br>';
```

_Saída de Tela:_

```php
1.1
float(1)
1.7976931348623E+308
2.2250738585072E-308
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Tipo String

No PHP as strings podem ser declaradas com aspas simples ` ' `ou aspas duplas ` " `.

_Exemplo:_

```php
   echo 'Eu sou uma string';
   echo '<br>';
   var_dump("Eu também");
```

_Saída de Tela:_

```php
Eu sou uma string
string(10) "Eu também"
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Concatenação 

No PHP para concatenar (unir) valores se utiliza o ponto `.`.

_Exemplo:_

```php
   //concatenação com aspas simples e aspas duplas
   echo("Nós também" . ' somos' . '<br>');
   //concatenação de string e valores
   echo("Número é " . 123);
   //concatenação string imprimindo com aspas simples e duplas
   echo "'Teste' " . '"Teste" ' . '\'Teste\' ' . "\"Teste\" " . "\\";
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Tipo Booleano 

No PHP é utilizado dois valores booleanos  Verdadeiro `True` e Falso `False`.
No PHP é possível converter outros tipos de valores para verdadeiro ou falso.

_Exemplo:_

```php
   echo '<br>' . var_dump(true);
   echo '<br>' . var_dump(False);
```

_Saída de Tela:_

```php
bool(true)
bool(false)
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Conversões do tipo Booleano 

_Segue as regras:_
```php
   echo '<br>' . var_dump((bool) 0); // apenas zero é false
   echo '<br>' . var_dump((bool) 20); //Outros números verdadeiro
   echo '<br>' . var_dump((bool) -1); //Valores negativos verdadeiro
   echo '<br>' . var_dump((bool) 0.0); //Falso
   echo '<br>' . var_dump((bool) 0.0000000001); //Qualquer numero diferente de zero é verdadeiro
   echo '<br>' . var_dump((bool) ""); // false
   echo '<br>' . var_dump((bool) "0"); // false
   echo '<br>' . var_dump((bool) " "); // todo resto é verdadeiro
   echo '<br>' . var_dump((bool) "00"); //verdadeiro
   echo '<br>' . var_dump((bool) "false"); //verdadeiro
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

[![Voltar](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Voltar.png)](./#php-fundamentos)
