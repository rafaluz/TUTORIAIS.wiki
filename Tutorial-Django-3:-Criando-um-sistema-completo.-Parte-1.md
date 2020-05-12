# Criando um sistema completo no Django 3

Neste tutorial iremos criar o AgendaMedica, um sistema em que os pacientes serão capazes de se cadastrar no sistema, agendar consultas com os médicos nos horários disponíveis. Já os médicos, serão capazes de aprovar consultas, cancelar (mandando e-mail com aviso do cancelamento), ver as consultas do dia, semana, mês. E realizar anotações sobre o paciente. Ao final, vamos ter aprendido a usar Class Based Views para criação de CRUDs, realizar filtros, níveis de permissão do usuário, envio de emails e muito mais. 

## Criando o projeto

Crie um ambiente virtual para o projeto e instale o django.   
> pip install django

Crie os apps   
* core: contem o nosso template base
* accounts: nosso sistema de autenticação de usuários
* consultation: contém os agendamentos e consultas)

> django-admin startapp core   
> django-admin startapp accounts   
> django-admin startapp consultation   

Lembre-se que de mover as pastas dos apps para dentro da pasta agenda_medica   

Registre os Apps no settings   
> 'agenda_medica.core',   
> 'agenda_medica.accounts',   
> 'agenda_medica.consultation'   

Crie os arquivos urls.py  
Depois, inclua eles no arquivo de urls geral.   

>     from django.contrib import admin
>     from django.urls import path, include
>     urlpatterns = [
>         path('admin/', admin.site.urls),
>         path('', include('agenda_medica.core.urls')),
>         path('', include('agenda_medica.accounts.urls')),
>         path('', include('agenda_medica.consultation.urls')),
>     ]

# Preparando o App Core (Nosso template Base)   
Vamos criar um template base em um app separado para que possamos reutilizar ele em outros projetos.   

Em core crie a pasta "**static**" e cole o template que você escolheu dentro dela. Aqui utilizaremos o template MaterialAdminLTE disponivel em: https://github.com/DucThanhNguyen/MaterialAdminLTE

Ainda em core, crie a pasta "**templates**" e dentro dela os arquivos **base.html** e **index.html**

No arquivo **base.html** cole o código HTML do seu template base, carregue os arquivos estáticos e crie os blocos content e title:   

> {% load static %}
> {% block title%}{% endblock %}
> {% block content%}{% endblock %}

Não esqueça que para carregar os arquivos css e javascript a importação deve ser feita nesse modelo:   
`<link rel="stylesheet" href="{% static 'MaterialAdminLTE-master/bower_components/bootstrap/dist/css/bootstrap.min.css' %}"`
....   
....   
`<script src="{% static 'MaterialAdminLTE-master/bower_components/jquery/dist/jquery.min.js' %}"></script>`


Agora que configuramos nosso template base, vamos ajeitar nossa página inicial, no arquivo **index.html** estenda o template base e exiba uma mensagem de boas vindas.

>     {% extends 'base.html' %}
>     {% block  title%}Página Inicial{% endblock title %}
>
>     {% block content %}
>
>     <div class="box box-default">
>         <div class="box-header with-border">
>             <!-- <h3 class="box-title">Blank Box</h3> -->
>         </div>
>         <div class="box-body">
>             <h3> Sejá bem-vindo ao Sistema de Agenda Médica</h3>
>         </div>
>    
>     </div>
>
>     {% endblock content %}


Agora crie a view:
>     def index(request):
>         return render(request, 'index.html')

Agora crie a rota.
>      path('', views.index, name='index'),

## Criando os Apps (Base, Accounts e Consultation)

## Escolhendo o template base

# Uma pausa para entender as Class Based Views
## CRUD de horário (Schedule)

## Read
class Scheduler(models.Model):

    # doctor = models.ForeignKey(User, verbose_name='User', related_name='scheduler', on_delete=models.CASCADE)
    day = models.DateField("Dia")
    hour = models.TimeField("Hora")

    def __str__(self):
        return self.day


## Create

Cria o botao de add
 <a class="btn btn-success pull-right bg-olive " href="{% url 'schedule_create' %}">
            <i class="fa fa-plus" aria-hidden="true"> Novo</i>
        </a>




## Update

## Delete