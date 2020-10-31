# Índice

[1. Laço de condição IF, ELSE](#la%C3%A7o-de-condi%C3%A7%C3%A3o-if-se--else-sen%C3%83o)

[2. Laço de condição ELSEIF encadeado](#la%C3%A7o-de-condi%C3%A7%C3%A3o-else-if-encadeado) 

[3. Laço de condição SWITCH](#la%C3%A7o-de-condi%C3%A7%C3%A3o-switch) 

[![Voltar](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Voltar.png)](./#php-fundamentos)

***

## Laço de condição `IF` (SE) , `ELSE` (SENÃO).
* O IF valida o retorno de `TRUE` e o "ELSE" o retorno de `FALSE`, laços de condição sempre validam um retorno boolean.

_Exemplo:_

```php
if(true) {
    echo "Verdadeiro - Primeira Linha <br>";
    echo "Verdadeiro - Segunda Linha <br>";
} else {
    echo "Falso - Primeira Linha <br>";
    echo "Falso - Segunda Linha <br>";
}
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Laço de condição "ELSE IF" encadeado.
* Também pode ser representado junto da seguinte maneira:  `elseif`.

_Exemplo:_

```php
if(false) {
    echo "Passo A<br>";
} else if(false) {
    echo "Passo B<br>";
} elseif(false) {
    echo "Passo C<br>";
} elseif(false) {
    echo "Passo D<br>";
} elseif(false) {
    echo "Passo E<br>";
} else {
    echo "Úlitmo Passo<br>";
}
```
[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Laço de condição `SWITCH`.
* A palavra `switch` realiza uma validação para vários casos possíveis.
* Para sair da condição é necessário utilizar a palavra `break`. 
* A palavra `default` é utilizada caso nenhum dos cases tenha sido validado como "TRUE".

_Exemplo:_

```php
$categoria = 'luxo';
switch ($categoria) {
    case 'luxo':
        $carro = 'Mercedes';
        $preco = 250000;
        break;
    //Agrupamento de "case"
    case 'suv':
    case 'suv simples':
        $carro = 'Renegade';
        $preco = 80000;
        break;
    case 'sedan':
        $carro = 'Etios';
        $preco = 55000;
        break;
    default:
        $carro = 'Mobi';
        $preco = 33000;
        break;
}
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

[![Voltar](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Voltar.png)](./#php-fundamentos)
