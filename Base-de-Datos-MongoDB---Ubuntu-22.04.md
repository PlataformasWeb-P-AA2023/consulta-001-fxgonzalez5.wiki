## Introducción
[MongoDB](https://www.mongodb.com/) es una [base de datos NoSQL](https://azure.microsoft.com/es-mx/resources/cloud-computing-dictionary/what-is-nosql-database?ranMID=46131&ranEAID=a1LgFw09t88&ranSiteID=a1LgFw09t88-Tt4c_TLxoR_1k2owKgxhCw&epi=a1LgFw09t88-Tt4c_TLxoR_1k2owKgxhCw&irgwc=1&OCID=AID2200057_aff_7806_1243925&tduid=%28ir__y0qvjufbq9kfb0qfhfk6a13g2m2x6qk61me9niwg00%29%287806%29%281243925%29%28a1LgFw09t88-Tt4c_TLxoR_1k2owKgxhCw%29%28%29&irclickid=_y0qvjufbq9kfb0qfhfk6a13g2m2x6qk61me9niwg00) orientada a documentos (no relacional) que no sigue la estructura de las bases de datos relacionales tradicionales basadas en tablas, se utiliza en muchas aplicaciones web modernas. Fue desarrollado para manejar grandes cantidades de datos heterogéneos y escalar horizontalmente, lo que significa que puede manejar grandes cantidades de datos en varios servidores.

En MongoDB, los datos se guardan en documentos JSON (notación de objetos de JavaScript) los cuales no tienen un esquema definido sino que son dinámicos, lo que significa que las aplicaciones pueden leer y escribir fácilmente los datos en varios lenguajes de programación. Puede alterar el esquema en cualquier momento y tan a menudo como sea necesario sin tener que configurar una nueva base de datos con un esquema actualizado. Además, MongoDB admite la indexación, búsqueda y consulta de datos, lo que facilita que los desarrolladores encuentren y manipulen los datos de manera eficiente.

Gracias a su escalabilidad, MongoDB puede manejar grandes cantidades de datos de manera eficiente y se puede implementar fácilmente en la nube o en una infraestructura de servidor distribuida.

## Requisitos Previos para la Instalación de MongoDB
1. Tener un usuario no root con privilegios de sudo

   `sudo su` - colocar la contraseña

   `nano /etc/sudoers` - editar el archivo que contiene los usuarios

   Colocar el nombre del usuario debajo del **"root"** y asignarle todos los permisos (ALL = (ALL:ALL) ALL)
   
   Para ingresar con el usuario creado `su nombre-usuario` y luego colocar la contraseña

2. Asegurarse que el sistema este actualizado.

   `sudo apt update` y `sudo apt upgrade`

3. Instalar la herramienta de cifrado y firmas digitales.

   `sudo apt install gnupg2`

## Configuración del sistema operativo para instalar MongoDB
1. Importar la clave  GPG de MongoDB
   
   `wget -nc https://www.mongodb.org/static/pgp/server-6.0.asc`

2. Verificar la autenticidad de los paquetes en el repositorio

   `cat server-6.0.asc | gpg --dearmor | sudo tee /etc/apt/keyrings/mongodb.gpg >/dev/null`

3. Agregar el repositorio MongoDB al administrador de paquetes del sistema

   `sudo sh -c 'echo "deb [ arch=amd64,arm64 signed-by=/etc/apt/keyrings/mongodb.gpg] https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/6.0 multiverse" >> /etc/apt/sources.list.d/mongo.list'`

4. Actualizar los paquetes disponibles

   `sudo apt update`

## Instalación de MongoDB
1. Instalar la ultima versión estable de MongoDB desde su repositorio

   `sudo apt install mongodb-org`

2. Iniciar el servicio de MongoDB

   `sudo systemctl start mongod`

3. Validar que el servicio de mongo este activo

   `sudo systemctl status mongod`

**Opcional:** Si el servicio esta "falid" esto se debe a problemas con los puertos, por lo cual, la primera solución sería reiniciar el computador y apenas se encuentre en el escritorio abrir la terminar e iniciar el servicio de mongo. Si el problema persiste, tocará cambiar el puerto aunque no es de mucha utilidad pero servirá.

   `sudo nano /etc/mongod.conf` - modificar el puerto por defecto: 27017

## Seguridad de MongoDB
De forma predeterminada, MongoDB no requiere una contraseña para acceder a la base de datos. Sin embargo, se recomienda establecer una contraseña para proteger la base de datos y evitar el acceso no autorizado.

1. Conectarse al shell de MongoDB

   `mongosh`

2. Cambiar a la base de datos de administración

   `use admin`

3. Crear un nuevo usuario

   `db.createUser({user: "usuario", pwd: "contraseña", roles: [ { role: "root", db: "admin" } ]})`

4. Salir del shell de MongoDB

   `exit`

5. Habilitar la autenticación para acceder a la base de datos

   `sudo nano /etc/mongod.conf`

   Se deberá buscar la secciòn de seguridad en el archivo de configuración y agregar la siguiente líneas:
   
      security:

         authorization: enabled

   Guarde los cambios y salga del editor.

6. Reiniciar el servicio de MongoDB

   `sudo systemctl restart mongod`

## Crear una nueva base de datos en MongoDB
1. Entra en el shell de MongoDB

   `mongosh`

2. Crear la nueva base de datos o entrar en una existente

   `use nueva-bd` - para que la base de datos exista debe ingresar un documento

3. Ingresar un registro o documento en la base de datos

   `db.nombre-colección.insertOne({nombre: "Francisco", apellido: "González", edad: 20})`

## Comandos Básicos de Mongo
1. Visualizar todas las bases de datos existentes

   `show databases` o `show dbs`

2. Visualizar en que base de datos se encuentra actualmente

    `db`

3. Visualizar las colecciones que tiene dicha base de datos

    `show collections`

4. Consultar todos los registros que contiene una colección de la base de datos

    `db.nombre-colección.find();`

## Bibliografìa
_Cómo instalar y asegurar MongoDB en Ubuntu 22.04._ (2023, febrero 27). Noviello.it. https://noviello.it/es/como-instalar-y-asegurar-mongodb-en-ubuntu-22-04/

_Cree Una Base De Datos En._ (s/f). MongoDB. Recuperado el 7 de mayo de 2023, de https://www.mongodb.com/es/basics/create-database

Drake, M. (2020, septiembre 11). _Cómo instalar MongoDB en Ubuntu 20.04._ Digitalocean.com; DigitalOcean. https://www.digitalocean.com/community/tutorials/how-to-install-mongodb-on-ubuntu-20-04-es