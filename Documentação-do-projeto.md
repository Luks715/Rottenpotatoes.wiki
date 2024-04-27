<h2>Introdução: Capítulo 4.1</h2>

Este mini-projeto, baseado no site Rotten Tomatoes, é uma aplicação web desenvolvida em Ruby on Rails que permite os usuários visualizarem, criarem e deletarem filmes em um Banco de Dados. Para isso, foi implementada a arquitetura MVC, sigla para Models, Views e Controller, que são os principais componentes do projeto. Models são abstrações de uma entidade que interagem com uma tabela relacional, views são formas de visualizar um model, e controllers fazem a comunicação entre views e models a partir de métodos CRUD (Create, Read, Update, Destroy), que possuem rotas RESTful associadas a cada um dos métodos. <br> Essas rotas lidam com mensagens HTTP GET e POST (E até PUT e DELETE em alguns casos) para realizar a comunicação entre o usuário e o banco de dados, isso é facilitado pelo fato de que Ruby on Rails utiliza de convenção de nomenclatura sobre configuração, de forma que a rota "edit_movie_path" já é gerada automaticamente pelo código "resources 'movies'", e é associada ao método"edit" do controller do modelo "movie".

<h2>Model movie</h2>
O primeiro passo apresentado pelo livro é criar o mod
