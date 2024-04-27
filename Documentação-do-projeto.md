<h2>Capítulo 4.1: Introdução</h2>

Este mini-projeto, baseado no site Rotten Tomatoes, é uma aplicação web desenvolvida em Ruby on Rails que permite os usuários visualizarem, criarem e deletarem filmes em um Banco de Dados. Para isso, foi implementada a arquitetura MVC, sigla para Models, Views e Controller, que são os principais componentes do projeto. Models são abstrações de uma entidade que interagem com uma tabela relacional, views são formas de visualizar um model, e controllers fazem a comunicação entre views e models a partir de métodos CRUD (Create, Read, Update, Destroy), que possuem rotas RESTful associadas a cada um dos métodos. 

<br> Essas rotas lidam com mensagens HTTP GET e POST (E até PUT e DELETE em alguns casos) para realizar a comunicação entre o usuário e o banco de dados, isso é facilitado pelo fato de que Ruby on Rails utiliza de convenção de nomenclatura sobre configuração, de forma que a rota "edit_movie_path" já é gerada automaticamente pelo código "resources 'movies'", e é associada ao método"edit" do controller do modelo "movie".

<h2>Capítulo 4.2: Model movie e migrações</h2>
Após uma breve explicação sobre como funciona um SGBD (Sistema Gerenciador de Banco de Dados) e uma tabela relacional, o livro nos mostra como definir um model e criar uma migration. O modelo oferecido para movie não contém linhas de código relevantes, porém, nos mostra que a classe Movie herda da classe ActiveRecords. 

<br> Dando uma rápida olhada no site "https://guides.rubyonrails.org/index.html", podemos ver que a classe ActiveRecord "facilitates the creation and use of business objects whose data requires persistent storage to a database", ou seja, é usada para criar modelos. Porém, essa classe também nos permite criar validações para o estado de um modelo antes de ele ser inserido na base de dados, por exemplo:

<br>class Movie < ApplicationRecord
<br>      validates :title, presence: true
<br>end

<br> Essa é uma implementação válida do model Movie, porém, por motivos de plágio, preferi manter a implementação do livro e utilizar ActiveRecord::Base.

<br>Migrations, por outro lado, são arquivos que descrevem alterações a serem feitas no esquema do banco de dados, como por exemplo, adicionar ou remover uma coluna. A migração para o modelo Movie oferecida possui as colunas title, rating, description, release_date e t.timestamps, que adiciona colunas para as datas de criação e da última atualização daquela instância de modelo. Decidi adicionar a coluna length para me diferenciar do livro.

<h2>Capítulo 4.4: Routes, Controllers e Views</h2>
Após o breve Capítulo 4.3, que nos oferece apenas uma tabela com rotas, seus métodos correspondentes e seus URLs, somos de fato apresentados ao que são rotas, controllers e views.

<h2>Extra: Capítulo 4.6: Forms</h2>
