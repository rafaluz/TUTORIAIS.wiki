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

