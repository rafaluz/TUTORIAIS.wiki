# Tutorial Django
### Nesse primeiro tutorial, veremos como criar um projeto Django, criar Apps, Views, Enviar dados para as views, configurar rotas, criar modelos, usar arquivos estáticos e estender templates.


### Instalar o django
`pip install Django==3.0.5`

### Criar um projeto
`django-admin startproject momeDoProjeto .`

## Comandos para gerenciar o projeto

### Executar a aplicação

`python manage.py runserver`

### Criar arquivos de migração
    
`python manage.py makemigrations`

### Executar as migrações

`python manage.py migrate`


### Criar App

`django-admin startapp nomeDoAPP`
        
Todo App criado deve ser incluido no settings.py


***
# Iniciando na prática

Primeiro, iremos criar um hello world

1. Crie um projeto chamado delivery
1. Crie um app chamado pedido
   1. mova para dentro da pasta delivery (ou já crie dentro dela)
   1. registre ele no settings ('delivery.pedido')
   1. Crie o arquivo urls.py

>     from django.urls import path   
>     from . import views   
>     urlpatterns = [ 
>         path('olamundo', views.helloWorld),   
>     ]  

   1. Agora inclua as urls de pedido dentro das urls gerais 
>     from django.urls import path, include 
>     path('', include('delivery.pedido.urls')),

1. Crie a view helloWorld

>     from django.http import HttpResponse  
>     def helloWorld(request):  
>         return HttpResponse('Olá, mundo!')  

## Criando um modelo

No arquivo models.py

>     class Produto(models.Model):
>         nome = models.CharField(max_length=70)
>         valor = models.FloatField()
>         def __str__(self):
>             return self.nome

Agora utilize o **makemigrations** para identificar o nomo modelo e o **migrate** para aplicar as alterações no banco de dados.

### Mexendo pelo terminal:     
### Abrir terminal   
`python manage.py shell `  

### importar o modelo    
`from . import models ` 

### Pegar a lista de produtos       
`Produto.objects.all()  `

### Salvar um produto no banco de dados   
> produto = Produto(nome="arroz",valor=3.50)  
> produto.save()  

### Pegar um único produto:    
> produto = Produto.objects.get(id=1)   
 
### remover o produto   
> produto.delete()

Como visualizar o banco de dados mais facilmente? Se você estiver utilizando o sqlite, utilize o sqliteStudio.
 
## Usando o django admin

Primeiro crie um superuser para ter acesso a página admin: `python manage.py createsuperuser`   
Acesse a url: localhost:8000/admin  

Registrando o modelo no arquivo admin.py:   
>     from . import models
>     admin.site.register(models.Produto)

## Listando os produtos

Criando a url: 
  
> path('listar_produto', views.listarProdutos, name='listar_produto'),  

Criando a view:   
Lembre de importar seu modelo       
>     def listarProdutos(request):
>         produtos = Produto.objects.all()
>         return render(request, 'produto/produto_list.html',{'produtos': produtos})

Criando o template:     
Deve-se criar uma pasta chamada "**templates**" dentro do app. Dentro dessa pasta deve-se criar pastas com o nome do modelo, neste caso "**produto**".   
>     {% for produto in produtos %}
>         <p>Nome: {{ produto.nome }}</p>
>         <p>Valor: {{ produto.valor }}</p>
>         <hr>
>     {% endfor %}

## Mostrando detalhes de um produto
URL:   
>    path('detalhar_produto/<<int:id>>', views.detalhesProduto, name='detalhar_produto'),

View:    
>     def detalhesProduto(request, id):
>         produto = Produto.objects.get(id=id)
>         return render(request, 'produto/produto_details.html',{'produto': produto})

Template:  
>     <p>Nome: {{ produto.nome }}</p>
>     <p>Valor: {{ produto.valor }}</p> 

## Estendendo Templates  
Criando o template base.html   
>     <nav>Aqui vem o navbar</nav>
>     <div style="background-color: bisque;">
>
>         {% block content%}{% endblock %}
>
>     </div>
>     <footer>Aqui vem o footer</footer>

Criando template estendido de base.html:    
>     {% extends 'base.html' %}
>     {% block title %} Aqui vem o Titulo da Pagina {% endblock title %}
>     {% block content %}
>           Aqui vem o nosso html
>     {% endblock content %}

## Adicionar CSS e Javascript   
Crie a pasta static, dentro dela a pasta css e javascript   
Dentro de css crie o arquivo estilo.css   
>     h1 {   
>         color: blue;   
>     }   
>     p {   
>         color: red;   
>     }   
Dentro de js crie o arquivo scripts.js   
> console.log('JS adicionado com sucesso!')   

Para carregar os arquivos staticos no base.html, adicione no inicio do documento:   
>    {% load static %}  

Importando css:   
`<link rel="stylesheet" href="{% static 'css/estilo.css' %}">`

Importando javascript   
>     <script src="{% static 'js/scripts.js' %}"></script>   

Agora, para praticar, importe os arquivos do bootstrap no seu template base.