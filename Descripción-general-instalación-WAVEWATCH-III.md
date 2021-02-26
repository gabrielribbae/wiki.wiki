## 1. Qué es WAVEWATCH III

WaveWatch III es un modelo de onda de tercera generación desarrollado en la NOAA / NCEP en el espíritu del modo de onda WAM.

Las ecuaciones que gobierna simulan variaciones temporales y espaciales de la profundidad media del agua y la corriente media, y el crecimiento y decaimiento de las olas como resultado
de la fuerza implícita del viento en la superficie, la disipación (por ejemplo, la formación de blancos) y el efecto de la fricción del fondo en la columna de agua. La física de las olas
rompientes no está incluida, por lo tanto, la aplicabilidad de este modelo está fuera de la zona de surf y en características de olas de mayor escala. Se utilizan tanto un esquema
numérico preciso de primer orden como uno de tercer orden para resolver las ecuaciones gobernantes.

### 1.1 Aspectos generales del software WAVEWATCH III

WAVEWATCH III esta escrito acorde al estandar ANSI FORTRAN-90, sin elementos dependientes segun el tipo de maquina utilizada, por lo tanto WAVEWATCH III (desde ahora WW3), podria ser
utilizado sin modificaciones en la mayoria de plataformas de computacion. Actualmente es utilizado y recomendado para sistemas GNU/Linux (actualmente no existe procedimiento para
ejecutarse en Windows). WW3 usa su propio preprocesador (programa que elimina comentarios, incluye otros archivos, etc.), que permite seleccionar opciones de los modelos
(programas, forma en la que se ejecutarán, etc) que soporta, previo a su compilacion.

Para su instalacion, un conjunto de scripts (para entornos de sistemas operativos UNIX/Linux) son incluidos para automatizar la instalacion en general y el uso del preprocesador en general.

### 1.2 Descripcion para instalar Wavewatch III:

Nota:

Previo a la descripcion del paso a paso es relevante mencionar que la documentacion oficial del proyecto (github + manual pdf), al estar en constante desarrollo, no posee instrucciones
muy detalladas sobre los requerimientos de software (programas, librerias, configuraciones de sistema), ni tampoco un orden que sea claro de seguir sin obtener fallos en su instalacion.
Por ende, este documento trata de simplificar e instruir al lector desde un enfoque paso a paso para quienes no posean conocimientos en cuanto a sistemas operativos y entornos GNU/Linux,
pero que si posean habilidades tecnologicas en manejo con sistemas operativos Windows y herramientas computacionales.

Entornos de sistemas utilizados:

- Notebook Asus N580GD Intel Core i5-8300H.
  > Windows 10 Pro 20H2.
   1. Oracle Virtualbox 6.18.
    > Ubuntu 20.04 Linux 5.8.0 KDE Plasma 5.18.5.
     > WAVEWATCH 3. Compilador GNU (GNU C, GNU FORTRAN), GNU NetCDF, HDF5, OpenMPI.
   2. Windows Subsystem for Linux (WSL).
    > Ubuntu 20.04 Linux 4.4.0-19041-Microsoft
     > WAVEWATCH 3. Compilador GNU (GNU C, GNU FORTRAN), GNU NetCDF, HDF5, OpenMPI.

Segun el manual de usuario, hasta la fecha, el software WAVEWATCH III es compatible con cualquier sistema operativo Linux (formalmente GNU/Linux). Por razones de simplicidad es
recomendable utilizar la distribucion Ubuntu GNU/Linux (alta compatibilidad y posee interfaz grafica amigable). Ubuntu, al ser una distribucion plug & play, posee instalado gran
parte de los requerimientos.

1. Para instalar desde un PC o laptop con Windows, se provee enlace en pagina web oficial con las instrucciones a seguir (https://ubuntu.com/tutorials/try-ubuntu-before-you-install#1-getting-started).
2. Para instalar Ubuntu Server desde página web oficial (https://ubuntu.com/download/server).
3. Para instalar como máquina virtual con Windows WSL (sólo Interfaz de línea de comandos o CLI), desde windows store (https://www.microsoft.com/store/productId/9NBLGGH4MSV6).
4. Para instalar como máquina virtual en Windows mediante Virtualbox y descargando desde web ejemplo (https://www.osboxes.org/ubuntu/).

### 1.3 Paradigmas de operaciones de cómputo

Para la utilización del software WW3 y en general en computación de alto rendimiento, se consideran dos alternativas para la simulación de grandes modelos computacionales.

- Secuencial (SEQ): WW3 puede ejecutar programas de forma secuencial. Es decir, con una sóla unidad de cómputo (CPU) o una máquina. Este es el método más simple de implementar,
  por lo que suele ser utilizado en casos pequeños problemas, lo que conlleva a que sea más lento para casos que se procese grandes cantidades de datos. Suele acompañarse con librerías
  científicas netcdf4 y hdf5 para el procesamiento de datos.

- Multiproceso (MPI): WW3 puede ser utilizado en conjunto con múltiples unidades de cómputos o varias máquinas. Este método es más complejo, pero a su vez potente para casos donde se
  requiera procesar grandes cantidades de datos. Se configuran las librerías netcd4 y hdf5 para el procesamiento múltiple o paralelo.

De acuerdo a ambas opciones, se procederá a indicar cuáles son los requisitos de software y configuración requeridos.

### 1.4 Descripcion de pre-requisitos de software (librerias y configuraciones adicionales):

Para la correcta instalación de WW3, se requieren algunos programas previamente instalados en el sistema a utilizar. Esto, según los requerimientos de proyecto, puede ser realizado
principalmente a través de dos opciones.

- Instalación de librerías o dependencias mediante repositorio (compilación de código fuente).
- Instalación de librerías mediante paquetes preconfigurados y precompilados (gestor de paquete).

Según lo investigado, la decisión de cual elegir yacen fundamentalmente en el tipo de compilador (programa que se encarga de transformar lenguaje de programación de alto nivel a código
binario ejecutable por una máquina) a utilizar y el paradigma de operación computacional.

El requerimiento especifico de WW3 es el compilador del lenguaje de programación FORTRAN, al ser este programado en el mismo lenguaje. Para este proyecto, se utilizan una de las
siguientes dos implementaciones de compilador FORTRAN: 

- GNU FORTRAN compiler.
- Intel FORTRAN compiler.
 
En relación a lo anterior, algunas librerías que WW3 requiere también usan un compilador del lenguaje de programación C, siendo las siguientes implementaciones de compilador para este
proyecto:

- GNU C compiler.
- Intel C compiler.

Adicionalmente, el código fuente debe ser configurado y compilado según el paradigma de operación computacional, ya sea SEQ o MPI.

### 2. Instalación rápida 

Se ha creado un script o programa que automatiza la preparación de los pre-requisitos y la configuración de WW3 para compilar programas y así enfocarse directamente en la familiarización de las opciones que WW3 posee para el modelado.

Para esto existen dos opciones:

- Instalador GNU Wavewatch III MPI
- Instalador Intel Wavewatch III MPI

Si el usuario desea, puede realizar el proceso paso a paso, según la sección de "Preparativos de instalación pre requisitos" y "Alternativas de instalación WW3" en la sección Wiki.
