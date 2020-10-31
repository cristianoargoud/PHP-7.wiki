# Índice

[1. Usando o include](#usando-o-include)

[2. Usando include em função](#usando-include-em-fun%C3%A7%C3%A3o) 

[3. Require vs Include](#require-vs-include) 

[4. Include_Once, Require_Once](#includerequire-once)

[![Voltar](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Voltar.png)](./#php-fundamentos)

***

## Usando o Include
* A declaração `include` inclui e avalia o arquivo informado.

_Arquivo:  include_arquivo.php_

```php
echo 'Carregando: include_arquivo.php<br>';

$variavel = 'Estou definida';

function soma($a, $b) {
    return $a + $b;
}
```

_Exemplo:_

```php
include('include_arquivo.php');

echo soma(3,8) . '!<br>';
echo "O conteúdo da variável é '{$variavel}'.";
```

_Saída de Tela:_

```php
Carregando: include_arquivo.php
11!
O conteúdo da variável é 'Estou definida'.
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Usando Include em Função
* Variáveis importadas pelo `include` dentro da função ficam visíveis somente dentro da função
* Funções importadas pelo `include` dentro da função ficam visíveis fora da função 

_Exemplo:_

```php
function carregarArquivo() {
    include('include_arquivo.php');

    echo  'Variável: ' . $variavel  . '<br>';
    echo 'Função Soma: ' . soma(2,5) . '<br>';
}

carregarArquivo();
echo  'Variável: ' . $variavel  . '<br>';
echo 'Função Soma: ' . soma(2,5) . '<br>';
```

_Saída de Tela:_

```php
Carregando: include_arquivo.php
Variável: Estou definida  
Função Soma: 7  
Variável:
Função Soma: 7
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Require vs Include
* Ao tentar incluir um arquivo inexistente o `include` gera um erro de "Warning" e continua a execução.

_Exemplo:_

```php
ini_set('display_errors',1);
echo 'Usando Include com arquivo inexistente...<br>';
include('arquivo_inexistente.php');
```

_Saída de Tela:_

```php
Usando Include com arquivo inexistente...
Warning: include(arquivo_inexistente.php): failed to open stream: No such file or directory ...
Fim do Arquivo
```

* Ao tentar incluir um arquivo inexistente o `require` gera um erro de "Fatal Error" e aborta a execução.

_Exemplo:_

```php
ini_set('display_errors',1);
echo 'Usando Require com arquivo inexistente...<br>';
require('arquivo_inexistente.php');
```

_Saída de Tela:_

```php
Usando Require com arquivo inexistente...
Fatal error: require(): Failed opening required 'arquivo_inexistente.php' (include_path='.;C:\php\pear') in ....
Fim do Arquivo
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Include/Require vs Return
* Require e Include podem receber retornos de arquivos.
* Se o arquivo não possuir um `return` retorna `1`.
* Se o arquivo não existir retorna `false`.

_Arquivo: return_usado.php_

```php
$variavelRetornada = 'Sou um retorno';
return $variavelRetornada;
```

_Exemplo:_

```php
$valorRetorno = require('return_usado.php');
echo "$valorRetorno<br>";  //sou um retorno
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Include/Require Once
* Utilizando o `include_once` ou o `require_once` é possível fazer a chamada várias vezes

_Arquivo: include_once_arquivo.php_

```php
echo 'Carregando: include_once_arquivo <br>';

$variavel = 'Estou definida';

function somar($a, $b) {
    return $a + $b;
}
```

_Exemplo:_

```php
include('include_once_arquivo.php');
echo 'Variável: ' . $variavel . '<br>';
$variavel = 'Novo Valor';
include_once('include_once_arquivo.php');
echo 'Variável: ' . $variavel . '<br>';
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

[![Voltar](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Voltar.png)](./#php-fundamentos)