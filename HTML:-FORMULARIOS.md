# FORMULÁRIOS HTML

Um formulário HTML é um dos principais elos de interação entre usuários e uma aplicação web, permitindo que os usuários enviem dados para o sistema web. Esses dados normalmente são enviados para um servidor, mas também podem ser utilizados na própria pagina para realizar alguma função.

De forma bem resumida um formulário HTML é usado para coletar a entrada do usuário. A entrada do usuário geralmente é enviada a um servidor para processamento.

## Criando um formulário HTML

Para inserir um formulário na página HTML devemos utilizar a tag `<form>`, ela serve como contêiner para diferentes tipos de elementos de entrada, como: campos de texto, caixas de seleção, botões de opção, botões de envio, etc.

>         <form>
>             .
>             .
>             elementos do formulário
>             .
>             .
>         </form>

Para criar campos onde o usuário insere informações no formulário, devemos utilizar o elemento **`<input>`**. O elemento `<input>` pode ser exibido de várias maneiras, dependendo do **type** atribuído. Seguem alguns exemplos:

>     <input type = "text">	    Exibe um campo de entrada de texto de linha única
>     <input type = "radio">	    Exibe um botão de opção (para selecionar uma das muitas opções)
>     <input type = "checkbox">   Exibe uma caixa de seleção (para selecionar zero ou mais de muitas opções)
>     <input type = "submit">	    Exibe um botão de envio (para enviar o formulário)
>     <input type = "button">	    Exibe um botão clicável

O elemento **`<label>`** define um rótulo para muitos elementos do formulário. Isso ajuda o usuário a saber qual informação ele deve inserir em cada lugar.

Observe que ao criar um **input** deve-se informar o atributo **name**, pois os dados enviados para o servidor são acessados pelos seus respectivos "name".      
Ao criar um **label** deve-se informar o atributo **for**, que recebe o **id** do input ao qual ele se refere. Abaixo tempos um exemplo de label e input:

>     <form>
>         <label for="nome_completo">Nome completo:</label><br>
>         <input type="text" id="nome_completo" name="nome"><br>
>     </form>

Após o usuário preencher os campos do formulário, para ele enviar esses dados é necessário que haja um botão enviar. Para criar esse botão de submissão dos dados utilizamos **`<input type="submit">`**. Ao clicarmos nele os dados são enviados para um manipulador de formulários. O manipulador de formulários é normalmente um arquivo no servidor com um script para processar dados de entrada.

O manipulador de formulários é especificado no atributo **action** do formulário.    
Também é interessante especificar o atributo **method**. Ele determina o método HTTP a ser usado ao enviar os dados do formulário. Os dados do formulário podem ser enviados como variáveis ​​de URL (com **method="get"**) ou como transação HTTP post (com **method="post"**). O método HTTP padrão ao enviar dados do formulário é GET. 

### Relembrando

Para criar um formulário usamos a tag **`<form>`**. Dentro dela devemos informar os elementos, como as entradas **`<input>`**, cada entrada deve ter um rótulo **`<label>`**. Para submeter os dados é necessário um botão de envio **`<input type="submit">`**. Devemos usar o atributo **action** para definir a ação a ser executada quando o formulário é enviado. Também podemos definir o método HTTP a ser usado ao enviar os dados, para isso usamos o atributo **method**.

Abaixo temos um exemplo que usa todos esses elementos base de um formulário, onde a entrada é o nome completo, os dados são enviados pelo método POST para o arquivo "action_page.php":

>     <form action="/action_page.php" method="post">
>         <label for="nome_completo">Nome completo:</label><br>
>         <input type="text" id="nome_completo" name="nome"><br>
>
>         <input type="submit" value="Enviar">
>     </form>

## Aprofundando um pouco mais

### Atributos de formulário
O form possui outros atributos além do action e method, são eles:

* **accept-charset**: Especifica as codificações de caracteres usadas para o envio do formulário
* **action**: Especifica para onde enviar os dados do formulário quando um formulário é enviado
* **autocomplete**: Especifica se um formulário deve ter o preenchimento automático ativado ou desativado
* **enctype**: Especifica como os dados do formulário devem ser codificados ao enviá-los ao servidor (apenas para method = "post")
* **method**: Especifica o método HTTP a ser usado ao enviar dados do formulário
* **name**: Especifica o nome do formulário
* **novalidate**: Especifica que o formulário não deve ser validado quando enviado
* **rel**: Especifica a relação entre um recurso vinculado e o documento atual
* **target**: Especifica onde exibir a resposta recebida após o envio do formulário 

Para mais informações acesse: https://www.w3schools.com/html/html_forms_attributes.asp

### Elementos de formulário

O elemento `<form>` pode conter um ou mais elementos de formulário, nós mostramos os elementos input e label, porém a vários outros, segue a lista:

* **`<form>`**	Define um formulário HTML para entrada do usuário
* **`<input>`**	Define um controle de entrada
* **`<textarea>`**	Define um controle de entrada multilinha (área de texto)
* **`<label>`**	Define um rótulo para um elemento <input>
* **`<fieldset>`**	Agrupa elementos relacionados em um formulário
* **`<legend>`**	Define uma legenda para um elemento <fieldset>
* **`<select>`**	Define uma lista suspensa
* **`<optgroup>`**	Define um grupo de opções relacionadas em uma lista suspensa
* **`<option>`**	Define uma opção em uma lista suspensa
* **`<button>`**	Define um botão clicável
* **`<datalist>`**	Especifica uma lista de opções predefinidas para controles de entrada
* **`<output>`**	 Define o resultado de um cálculo

Para mais informações acesse: https://www.w3schools.com/html/html_form_elements.asp

### Tipos de entrada

Existem diferentes tipos de entrada que você pode usar em HTML como texto, email, telefone, arquivo, data, imagem, senha e muito mais. Segue abaixo a lista de tipos de entradas HTML. 

* **`<input type="button">`**
* **`<input type="checkbox">`**
* **`<input type="color">`**
* **`<input type="date">`**
* **`<input type="datetime-local">`**
* **`<input type="email">`**
* **`<input type="file">`**
* **`<input type="hidden">`**
* **`<input type="image">`**
* **`<input type="month">`**
* **`<input type="number">`**
* **`<input type="password">`**
* **`<input type="radio">`**
* **`<input type="range">`**
* **`<input type="reset">`**
* **`<input type="search">`**
* **`<input type="submit">`**
* **`<input type="tel">`**
* **`<input type="text">`**
* **`<input type="time">`**
* **`<input type="url">`**
* **`<input type="week">`**
   
Para mais informações acesse: https://www.w3schools.com/html/html_form_input_types.asp