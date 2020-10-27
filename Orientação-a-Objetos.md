## Definição de uma Classe, Atributos e Métodos
* A palavra `class` define uma classe
* `public` define a visibilidade dos Atributos e Métodos da Classe
* É necessário usar a palavra `$this` para acessar os atributos da classe nos Métodos

_Exemplo:_

```php
// Função = Metodo 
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
* O método `__construct()` é executado sempre que a classe é instanciada.
* O método `__destruct()` é executado quando o objeto é destruído.

_Exemplo:_

```php
class Pessoa {
    public $nome;
    public $idade;

    //Método Construtor recebendo parâmetros
    function __construct($novoNome, $idade = 18) {
        echo 'Constructor Invocado! <br>';
        $this->nome = $novoNome;
        $this->idade = $idade;
    }

    //Método Destrutor 
    function __destruct() {
        echo 'E morreu! <br>'; 
    }

    public function apresentar() {
        echo "{$this->nome}, {$this->idade} anos <br>"; 
    }
}

//Criar o objeto passando parâmetros
$pessoa = new Pessoa('Rebeca Maria', 40);

//Chama o Método do Objeto
$pessoa->apresentar();

//Chama o destrutor
unset($pessoa);


```

## Herança
* Para criar uma herança usar as palavras `class NovaClasse extends`
* Para reutilizar um método da Classe Pai utiliza-se a palavra `parent::`

_Exemplo:_

```php
//Criação da Classe
class Pessoa {
    public $nome;
    public $idade;

    function __construct($nome, $idade) {
        $this->nome = $nome;
        $this->idade = $idade;
        echo 'Pessoa Criada! <br>';
    }

    function __destruct() {
        echo 'Pessoa diz: Tchau !!';
    }

    public function apresentar() {
        echo "{$this->nome}, {$this->idade} anos<br>"; 
    }
}

//Criando um Herança da Classe Pessoa
class Usuario extends Pessoa {
    public $login;

    //Método Construtor
    function __construct($nome, $idade, $login) {
        //Reutilizando o construtor da classe Pai
        parent::__construct($nome, $idade);
        $this->login = $login;
        echo 'Usuario Criado! <br>';
    }

    //Método Destrutor
    function __destruct() {
        echo 'Usuário diz: Tchau <br>';
        //Chamando o Destruct da classe Pai
        parent::__destruct();
    }

    //Adicionando na função Apresentar
    public function apresentar() {
        echo "@{$this->login}: !!!";
        //Reutilizar a função da Classe Pai
        parent::apresentar();
    }
}

//Estancia a classe Usuario
$usuario = new Usuario('Gustavo Mendonça', 21, 'gust_mend');
$usuario->apresentar();

unset($usuario);
```


[VOLTAR](.)




