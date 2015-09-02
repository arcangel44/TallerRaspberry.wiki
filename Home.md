Guia base de datos

1. instalar paquetes mysql

apt-get install python-mysqldb

sudo pip install requests

sudo pip install pymysql

sudo apt-get install mysql-server mysql-client php5-mysql

(cuando instala pide crear contrasenia, en lo posible dejar usuario: root, contrasenia: raspberry)

2. crear base de datos:

mysql -u root -p //entrar a mysql

CREATE DATABASE ganados; //crea una base de datos llamada “ganados”

use ganados; //ingresa a la base de datos

CREATE TABLE temps (

temp1 FLOAT, temp2 FLOAT, created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP

);

//crea una tabla llamada temps TIENE QUE LLAMARSE ASI con dos variables float y la tercera variable es la hora en la que se modificaron por ultima vez

SHOW TABLES //deberia mostrar la tabla creada si todo esta bien