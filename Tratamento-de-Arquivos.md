## Abrindo Arquivo no Modo de Gravação

_Exemplo:_

```php
//Abre o arquivo no modo de "Gravação"
$arquivo = fopen('teste.txt','w');
//Grava dados no arquivo
fwrite($arquivo, "Valor inicial\n");
//Fecha o Arquivo
fclose($arquivo);
```

## Abrindo Arquivo no Modo de Inclusão

_Exemplo:_

```php
//Abre o arquivo no modo de "Inclusão"
$arquivo = fopen('teste.txt','a');
//Grava novos dados no arquivo
fwrite($arquivo, "Segunda linha\n");
//Fecha o Arquivo
fclose($arquivo);
```

## Lendo Arquivo linha a linha

_Exemplo:_

```php
//Abre o arquivo no modo de "Leitura"
$arquivo = fopen('teste.txt', 'r');
while (True) {
    $linha = fgets($arquivo);
	if ($linha==null) break;
	echo $linha . '<br>';
}

fclose($arquivo);
```

## Upload de Arquivos

_Exemplo:_

```php
if($_FILES && $_FILES['arquivo']) {
    $pastaUpload = 'C:\Users\usuario\Desktop\\' ;
    $nomeArquivo = $_FILES['arquivo']['name'];
    $arquivo = $pastaUpload . $nomeArquivo;
    $tmp = $_FILES['arquivo']['tmp_name'];

    if (move_uploaded_file($tmp, $arquivo)) {
        echo "<br>Arquivo válido e enviado com sucesso.";
    } else {
        echo "<br>Erro no upload de arquivo!";
    }
}
```
### Códgo HTML para Upload

```html
<!-- enctype é o encode que permite suporte de arquivos -->
<form action="" method="post"  enctype="multipart/form-data">
<input name="arquivo"  type="file">
<button>Enviar</button>
</form>
```