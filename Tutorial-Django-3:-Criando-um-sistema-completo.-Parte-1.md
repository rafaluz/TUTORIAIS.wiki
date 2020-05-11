# Criando um sistema completo no Django 3

Neste tutorial iremos criar o AgendaMedica, um sistema em que os pacientes serão capazes de se cadastrar no sistema, agendar consultas com os médicos nos horários disponíveis. Já os médicos, serão capazes de aprovar consultas, cancelar (mandando e-mail com aviso do cancelamento), ver as consultas do dia, semana, mês. E realizar anotações sobre o paciente. Ao final, vamos ter aprendido a usar Class Based Views para criação de CRUDs, realizar filtros, níveis de permissão do usuário, envio de emails e muito mais. 

## Criando o projeto
Cria o ambiente virtual

pip install django

django-admin startapp core
django-admin startapp accounts
django-admin startapp consultation

registrar os apps
'agenda_medica.core',
'agenda_medica.accounts',
'agenda_medica.consultation'

Criar os urls.py


Depois, inclui eles nas urls gerais.

from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),

    path('', include('agenda_medica.core.urls')),
    path('', include('agenda_medica.accounts.urls')),
    path('', include('agenda_medica.consultation.urls')),
]


Em core criar a pasta static e templates

cola o template em static

cria o base.html e cola o codigo html

Cria a index.html e estende de base.html

Cria a view e a rota.

Rodou, agora vamos ajeitar os css e javascript para o template ficar bonito


## Criando os Apps (Base, Accounts e Consultation)

## Escolhendo o template base

# Uma pausa para entender as Class Based Views
## CRUD de horário (Schedule)

## Create

## Read

## Update

## Delete