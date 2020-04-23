# Tutorial Django

### instalar o django
`pip install django`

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
# Iniciando na prática (criando um hello world)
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

    path('', include('delivery.pedido.urls')),

1. Crie a view helloWorld

>     from django.http import HttpResponse  
>     def helloWorld(request):  
>         return HttpResponse('Olá, mundo!')  

