# Índice

[1. Constantes](#constantes)

[2. Constantes Mágicas](#constantes-m%C3%A1gicas) 

[![Voltar](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Voltar.png)](./#php-fundamentos)

***

## Constantes

Constantes são variáveis que não podem ser alteradas, segue algumas regras para criação de constantes:

* Utilize a função `define()`.
* Utilizar letras maiúsculas separadas por underline `_`.
* A referência a constante não deve possuir um `$` antes do nome.

_Exemplo:_

```php
define('TAXA_DE_JUROS', 5.9);
echo TAXA_DE_JUROS;
```

* É possível utilizar a palavra `const` para criação de constantes. 
* Constantes não podem receber variáveis utilizando a palavra `const`.
* Não é possível declarar Constantes dentro de outros `escopos` utilizando a palavra `const` .

_Exemplo:_

```php
const NOVA_TAXA = 2.5;
echo NOVA_TAXA;
```

* Para atribuir variáveis a uma Constante deve-se utilizar o `define()`.

 _Exemplo:_

```php
$valorVariavel = 2.8;
define('NOVISSIMA_TAXA', $valorVariavel);
echo NOVISSIMA_TAXA;
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Constantes Mágicas

O PHP fornece um grande número de [constantes predefinidas](https://www.php.net/manual/pt_BR/reserved.constants.php) para qualquer script que execute. A maioria dessas constantes, entretanto, são criadas por várias extensões, e estarão presentes somente quando essas extensões estiverem disponíveis, tanto por carregamento dinâmico quanto por compilação direta.

Há nove constantes mágicas, que mudam dependendo de onde são utilizadas. Por exemplo, o valor de __LINE__ depende da linha em que é utilizada em seu script. Todas essas constantes "mágicas" são resolvidas em tempo de compilação, ao contrário das constantes regulares que são resolvidas em tempo de execução. Essas constantes especiais são case-insentitive e estão descritas a seguir:

Acesse o link [Constantes Mágicas](https://www.php.net/manual/pt_BR/language.constants.predefined.php) para maiores detalhes:

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

[![Voltar](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Voltar.png)](./#php-fundamentos)
