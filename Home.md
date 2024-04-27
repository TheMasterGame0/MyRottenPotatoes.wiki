# Funcionamento das páginas

Está parte será responsável por explicar o funcionamento das páginas feitas. Para mais informações sobre o modelo definido para o tipo "Movie", acesse o link [aqui](https://github.com/TheMasterGame0/MyRottenPotatoes/wiki/Modelo).

As páginas feitas em ruby com auxílio do Rails, possuem um sistema de routers para serem encontradas ao serem hospedadas pelo servidor. 
```
Rails.application.routes.draw do
  root "movies#index"

  resources :movies
end
```

O comando `root` é utilizado para definir qual será a página inicial, e o `resorources` define diversas funções que possibilitam o endereçamento de outras páginas sem precisar definir individualmente os comandos GET, POST e DELETE.

## Página Inicial

A página principal que lista todos os filmes que foram criados.

Para listar os filmes apresentados, é utilizada uma lista não ordenada `<ul>` realizando uma operação "do" com o @movies.each.
Os títulos dos valores gerados são colocados na lista junto com o link para a página do filme iterado. O código utilizado é como segue:
```
<% @movies.each do |movie| %>
 <li>
  <a href="<%= movie_path(movie) %>">
   <%= movie.titulo %>
  </li>
<% end %>
```

## Formulário

Para as páginas de criação de novos filmes e a edição de filmes existentes, foi utilizado um formulário que é idêntico em ambas as páginas. Como uma maneira de evitar a repetição de código, foi criado o arquivo `_form.html.erb` com o formulário que seria utilizado.

Iniciando com `<%= form_with model: movie do |form| %>` o formulário será iniciado com a variável form que será utilizada nos campos e utiliza como modelo o que foi definido em "movie" para poder fazer a associação dos valores que serão passados com os campos do objeto que será salvo.

Todos os campos seguem o mesmo padrão que ficou confinado em divs como a parte a seguir:
```
<div>
  <%= form.label "Título" %><br>
  <%= form.text_field :titulo %>
  <% movie.errors.full_messages_for(:titulo).each do |message| %>
    <div><%= message %></div>
  <% end %>
</div>
```
O campo de "Título" e "Classificação" foram do tipo `text_field` e os campos "Descrição" e "Data de Lançamento" foram dos tipos `text_area`.

A parte que possuir `errors.full_messages_for` está utilizando o método each e o "do" para conseguir obter os erros que foram encontrados no campo especificado e mostrá-lo logo a baixo dos respectivos campos.

Ao final do formulário foi incluído o botão para o envio dos dados: `<div> <%= form.submit %> </div>`.

As páginas que farão uso do formulário tem a linha `<%= render "form", movie: @movie %>` para renderizar o formulário montado passando a instância da classe Movie para ele. No caso do new, essa instância ainda estará vazia e por isso o form virá em branco.

## Mostrar instância de Movie

A página que ficou responsável por mostrar algum filme que foi selecionado na página inicial começa com o título do filme selecionado e nos 3 parágrafos seguintes lista os demais parâmetros de "movie" que são classificação indicativa, descrição e data de lançamento.

Ao final das informações foram incluídos dois botões:
<ul>
<li> Editar: Utiliza `edit_movie_path(@movie)` para renderizar a página de edição com as informações do filme da página atual.
<li> Deletar: Fica responsável por deletar o filme atual chamando o método `:delete`. Por garantia ainda pede uma confirmação do usuário antes de executar o método.
</ul>
