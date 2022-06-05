<div align="justify">

# GestiNess installation requirements

These are the basic requirements to install the GestiNess application. If your device does not meet these minimum requirements, it may have errors.
In order to compile and/or make any modification, the following is required: 

## Hardware requirements

| Name | Description |
| --- | --- |
| Processor: | Intel Core i3, minimum dual core 1GHz |
| RAM: | 2GB |
| Hard drive space: | 2GB |
| Internet connection: | Essential |

## Software Requirements

| Name | Description | Version |
| --- | --- | --- |
| Operating System: | Windows, Mac, Linux, Android | Windows 8, MacOS X Yosemite, Linux Mint |
| Java Compiler: | VSCODE, Eclipse, Netbeans, IntelliJ | VSCODE 1.55, Eclipse4.8, Netbeans 12, IntelliJ 2021.1.3 |
| Java: | J.D.K. | 1.8 |
| Java: | JRE | 8 |
| Web Browsers: | --- | Internet Explorer 9.0, Firefox 3.6, Google Chrome 63.0.3239.132, Safari 10.1.2 |
| Maven: | --- | 3.6.3 |

## Installation

The way to install the program or programs necessary for the deployment of the application depending on your operating system will be detailed below.

### <img src="https://github.com/alexey1254/proyecto-ets/blob/main/imagenes/logos/logo_windows.png" width="40px"> Windows

#### Java and Maven Installation
First of all we check if we have Java installed and what is its version. We must open the CMD and write the following:
```
java -version
```

If we do not have it installed or its version is lower than the required one, we can install it by downloading from the following <a href="https://www.oracle.com/java/technologies/java-se-glance.html">link</a> the desired version. Once downloaded, we will proceed to execute the file and start the installation following the steps of the installer. When the installation is complete, we check that it has been installed correctly by opening the CMD console and executing the following command:
```
java -version
```

We will do the same with Maven, we will check in the CMD if we already have it and what its version is with:
```
mvn -version
```

If we do not have it or its version is lower than the required one, we can download from the following <a href="https://maven.apache.org/download.cgi">link</a> the desired version that is compatible with our operating system. Once downloaded, all we have to do is unzip the file and place it wherever we want, in my case, for example, I have placed it in ```"C:/Program Files/Maven"```. Once this is done, we must add it to the PATH environment variables with the following: ```C:\"Program Files"\Maven\apache-maven-X.X.X\bin```, and create a system variable named MAVEN_HOME with value ```C:\"Program Files"\Maven\apache-maven-X.X.X.```, where the X will represent the version we have. Once the above is done, we open CMD and check that it works correctly with:
```
mvn -version
```

### <img src="https://github.com/alexey1254/proyecto-ets/blob/main/imagenes/logos/logo_mac.png" width="60px"> MAC

#### Java and Maven Installation

First of all we check if we have Java installed and what is its version. To do this we must open a terminal and write the following:
```
java -version
```

If we do not have it installed or its version is lower than the required one, we can install it by downloading from the following <a href="https://www.oracle.com/java/technologies/java-se-glance.html">link</a> the desired version that is compatible with our operating system. Once downloaded, we will proceed to execute the file and start the installation following the steps of the installer. When the installation is finished, we verify that it has been installed correctly by opening a new terminal and executing the following command:
```
java -version
```

We will do the same with Maven, we will check in the terminal if we already have it and what its version is with:
```
mvn -version
```

If we do not have it or its version is lower than the required one, we can download the desired version from the following <a href="https://maven.apache.org/download.cgi">link</a>. Once downloaded, we only have to decompress the file and place it wherever we want, in my case, for example, I have placed it in ```"Downloads"```. Once this is done, we must change its permissions in the terminal with the command: ```chown -R root:Username Downloads/apache-maven*```. Once this is done we move the directory to ```"/opt"```. We open the ```.profile``` file with an editor, and add the following: ```export PATH=$PATH:/opt/apache-maven/bin```, save and close the file. Once the above is done, we open a new terminal and check that it works correctly with:
```
mvn -version
```

### <img src="https://github.com/alexey1254/proyecto-ets/blob/main/imagenes/logos/logo_linux.png" width="70px"> Linux

#### Java and Maven Installation

First of all we check if we have Java installed and what is its version. To do this we must open a terminal and write the following:
```
java -version
```

If we do not have it installed or its version is lower than the required one, we can install it from repositories. For this we will proceed to update the repositories, and install the Java OpenJDK in the version that we want, it will be enough to change the word XX for the version that we want:
```
apt update
apt install openjdk-XX-jdk
```

When the installation is finished, we check that it has been installed correctly by opening the terminal and executing the following command:
```
java -version
```

We will do the same with Maven, we will check in the terminal if we already have it and what its version is with:
```
mvn -version
```

If we do not have it or its version is lower than the required one, we can download it from repositories. To do this we will proceed to update the repositories, and install Maven in its default version:
```
apt update
apt install maven
```

When the installation is finished, we check that it has been installed correctly by opening the terminal and executing the following command:
```
mvn-version
```

#### Installing the IDE from repositories

If you prefer to install the IDEs from repositories you can follow the steps described in the following <a href="https://github.com/GraceCaraballoP/IDE">link</a> and select the IDE you prefer or do it in the way described in the next point.



## Installing the IDE(Development Environment)

As can be seen in the table above, different IDEs can be chosen, below are the links to their official pages to proceed with the download and subsequent installation of the one we want:
<ul>
	<li>
		Visual Studio Code: <a href="https://code.visualstudio.com/">download here</a>
	</li>
	<li>
		Eclipse: <a href="https://www.eclipse.org/downloads/packages/">download here</a>
	</li>
	<li>
		Apache NetBeans 12.5: <a href="https://netbeans.apache.org/download/nb125/nb125.html">download here</a>
	</li>
	<li>
		JetBrains IntelliJ IDEA 2021.3.2: <a href="https://www.jetbrains.com/es-es/idea/">download here</a>
	</li>
</ul>

</div>

### [Go back](https://github.com/alexey1254/proyecto-ets/wiki/%F0%9F%87%AC%F0%9F%87%A7-ENG_Home)
