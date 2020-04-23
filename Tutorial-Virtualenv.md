# Tutorial Virtualenv

#Instalando virtualenv

`sudo pip install virtualenv`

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

`pip freeze`

#Criando lista das dependências do ambiente

`pip freeze > requeriments.txt`

#Instalando dependencias de um projeto dentro do ambiente

`pip install -r requirements.txt`



Observação1: criar o ambiente dentro da pasta do projeto Django

Observação2: não esquecer de adicionar a pasta do ambiente virtual no .gitignore para que ele não seja enviado para o github.

Observação3: É melhor usar o virtualenvwrapper, ou anaconda.
