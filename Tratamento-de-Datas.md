# Índice

[1. Definindo informações Locais](#definindo-informa%C3%A7%C3%B5es-locais)

[2. Tempo em Segundos](#tempo-em-segundos) 

[3. Formatação da Data Atual](#formata%C3%A7%C3%A3o-da-data-atual) 

[4. Formatação da Data e Hora](#formata%C3%A7%C3%A3o-da-data-e-hora) 

[5. Formatação Data e Hora formato Linux](#formata%C3%A7%C3%A3o-data-e-hora-formato-linux) 

[6. Criando DateObject](#criando-dateobject) 

[7. Definindo o TimeZone](#definindo-o-timezone) 

[![Voltar](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Voltar.png)](./#php-fundamentos)

***

## Definindo informações Locais
* Utilizando o **Setlocale()** para definir a região local Brasil

_Exemplo:_

```php
//Define informações Locais
setlocale(LC_ALL,'pt_BR', 'pt_BR.utf-8', 'pt_BR.utf-8', 'portuguese');
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Tempo em Segundos

_Exemplo:_

```php
//Tempo em segundos
echo time() ;   //1605039161
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Formatação da Data Atual
* Utiliza-se o **date()** para formatação de datas

_Exemplo:_

```php
//Data atual formatada
echo date('D, d \d\e M \d\e Y H:i A') ;   //Tue, 10 de Nov de 2020 20:12 PM
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Formatação da Data e Hora
* Utiliza-se o **strftime()** para formatação de data e hora.
* Utiliza o **setlocale()** para exibição.

_Exemplo:_

```php
//Formata data e hora com as configurações locais
echo strftime('%A, %d de %B de %Y', time()) ;   //terça-feira, 10 de novembro de 2020
```

### Formatação Data e Hora para o próximo dia

_Exemplo:_

```php
//Define a data para o próximo dia
$amanha = time() + (24 * 60 * 60);
echo strftime('%A, %d de %B de %Y', $amanha) ; // quarta-feira, 11 de novembro de 2020
```

### Formatação Data e Hora para o próxima semana

_Exemplo:_

```php
//Define a data para próxima semana
$proximasemana = strtotime('+1 week');
echo strftime('%A, %d de %B de %Y', $proximasemana) ;   // terça-feira, 17 de novembro de 2020
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Formatação Data e Hora formato Linux

_Exemplo:_

```php
//Formato de Hora Linux
$datafixa = mktime(15, 30, 50, 1, 25, 1975);
echo strftime('%A, %d de %B de %Y - %H:%M:%S', $datafixa) ;   //sábado, 25 de janeiro de 1975 - 15:30:50
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Criando DateObject
* Criando um objeto do Tipo DateTime

_Exemplo:_

```php
$agora = new DateTime();
```

### Formatando data com DateObject

_Exemplo:_

```php
//Método formatação de data 
$formatoData1 = 'D, d \d\e M \d\e Y';
$agora = new DateTime();
echo $agora->format($formatoData1) ; //Tue, 10 de Nov de 2020
```

### Método GetTimestamp

_Exemplo:_

```php
$formatoData2 = '%A, %d de %B de %Y';
$agora = new DateTime();
echo strftime($formatoData2, $agora->getTimestamp()) ; //terça-feira, 10 de novembro de 2020
```

### Data para a próxima semana com DateObject

_Exemplo:_

```php
$formatoData2 = '%A, %d de %B de %Y';
$amanha = new DateTime('+2 week');
echo strftime($formatoData2, $amanha->getTimestamp()) ; //terça-feira, 24 de novembro de 2020
```

### Formatação com Data Fixa

_Exemplo:_

```php
$formatoDataHora = '%A, %d de %B de %Y - %H:%M:%S';
$dataFixa = new DateTime('1975-01-25 15:30:50');
echo strftime($formatoDataHora, $dataFixa->getTimestamp()) ;  //sábado, 25 de janeiro de 1975 - 15:30:50
```

### Adicionando 1 dia com o método Modify()

_Exemplo:_

```php
$formatoDataHora = '%A, %d de %B de %Y - %H:%M:%S';
$dataFixa = new DateTime('1975-01-25 15:30:50');
$dataFixa->Modify('+1 day');
echo strftime($formatoDataHora, $dataFixa->getTimestamp()); //domingo, 26 de janeiro de 1975 - 15:30:50
```

### Setando data pelo Objeto setDate()

_Exemplo:_

```php
$formatoDataHora = '%A, %d de %B de %Y - %H:%M:%S';
$agora = new DateTime();
$agora->setDate(2000, 5, 20);
echo strftime($formatoDataHora, $agora->getTimestamp()) ; //sábado, 20 de maio de 2000 - 21:35:46
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

## Definindo o TimeZone

_Exemplo:_

```php
$tz = new DateTimeZone('America/Sao_Paulo');
$agora = new DateTime(null, $tz);
echo $agora->format('d/M/Y H:i:s');
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#)

[![Voltar](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Voltar.png)](./#php-fundamentos)
