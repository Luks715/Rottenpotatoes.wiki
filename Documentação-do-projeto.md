<h2>Testando o código</h2>
Primeiramente, talvez você tenha percebido que o aluno Arthur Diehl aparece como colaborador nesse repositório, e isso se deve principalmente ao fato de que não consegui instalar nem o Ruby e nem o Rails em meu sistema operacional Windows, para isso, precisei baixar o WSL (Windows Subsistem Linux) em meu computador e aí então baixar o Ruby e o Rails.

<br>Infelizmente, o WSL não contém interface gráfica e, sem aplicativos externos, não consegue rodar nenhum navegador, parte essencial para realizar testes e debugs do projeto, dado que ele é uma aplicação web. Então pedi ajuda ao Arthur para debugar o código e procurar por erros para que eu pudesse arrumar, por exemplo, era possível editar os campos id, created_at, updated_at na primeira versão da view New, um problema que eu não teria sido capaz de identificar por conta própria.

<br> Agora que isso está esclarecido, seguiremos com a documentação do projeto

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
Após o breve Capítulo 4.3, que nos oferece apenas uma tabela com rotas, seus métodos correspondentes e seus URLs, somos de fato introduzidos ao que são rotas, controllers e views.

<br>Similarmente a implementação do modelo Movie, a implementação de MoviesController está incompleta, possuindo apenas a implementação do método Index, responsável por retornar todas as instâncias na tabela, e o método Show, responsável por mostrar apenas uma instãncia da tabela, utilizando o id como chave. Mas sua herança da classe ApplicationController pode nos oferecer mais informações acerca de sua função. 

<br>Olhando novamente no site Rails Guides podemos ver que "the controller is responsible for making sense of the request and producing the appropriate output. Luckily, Action Controller does most of the groundwork for you and uses smart conventions to make this as straightforward as possible.", ou seja, o controller é responsável por gerenciar as mensagens HTTP geradas pelo usuário, como mostrava a tabela do capítulo 4.3.

Ainda não entendo como o controller sabe diferenciar uma chamada de método Destroy e Update, por exemplo, visto que o método para ambos é movie_path(m).

<br>E por fim, Views, que de forma simplificada (descrita pela extensão do arquivo) são arquivos html embebídos com código ruby, ou seja, um código html que também consegue rodar código ruby através da tag específica para essa funcionalidade (<% %>). São utilizados para mostrar as informações desejadas acerca do modelo em questão.

<br>Um exemplo de código Ruby sendo utilizado em conjunto com html pode ser encontrado em minha implementação da View Show. A implementação oferecida pelo livro não leva em consideração a adição de novas colunas, por exemplo, o parâmetro length. Ao invés de simplesmente adicionar um campo novo para mostrar a informação salva na coluna length, decidi criar um código que itera sobre todas as colunas da tabela relacional associada ao model Movie e a partir disso mostrar as informações na tela. tomando cuidado para não mostrar as informações id, created_at e updated_at. Dessa forma a view show não precisa ser atualizada caso uma nova coluna seja adiciona à tabela do model Movie

<h2>Capítulo 4.6: Forms</h2>
Embora a leitura deste capítulo não estivesse inclusa nas diretrizes desse projeto, achei melhor dar uma leitura rápida e utilizar essa função na View do método New/Create. Cuja implementação, similar à da view Show, envolve iterar sobre as colunas do model Movie. Dessa vez, para dar nome aos labels e inputs do formulário que devem ser preenchidos com as informações necessárias para criar um filme.