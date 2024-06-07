# integracao sqlserver entityframeworkcore

* nós vamos colocar a integração separada da api ela ficará em uma biblioteca de classe

![image](https://github.com/GustavoArielRos/integracao-sqlserver-entityframeworkcore/assets/101509337/0623a13e-f7c6-48f4-9d83-b5a3b7fb700e)

![image](https://github.com/GustavoArielRos/integracao-sqlserver-entityframeworkcore/assets/101509337/fb296faa-dd42-4cd5-9e84-f46969198959)



* nessa infraestrutura vamos instalar os pacotes

* microsfot.entityframewokrcore
* entityframeworkcore.sqlserver
* npgsql.postgresql
* mysql.entity

## DBCONTEXT

* o DbContext é o contexto onde vai se conectar com o banco  de dados

![image](https://github.com/GustavoArielRos/integracao-sqlserver-entityframeworkcore/assets/101509337/e13caaf2-e9b8-4c2f-ab83-607ed696f59e)


## JSON

* no appseting.json é onde pegar a escrita da conexão a conection string

![image](https://github.com/GustavoArielRos/integracao-sqlserver-entityframeworkcore/assets/101509337/3d87cc60-5236-4f18-8d6c-7849bc9052c9)

![image](https://github.com/GustavoArielRos/integracao-sqlserver-entityframeworkcore/assets/101509337/1fe08f06-de57-44a4-8f1b-bf4aeac11119)

## testar a parte de conexão

* eu fiz outra biblioteca de classes para ter isso

* fazer a entidade aqui , que no caso é a tabela

![image](https://github.com/GustavoArielRos/integracao-sqlserver-entityframeworkcore/assets/101509337/023f9548-3f2c-4f2c-bd3d-0663353f726c)

* tenho que adicionar as referências desse projeto, para isso eu vou em "dependecias" la do Users.Infra

![image](https://github.com/GustavoArielRos/integracao-sqlserver-entityframeworkcore/assets/101509337/617d1fdc-f07e-4aae-9656-d856dddbb457)

## Injeção de depnencia

* temos que colocar o contexto que criamos la na API "Program.cs"

![image](https://github.com/GustavoArielRos/integracao-sqlserver-entityframeworkcore/assets/101509337/c6794521-c41a-46af-b28e-99dc2c6a1ce4)

## Criando um controlador

* no controler eu pego os dados do banco e faços os métodos http

![image](https://github.com/GustavoArielRos/integracao-sqlserver-entityframeworkcore/assets/101509337/8640b144-ba27-436e-91cc-4c5661544d31)

![image](https://github.com/GustavoArielRos/integracao-sqlserver-entityframeworkcore/assets/101509337/8725a005-6079-486d-8012-741ddfaa736e)

![image](https://github.com/GustavoArielRos/integracao-sqlserver-entityframeworkcore/assets/101509337/29d99535-370a-4771-b9fb-be13ff98afde)


## Resumo

* eu criei duas bibliotecas de classe 

![image](https://github.com/GustavoArielRos/integracao-sqlserver-entityframeworkcore/assets/101509337/ca56dcdd-bf7e-4847-be1a-22f0f7ba6d55)

* a biblioteca de classe Infraestrutura é onde vai ter o DbContext(pega os dados do banco através da conectionstring)
* a biblioteca de classe User vai ter uma pASTA enTIDADES ONDE TEM A CLASSE "User" que é tabela do sql em formato de classe


* Na API eu tenho a pasta Controller que é basicamente onde tem os métodos HTTP(get,post, delete etc...)
* para cada entidade(tabela) eu tenho que ter uma controler(métodos http)

![image](https://github.com/GustavoArielRos/integracao-sqlserver-entityframeworkcore/assets/101509337/53b121d0-5963-426d-b972-cfb76034783a)

* Na API também é onde tem o appsettings que de fato faz a conexão com o banco de dados






