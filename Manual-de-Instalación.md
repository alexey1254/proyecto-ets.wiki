# Requisitos de la instalación de GestiNess

<div align="justify">

Estos son los requisitos básicos para instalar la aplicación GestiNess. Si tu dispositivo no cumple estos requisitos mínimos, es posible que presente errores.
Para poder compilar y/o realizar cualquier modificación se requiere de lo siguiente:

<h2>Requisitos hardware</h2>
<table>
	<tr align="center">
		<th>Nombre</th>
		<th>Descripción</th>
	</tr>
	<tr>
		<td>Procesador:</td>
		<td>Intel Core i3, mínimo doble núcleo a 1 GHz</td>
	</tr>
	<tr>
		<td>RAM:</td>
		<td>2GB</td>
	</tr>
	<tr>
		<td>Espacio en disco duro:</td>
		<td>2GB</td>
	</tr>
	<tr>
		<td>Conexión a Internet:</td>
		<td>Imprescindible</td>
	</tr>
</table>

<h2>Requisitos Software</h2>

<table>
	<tr align="center">
		<th>Nombre</th>
		<th>Descripción</th>
		<th>Versión</th>
	</tr>
	<tr>
		<td>Sistema Operativo:</td>
		<td>Windows, Mac, Linux, Android</td>
		<td>Windows 8, MacOS X Yosemite, LinuxMint</td>
	</tr>
	<tr>
		<td>Compilador de Java:</td>
		<td>VSCODE, Eclipse, Netbeans, IntelliJ</td>
		<td>VSCODE 1.55, Eclipse4.8,Netbeans 12,IntelliJ 2021.1.3</td>
	</tr>
	<tr>
		<td>Java:</td>
		<td>JDK</td>
		<td>1.8</td>
	</tr>
	<tr>
		<td>Java:</td>
		<td>JRE</td>
		<td>8</td>
	</tr>
	<tr>
		<td>Navegadores Web:</td>
		<td> --- </td>
		<td>Internet Explorer 9.0, Firefox 3.6, Google Chrome 63.0.3239.132, Safari 10.1.2</td>
	</tr>
	<tr>
		<td>Maven:</td>
		<td> --- </td>
		<td>3.6.3 </td>
	</tr>
</table>

<h2>Instalación</h2>
A continuación se detallará la forma de instalar el programa o programas necesarios para el despliegue de la aplicación 
dependiendo de tu sistema operativo.

<h3><img src="https://github.com/alexey1254/proyecto-ets/blob/main/imagenes/logos/logo_windows.png" width="40px"> Windows</h3>
<h4>Instalación Java y Maven</h4>
En primer lugar comprobamos si tenemos Java instalado y cual es su versión. Debemos abrir la CMD y escribir lo siguiente:
```
java -version
``` 

Si no lo tenemos instalado o su versión es inferior a la requerida podemos instalarlo descargando desde el siguiente <a href="https://www.oracle.com/java/technologies/java-se-glance.html">enlace</a> la versión deseada. Una vez descargado procederemos a ejecutar el archivo y comenzar la instalación siguiendo los pasos del instalador. Cuando la instalación haya finalizado comprobamos que se haya instalado correctamente abriendo la consola CMD y ejecutando el comando siguiente:
```
java -version
``` 

Haremos lo mismo con Maven, comprobaremos en el CMD si ya lo tenemos y cual es su versión con:
```
mvn -version
```
Si no lo tenemos o su versión es inferior a la requerida podemos descargarnos desde el siguiente <a href="https://maven.apache.org/download.cgi">enlace</a> la versión deseada que sea compatible con nuestro sistema operativo. Una vez descargado solo deberemos descomprimir el archivo y situarlo donde queramos, en mi caso por ejemplo lo he colocado en ```"C:/Archivos de Programa/Maven"``` . Una vez hecho esto deberemos añadirlo a las variables de entorno PATH con lo siguiente: ```C:\"Archivos de Programa"\Maven\apache-maven-X.X.X\bin```, y creamos una variable del sistema con nombre MAVEN_HOME y con valor ```C:\"Archivos de Programa"\Maven\apache-maven-X.X.X.```, dónde las X representarán la versión que tengamos. Una vez hecho lo anterior abrimos CMD y comprobamos que funciona correctamente con: 
```
mvn -version
``` 

<h3><img src="https://github.com/alexey1254/proyecto-ets/blob/main/imagenes/logos/logo_mac.png" width="60px"> MAC</h3>
logo_mac

<h4>Instalación Java y Maven</h4>
En primer lugar comprobamos si tenemos Java instalado y cual es su versión. Para ello debemos abrir una terminal y escribir lo siguiente:
```
java -version
``` 

Si no lo tenemos instalado o su versión es inferior a la requerida podemos instalarlo descargando desde el siguiente <a href="https://www.oracle.com/java/technologies/java-se-glance.html">enlace</a> la versión deseada que sea compatible con nuestro sistema operativo. Una vez descargado procederemos a ejecutar el archivo y comenzar la instalación siguiendo los pasos del instalador. Cuando la instalación haya finalizado comprobamos que se haya instalado correctamente abriendo una nueva terminal y ejecutando el comando siguiente:
```
java -version
``` 

Haremos lo mismo con Maven, comprobaremos en la terminal si ya lo tenemos y cual es su versión con:
```
mvn -version
```
Si no lo tenemos o su versión es inferior a la requerida podemos descargarnos desde el siguiente <a href="https://maven.apache.org/download.cgi">enlace</a> la versión deseada. Una vez descargado solo deberemos descomprimir el archivo y situarlo donde queramos, en mi caso por ejemplo lo he colocado en ```"Descargas"``` . Una vez hecho esto deberemos cambiar sus permisos en la terminal con el comando: ```chown -R root:NombreDeUsuario Downloads/apache-maven*```. Una vez hecho esto movemos el directorio a ```"/opt"```. Abrimos con un editor el fichero ```.profile```, y añadimos lo siguiente:```export PATH=$PATH:/opt/apache-maven/bin```, guardamos y cerramos el archivo. Una vez hecho lo anterior abrimos una nueva terminal y comprobamos que funciona correctamente con:
```
mvn -version
``` 

<h3><img src="https://github.com/alexey1254/proyecto-ets/blob/main/imagenes/logos/logo_linux.png" width="70px"> Linux</h3>
logo_linux

<h4>Instalación Java y Maven</h4>
En primer lugar comprobamos si tenemos Java instalado y cual es su versión. Para ello debemos abrir una terminal y escribir lo siguiente:
```
java -version
``` 

Si no lo tenemos instalado o su versión es inferior a la requerida podemos instalarlo desde repositorios. Para ello procederemos a actualizar los repositorios, e instalar el Java OpenJDK en la versión que queramos, bastará con cambiar la palabra XX por la versión que deseemos:
```
apt update
apt install openjdk-XX-jdk
```

Cuando la instalación haya finalizado comprobamos que se haya instalado correctamente abriendo la terminal y ejecutando el siguiente comando:
```
java -version
```

Haremos lo mismo con Maven, comprobaremos en la terminal si ya lo tenemos y cual es su versión con:
```
mvn -version
```
Si no lo tenemos o su versión es inferior a la requerida podemos descargarlo desde repositorios. Para ello procederemos a actualizar los repositorios, e instalar el Maven en su versión por defecto:
```
apt update
apt install maven
```  
Cuando la instalación haya finalizado comprobamos que se haya instalado correctamente abriendo la terminal y ejecutando el siguiente comando:
```
mvn-version
```
<h4>Instalación del IDE desde repositorios </h4>
Si prefieres instalar los IDE desde repositorios puedes seguir los pasos que se describen en el siguiente <a href="https://github.com/GraceCaraballoP/IDE">enlace</a> y seleccionar el IDE que prefieras o hacerlo de la forma descrita en el punto siguiente.


<h2>Instalación del IDE(Entorno de Desarrollo)</h2>

Como se puede observar en la tabla anterior se pueden elegir diferentes IDE, a continuación se encuentran los enlaces 
a sus páginas oficiales para proceder a la descarga y posterior instalación del que deseemos:
<ul>
	<li>
		Visual Studio Code: <a href="https://code.visualstudio.com/">descargar aquí</a>
	</li>
	<li>
		Eclipse: <a href="https://www.eclipse.org/downloads/packages/">descargar aquí</a>
	</li>
	<li>
		Apache NetBeans 12.5: <a href="https://netbeans.apache.org/download/nb125/nb125.html">descargar aquí</a>
	</li>
	<li>
		JetBrains IntelliJ IDEA 2021.3.2: <a href="https://www.jetbrains.com/es-es/idea/">descargar aquí</a>
	</li>
</ul>

</div>