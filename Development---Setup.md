Development Environment Setup
Genfersco
Sistema de Estadísticas de Partidos de Basquet (SEPBas)

1- Vision general ocumento
1.1 Introducción
Este documento tiene la intension de asistir en el setup del entorno de desarrollo para el proyecto SEPBas. Este esta compuesto por dos secciones principales: La primer seccion "Setup Herramientas" es necesario para poder instalar el software principal para el desarrollo. La segunda "Setup Proyecto", es para instalar el proyecto para poder desarrollar.

3- Setup Herramientas
3.1 Instalar JDK

Por problemas de seguridad se recomienda instalar JDK 6
link: http://www.oracle.com/technetwork/java/javase/downloads/jdk-6u27-download-440405.html

Notes:
i. Por favor bajar la version de 64-bit si tu computadora tiene un S.O de 64-bit (en Windows, boton derecho en "Computadora", propiedades, y deberia decirte el S.O utilizado)
a. Instalar el JDK usando la configuracion por omision. 
b. Agregar las siguientes variables de entorno al sistema operativo: 
JAVA_HOME apuntando a la carpeta de instalacion del JDK
c. Agregar a la variable "Path" como primer entrada la carpeta "bin" del JDK de la forma: “%JAVA_HOME%\bin”
d. Verificar que el setup de las variables de entorno esten andando: Abrir un cmd prompt o consola de windows y escribir "java -version". Al ejecutar deberia mostrar la version del JDK que se ha instalado.
