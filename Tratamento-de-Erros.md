# Índice

[1. Hierarquia de erros no PHP](#hierarquia-de-erros-no-php)

[2. Try Catch](#try--catch) 

[3. Criando Exceptions](#criando-exceptions) 

[4. Criando erros personalizados por Exception](#criando-erros-personalizados-por-exception)

[5. Mostrar erros na tela](#mostrar-erros-na-tela)

[6. Não mostrar erros na tela](#n%C3%A3o-mostrar-erros-na-tela)

[7. Filtrar os erros na tela](#filtrar-os-erros-na-tela)

[8. Função do Usuário para manipular erros](#fun%C3%A7%C3%A3o-do-usu%C3%A1rio-para-manipular-erros)

[![Voltar](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Voltar.png)](./#php-fundamentos)

***

## Hierarquia de erros no PHP
* Os erros no PHP podem ser acessados no seguinte link:

[Hierarquia de Erros do PHP](https://www.php.net/manual/pt_BR/language.errors.php7.php)

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Try / Catch
* No bloco `try` deve ficar o código que poderá gerar um erro.
* Cada bloco `catch` está associado a um tipo de erro.
* É possível existir vários blocos "catch" associados a um "try".

_Exemplo:_

```php
try {
   echo intdiv(7,0) ;
} catch (Error $e) {
   echo "Ocorreu um erro !";
   echo 'Erro: ' . $e->getMessage() . '<br>';
}
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

##  Criando "Exceptions" 
* É possível criar exceções Próprias.
* Para que uma exceção seja lançada é preciso utilizar a palavra `throw`.
* É possível associar erros mais específicos com o "catch" ex: `DivisionByZeroError`.
* A palavra `Throwable` é utilizada para erros mais genéricos caso não exista um tratamento mais específico.
* O bloco `finally` sempre será executado.

_Exemplo:_

```php
$t = 3;
$a = [1, 2, 3];
$b = [0,'$',1];
for($i = 0; $i < $t; $i++) {
    try {
      if(!is_numeric($a[$i])) {
        throw new Exception("Valor não pode ser convertido para inteiro: '{$a[$i]}'");
      } elseif(!is_numeric($b[$i])) {
        throw new Exception("Valor não pode ser convertido para inteiro: '{$b[$i]}'");
      } else {
        echo 'Resultado da Divisão: ' . intdiv($a[$i],$b[$i]) . '<br>' ;
      }
    } catch(DivisionByZeroError $e) {
        echo 'Erro: Divisão por zero não permitida' . '<br>' ;
    } catch(Exception $e) {
        echo 'Erro: ' . $e->getMessage() . '<br>';
    } finally {
      echo '--------------------------------------------------------------- <br>';
    }    
}
```

_Saída de Tela:_

```php
Erro: Divisão por zero não permitida
---------------------------------------------------------------
Erro: Valor não pode ser convertido para inteiro: '$'
---------------------------------------------------------------
Resultado da Divisão: 3
---------------------------------------------------------------
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

##  Criando Erros Personalizados por "Exception"
* É utilizado uma herança da classe "Exception"
* Deve ser criado uma função de "construtora" da classe, os seguintes parâmetros foram criados:
    * `$message`  - Uma mensagem.
    * `$code` - Código da exceção.
    * `$previous` -  Se a exceção não foi causada por outra exceção.
* É utilizado o `throw new` para gerar uma exceção da classe personalizada.
* Utilizado o `Try` e o `catch` para tratar a exceção.

_Exemplo:_

```php
class FaixaEtariaException extends Exception {
    public function __construct($message, $code = 0, $previous = null) {
        //Reutilizou o construtor da Classe Pai  
        parent::__construct($message, $code, $previous);
    }
}

function calcularTempoAposentadoria($idade) {
    if($idade < 18 ) {
        //Lança um exceção baseado em uma lógica
        throw new FaixaEtariaException('Ainda está muito longe');
    }
    if($idade > 70) {
        throw new FaixaEtariaException('Já deveria estar aposentado');
    }
    return 70 - $idade; 
}

$idadesAvaliadas = [15, 30, 60, 80];

foreach($idadesAvaliadas as $idade) {
    try {
        //Se for gerado uma exceção a execução salta para o "catch"
        $tempoRestante = calcularTempoAposentadoria($idade);
        echo "Idade: $idade, $tempoRestante anos restantes<br><br>";
    } catch(FaixaEtariaException $e) {
        echo "Não foi possível calcular para $idade anos.<br>";
        echo "Motivo: {$e->getMessage()}<br><br>";
    }
}

echo "Fim";
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Mostrar erros na tela
* Com o comando `ini_set()` é possível exibir erros na tela

_Exemplo:_

```php
ini_set('display_errors', 1);
echo  4 / 0 ;
```

_Saída de tela:_

```php
Warning: Division by zero in C:\Users\computador\Desktop\CURSO PHP\gerenciador_erro.php on line 6
INF
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Não Mostrar erros na tela
* Para não exibir os erros na tela utilizar o comando `ini_restore()`.

_Exemplo:_

```php
ini_restore('display_errors');
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Filtrar os Erros na tela
* Para filtrar quais erros devem ser reportados utilizar a função `Error_reporting()`.
* O PHP tem vários níveis de erros, usando esta função é possível definir o nível durante a execução do seu script.
* Retorna o nível anterior de error_reporting.
* Para maiores informações acessar:  [Error_reporting()](https://www.php.net/manual/pt_BR/function.error-reporting.php).

_Sintaxe:_

```php
error_reporting ([ int $nível ] ) : int 
```

_Exemplo:_

```php
//Mostra todos os tipos de Mensagens 
error_reporting(E_ALL);
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Função do usuário para manipular erros.
* O manipulador padrão de erros do PHP é completamente ignorado.
* As configurações de error_reporting() não terão efeito e o seu manipulador de erro será chamado.
* Para maiores informações acessar:  [set_error_handler](https://www.php.net/manual/pt_BR/function.set-error-handler.php).

_Sintaxe:_

```php
set_error_handler ( callback $error_handler [, int $error_types ] ) : mixed;
```

* $error_handler - Função do Usuário.
    * A função do usuário precisa aceitar dois parâmetros: o código de erro, e uma string descrevendo o erro. 
    * Existem três parâmetros opcionais que podem ser Informados:
        * o nome do arquivo no qual o erro aconteceu.
        * o número da linha na qual o erro aconteceu.
        * o contexto no qual o erro aconteceu (uma matriz que aponta para a tabela de símbolos ativos no ponto em que o erro aconteceu).
    * Se a função retornar FALSE então o manipulador de erro normal continua.
        
        _Sintaxe:_

        ```php
        handler ( int $errno , string $errstr [, string $errfile [, int $errline [, array $errcontext ]]] )
        ```
* $error_types - Tipos de Erros.
    * Pode ser usado para mascarar o uso da função error_handler da mesma maneira que a configuação error_reporting controla quais erros são exibidos. 
    * Sem esta mascara definida a função error_handler será chamada para cada erro sem se importar com a definição de error_reporting.
    * Existem 4 tipos de erros principais:
        * Notice - Continuam a execução do programa.
        * Warning - Continuam a execução do programa.
        * Fatal Error - Cancela a execução do programa
        * Parse Error - Cancela a execução do programa

_Exemplo:_

```php
function filtrarMensagem($errono, $errstring) {
    $text = 'include' ;
    // Retorna False se não encontrou a String
    return !!stripos(" $errstring", $text);    
}

set_error_handler('filtrarMensagem', E_WARNING);
```


[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

[![Voltar](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Voltar.png)](./#php-fundamentos)

