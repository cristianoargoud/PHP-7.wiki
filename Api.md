## Definindo informações Locais
* Utilizando o **Setlocale()** para definir a região local Brasil

_Exemplo:_

```php
//Define informações Locais
setlocale(LC_ALL,'pt_BR', 'pt_BR.utf-8', 'pt_BR.utf-8', 'portuguese');
```


## Tempo em Segundos

_Exemplo:_

```php
//Tempo em segundos
echo time() ;   //1605039161
```

## Formatação da Data Atual
* Utiliza-se o **date()** para formatação de datas

_Exemplo:_

```php
//Data atual formatada
echo date('D, d \d\e M \d\e Y H:i A') ;   //Tue, 10 de Nov de 2020 20:12 PM
```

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

## Formatação Data e Hora formato Linux

_Exemplo:_

```php
//Formato de Hora Linux
$datafixa = mktime(15, 30, 50, 1, 25, 1975);
echo strftime('%A, %d de %B de %Y - %H:%M:%S', $datafixa) ;   //sábado, 25 de janeiro de 1975 - 15:30:50
```

