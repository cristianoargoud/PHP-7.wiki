## Definição de uma Classe, Atributos e Métodos
* A palavra `class` define uma classe
* `public` define a visibilidade dos Atributos e Métodos da Classe
* É necessário usar a palavra `$this` para acessar os atributos da classe nos Métodos

_Exemplo:_

```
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
```

## Criando a classe
