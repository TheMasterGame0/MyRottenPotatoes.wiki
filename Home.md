# Funcionamento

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