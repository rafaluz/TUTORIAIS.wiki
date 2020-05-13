# Class Based Views
### Neste tutorial, veremos como usar as Class Based Views do Django para criação de um CRUD (Create, Read, Update e Delete).

Esse tutorial é uma continuação do tutorial de introdução, seguiremos alterando o código feito nele.

## Read   
Vamos começar com a leitura, primeiro exibiremos todos os produtos com o ListView e exibiremos os detalhes de um único produto com o DetailView.

### ListView

Faça a importação da view generica ListView.   
>     from django.views.generic import ListView

Agora, ao invés de criarmos uma função, iremos criar uma classe. Por padrão a ListView necessita apenas que seja informado o modelo. 

>     class ProdutoList(ListView):
>         model = Produto

No urls.py devemos para ProdutoList.as_view():

>      path('listar_produto', views.ProdutoList.as_view(), name='listar_produto'),

A lista de produtos é enviada para o html (produto_list.html), com o nome padrão object_list, então devemos atualizar também.

>     {% for produto in object_list %}
>         <p>Nome: {{ produto.nome }}</p>
>         <p>Valor: {{ produto.valor }}</p>
>         <hr>
>     {% endfor %}

Acesse a URL e veja que aparecera um erro:    
**TemplateDoesNotExist at /listar_produto**    
**pedido/produto_list.html**    
Isso ocorre pois por padrão o template deve estar no seguinte caminho: **nomeApp/nomeModelo_list.html**. Podemos criar a pasta pedido dentro de template e mover nosso html para dentro dela. Ou podemos definir manualmente o nosso template na nossa view através do atributo **template_name**.

>     class ProdutoList(ListView):
>         model = Produto
>         template_name = 'produto/produto_list.html'

Note que agora os produtos são exibidos normalmente. Podemos sobrescrever diversas coisa padrões do Django, como por exemplo o atributo **context_object_name** para enviar pro html a lista de produtos com nome diferente de object_list.

## Create
## Update
## Delete


