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
Isso ocorre pois por padrão o template deve estar no seguinte caminho: **nomeapp/nomedomodelo_list.html**. Podemos criar a pasta pedido dentro de template e mover nosso html para dentro dela. Ou podemos definir manualmente o nosso template na nossa view através do atributo **template_name**.

>     class ProdutoList(ListView):
>         model = Produto
>         template_name = 'produto/produto_list.html'

Note que agora os produtos são exibidos normalmente. Podemos sobrescrever diversas coisas padrões do Django, como por exemplo o atributo **context_object_name** para enviar pro html a lista de produtos com nome diferente de object_list.

### DetailView
Imagine que o seu modelo (no nosso caso produto) tivesse muitos atributos. Seria interessante uma tela para exibir os atributos de um único produto. Por isso criamos a função detalhesProduto no tutorial anterior. Agora iremos cria-la utilizando a generic view DetailView.

Importação   
>      from django.views.generic import DetailView

Agora vamos criar nossa classe, para DetailView o template deve estar em **nomeapp/nomedomodelo_detail.html** então vamos setar manualmente com template_name. Lembre-se que é interessante sempre seguir os padrões.

>     class produtoDetail(DetailView):
>         model = Produto
>         template_name = 'produto/produto_details.html'

Atualizando a nossa rota, vale destacar que o DetailView recebe "pk" como padrão, se deixarmos "id" receberemos o erro: Generic detail view produtoDetail must be called with either an object pk or a slug in the URLconf.

>    path('detalhar_produto/<int:pk>', views.produtoDetail.as_view(), name='detalhar_produto'),

Agora, para finalizar, no nosso template, recebemos o objeto com o nome object.

>     <p>Nome: {{ object.nome }}</p>
>     <p>Valor: {{ object.valor }}</p>

## Create

Não realizamos a criação de produtos no tutorial anterior com funções, então pesquisem e observem a quantidade de código produzido. Agora, comparem com a simplicidade de cadastrar um produto com o CreateView.

Primeiro, vamos importa-lo. Aproveitem e importem UpdateView e DeleteView que serão utilizados mais a frente.

>     from django.views.generic.edit import CreateView, UpdateView, DeleteView

Agora vamos criar nossa view. Basta definir o modelo, os atributos que serão mostrados (fields) e definir a página que será redirecionada em caso de sucesso.
Como não estamos seguindo o padrão, vamos definir manualmente também o nosso template. 

>     class ProdutoCreate(CreateView):
>         model = Produto
>         template_name = 'produto/produto_create.html'
>         fields = ['nome','valor']
>    
>         def get_success_url(self):
>             return reverse('listar_produto')

Observações:   
* Se tivermos muitos atributos, podemos definir `fields = '__all__'` para não ter que digitar de um por um. Podemos omitir os fields se definirmos um formulário com **form_class**. Mas isso é conteúdo pra uma outra aula.
* Observe que em urls.py nós nomeamos as urls com o atributo **name** (name='criar_produto'). Podemos utilizar esse nome para chamar uma URL e foi o que fizemos em get_success_url utilizamos o nome listar_produto, que é mais prático do que digitar todo o caminho novamente.

## Update
## Delete


