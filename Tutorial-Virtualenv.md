# Tutorial Virtualenv

#Instalando virtualenv no Linux (Ubunto)

`sudo apt update`    
`sudo apt install python3-pip`

`sudo pip3 install virtualenv`

#Criando ambiente virtual

`virtualenv NomeDoAmbienteVirtual`

#Ou especificando a versão do python:

`virtualenv NomeDoAmbienteVirtual -p python3.5`

`virtualenv --python=python3.5 NomeDoAmbienteVirtual`


#Entrando no ambiente virtual

`source NomeDoAmbienteVirtual/bin/activate`

#Saindo do ambiente virtual

`deactivate`

#Removendo ambiente virtual

`rm -r NomeDoAmbienteVirtual`


***

#Ver tudo que está instalado no ambiente

`pip3 freeze`

#Criando lista das dependências do ambiente

`pip3 freeze > requeriments.txt`

#Instalando dependencias de um projeto dentro do ambiente

`pip3 install -r requirements.txt`



Observação1: criar o ambiente dentro da pasta do projeto Django

Observação2: não esquecer de adicionar a pasta do ambiente virtual no .gitignore para que ele não seja enviado para o github.

Observação3: É melhor usar o virtualenvwrapper, ou anaconda.


***

# Instalando virtualenv no Windows    
###  Instale o python   
 `https://www.python.org/downloads/`

-Faça o download e instale o python   
  Não esqueçam de marcar a opção: "Add python 3.xx to PATH"   
-Agora já podemos utilizar o comando pip dentro do CMD (Prompt de Comando)

### Abra o CMD do windows

### Instalar virtualenv
    pip install virtualenv

### Criar ambiente
    virtualenv nome_do_ambiente

### Entrar no ambiente
    nome_do_ambiente\Scripts\activate

### Sair do ambiente
    deactivate

### Instalar pacotes
    pip instal nome_do_pacote 
  
    ex: pip install Django==3.0.5





