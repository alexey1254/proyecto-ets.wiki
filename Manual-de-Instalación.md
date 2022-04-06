# Requisitos de la instalación de GestiNess

<div align="justify">

Estos son los requisitos básicos para instalar la aplicación GestiNess. Si tu dispositivo no cumple estos requisitos mínimos, es posible que presente errores.
Para poder compilar y/o realizar cualquier modificación se requiere de lo siguiente:

</div>

## Requisitos hardware
|Nombre	| Descripción|
|Procesador:| Intel Core i3, mínimo doble núcleo a 1 GHz |
|RAM:| 2GB |
|Espacio en disco duro:| 2GB |
|Conexión a Internet:| Imprescindible |

## Requisitos Software
|Nombre	| Descripción| Versión|
|Sistema Operativo:| Windows, Mac, Linux, Android | Windows 8, MacOS X Yosemite, LinuxMint |
|Compilador de Java:| VSCODE, Eclipse, Netbeans, IntelliJ | VSCODE 1.55, Eclipse4.8,Netbeans 12,IntelliJ 2021.1.3 |
|Idioma:|	Español, Inglés| --- |
|Java:|	JDK| 1.8 |
|Java:|	JRE| 8 |
|Navegadores Web:| --- | Internet Explorer 9.0, Firefox 3.6, Google Chrome 63.0.3239.132, Safari 10.1.2 |
|Maven:| --- | 3.6.3 |

<div align="justify">

<h2>Instalación</h2>
A continuación se detallará la forma de instalar el programa o programas necesarios para el despliegue de la aplicación 
dependiendo de tu sistema operativo.

<h3>Windows</h3>
logo_windows
<h4>Instalación Java y Maven</h4>
En primer lugar comprobamos si tenemos Java instalado y cual es su versión. Debemos abrir la CMD y escribir lo siguiente:

``` java -version ``` 

Si no lo tenemos instalado o su versión es inferior a la requerida podemos instalarlo descargando desde el siguiente <a href="https://www.oracle.com/java/technologies/java-se-glance.html">enlace</a> la versión deseada. Una vez descargado procederemos a ejecutar el archivo y comenzar la instalación siguiendo los pasos del instalador. Cuando la instalación haya finalizado comprobamos que se haya instalado correctamente comprobamos que se haya instalado correctamente abriendo la consola CMD y ejecutamos el comando siguiente:

``` java -version ``` 

Haremos lo mismo con Maven, comprobaremos en el CMD si ya lo tenemos y cual es su versión con:
``` mvn -version ```
Si no lo tenemos o su versión es inferior a la requerida podemos descargarnos desde el siguiente <a href="https://maven.apache.org/download.cgi">enlace</a> la versión deseada. Una vez descargado solo deberemos descomprimir el archivo y situarlo donde queramos, en mi caso por ejemplo lo he colocado en ```"C:/Archivos de Programa/Maven"``` . Una vez hecho esto deberemos añadirlo a las variables de entorno PATH con lo siguiente: ```C:\"Archivos de Programa"\Maven\apache-maven-X.X.X\bin```, y creamos una variable del sistema con nombre MAVEN_HOME y con valor ```C:\"Archivos de Programa"\Maven\apache-maven-X.X.X.```, dónde las X representarán la versión que tengamos. Una vez hecho lo anterior abrimos CMD y comprobamos que funciona correctamente con:``` mvn -version ``` 


<h4>Instalación del IDE(Entorno de Desarrollo)</h4>

Como se puede observar en la tabla anterior se pueden elegir diferentes IDE, a continuacion se encuentran los enlaces 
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