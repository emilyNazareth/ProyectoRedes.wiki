Una vez descargado el proyecto en su computador debe realizar una serie de pasos que se le detallaran a continuación para poder ejecutarlo:
## Ejecutar el servidor FTP

 1. Abra Netbeans y seleccione la opción File->Open Project

![alt text](https://i.ibb.co/XSGyYJ1/1.png)

2.Seleccione la carpeta donde guardo el proyecto clonado anteriormente de github y seleccione el que se llama FTPServer  

![alt text](https://i.ibb.co/KGmGytZ/2.png)

3.Al extender el árbol dando doble click sobre FTPServer seleccione Source Packages->main.java.cr.ac.ucr.redes.ftpserver->ServerFTP.java y click izquierdo Run File tomara unos segundos.

![alt text](https://i.ibb.co/KXQwPyG/3.png)

4. Se desplegara una ventana como la que se muestra a continuación

![alt text](https://i.ibb.co/YXB4NyL/4.png)

5. Presione el boton que dice Start y ahora se mostrara deshabilitado , esto significa que el servidor ya esta corriendo 

![alt text](https://i.ibb.co/4p3rHTT/5.png)

6. El siguiente paso es crear los usuarios para eso utilizaremos la seccion Create User, en **Username **indique el nombre que usted desee ponerlo al usuario y en el campo **Password **digite la contraseña que desee luego presione el botón Create, al hacerlo los campos volverán a estar en blanco lo cual indica que su usuario ya fue creado

![alt text](https://i.ibb.co/nRt4d3r/6.png)

7.Para verificar que su usuario se creo correctamente puede ir a el escritorio de su computadora ahí encontrara una carpeta con el nombre ftp 

![alt text](https://i.ibb.co/kDPHcLz/7.png)

8.Adentro una carpeta con el nombre que usted dígito a la hora de crear el usuario 
 
![alt text](https://i.ibb.co/KjhzyG1/8.png)1. 

## Ejecutar el cliente
 1. Abra Netbeans y seleccione la opción File->Open Project

![alt text](https://i.ibb.co/XSGyYJ1/1.png)


2.Seleccione la carpeta donde guardo el proyecto clonado anteriormente de github y seleccione el que se llama ClienteFtp

![alt text](https://i.ibb.co/vqzd88L/9.png)

3.Al extender el árbol dando doble click sobre FTPServer seleccione Source Packages->cliene->Cliente.java y click izquierdo Run File tomara unos segundos.

![alt text](https://i.ibb.co/py8fTFv/10.png)

4. Se desplegara una ventana como la que se muestra a continuación

![alt text](https://i.ibb.co/LgJ1Tjs/11.png)


5.El campo **user **corresponde al nombre con el que creo previamente en el FTPServer, en este caso seria test o el que usted ingreso cuando lo creo y en el campo **pass**  la contraseña que le asigno al usuario cuando lo creo anteriormente y luego presione el botón Log in, con esto hemos logrado conectarnos a nuestro FTPServer y nos mostrara un mensaje en caso de que la conexión fue exitosa 

![alt text](https://i.ibb.co/MsX32k8/12.png)


6. Si al presionar Log In el mensaje que muestra es el siguiente:

![alt text](https://i.ibb.co/J3dKRwq/13.png)

**Asegúrese de que ingreso los mismos datos  de username y password que uso a la hora crear el usuario en el FTPServer ** ya que uno de los dos campos no coinciden 


