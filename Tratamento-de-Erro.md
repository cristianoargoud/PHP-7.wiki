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

[VOLTAR](.)