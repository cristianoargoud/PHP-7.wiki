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


