# INTRODUÇÃO A LINGUAGEM HTML

## Conceitos iniciais
HyperText Markup Language (HTML) que significa Linguagem de Marcação de Hipertexto é uma linguagem de marcação utilizada na construção de páginas na Web. Com HTML, você pode criar seu próprio site.

Documentos HTML podem ser interpretados por navegadores (google chrome, mozila firefox, microsoft edge, opera, safari, etc).

Inicialmente, a HTML era utilizada também para estilizar o documento (fontes, cores, etc). Hoje essa função fica a cargo de arquivos CSS, enquanto que a linguagem Javascript fica encarregada de produzir conteúdo dinâmico. A combinação dessas três tecnologias formam as páginas Web.

Uma boa fonte de referência sobre HTML na Internet é a organização que a padroniza: World Wide Web Consortium (W3C). Acesse www.w3schools.com e obtenha um vasto tutorial de HTML.

## Estrutura de uma página .html

As nossas páginas web são arquivos de textos simples salvos com a extensão .html, para criar-mos uma página, primeiro devemos escolher algum editor de texto ou IDE. Como sugestão temos o notepad++, Sublime Text e principalmente o Visual Studio Code (VS Code).

Após abrir seu editor, criar um novo arquivo em branco e salva-lo com a extensão .html devemos criar a estrutura base do nosso documento.

>     <!DOCTYPE html>
>     <html>
>         <head>
>             <meta charset="UTF-8">
>             <title>Titulo da nossa página</title>
>         </head>
>         <body>
>             Aqui vem o conteúdo a ser exibido na nossa página
>         </body>
>     </html>


Vamos entender a estrutura base do arquivo HTML.
* `<!DOCTYPE html>` indica que esse arquivo é um documento HTML5, como não informamos a versão ele considera a mais atual (versão 5).
* `<html> ... </html>`  Marca o inicio e o fim do documento HTML
* `<head> ... </head>` Aqui colocamos informações do cabeçalho, são informações para o navegador.
* `<body> ... </body>` Corpo do documento. Aqui é onde inserimos o conteúdo que queremos exibir.

Agora, você já sabe que deve colocar o conteúdo a ser exibido dentro da tag `<body>`. Porém, como fazer isso? 

O HTML descreve a estrutura de uma página da web e consiste em uma série de elementos, estes elementos informam ao navegador como exibir o conteúdo. Basicamente, os elementos HTML rotulam partes de conteúdo como "isto é um título", "isto é um parágrafo", "isto é um link", etc.

Um elemento HTML é definido por uma tag inicial, algum conteúdo e uma tag final:
<tagname> O conteúdo vem aqui... </tagname>

Note que o elemento HTML é tudo, desde a tag inicial até a tag final, como no exemplo abaixo, onde temos a tag de abertura "`<h1>`", o conteúdo "Meu primeiro título" e a tag de fechamento "`</h1>`".     
`<h1> Meu primeiro título </h1> ` 

Então você já compreendeu que todo o conteúdo que quisermos exibir em uma página HTML devera ser envolvido por tags, e que essas tags dão significado ao conteúdo, se ele é um título, se é um parágrafo, se é uma imagem, etc...


# Conhecendo algumas das principais TAGs

## Cabeçalhos HTML

Os cabeçalhos HTML são definidos com as tags `<h1>` até `<h6>`.

`<h1>Cabeçalho 1</h1>`   
`<h2>Cabeçalho 2</h2>`   
`<h3>Cabeçalho 3</h3>`   

Resultado:   
> <h1>Cabeçalho 1</h1> 
> <h2>Cabeçalho 2</h2>   
> <h3>Cabeçalho 3</h3>



## Parágrafos HTML
Os parágrafos HTML são definidos com a tag `<p>`.    
`<p>Este é um parágrafo.</p>`    
`<p>Este é outro parágrafo.</p>`    

Resultado:
> <p>Este é um parágrafo.</p>    
> <p>Este é outro parágrafo.</p>


## Links HTML
Os links HTML são definidos com a tag `<a>`:

Exemplo: `<a href="https://www.ifpi.edu.br">Este é um link para o site do ifpi</a>`   

Resultado: 
> <a href="https://www.ifpi.edu.br">Este é um link para o site do ifpi</a>

## Imagens HTML
As imagens HTML são definidas com a tag `<img>`.

As maioria das tags possuem atributos, a tag `<img>` por exemplo necessita que o atributo src (origem do arquivo) seja informado. Também podemos informar outros atributos como um texto alternativo (alt), width (largura), e height (altura).

`<img src="endereçoDaImagem/nomeDaImagem.jpg" alt="Texto alternativo" width="500" height="400">`

Exemplo:
`<img src="https://www.ifpi.edu.br/topo_ifpi.png" alt="Logo do IFPI" width="100" height="110">`

Resultado:
<img src="https://www.ifpi.edu.br/topo_ifpi.png" alt="Logo do IFPI" width="100" height="110">


## Tabelas HTML
As tabelas HTML permitem que os desenvolvedores da web organizem os dados em linhas e colunas.   

Definimos uma tabela com a tag `<table>`.    
Cada linha da tabela é definida com uma tag `<tr>`.     
Cada cabeçalho da tabela é definido com uma tag `<th>`.      
Cada dado/célula da tabela é definido com uma tag `<td>`.    

Exemplo:
>     <table style="width:100%">
>         <tr>
>           <th>Nome</th>
>           <th>Telefone</th>
>           <th>Idade</th>
>         </tr>
>         <tr>
>           <td>Rafael</td>
>           <td>(89)99999-9999</td>
>           <td>28</td>
>         </tr>
>         <tr>
>           <td>Ifpiano</td>
>           <td>(89)98888-88888</td>
>           <td>110</td>
>         </tr>
>      </table>

Resultado:
<table style="width:100%">
  <tr>
    <th>Nome</th>
    <th>Telefone</th>
    <th>Idade</th>
  </tr>
  <tr>
    <td>Rafael</td>
    <td>(89)99999-9999</td>
    <td>28</td>
  </tr>
  <tr>
    <td>Ifpiano</td>
    <td>(89)988888-88888</td>
    <td>110</td>
  </tr>
</table>

# Listas HTML
As listas HTML permitem que os desenvolvedores da web agrupem um conjunto de itens relacionados em listas.
     
### Lista não ordenada    
Uma lista não ordenada começa com a tag `<ul>`    
Cada item da lista começa com a tag `<li>`    
Os itens da lista serão marcados com marcadores (pequenos círculos pretos) por padrão:    

Exemplo:     
>         <ul>
>             <li>Café</li>
>             <li>Chá</li>
>             <li>Leite</li>
>         </ul>

Resultado:    
        <ul>
            <li>Café</li>
            <li>Chá</li>
            <li>Leite</li>
        </ul>

###  Lista ordenada
Uma lista ordenada começa com a tag `<ol>`.     
Cada item da lista começa com a `<li>`.    
Os itens da lista serão marcados com números por padrão:    

Exemplo:     
>         <ol>
>             <li>Café</li>
>             <li>Chá</li>
>             <li>Leite</li>
>         </ol>

Resultado:    
        <ol>
            <li>Café</li>
            <li>Chá</li>
            <li>Leite</li>
        </ol>


# Elementos de formatação HTML
Os elementos de formatação foram projetados para exibir tipos especiais de texto:

`<b>` - Texto em negrito    
`<strong>` - texto importante    
`<i>` - texto em itálico    
`<em>` - Texto enfatizado     
`<mark>` - texto marcado    
`<small>` - Texto menor    
`<del>` - Texto excluído    
`<ins>` - texto inserido    
`<sub>` - Texto subscrito    
`<sup>` - Texto sobrescrito   

# Estilos HTML
O atributo style é usado para adicionar estilos a um elemento, como cor, fonte, tamanho e muito mais... o atributo style possui a seguinte sintaxe:

`<nomeDaTag style="propriedade:valor;">`

A seguir temos algumas propriedades:

* `background-color` para a cor de fundo    
Exemplo: `<body style="background-color:blue;"> ... </body>`

* `color` para cores de texto     
Exemplo: `<p style="color:red;">Este é um parágrafo.</p>`

* `font-family` para fontes de texto     
Exemplo: `<p style="font-family:courier;">Este é um parágrafo.</p>`

* `font-size` para tamanhos de texto    
Exemplo:  `<p style="font-size:160%;">Este é um parágrafo.</p>`

* `text-align` para alinhamento de texto    
Exemplo: `<h1 style="text-align:center;">Cabeçalho centralizado</h1>`

Não iremos nos focar muito no atributo style, pois iremos realizar todas as estilizações do site utilizando CSS.



# Comentários HTML
Comentários HTML não são exibidos no navegador, mas podem ajudar a documentar seu código-fonte HTML.

`<!-- Escreva seu comentário aqui... -->`

# Bloco HTML e elementos embutidos

Cada elemento HTML tem um valor de exibição padrão, dependendo de que tipo de elemento ele é. Existem dois valores de exibição: block e inline.     
Um elemento de nível de bloco sempre começa em uma nova linha e ocupa toda a largura disponível    
Um elemento embutido não começa em uma nova linha e só ocupa a largura necessária    

O elemento `<div>` é um nível de bloco e é frequentemente usado como um contêiner para outros elementos HTML. Quando usado junto com CSS, o elemento `<div>` pode ser usado para estilizar blocos de conteúdo.

Exemplo:
        <div style="background-color:black;color:white;padding:20px;">
            <h2>London</h2>
            <p>London is the capital city of England. It is the most populous city in the United Kingdom, with a metropolitan area of over 13 million inhabitants.</p>
        </div>



O <span>elemento é um contêiner embutido usado para marcar uma parte de um texto ou uma parte de um documento




<pre class=”prettyprint”> 
XXXXXXXXXXXXXXXX
</pre>

## Fontes
https://pt.wikipedia.org/wiki/HTML   
https://www.w3schools.com/