### Códigos PHP podem ser utilizados dentro de um código HTML utilizando a tag `<?php` para iniciar o código e `?>` para finalizar o código. 
Com a utilização desta tag é necessário utilizar o ponto e virgula `;` para finalizar o código.

_Exemplo:_

```php
<html>
<head>
</head>
<body>
    <p>Exemplo de código PHP no HTML</p>

    <?php
        echo "minha linha php";
    ?>
</body>
</html>
```

### Pode-se utilizar uma *Short Tag*  `<?=` para abreviar o inicio do código e `?>` para finalizar.
Com a utilização de Short Tags não é necessário a utilização de ponto e virgula após o código PHP.

_Exemplo:_

```php
<p>10 mais 10 é igual a <?= 10 + 10 ?></p>
```

### Códigos HTML podem ser utilizado dentro do PHP.

_Exemplo:_

```php
<?php
echo 'Olá';
echo '<small>';
echo ' Mundo!';
echo '</small>';
?>

<?= "<div> Outra forma de me 'expressar'! </div>"  ?>
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

[![Voltar](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Voltar.png)](./#php-fundamentos)

