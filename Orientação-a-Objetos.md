## Definição de uma Classe, Atributos e Métodos
* A palavra `class` define uma classe
* `public` define a visibilidade dos Atributos e Métodos da Classe
* É necessário usar a palavra `$this` para acessar os atributos da classe nos Métodos

_Exemplo:_

```php
//Função = Metodo
class Cliente {
    //Atributos
    public $nome = 'Anônimo';
    public $idade = 18;

    //Cria um Metodo para a Classe
    public function apresentar() {
        //Usar $this para acessar as propriedades do objeto
        return "Nome: {$this->nome} <br> Idade: {$this->idade}<br>";
    }
}

//Cria um objeto da Classe
$c1 = new Cliente();

//Acessando os atributos padrões do objeto
echo "Nome: {$c1->nome} <br>";
echo "Idade: {$c1->idade} <br>";

//Altera os atributos do Objeto
$c1->nome = 'Ana Silva';
$c1->idade = 27;

//Executa o Método do Objeto
echo $c1->apresentar();
```

## Construtor e Destrutor

_Exemplo:_

```
class Pessoa {
    public $nome;
    public $idade;

    function __construct($novoNome, $idade = 18) {
        echo 'Constructor Invocado! <br>';
        $this->nome = $novoNome;
        $this->idade = $idade;
    }

    function __destruct() {
        echo 'E morreu! <br>'; 
    }

    public function apresentar() {
        echo "{$this->nome}, {$this->idade} anos <br>"; 
    }
}

//Criar o objeto passando parametros
$pessoa = new Pessoa('Rebeca Maria', 40);
$pessoa->apresentar();
//Chama o destrutor
unset($pessoa);

$pessoaB = new Pessoa('João Pessoa', 13);
$pessoaB->apresentar();
//Chama o destrutor com NULL
$pessoaB =  null;

```




