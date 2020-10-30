# Escopo

[1. Definição de uma Classe, Atributos e Métodos](#defini%C3%A7%C3%A3o-de-uma-classe-atributos-e-m%C3%A9todos)

[2. Construtor e Destrutor](#construtor-e-destrutor) 

[3. Herança](#heran%C3%A7a) 

[4. Visibilidades](#visibilidades)

[5. Membros Estáticos](#membros-est%C3%A1ticos)

[6. Interface](#interface)

[7. Classe Abstrata](#classe-abstrata)

[8. Modificador Final](#modificador-final)

[9. Traits](#traits)

[10. Conflitos de Traits](#conflitos-de-traits)

[11. Métodos Mágicos](#m%C3%A9todos-m%C3%A1gicos)

[12. Polimorfismo](#polimorfismo)

***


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

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#escopo)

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

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#escopo)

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
[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#escopo)

## Visibilidades
* `public`:
  * Classe Instanciada:
    * Método: `Visível`
    * Propriedades: `Visível`
  * Classe Herdada:
    * Método: `Visível`
    * Propriedades: `Visível`
* `protected`:
  * Classe Instanciada:
    * Método:  `Não visível`
    * Propriedades: `Não visível diretamente`, `Visível por método público`
  * Classe Herdada:
    * Método: `Não visível diretamente`, `Visível por método público`
    * Propriedades: `Não visível diretamente`, `Visível por método público` 
* `private`:
  * Classe Instanciada:
    * Método:  `Não visível diretamente`, `Visível por método público`  
    * Propriedades: `Não visível diretamente`, `Visível por método público` 
  * Classe Herdada:
    * Método: `Não visível`, `Não herdado`
    * Propriedades: `Não visível`, `Não herdado`

_Exemplo:_

```php
class A {
    public $publico = 'Publico';
    protected $protegido = 'Protegido';
    private $privado = 'Privado';

    //Método visível fora do Objeto
    public function mostrarA() {
        //Método protegido visível fora da classe
        $this->naoMostrar();
        echo "Class a) Publico = {$this->publico} <br>";
        echo "Class a) Protegido = {$this->protegido} <br>";
        echo "Class a) Privado = {$this->privado} <br>";
    }

    protected function vaiPorHeranca() {
        echo 'Serei transmitido por herança! <br>'; 
    }
    
    //Não será mostrada fora do Objeto
    private function naoMostrar() {
        echo 'Não vou imprimir! <br>';
    } 
}

$a = new A();
$a->mostrarA(); 

//Herdando a Classe e recebendo as propriedades
class B extends A {
    public function mostrarB() {
        echo "Class B) Publico = {$this->publico} <br>";

        echo "Class B) Protegido = {$this->protegido} <br>";
        //Visível somente na classe que é criado
        echo "Class B) Privado = {$this->privado} <br>";
        //Só pode ser acessado dentro da classe que herdou
        parent::vaiPorHeranca();
    }
}

$b = new B();

$b->mostrarB();
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#escopo)

## Membros Estáticos
* Propriedades e constantes marcados com `static` pertencem a **Classe** e tem seu acesso diferenciado 
* Para acessar uma propriedade e constante `static` utiliza-se a palavra `self::`
* Para acessar um Método `static` deve-se acessar diretamente com `::`
* É possível acessar um static diretamente sem instanciar a classe 

_Exemplo:_

```php
class A {
    public $naoStatic = 'Variável de instancia';
    public static $static = 'Variável de classe (Estática)';

    public function mostrarA() {
        echo "Não estática = {$this->naoStatic} <br>";
        //Usando self:: para acessar uma variavel estatica
        echo "Estática = "  . self::$static . "<br>";
    }
     
    public static function mostrarStaticA() {
        echo "Função Estática = " . self::$static . "<br>";
    }
}

//Acessando via Instancia
$ObjetoA = new A();
$ObjetoA->mostrarA();
echo '<br>';

//Acessando uma variavel statica direto da classe
echo A::$static, ' Acesso direto a Classe<br>';
//Forma correta de acessar uma função estatica direto da classe
A::mostrarStaticA();

echo '<br>';
A::$static = "Alterado membro de classe!";
echo A::$static, '<br>'; //acessear diretamente pela classe
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#escopo)

## Interface
* Na interface deve-se definir métodos e comportamentos  que devem ser implementados a partir das classes
* Quando implementado interfaces as funções declaradas nestas devem ser obrigatoriamente implementadas
* Utiliza-se a palavra `implements` para referenciar uma **interface**
* Uma classe pode implementar múltiplas interfaces
* Interfaces devem apenas possuir os métodos **públicos** declarados 
* Uma interface pode estender de múltiplas interfaces utilizando a palavra `extends`

_Exemplo:_

```php
interface Animal {
    function respirar();
}

interface Mamifero {
    function mamar();
}

//Interface extendendo multiplas interfaces
interface Canino extends Animal, Mamifero {
    function latir(): string;
}


// Classe implementando multiplas Interfaces
class Cachorro implements Canino {
    function respirar()  {
        return 'Irei usar oxigênio!';
    }

    function latir(): string {
        return 'au au';
    }

    function mamar() {
        return 'Irei beber leite';
    }

}

$animal1 = new Cachorro();
echo $animal1->respirar(), '<br>';
echo $animal1->latir(), '<br>';
echo $animal1->mamar(), '<br>';
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#escopo)

## Classe Abstrata
* Uma interface possui 0% dos métodos implementados
* Uma classe concreta possui 100% dos métodos implementados
* Uma classe abstrata possui todos os métodos sem corpo ou todos os métodos implementados
* Uma classe abstrata não pode ser **Instanciada**
* Para definir uma classe abstrata utiliza-se a palavra `abstract` 
* O propósito de uma classe abstrata é ser **Herdada**
* Métodos abstratos pode ser apenas `public` ou `protected`
* Classes abstratas podem ser herdadas por outras classes abstratas
* Em uma classe **Concreta** estendida de uma classe **Abstrata** todos os métodos da classe abstrata devem ser definidos
* É possível aumentar o nível de visibilidade desde que ele seja aumentado

_Exemplo:_

```php
//Classe abastrata não é obrigado a implementar os METODOS
abstract class Abstrata {
    public abstract function metodo1();
    protected abstract function metodo2($parametro);
}

//Classe Abstrata herdada por outra classe abstrata
abstract class FilhaAbstrata extends Abstrata {
    public function metodo1() {
        echo "Executando método 1<br>";
    }   
    
    public abstract function metodo3();
}

//Na Classe CONCRETA os METODOS herdados são obrigados a serem implementados
class Concreta extends FilhaAbstrata {
    public function metodo1() {
        echo "Executando método 1 extendido <br>";
        //Chama diretamente o METODO da classe 
        parent::metodo1();
            }
    //Metodo protegido não pode ser acessado pela classe instanciada
    protected function metodo2($parametro) {
        echo "Executando método 2, com parametro $parametro <br>";        
    }

    public function metodo3() {
        echo "Executando método 3 <br>";
        $this->metodo2('interno');
    }
}

$c = new Concreta();
$c->metodo1();
$c->metodo3();
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#escopo)

## Modificador Final
* Evita que determinados Métodos ou Funções sejam sobrescritos
* Uma classe que não pode ser herdada utiliza a palavra `final`


_Exemplo:_

```php
//Classe Abstrata pode ter metodos Abstratos
//Classe Abstrata pode ter metodos Concretos
abstract class ClasseAbstrata {
    //Obrigatório a implementação na Classe Concreta
    abstract public function metodo1();

    //Função que não pode ser sobreescrita na Herança (final)
    final public function metodo2() {
        echo 'Não vou mudar!<br>';
    }
}

//Extendendo uma Classe Abstrata
class ClasseExtendida extends ClasseAbstrata {
    public function metodo1() {
        echo 'Executando médoto1<br>';
    }
}

//Instanciando uma Classe
$classe = new ClasseExtendida();
$classe->metodo1();
$classe->metodo2();

//Classe marcada como "final" não pode ser herdada, somente instanciada
final class Unica {
    public $atributo = 'valor único!!';
}

$unica = new Unica();
echo $unica->atributo;
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#escopo)

## Traits
* Reutilização de Código dentro de uma Classe sem o uso de herança
* Para utilizar um **Trait** utilize a palavra `use`
* Métodos e Atributos não podem ser acessados diretamente de um **Trait**

_Exemplo:_

```php
 trait Validacao {
    public $a = 'Valor a';
    public function ValidarString($parametro) {
        return isset($parametro) && $parametro !== '';
    }
}

trait ValidacaoMelhor {
     public $b = 'Valor b';
     //atributo privado 
     private $c = 'Valor c privado';
     public function validarStringMelhor($parametro) {
         return isset($parametro) && trim($parametro);
     }
}

//Classe utilizando metodos criados por "Trait"
class Usuario {
    use Validacao, ValidacaoMelhor;
    //Acesso o valor privado da "TRAIT"
    public function imprimirValorC() {
        echo '<br>', $this->c;
    }
}

//Instanciando a classe Usuario
$usuario = new Usuario();

//Acessando os Atributos das "TRAIT" utilizados pela classe
echo $usuario->a, '<br>';
echo $usuario->b, '<br>';
//Imprimindo o Atributo privado da TRAIT
echo $usuario->imprimirValorC();
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#escopo)

## Conflitos de Traits
* Tratamento para quando existe conflito de funções com o mesmo nome
* Para escolher qual função usar no conflito utiliza-se `insteadOf` e o simbolo `::`  ex: `trait::função insteadOf trait_ignorado`
* É possível utilizar um **Alias** para substituição do nome da função usando a palavra `as` ex: `trait::função as novonome`

_Exemplo:_

```php
// Tratamento para "Traits" duplicados
trait validacao {
    public function validarString($parametro) {
        return isset($parametro)  && $parametro !== '';
    }
}

trait validacaoMelhor {
    public function validarString($parametro) {
        return isset($parametro) && trim($parametro);
    }
}

class Usuario {
    //Utilizando o "insteadOf" para resolver conflitos
    use validacao, validacaoMelhor {
        validacaoMelhor::validarstring insteadOf validacao;
        //Resolução de conflito por substituição (Alias)
        validacao::validarString as validacaoSimples;
    }
}

$usuario = new Usuario();
//Função resolvida com "insteadOf"
$usuario->validarString(' ');
echo '<br>';
//Função resolvida por substituição
$usuario->validacaoSimples(' ');
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#escopo)

## Métodos Mágicos
* Para visualizar os métodos mágicos do PHP acessar o link:  [Métodos Mágicos](https://www.php.net/manual/pt_BR/language.oop5.magic.php)
* O construtor `__construct()` e o destrutor `__destruct()` são métodos mágicos
* Todos os métodos mágicos **DEVEM** ser declarados como public

_Exemplo:_

```php
class Pessoa {
    public $nome;
    public $idade;

    function __construct($nome, $idade) {
        echo 'Construtor Invocado!<br>';
        $this->nome = $nome;
        $this->idade = $idade;
    }

    function __destruct() {
        echo 'E morreu!';
    }
    //Permite que uma classe decida como se comportar quando convertida para uma string
    public function __toString() {
        return "{$this->nome} tem {$this->idade} anos.";
    }

    //Força a classe a ser convertida para uma String
    public function apresentar() {
        echo $this . "<br>";
    }
    //Utilizado para ler propriedades inacessíveis 
    public function __get($atrib) {
        echo "Lendo atributo não declarado: {$atrib}<br>"; 
    }
    //Utilizado para escrever dados em propriedades inacessíveis.
    public function __set($atrib, $valor) {
        echo "Alterando atributo não declarado: {$atrib}/{$valor}<br>";
    }
    //Utilizado ao invocar métodos inacessíveis em um contexto de objeto
    public function __call($metodo, $params) {
        echo "Tentando executar método (${metodo}), ";
        echo "com os parametros: ";
        print_r($params);
    }
}
//Executa o metodo construtor __construct()
$pessoa = new Pessoa('Ricardo', 40);

//Executa o __toString
$ pessoa->apresentar();

//Classe tenta retornar uma string e roda o método __toString()
echo $pessoa, '<br>' ;

//Utilizado uma propriedade inacessível com __get()
$pessoa->nomeCompleto;

//Tentando atribuir um valor a uma propriedade inacessível __set()
$pessoa->nomeCompleto = 'Novo Valor'; 

//Tentando executar um método não existente __call()
$pessoa->exec(1, 'Teste', True, [1,2,3]);

echo '<br>';
//E executa o destrutor __destruct()
$pessoa = null;
```

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#escopo)

## Polimorfismo
* Usar uma Classe que pode assumir o Papel de outras classes Ex: `Comida -> Arroz -> Feijao -> Sorvete`

_Exemplo:_

```php
abstract class Comida {
    public $peso;
}

class Arroz extends Comida {
    
}

class Feijao extends Comida {
    
}

class Pessoa {
    public $peso;

    function __construct($peso) {
        $this->peso = $peso;
    }
    //Parâmetro $comida é a classe Arroz
    public function comer(Comida $comida) {
        $this->peso += $comida->peso;
    }
}

//Instanciando a Classe Arroz
$c1 = new Arroz();
//Atribuindo o valor de "Peso" estendido da classe "Arroz"
$c1->peso = 0.50;

//Instanciando a Classe Feijao
$c2 = new Feijao();
//Atribuindo o valor de "Peso" estendido da classe "Feijao"
$c2->peso = 1.50;

//Instanciando a Classe Pessoa e atribuindo o "Peso" pelo Construtor
$p = new Pessoa(80.00);
//Atribuindo "Peso" da Classe "Arroz" ao "Peso" da classe "Pessoa"
$p->comer($c1);
$p->comer($c2);

echo $p->peso;
```
[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Topo.png)](#escopo)

[![Escopo](https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Voltar.png)](..)

<p align="left">
  <a href="https://github.com/cristianoargoud/PHP-7/wiki">
    <img src="https://raw.githubusercontent.com/cristianoargoud/PHP-7/main/imagens/Voltar.png" width=205 height=40>
  </a>
</p>
