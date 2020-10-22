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
}
```

