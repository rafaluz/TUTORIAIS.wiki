# Realizando Deploy no Heroku

Antes de tudo certifique-se que seu projeto está com o git inicializado.

Crie o arquivo .gitignore e adicione tudo que não deve ir para o repositório remoto como ambiente virtual, BD, etc..

> delivery-virtual/    
> *.pyc    
> *.pyo    
> *.json    
> db.sqlite3    
> settings_local.py    
> media/    
> *.sqlite3    
> .env    
> .DS_Store   

## Heroku

* Criar uma conta no Heroku. Para isso, acesse www.heroku.com

* Agora crie um repositório. Criamos o nosso com o nome **deliveryrafa**

### Configurações no settings.py
* Adicione o domínio: `ALLOWED_HOSTS = ['https://deliveryrafa.herokuapp.com']`
* Importe o django_heroku: `import django_heroku`
* Na ultima linha insira: `django_heroku.settings(locals())`
* Adicione o comando: STATIC_ROOT = os.path.join(BASE_DIR, 'staticfile')

### Crie um arquivo chamado Procfile na pasta raiz do projeto:
`web: gunicorn delivery.wsgi`

### Instale o heroku no PC
`sudo snap install heroku --classic`

### login no heroku
`heroku login`

### Instalação das dependências
> pip install django-heroku    
> pip install gunicorn    

### Criar o requeriments
`pip freeze > requirements.txt`

### Realizar o Deploy

> heroku git:remote -a deliveryrafa   
> 
> git add .    
> git commit -m "Deploy da aplicação"   
> git push -u heroku master    

Seu sistema já está no servidor, porém com erro, por não encontrar as tabelas do banco de dados, para resolver isso vamos aplicar as migrações ao banco de dados.
> heroku run python manage.py migrate
