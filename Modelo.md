#Modelo utilizado para Movie

Está página estará dedicada a explicar como foi feita a definição de Movie e demais partes relacionadas.

## movie.rb

Neste arquivo foi definido que a classe "Movie" iria receber os métodos de `ApplicationRecord` e foram definidos critérios de validação dos campos que o objeto da classe deveria ter. No código que poderá ser visto em seguida, o termo `validates` é utilizado para definir o campo que deverá ser validado, e após as virgulas são definidas as validações a serem feitas. A validação `presence` determina que o campo deve ser preenchido para criação de uma instância da classe, o campo `length`  determina critérios de comprimento do campo, como tamanho mínimo e máximo.

```
class Movie < ApplicationRecord
  validates :titulo, presence: true
  validates :classificacao, presence: true
  validates :descricao, presence: true, length: { minimum: 10 }
  validates :dataLancamento, presence: true
end
```

## Esquema escolhido

Para definir o esquema, foi definida a classe "CreateMovies" que contem os métodos de ActiveRecord::Migration. Nela foi definido o método "change"
que contem a parte responsável por criar a tabela de "Movies" que irá conter as diversas instâncias do objeto no Banco de Dados. O código do método "change" é:
```
create_table :movies do |t|
  t.string :titulo
  t.string :classificacao
  t.text :descricao
  t.datetime :dataLancamento

  # Responsável por controlar data de criação e modificação
  t.timestamps
end
``` 

Neste código, dois campos são definidos como sendo do tipo string, um como texto(o que diferencia pelo tamanho de caracteres aceitos no objeto) e um como datetime para receber objetos do tipo Data. Como está no comentário, o t.timestamps inclui na tabela a data de criação do objeto e sua última modificação, que são ambos do tipo datetime.

## Controlador de Movie

Para conseguir definir as diferentes operações que precisariam ser feitas com as instâncias da classe Movie, foi criada a classe MoviesController incluindo os métodos de `ApplicationController`.

As definições que foram feitas são:
<ul>
<li> **index**: Define @movies como `Movie.all`, a qual lista todas as instâncias de Movie.
<li> **new**: Define @movie como Movie.new.
<li> **show**: Este método pega o ID que está sendo passado e utiliza o método "find(ID)" de Movie e atribui o resultado a @movie.
<li> **edit**: Como o método show, pega o ID e busca em Movie por ele para atribuí-lo a @movie.
<li> **destroy**: Obtem a instância de Movie pelo id, utiliza o método destroy nele e utiliza ´redirect_to root_path´ para renderizar a página raiz que foi definida.
<li> **create**: Utiliza Movie.new(movie_params) para obter a nova instância de movie e em seguida utiliza o método save no objeto criado. Se for um sucesso a página do filme criado é renderizada caso contrário o erro é informado.
<li> *update* : Utiliza o método find para encontrar a instância de Movie que será atualizada, utiliza o método update(movie_params) para atualizar a instância de movie. Se for um sucesso renderiza a página do filme atualizado, caso contrário mostra que ocorreu um erro.
</ul>

Para auxiliar os métodos criados, foi definida o método privado `movie_params` que obtém os parâmetros necessários para instanciar Movie e os passa para quem chamar o método.








 