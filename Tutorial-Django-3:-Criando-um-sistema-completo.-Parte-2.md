# Criando um sistema completo no Django 3
### Parte 2 - App Accounts (Sistema de Usuários e Autenticação do Django)

## Cadastro de Usuário 

Vamos criar uma tela de cadastro de usuários, para isso, começamos definindo nosso modelo. Porém, antes disso, vamos criar um modelo abstrato que fornecerá atributos de auditoria para outros modelos do nosso projeto. 

>     class AuditModel(models.Model):
>         # Audit Fields
>         create_on = models.DateTimeField('Criado em', auto_now_add=True)
>         updated_on = models.DateTimeField('Atualizado em', auto_now=True)
>
>         class Meta:
>             abstract=True

Os objetos do tipo **User** são o núcleo do sistema de autenticação do Django, porém utilizar o usuário padrão do Django pode nos trazer algumas amarrações. Para tornar o processo mais flexível e customizado iremos criar nosso próprio usuário, para isso devemos estender de AbstractUser.     
    
    from django.contrib.auth.models import AbstractUser

    class Usuario(AbstractUser,AuditModel):
        username = None
        email = models.EmailField("Email", unique=True)
        nome_completo = models.CharField(max_length=255)
        cpf = models.CharField(max_length=14)
        telefone = models.CharField(max_length=14)
        is_staff = models.BooleanField('Equipe', default=False)
        is_active = models.BooleanField('Ativo', default=True)
        TYPE_CHOICES = (('Médico', 'Médico'), ('Paciente', 'Paciente'))
        type_user = models.CharField('Tipo', max_length=8, choices=TYPE_CHOICES, default='Paciente', help_text='*')
        
        USERNAME_FIELD = 'email'
        REQUIRED_FIELDS = []
        
        def __str__(self):
            return self.nome_completo


Saiba que o user padrão do Django possui alguns atributos primários como username, password, email, etc. Como queremos que o usuário se logue apenas usando o email, nos configuramos para o username ser igual ao email. Como o nosso Usuario será utilizado para autenticação, devemos aponta-lo na variável **AUTH_USER_MODEL** no settings.py:

    AUTH_USER_MODEL = 'accounts.Usuario'

Agora podemos identificar as alterações (**makemigrations**) e migra-las (**migrate**) para o banco de dados.     

Vamos criar a view, para isso herdaremos de CreateView.              
>      from .models import *    
>      from .forms import *    
>      from django.urls import reverse_lazy    
>      from django.views.generic.edit import CreateView, UpdateView, DeleteView, FormView, FormMixin    
>         
>     class UsuarioCreate(CreateView):
>         model = Usuario
>         template_name = 'usuario/add.html'
>         form_class = CreateUserForm
>         success_url = reverse_lazy('accounts:login')

Note que agora temos um elemento que não tínhamos visto ainda, o form_class, nele devemos definir qual formulário será usado. Lembre-se de criar o arquivo forms.py:

    from django import forms
    from django.contrib.auth.forms import UserCreationForm, PasswordResetForm
    from .models import *

    class CreateUserForm(UserCreationForm):
        class Meta:
            model = Usuario
            fields = ['email', 'password1','password2', 'nome_completo', 'cpf', 'telefone']

Agora vamos definir a rota para nossa view:    
>     from django.urls import path   
>     from .views import * 
>     
>     app_name = "accounts"
>
>     urlpatterns = [ 
>         path('accounts/usuario_create', UsuarioCreate.as_view(), name="usuario_create"),
>     ]  

Para finalizar vamos criar o template **add.html**:    
>     <form method="post">{% csrf_token %}
>         {{ form.as_p }}
>         <input type="submit" value="Save" />
>     </form>

Observe que o nosso formulário não possui estilização, então vamos utilizar o potencial do nosso template que é baseado em boostrap. Para isso utilizaremos o [Django Widget Tweaks](https://pypi.org/project/django-widget-tweaks/) que nos permite adicionar classes html ao nosso formulário django. Primeiro devemos instala-lo:

    pip install django-widget-tweaks

Agora devemos registra-lo como um app instalado no settings.py:
>     INSTALLED_APPS = [
>         ...
>         'widget_tweaks',
>         ...
>     ]

Devemos examinar a criação de formulários no nosso template para verificar quais classes devem ser utilizadas nos elementos. Há várias formas de usar o django widget tweaks, aqui vamos usar apenas o add_class, nosso formulário fica assim:

        <form method="post" >{% csrf_token %}
            <div class="box-body">
                {% for field in form %}
                    {% if field.errors %}
                        <div class="form-group col-md-4 has-error">
                            <label for="{{ fidel.name }}">{{ field.label }}</label>
                            {{ field|add_class:"form-control"}}
                            {% for erro in field.errors %}
                                <span class="text-red">{{ erro }}</span> </br>
                            {% endfor %}
                        </div>

                    {% else %}
                        <div class="form-group col-md-4">
                            <label for="{{ fidel.name }}">{{ field.label }}</label>
                            {{ field|add_class:"form-control"}}
                        </div>
                        
                    {% endif %}
                {% endfor %}
            </div>
            <div class="box-footer"></div>
                <input type="submit" class="btn btn-primary pull-right" value="Cadastrar" />
            </div>  
        </form>

## Login

O Django nos dá algumas funcionalidades prontas, como login, logout, alterar senha e recuperar senha prontas. Podemos utilizar elas importando: 

    from django.contrib.auth import views

A [documentação](https://docs.djangoproject.com/en/3.0/topics/auth/default/) nos diz que incluir a rota:     
>       path('accounts/', include('django.contrib.auth.urls')),

Já nos dá [todas as rotas que precisaremos](https://github.com/django/django/blob/master/django/contrib/auth/urls.py).

E ai bastaria criar os respectivos templates na pasta **registration** como podemos ver [github oficial](https://github.com/django/django/tree/master/django/contrib/admin/templates/registration). Porém, iremos criar manualmente para entendermos o que elas fazem.

Vamos começar criando nossa rota de **login** chamando a função **LoginView**. O template padrão deve ficar em **registration/login.html** porém como criamos o nosso diferente devemos aponta-lo em template_name.

    path('login/', views.LoginView.as_view(template_name='usuario/login.html'), name='login'),

Devemos adicionar no settings.py para onde devemos ir após realizarmos o login:

>     LOGIN_REDIRECT_URL = 'core:index'

Por fim vamos criar nosso template, para isso podemos copiar o formulário de criação do usuário e modifica-lo:

>         {% if form.errors %}
>             <div class="alert alert-danger alert-dismissible">
>                 <button type="button" class="close" data-dismiss="alert" aria-hidden="true">×</button>
>                 <h4><i class="icon fa fa-ban"></i> Falha no Login!</h4>
>                 Usuário ou senha invalidos!
>               </div>
>         {% endif %}
>         <form method="post" >{% csrf_token %}
>             <div class="box-body">
>                 {% for field in form %}
>                     
>                         <div class="form-group col-md-4">
>                             <label for="{{ fidel.name }}">{{ field.label }}</label>
>                             {{ field|add_class:"form-control"}}
>                         </div>
>                     
>                 {% endfor %}
>             </div>
>             <div class="box-footer"></div>
>                 <input type="submit" class="btn btn-primary pull-right" value="Entrar" />
>             </div>  
>         </form>

Agora já conseguimos nos logar, porém como saberemos se deu certo? Podemos começar exibindo o nome do usuário logado na página inicial que criamos no app core. Para isso usamos **{{ request.user }}**.

>     <h3> Sejá bem-vindo(a) {{ request.user }} ao Sistema de Agenda Médica</h3>

O nosso template base possui no canto superior direito informações sobre o usuário logado, vamos personaliza-lo. Note que temos o campo nome_completo, imagine que você deseja exibir apenas o primeiro nome? Podemos criar uma função no nosso modelo para fazer isso e chama-la direto no nosso template. No nosso modelo Usuario vamos adicionar a função:

>     def primeiro_nome(self):
>         return self.nome_completo.split()[0]

Agora no nosso template podemos chama-la da seguinte maneira:

>     {{ request.user.primeiro_nome }}

Vale ressaltar que há outras formas de exibir o primeiro nome, o User do django por padrão possui os atributos first_name e last_name. Porém essa foi uma boa oportunidade de aprender a criar **funções nos modelos** e chama-las no template.

## Logout

Agora que o nosso usuário está se logando, devemos poder encerrar sua sessão. Para isso vamos 
utilizar a função do Django LogoutView que havíamos importado anteriormente, bastando apenas definir para qual página o usuário sera direcionado ao fazer o logout:

>     path('logout/', LogoutView.as_view(next_page='accounts:login'), name='logout'),

O nosso template base já possui um botão para logout, vamos chamar nossa rota nele.    
>     {% url 'accounts:logout'%}

Pronto, agora nosso login e logout estão funcionando perfeitamente.

### Protegendo as views

Agora que já conseguirmos logar usuários no sistema, podemos começar a proteger nossas views. Como exemplo, vamos proteger nossa view **index** localizada no app core. Vamos utilizar o decorator **login_required**.

>     from django.contrib.auth.decorators import login_required

Depois basta colocar o decorator em cima da view:

>     @login_required
>     def index(request):
>         return render(request, 'index.html')

Pronto, a página inicial já está protegida, ao tentar acessar ela você notara que é redirecionado para a página de login. Você pode usar esse decorator para proteger páginas que não são públicas e devem ser acessadas apenas por usuários autenticados.

## Alterar Senha

Para alterar o password o Django realiza duas etapas, o **PasswordChangeView** e o **PasswordChangeDoneView**. O primeiro exibe o formulário de alteração e o segundo apresenta uma tela com a mensagem de que a senha foi alterada. 
Vamos criar as rotas:

>     # Alterar password
>     path('password_change/', views.PasswordChangeView.as_view(
>         template_name='usuario/password_change_form.html', 
>         success_url=reverse_lazy('accounts:password_change_done',
>         )), name='password_change'),
>     path('password_change/done/', views.PasswordChangeDoneView.as_view(template_name='usuario/password_change_done.html',), name='password_change_done'),

Agora basta criar os templates html. Vamos começar com o **password_change_form.html**. Pdemos utilizar o mesmo formulário do add.html

>         <form method="post" >{% csrf_token %}
>             <div class="box-body">
>                 {% for field in form %}
>                     {% if field.errors %}
>                         <div class="form-group col-md-4 has-error">
>                             <label for="{{ fidel.name }}">{{ field.label }}</label>
>                             {{ field|add_class:"form-control"}}
>                             {% for erro in field.errors %}
>                                 <span class="text-red">{{ erro }}</span> </br>
>                             {% endfor %}
>                         </div>
>
>                     {% else %}
>                         <div class="form-group col-md-4">
>                             <label for="{{ fidel.name }}">{{ field.label }}</label>
>                             {{ field|add_class:"form-control"}}
>                         </div>
>                         
>                     {% endif %}
>                 {% endfor %}
>             </div>
>             <div class="box-footer"></div>
>                 <input type="submit" class="btn btn-primary pull-right" value="Cadastrar" />
>             </div>  
>         </form>

Agora vamos criar o **password_change_done.html**
>         <h2>Senha Alterada com Sucesso</h2>
>         <a class="btn btn-primary btn-raised btn-block btn-flat" href="{% url 'core:index' %}">Ir para a página inicial</a>

Agora vamos configurar a ação de alterar senha no botão do nosso template base:
>       {% url 'accounts:password_change' %}

Pronto, com isso já conseguimos alterar a senha do usuário.

## Recuperar Senha

É comum o usuário esquecer sua senha, por isso devemos possibilitar que ele a recupere. Para isso, o Django já tem um padrão, em que o usuário informa o email (**PasswordResetView**), uma tela é apresentada informando que foi enviado um link de recuperação para o email (**PasswordChangeDoneView**). Após ir no email e clicar no link, o usuário é encaminhado para o formulário em que ira informar a nova senha (**PasswordResetConfirmView**). Por fim é apresentado uma tela informando que a senha foi recuperada com sucesso (**PasswordResetCompleteView**).

Agora vamos configurar todas essas etapas. Primeiro criaremos a rota PasswordResetView, nela temos que definir o template, o template do email enviado e para onde o usuário será direcionado. Adicione lógo também a rota do PasswordResetDoneView.

>     #form para colocar email
>     path('password_reset/', views.PasswordResetView.as_view(
>         template_name='usuario/password_reset.html',
>         email_template_name='usuario/password_reset_email.html',
>         success_url=reverse_lazy('accounts:password_reset_done'),
>         ), name='password_reset'),
>     # mensagem apos enviar o email
>     path('password_reset/done/', views.PasswordResetDoneView.as_view(template_name='usuario/password_reset_done.html'), name='password_reset_done'),

Agora vamos criar o template **password_reset.html**, podemos usar o mesmo formulário criado em add.html, mudando apenas as informações na página.
>     .... aqui vem o FORMULÁRIO, pode ser o mesmo de add.html

Crie o template do email que será enviado: **password_reset_email.html**. Perceba que adicionamos comando para que sejá gerado uma url única, ela só poderar ser aberta uma vez. Caso o usuário clique e não altere a senha, ele tera que recomeçar o processo para receber um novo email.

>         {% load i18n %}{% autoescape off %}
>
>         Você está recebendo este e-mail porque solicitou uma redefinição de senha para sua conta de usuário no sistema AgendaMédica
>
>         Por favor, vá para a página seguinte e escolha uma nova senha: 
>         {% block reset_link %}
>         {{ protocol }}://{{ domain }}{% url 'accounts:password_reset_confirm' uidb64=uid token=token %}
>         {% endblock %}
>
>         Seu nome de usuário, caso você tenha esquecido:  {{ user.get_username }}
>
>         Obrigado por usar o AgendaMédica!
>
>         {% endautoescape %}

Por fim, criamos o **password_reset_done.html**, bastando apenas conter uma mensagem informando o usuário a acessar seu email.    
>       <h2>Foi enviado um link para o seu email</h2>

Agora vamos criar as duas rotas que faltam:

>     # form para inserir a nova senha
>     path('reset/<uidb64>/<token>/', views.PasswordResetConfirmView.as_view(
>         template_name='usuario/password_reset_confirm.html',
>         success_url=reverse_lazy('accounts:password_reset_complete'),
>         ), name='password_reset_confirm'),
>     # mensagem apos redefinir a senha
>     path('reset/done/', views.PasswordResetCompleteView.as_view(template_name='usuario/password_reset_complete.html'), name='password_reset_complete'),

Após o usuário ir na sua caixa de email e clicar no link, será chamado o template **password_reset_confirm.html**:

>         {% if validlink %}
>         Digite sua nova senha duas vezes para que possamos verificar se você a digitou corretamente.
>
>             .... aqui vem o FORMULÁRIO, pode ser o mesmo de add.html
>
>         {% else %}
>             O link de redefinição de senha era inválido, possivelmente porque já foi usado. Solicite uma nova redefinição de senha
>         {% endif %}

Para finalizar totalmente o processo de recuperação de senha, é apresentado o template **password_reset_complete.html**: 

>     <h2> Sua senha foi redefinida com sucesso!</h2>
>     <a href="{% url 'accounts:login' %}"> Clique aqui </a> para acessar a página de login.

Pronto, terminamos a funcionalidade de recuperar senhas. Lembre-se de ir na tela de login e adicionar o link: **esqueceu a senha?** que inicia essas etapas de recuperação de senha.      
Agora vamos finalizar criando a página onde o usuário poderá alterar seus dados pessoais.

## Editar Usuário

A tela de edição fica como um desafio para vocês, ok? Abraços!