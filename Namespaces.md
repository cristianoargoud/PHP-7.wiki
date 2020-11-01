# Índice

[1. Operadores Aritméticos](#operadores-aritm%C3%A9ticos)

[2. Operador de Concatenação](#operador-de-concatena%C3%A7%C3%A3o) 

[3. Operadores de Comparação](#operadores-de-compara%C3%A7%C3%A3o) 

[4. Operadores Lógicos](#operadores-l%C3%B3gicos)

[5. Operador Ternário](#operador-tern%C3%A1rio)

[6. Tabela Verdade](#tabela-verdade)

[![Voltar](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Voltar.png)](./#php-fundamentos)

***



## Estrutura Básica de um Namespace
* Um dos principais objetivos de se utilizar **Namespaces** é evitar conflitos com a API do PHP, com a aplicação e biblioteca de terceiros.
* Possibilidade de criar Apelidos (Alias) para acessar Namespaces.
* A constante `__NAMESPACE__` armazena o nome da Namespace atual.
* Constantes criadas sem informar o Namespace serão criadas no Namespace **Raiz do PHP**.
* Para acessar uma constante criada no Raiz do PHP utiliza-se a `\` na frente do nome da constante.
* Funções são sempre criadas no Namespace atual.
* Funções da API podem ser recriadas, recriando as funções no Namespace atual e acessando de forma absoluta.

_Exemplo:_

```php
<?php namespace contexto; ?>

<div class="titulo">Exemplo Básico</div>

<?php 
//Imprime o nome da Namespace atual
echo __NAMESPACE__ . '<br>';
//Define uma constante associada ao Namespace atual
const constante1 = 123;

//Define uma constante no Raiz do PHP
define('constante2', 234);

//Define uma constante informando o Namespace
define(__NAMESPACE__ . '\constante3', 345);

//Define uma constante em outro Namespace
define('outro_contexto\constante4', 456);

//Constantes no Namespace Atual
echo constante1 . '<br>';
echo constante3 . '<br>';

//Constante acessada de forma absoluta
echo \contexto\constante3 .  '<br>';

//Acessando a constante por função
echo constant(__NAMESPACE__ . '\constante3') . '<br>';

//Constante na Raiz do PHP
echo constante2 . '<br>';
echo \constante2 . '<br>';

//Acessando a constante em outro Namespace
echo \outro_contexto\constante4 . '<br>';

 function strpos($str, $text) {
     echo "Buscando o texto '{$text}' em '{$str}' <br>";
     return 1;
 }

 //Função criada no Nomespace atual
 echo strpos('Texto genérico para busca','busca') . '<br>';
 //Função da API do PHP
 echo \strpos('Texto genérico para busca','busca') . '<br>';
```

## Sub-Namespaces

_Exemplo:_

```php
namespace App;

//Namespace Atual
echo __NAMESPACE__  . '<br>';
const constante = 123;

//Criando um Sub-Namespace dentro de "App" e alterando o atual
namespace App\Principal;
echo __NAMESPACE__  . '<br>';
const constante = 234;

//Imprime o Namespace Atual
echo constante . '<br>';
//Imprime em outro Namespace
echo constant('\\' . 'App' . '\constante') . '<br>';
echo \App\constante . '<br>';
```

## Use / As
* A palavra `use` é utilizada para se referir a uma informação em outra NameSpace
* A palavra `as` é utilizada para se criar um **Alias** para uma NameSpace

_Exemplo arquivo: "use_as_arquivo.php"_

```php
<?php 
namespace Primeiro\Segundo\Terceiro; 

echo __NAMESPACE__ . '<br>';
define(__NAMESPACE__ . '\constante', 123);

function soma($a, $b) {
    return $a + $b;
}

class Classe {
    public $var;

    function func() {
        echo __NAMESPACE__ . ' -> ' .
        __CLASS__ . ' -> ' . __METHOD__ . '<br>';
    }
}
```

_Exemplo arquivo: "use_as.php"_

```php
<?php namespace Outro\Nome; ?>

<div class="titulo">Use/As</div>

<?php 
//Imprime o Namespace Atual
echo __NAMESPACE__ . '<br>';

//Inclui o arquivo 
include('use_as_arquivo.php');

//Função para gerar conflito 
function somar($a, $b) {
    return $a . $b;
}

//Classe para gerar conflito
class Classe {
    public $var;

    function func() {
        echo __NAMESPACE__ . ' -> ' .
        __CLASS__ . ' -> ' . __METHOD__ . '<br>';
    }
}

//Usando o "use" para acessar a contante de outra NameSpace
use const Primeiro\Segundo\Terceiro\constante;
echo constante . '<br>';

//Criando um Alias para uma NameSpace
use Primeiro\Segundo\Terceiro as Alias;
//Acessando a função "Soma" em outro NameSpace por Alias
echo Alias\soma(1,2) . '<br>';

//Usando o "use" e o "as" para acessar uma função conflitante em outra NameSpace
use function Primeiro\Segundo\Terceiro\soma as SomaReal;
echo somaReal(1,2) . '<br>';

//Usando o "Alias" uma classe conflitante em outra NameSpace
$a = new Alias\Classe();
$a->func();

//Usando o "use" e o "as" para acessar uma classe conflitante em outra NameSpace
use \Primeiro\Segundo\Terceiro\Classe as NovaClasse;
$d = new NovaClasse();
$d->func();
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

[![Voltar](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Voltar.png)](./#php-fundamentos)
