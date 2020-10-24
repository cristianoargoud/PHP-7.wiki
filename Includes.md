## Usando o Include
* A declaração `include` inclui e avalia o arquivo informado.

_Arquivo:  include_arquivo.php_

```
echo 'Carregando: include_arquivo.php<br>';

$variavel = 'Estou definida';

function soma($a, $b) {
    return $a + $b;
}
```

_Exemplo:_

```
include('include_arquivo.php');

echo soma(3,8) . '!<br>';
echo "O conteúdo da variável é '{$variavel}'.";

```

_Saída de Tela:_

```
Carregando: include_arquivo.php
11!
O conteúdo da variável é 'Estou definida'.
```

## Usando Include em Função
* Variáveis importadas pelo `include` dentro da função ficam visíveis somente dentro da função
* Funções importadas pelo `include` dentro da função ficam visíveis fora da função 

_Exemplo:_

```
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

```
Carregando: include_arquivo.php
Variável: Estou definida  
Função Soma: 7  
Variável:
Função Soma: 7
```

## Require vs Include
* Ao tentar incluir um arquivo inexistente o `include` gera um erro de "Warning" e continua a execução.

_Exemplo:_

```
ini_set('display_errors',1);
echo 'Usando Include com arquivo inexistente...<br>';
include('arquivo_inexistente.php');
```

_Saída de Tela:_

```
Usando Include com arquivo inexistente...
Warning: include(arquivo_inexistente.php): failed to open stream: No such file or directory ...
Fim do Arquivo
```

* Ao tentar incluir um arquivo inexistente o `require` gera um erro de "Fatal Error" e aborta a execução.

_Exemplo:_

```
ini_set('display_errors',1);
echo 'Usando Require com arquivo inexistente...<br>';
require('arquivo_inexistente.php');
```

_Saída de Tela:_

```
Usando Require com arquivo inexistente...
Fatal error: require(): Failed opening required 'arquivo_inexistente.php' (include_path='.;C:\php\pear') in ....
Fim do Arquivo
```



