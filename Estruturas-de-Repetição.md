## Laço `WHILE`
* Executa o laço enquanto a condição for "VERDADEIRA".

_Exemplo:_

```
const VALOR_LIMITE = 5;
$contador = 0;

while($contador < VALOR_LIMITE) {
    echo "while $contador <br>";
    $contador++;
}
```

## Laço `DO WHILE`
* Executa as instruções antes da validação do laço.
* Ao final da instrução deve ser colocado o ponto e virgula `;`.

_Exemplo:_

```
const VALOR_LIMITE = 15;
$contador = 0;

do {
    echo "do-while $contador <br>";
    $contador++;
} while($contador < VALOR_LIMITE);

```

## CONTINUE  e  BREAK
* A palavra `Continue` faz com que o laço salte para a validação e não execute mais nenhuma instrução.
* A palavra `Break` faz com que o laço While seja "FINALIZADO".

_Exemplo:_

```
const VALOR_LIMITE = 5;
$contador = 0;

//Laço Infinito
while(true) {
    if ($contador === 3) {
        $contador++;
        continue;   //Pula para a validação do While
    }    
    echo "while(true) $contador <br>";
    $contador++;
    if($contador >= VALOR_LIMITE) break; // Cancela o While
}
```

## Laço FOR
* O laço `For` executa uma instrução de código enquanto a validação não for `Verdadeira`.
* O laço possui três parâmetros separados por ponto e virgula `;` são eles:  `Inicializador da variável ; Validação ; Incremento`.

### Laço for com 3 parâmetros (Inicializador, Validação e Incremento).

_Exemplo:_

```
for($cont = 1; $cont <= 5; $cont++) {
    echo "$cont <br>";
}
```

### Laço for com 2 parâmetros (Validação e Incremento).

_Exemplo:_

```
for(; $cont <= 10; $cont++) {
    echo "$cont <br>";
}
```

### Laço for com 1 parâmetro (Validação).

_Exemplo:_

```
for(; $cont <= 15; ) {
    echo "$cont <br>";
    $cont++;
}
```

