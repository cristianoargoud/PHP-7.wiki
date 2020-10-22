## Hierarquia de erros no PHP
* Os erros no PHP podem ser acessados no seguinte link:

[Hierarquia de Erros do PHP](https://www.php.net/manual/pt_BR/language.errors.php7.php)


## Try / Catch
* No bloco `try` deve ficar o código que poderá gerar um erro.
* Cada bloco `catch` está associado a um tipo de erro.
* É possível existir vários blocos "catch" associados a um "try".

_Exemplo:_

```
try {
   echo intdiv(7,0) ;
} catch (Error $e) {
   echo "Ocorreu um erro !";
   echo 'Erro: ' . $e->getMessage() . '<br>';
}
```


##  Criando "Exceptions" 
* É possível criar exceções Próprias.
* Para que uma exceção seja lançada é preciso utilizar a palavra `throw`.
* É possível associar erros mais específicos com o "catch" ex: `DivisionByZeroError`.
* A palavra `Throwable` é utilizada para erros mais genéricos caso não exista um tratamento mais específico.
* O bloco `finally` sempre será executado.

_Exemplo:_

```
try {
    throw new Exception('Ocorreu um Erro de Exception!');
    echo intdiv(7,0);
} catch(DivisionByZeroError | Exception $e) {
    echo 'Divisão por zero<br>';
} catch(Throwable $e) {
    echo 'Erro encontrado: ' . $e->getMessage() . '<br>';
}  finally {
    echo 'Sempre executado!';
}
```


##  Criando Erros Personalizados por "Exception"
* É utilizado uma herança da classe "Exception"
* Deve ser criado uma função de "construtora" da classe, os seguintes parâmetros foram criados:
    * `$message`  - Uma mensagem.
    * `$code` - Código da exceção.
    * `$previous` -  Se a exceção não foi causada por outra exceção.
* É utilizado o `throw new` para gerar uma exceção da classe personalizada.
* Utilizado o `Try` e o `catch` para tratar a exceção.

_Exemplo:_

```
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




[VOLTAR](.)