## Laço de condição `IF` (SE) , `ELSE` (SENÃO).
* O IF valida o retorno de `TRUE` e o "ELSE" o retorno de `FALSE`, laços de condição sempre validam um retorno boolean.

_Exemplo:_

```
if(true) {
    echo "Verdadeiro - Primeira Linha <br>";
    echo "Verdadeiro - Segunda Linha <br>";
} else {
    echo "Falso - Primeira Linha <br>";
    echo "Falso - Segunda Linha <br>";
}
```

## Laço de condição "ELSE IF" encadeado.
* Também pode ser representado junto da seguinte maneira:  `elseif`.

_Exemplo:_

```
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

## Laço de condição `SWITCH`.
* A palavra `switch` realiza uma validação para vários casos possíveis.
* Para sair da condição é necessário utilizar a palavra `break`. 
* A palavra `default` é utilizada caso nenhum dos cases tenha sido validado como "TRUE".

_Exemplo:_

```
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


[VOLTAR](.)