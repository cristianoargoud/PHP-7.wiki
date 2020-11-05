## Sessão
* Para criar uma nova sessão utiliza-se a palavra `session_start()`.
* **session_start()** permite que um arquivo utilize uma sessão já criada anteriormente reaproveitando as variáveis desta sessão.
* A palavra `$_SESSION[]` permite criar variáveis dentro da sessão iniciada com **session_start()**.
* A palavra `session_destroy()` destrói a sessão atual.

_Exemplo arquivo: **basico_sessao.php**_

```php
<?php
//Permite utilizar a Sessão dentro do arquivo
session_start();

//Mostra os valores da sessão atual
echo 'Basico_Sessao: Valores atuais da Sessão: <br>';
print_r($_SESSION);
echo '<br>';
?>

<p>
    <a href="/sessao/basico_sessao_alterar.php">
    Alterar dados da Sessão
    </a>
</p> 

<p>
    <a href="/sessao/basico_sessao_limpar.php">Limpar Sessão</a>
</p>
```

_Exemplo arquivo: **basico_sessao_alterar.php**_

```php
<?php
//Permite utilizar a Sessão dentro do arquivo
session_start();

//Imprime os valores da sessão atual
echo 'Basico_Sessão_Alterar: Valores da Sessão <br>' ;
print_r($_SESSION);

//Adiciona o "nome" e "email" a Sessão
if(!$_SESSION['nome']) {
    $_SESSION['nome'] = 'Usuario';
}
//Adiciona o "email" a Sessão
if(!$_SESSION['email']) {
    $_SESSION['email'] = 'usuario@email.com';
}
?>

<p> 
    <b>Nome: </b> <?= $_SESSION['nome'] ?><br>
    <b>E-mail: </b> <?= $_SESSION['email'] ?>
</p>

<p>
    <a href="basico_sessao.php">Voltar</a>
</p>
```

_Exemplo arquivo: **basico_sessao_limpar.php**_

```php
<?php
//Permite ao arquivo utilizar a sessão
session_start();

//Destroi a sessão atual
session_destroy();
?>

<p>
    <a href="http://localhost:8080/exercicio.php?dir=sessao&file=basico_sessao">
    Basico Sessão
    </a>
</p> 
```