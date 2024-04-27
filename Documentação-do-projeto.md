<h2>Problemas ao testar o código</h2>
Primeiramente, talvez você tenha percebido que o aluno Arthur Diehl aparece como colaborador nesse repositório, isso se deve ao fato de que tive problemas na hora de iniciar o servidor Rails em meu computador, então pedi ajuda ao Arthur para me ajudar a debugar o código e procurar por erros para que eu pudesse arrumar, por exemplo, era possível editar os campos id, created_at, updated_at na primeira versão da view New, um problema que eu não teria sido capaz de identificar por conta própria.

<br> Agora que isso está esclarecido, seguiremos com a documentação do projeto

<h2>Capítulo 4.1: Introdução</h2>

Este mini-projeto, baseado no site Rotten Tomatoes, é uma aplicação web desenvolvida em Ruby on Rails que permite os usuários visualizarem, criarem e deletarem filmes em um Banco de Dados. Para isso, foi implementada a arquitetura MVC, sigla para Models, Views e Controller, que são os principais componentes do projeto. Models são abstrações de uma entidade que interagem com uma tabela relacional, views são formas de visualizar um model, e controllers fazem a comunicação entre views e models a partir de métodos CRUD (Create, Read, Update, Destroy), que possuem rotas RESTful associadas a cada um dos métodos. 

<br> Essas rotas lidam com mensagens HTTP GET e POST (E até PUT e DELETE em alguns casos) para realizar a comunicação entre o usuário e o banco de dados, isso é facilitado pelo fato de que Ruby on Rails utiliza de convenção de nomenclatura sobre configuração, de forma que a rota "edit_movie_path" já é gerada automaticamente pelo código "resources 'movies'", e é associada ao método"edit" do controller do modelo "movie".

<h2>Capítulo 4.2: Model movie e migrações</h2>
Após uma breve explicação sobre como funciona um SGBD (Sistema Gerenciador de Banco de Dados) e uma tabela relacional, o livro nos mostra como definir um model e criar uma migration. O modelo oferecido para movie não contém linhas de código relevantes, porém, nos mostra que a classe Movie herda da classe ActiveRecords. 

<br> Dando uma rápida olhada no site "https://guides.rubyonrails.org/index.html", podemos ver que a classe ActiveRecord "facilitates the creation and use of business objects whose data requires persistent storage to a database", ou seja, é usada para criar modelos e migrations. Porém, essa classe também nos permite criar validações para o estado de um modelo antes de ele ser inserido na base de dados, por exemplo:

```
class Movie < ApplicationRecord
    validates :title, presence: true
end
```

<br> (A partir de Rails 5 essa classe se tornou ApplicationRecord)

<br>Migrations, por outro lado, são arquivos que descrevem alterações a serem feitas no esquema do banco de dados, como por exemplo, adicionar ou remover uma coluna. A migração para o modelo Movie oferecida possui as colunas title, rating, description, release_date e t.timestamps, que adiciona colunas para as datas de criação e da última atualização daquela instância de modelo. Decidi adicionar a coluna length para me diferenciar do livro.

```
class Dbmigration < ActiveRecord::Migration[7.1]
  def change
    create_table :movies do |t|
      t.string 'title'
      t.string 'rating'
      t.string 'length'
      t.text 'description'
      t.datetime 'release_date'

      # Add fields that let Rails automatically keep track
      # of when movies are added or modified:
      t.timestamps
    end
  end
end
```

<h2>Capítulo 4.4: Routes, Controllers e Views</h2>
Após o breve Capítulo 4.3, que nos oferece apenas uma tabela com rotas, seus métodos correspondentes e seus URLs, somos de fato introduzidos ao que são rotas, controllers e views.

```
  Helper method   |   URI returned   | RESTful route and action
movies_path       |   /movies        |   GET /movies index
movies_path       |   /movies        |   POST /movies create
new_movie_path    |   /movies/new    |   GET /movies/new new
edit_movie_path(m)|   /movies/1/edit |   GET /movies/:id/edit edit
movie_path(m)     |   /movies/1      |   GET /movies/:id show
movie_path(m)     |   /movies/1      |   PUT /movies/:id update
movie_path(m)     |   /movies/1      |   DELETE /movies/:id destroy
```
<br>Ainda não entendo como o controller sabe diferenciar uma chamada de método Destroy e Update, por exemplo, visto que o método para ambos é movie_path(m).

<br>Similarmente a implementação do modelo Movie, a implementação de MoviesController está incompleta, possuindo apenas a implementação do método Index, responsável por retornar todas as instâncias na tabela, e o método Show, responsável por mostrar apenas uma instância da tabela, utilizando o id como chave. Mas sua herança da classe ApplicationController pode nos oferecer mais informações acerca de sua função. 

<br>Olhando novamente no site Rails Guides podemos ver que "the controller is responsible for making sense of the request and producing the appropriate output. Luckily, Action Controller does most of the groundwork for you and uses smart conventions to make this as straightforward as possible.", ou seja, em conjunto com routes.rb o controller é responsável por gerenciar as mensagens HTTP geradas pelo usuário, como mostrava a tabela do capítulo 4.3.

```
Rails.application.routes.draw do
  # Define your application routes per the DSL in https://guides.rubyonrails.org/routing.html

  resources 'movies'
  root 'movies#index'

  # Reveal health status on /up that returns 200 if the app boots with no exceptions, otherwise 500.
  # Can be used by load balancers and uptime monitors to verify that the app is live.
  get "up" => "rails/health#show", as: :rails_health_check

  # Defines the root path route ("/")
  # root "posts#index"
end
```


```
class MoviesController < ApplicationController
  def index
    @movies = Movie.all
  end

  def show
    id = params[:id]
    @movie = Movie.find(id)
  end

  def new
    @movie = Movie.new
  end

  def create
    if @movie = Movie.create(params.require(:movie).permit(:title, :rating, :length, :description, :release_date))
      flash[:notice] = "#{@movie.title} was successfully created"
      redirect_to movies_path
    else
      flash[:alert] = "there was an error during the creation #{@movie.title}"
      render 'new'
    end
  end

  def update
    @movie = Movie.find(params[:id])
    if @movie.update(params.require(:movie).permit(:title, :rating, :length, :description, :release_date))
      flash[:notice] = "#{@movie.title} was successfully updated"
      redirect_to movies_path(@movie)
    else
      flash[:alert] = "#{@movie.title} could not be updated"
      render 'edit'
    end
  end

  def edit
    @movie = Movie.find(params[:id])
  end

  def destroy
    @movie = Movie.find(params[:id])
    if @movie.destroy
      flash[:notice] = "#{@movie.title} was successfully deleted"
      redirect_to movies_path
    else
      flash[:alert] = "#{@movie.title} could not be deleted, try again"
      render 'edit'
    end
  end
end
```
<br>E por fim, Views, que de forma simplificada (descrita pela extensão do arquivo) são arquivos html embebídos com código ruby, ou seja, um código html que também consegue rodar código ruby através da tag específica para essa funcionalidade (<% %>). São utilizados para mostrar as informações desejadas acerca do modelo em questão.


<br> As duas principais views do programa são "application.html.erb" e "index.html.erb", application sendo a view que renderiza todas as outras views e index sendo a principal view, pois é apresentada ao usuário logo após iniciar a aplicação.

```
<h1> All movies </h1> 
<%= link_to 'Add Movie', new_movie_path, :class => 'btn btn-primary'%>

<div id="movies">
    <div class="row">
        <div class="col-8">Movie Title</div>
        <div class="col-2">Rating</div>
        <div class="col-2">Release Date</div>
    </div class="row">
    <%- @movies.each do |movie|%>
        <div class="col-8"> <%=link_to movie.title, movie_path(movie)%> </div>
        <div class="col-2"> <%=movie.rating%></div>
        <div class="col-2"> <%= movie.release_date.present? ? movie.release_date.strftime('%F') : 'N/A' %></div>
    <% end %>
</div>
```

<br>Um exemplo de código Ruby sendo utilizado em conjunto com html pode ser encontrado em minha implementação da View Show. A implementação oferecida pelo livro não leva em consideração a adição de novas colunas, por exemplo, o parâmetro length. Ao invés de simplesmente adicionar um campo novo para mostrar a informação salva na coluna length, decidi criar um código que itera sobre todas as colunas da tabela relacional associada ao model Movie e a partir disso mostrar as informações na tela. tomando cuidado para não mostrar as informações id, created_at e updated_at. Dessa forma a view show não precisa ser atualizada caso uma nova coluna seja adiciona à tabela do model Movie.

```
<h1>Details about <%= @movie.title%> </h1>

<div id="metadata">
    <ul>
        <% Movie.columns.each do |column|%>
            <% if column.name.to_s == "id" || column.name.to_s == "created_at" || column.name.to_s == "updated_at" || column.name.to_s == "description" %>

            <% else%>
                <li>
                    <%="#{column.name.capitalize}: #{@movie.send(column.name)}"%>
                </li>
            <% end %>
        <% end %>
    </ul>

    <div id="description">
        <h2>Description: </h2>
        <p> <%= @movie.description%> <p>
    </div>
</div>

<%= link_to 'Edit this movie', edit_movie_path(@movie), :class => 'btn'%>
<%= link_to 'Back to movie list', movies_path, :class => 'btn btn-primary'%>
```

<br> Ênfase nos métodos "columns" de ApplicationRecord, que permite iterar sobre todas as colunas da tabela relacional, e "send" para chamar os getters de forma dinâmica.

<h2>Capítulo 4.6: Forms</h2>
Embora a leitura deste capítulo não estivesse inclusa nas diretrizes desse projeto, achei melhor dar uma leitura rápida e utilizar essa função na View do método New/Create. Cuja implementação, similar à da view Show, envolve iterar sobre as colunas do model Movie. Dessa vez, para dar nome aos labels e inputs do formulário que devem ser preenchidos com as informações necessárias para criar um filme.

<br> Minha primeira ideia foi utilizar a tag html <template> para fazer isso, porém, foi mais fácil utilizar o Ruby para fazer essa aplicação.

```
<h1>Create a new Movie</h1>

<%= link_to 'Cancel and go back to movies list', movies_path, :class => 'btn btn-primary'%>

<div class="container">
    <form action="/movies" method="post">
        <%= hidden_field_tag :authenticity_token, form_authenticity_token %>
        <% Movie.columns.each do |column|%>
            <% if column.name.to_s == "id" || column.name.to_s == "created_at" || column.name.to_s == "updated_at" %>

            <% else%>
                <div class="container_campos">
                    <label for="<%= "movie_#{column.name}" %>"> <%= column.name.capitalize %>: </label>
                    <input type="text" id="<%= "movie_#{column.name}" %>" name= <%= "movie[#{column.name}]"%>>
                </div>
            <%end%>
        <%end%>
        <div id="container_confirma">
            <input type="submit" value="Add Movie">
        </div>
    </form>
</div>
```