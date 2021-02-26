# 1. Preparativos de instalación pre requisitos

Para la instalacion de un programa a traves de su codigo fuente, en Linux existen un conjunto de herramientas (GNU tools) que facilitan este proceso. Por defecto, estas instalan
el compilador GNU C o GCC C compiler. Estas herramientas también son utilizadas para la configuración del entorno de compilación Intel
(https://software.intel.com/content/www/us/en/develop/articles/using-intel-compilers-for-linux-with-ubuntu.html). 

A continuación, se especifica el procedimiento para la instalación de pre requisitos basados en compiladores GNU e Intel, para las implementaciones SEQ y MPI.

## 1.1 Opción A: Instalación pre requisitos compiladores GNU

A partir de este punto, se asume que el usuario ha instalado correctamente Ubuntu a través de los métodos previamente mencionados.

### 1.1.1 Opción A.1: Implementación SEQ
Esta implementación es la más simple. Consiste en el uso de programas para un solo computador y de procesamiento SEQ. Según la distribución de Linux, es posible que se encuentre
un paquete de software ya configurado para instalar. En el caso de Ubuntu, esto es llevado a cabo.

#### 1.1.1.1 Actualizar repositorio de programas.

En Ubuntu debe abrir una terminal (buscar en lista de aplicaciones o presionando Ctrl+Alt+T) y ejecutar lo siguiente:

    sudo apt update

Para que el comando sea correctamente ejecutado, debe proveer la contraseña del usuario root (administrador) que el comando sudo (superuser do) solicita.

#### 1.1.1.1 Compilador Fortran GNU.

Por defecto el paquete viene configurado tal que WW3 detecta su existencia sin problemas. Para instalarlo debe abrir una terminal y ejecutar el siguiente comando:

    sudo apt install gfortran

#### 1.1.1.2 Librerias para HDF (Hierarchical Data Format).

Es un conjunto de formatos (HDF4, HDF5) diseñados para almacenar y organizar largas cantidades de datos cientificos. Libreria escrita principalmente en C, C++ y FORTRAN, siendo la ultima requerida por WW3 (opcional, instalado en paso anterior).

    sudo apt install libhdf5-serial-dev

#### 1.1.1.3 Librerias para NetCDF (Network Common Data Form). 

Son un conjunto de librerias que permite la creacion y el uso de formatos de archivo destinado a almacenar datos cientificos multidimensionales (arreglos, matrices). Existen en su version 3.x y 4.x. La version 4.x habilita el uso del formato HDF5. Libreria escrita principalmente en C, C++ y FORTRAN (Fuente: https://www.unidata.ucar.edu/software/netcdf/docs/getting_and_building_netcdf.html#building). Para WW3 se requiere libreria FORTRAN, la cual a su vez depende de la libreria NetCDF en C y debe ser instalada previamente (Fuente: https://www.unidata.ucar.edu/software/netcdf/fortran/docs/):

    sudo apt install libnetcdf-dev

La instalación de este paquete también contiene la librería HDF5 SEQ.

#### 1.1.1.4 Librería NetCDF-Fortran.

Esta librería es necesaria en el caso que se utilice el lenguaje de programación Fortran junto a NetCDF. Para instalar la API de Fortran para NetCDF:
	
    sudo apt install libnetcdff-dev

Teniendo preparado los requisitos anteriores, se puede continuar con la instalación de WW3.

### 1.1.2 Opción A.2: Implementación MPI

Para esta alternativa, dada su complejidad, se recomienda ser configurada e instalada desde su código fuente. De todas formas, algunos pasos pueden ser realizados utilizando
paquetes del repositorio para su fácil instalación.

#### 1.1.2.1 Actualizar repositorio de programas e instalación de herramientas GNU.

En Ubuntu debe abrir una terminal (buscar en lista de aplicaciones o presionando Ctrl+Alt+T) y ejecutar lo siguiente:

    sudo apt update && sudo apt install build-essential

#### 1.1.2.2 Compilador Fortran GNU.

Por defecto el paquete viene configurado tal que WW3 detecta su existencia sin problemas. Para instalarlo debe abrir una terminal y ejecutar el siguiente comando:

    sudo apt-get install gfortran

#### 1.1.2.3 Librería para programa de ejecución de códigos paralelos.
 
Para ejecutar código MPI, en este caso se utiliza la implementación OpenMPI, junto a un _wrapper_ para compilación mpi ompicc (Fuente: https://lsi.ugr.es/jmantas/ppr/ayuda/datos/instalaciones/Instalacion_OpenMPI.pdf):

    sudo apt install openmpi-bin libopenmpi-dev

Adicionalmente, si desea ejecutar programas con MPI en modo root, debe crear las siguientes variables de entorno. Para hacer el cambio definitivo cada vez que se abra una terminal,
deben ser definidas en el archivo .bashrc de un usuario específico. Este archivo se encuentra en la ubicación "/root/.bashrc" (caso usuario "root"), "/home/user/.bashrc" (caso donde usuario se llama "user" )
o "/etc/bash.bashrc" (caso para nivel de sistema). Para definirlas de forma temporal, ejecutar lo siguiente en una terminal:

    export OMPI_ALLOW_RUN_AS_ROOT=1
    export OMPI_ALLOW_RUN_AS_ROOT_CONFIRM=1

#### 1.1.2.4 NetCDF y dependencias.

A continuación, se presentan los pasos para instalar netcdf junto a sus dependencias. Esta opción considera una instalación del tipo librerías compartidas, debido a su simplicidad de configuración. Para este caso, NetCDF4  y sus dependencias (Zlib, HDF5) se intalará en el directorio /usr/local, al ser este un directorio definido por defecto para la instalación de programas dentro de entornos linux (directorio incluido en variable de entorno PATH).

Por otro lado, las librerías, ejecutables y cabeceras estarán distribuidos respectivamente en las carpetas /lib, /bin e /include de la misma. Ademas, cada dependencia será configurada como librería dinámica o compartida, por lo que netCDF4 estará disponible para otros programas que deseen utilizarla (https://www.unidata.ucar.edu/software/netcdf/docs/getting_and_building_netcdf.html).

#### 1.1.2.5 Instalación de Zlib.

Librería necesaria para NetCDF. Ejecutar lo siguiente en la terminal:

    sudo su
    wget http://www.zlib.net/zlib-1.2.11.tar.gz
    tar -xf zlib-1.2.11.tar.gz
    cd zlib-1.2.11
    ZDIR=/usr/local
    ./configure --prefix=${ZDIR}
    make check
    make install

#### 1.1.2.6 Instalación de HDF5.

Librería necesaria para NetCDF. Ejecutar lo siguiente en la terminal:

    wget https://github.com/HDFGroup/hdf5/archive/hdf5-1_10_7.tar.gz
    tar -xvf hdf5-1_10_7.tar.gz
    cd hdf5-1_10_7
    H5DIR=/usr/local
    CC=mpicc FC=mpif90 ./configure --enable-shared --enable-parallel --enable-fortran --with-zlib=${ZDIR} --prefix=${H5DIR} --enable-hl
    make check
    make install

#### 1.1.2.7 Instalación de NetCDF-C.

Librería base para utilizar NetCDF. Ejecutar lo siguiente en la terminal:

    wget https://www.unidata.ucar.edu/downloads/netcdf/ftp/netcdf-c-4.7.3.tar.gz
    tar -xvf netcdf-c-4.7.3.tar.gz
    cd netcdf-c-4.7.3
    NCDIR=/usr/local
    CC=mpicc CPPFLAGS=-I${H5DIR}/include LDFLAGS=-L${H5DIR}/lib ./configure --enable-shared --enable-parallel-tests --disable-dap --prefix=${NCDIR}
    make check
    make install

#### 1.1.2.8 Instalación de NetCDF-Fortran.

Librería necesaria para utilizar Fortran en NetCDF (https://www.unidata.ucar.edu/software/netcdf/docs/building_netcdf_fortran.html):

    wget https://github.com/Unidata/netcdf-fortran/archive/v4.5.2.tar.gz
    tar -xvf v4.5.2.tar.gz
    cd v4.5.2
    NFDIR=/usr/local
    CC=mpicc FC=mpif90 CFLAGS=-DgFortran CPPFLAGS=-I${NCDIR}/include LDFLAGS=-L${NCDIR}/lib ./configure --prefix=${NFDIR}
    make check
    make install

Teniendo preparado los requisitos anteriores, se puede continuar con la instalación de WW3.

## 1.2 Opción B: Instalación pre requisitos compiladores Intel

El uso de compiladores Intel está orientado para computación HPC (distribuida), pero también puede ser utilizado con compiladores para procesamiento secuencial.

### 1.2.1 Implementación SEQ

**PENDIENTE**

### 1.2.2 Implementación MPI

**PENDIENTE**

# 2. Instalación de WAVEWATCH-III

La siguiente sección es creada a partir del repositorio github de WW3 (https://github.com/NOAA-EMC/WW3/wiki/Quick-Start-for-Users).
Actualmente existen dos métodos u opciones de instalación:

- **Opción A**: Via paquete en formato ".tar". Procedimiento que automatiza un par de pasos para la instalacion de WW3 en un sistema Linux.
- **Opción B**: Instalación desde el código fuente.

## 2.1 Opción A: Instalación desde el repositorio de Github

Este procedimiento consiste en descargar el repositorio donde se encuentra el código fuente mediante la herramienta git. Luego, se debe descargar el conjunto de códigos ejemplos con los que WW3 recomienda partir para familiarizarse con el programa.

### 2.1.1 Clonar el repositorio.

El comando git clone tomará la versión 6.0.7.1 de la dirección web especificada:

    git clone -b 6.07.1 https://github.com/NOAA-EMC/WW3

### 2.1.2 Mover directorio WW3 a directorio de instalación deseado.

En este caso y en general, se recomienda que programas específicos se instalen en directorio /opt. Luego, se deben modificar
los permisos de acceso para la carpeta con el comando chown, donde **user** es el usuario ejemplo utilizado. Para esto se ejecuta lo siguiente:

    sudo mv /WW3 /opt/
    sudo chown -R user:user /opt/WW3
    cd WW3

### 2.1.3 Preparación de Wavewatch para compilar con NetCDF4.

Cada vez que se compile, se deben exportar las siguientes variables de entorno. Para hacer este cambio definitivo cada vez que se abra una terminal, estas variables deben ser agregadas al archivo **.bashrc**.

    export WWATCH3_NETCDF=NC4 

#### 2.1.3.1 Opción NetCDF4-SEQ:

    export NETCDF_CONFIG=/usr/bin/nc-config

#### 2.1.3.2 Opción NetCDF4-MPI:

    export NETCDF_CONFIG=/usr/local/bin/nc-config
    export PATH=${PATH}:/usr/bin:/usr/local/bin

Para el caso en que se modifique el archivo **.bashrc**, debe ejecutarse el siguiente comando:

    source ~/.bashrc

### 2.1.4 Configuración de compilador y de opciones de compilación de los programas WW3.

Los programas de Wavewatch III debe ser configurados acorde al tipo de modelo y al tipo de ejecución computacional que este conlleva. Para ello, se utiliza un script que permite dicha configuración. Desde la carpeta raíz de WW3 (/opt/WW3), ejecutar lo siguiente:

    ./model/bin/w3_setup model -c <comp> -s <switch>

Donde **comp** corresponde al compilador, por lo general **gnu** o **intel**, mientras que **switch** corresponde a las configuraciones de ejecución y del modelo en sí (ej: **Ifremer1**). Las opciones, al igual que **comp**, se encuentran en la carpeta /model/bin bajo diferentes nombres (ej: comp.Gnu, switch.Ifremer1). Tras ejecutar dicho comando, se desplegará el siguiente menú:

    Setting up environment variables. 
       Existing config file found: 
         /opt/WW3/model/bin/wwatch3.env 

    Current settings: 
          Printer (listings)       : printer 
          FORTRAN comp. (aux only) : gfortran 
          C Compiler (aux only)    : gcc 
          Scratch directory        : /opt/WW3/model/tmp 
          Save source code         : yes 
          Save listings            : yes 

    Update settings ? [y/n]

Esto refiere a otra configuración, la cual corresponde a los compiladores auxiliares. De forma adicional, se debe elegir modificar o no el archivo de configuración. Esto, de acuerdo a si se utilizará GNU o Intel. Para el caso de GNU, el archivo se deja por defecto escribiendo **n**, mientras que para Intel, se debe modificar ingresando la letra **y**. En el compilador Fortran ingresar **ifort**, mientras que en el compilador C, ingresar **icc**. Al actualizar y aceptar ambas configuraciones. se generará archivos que permiten la compilación de los programas configurados de acuerdo al **switch** elegido.

### 2.1.5 Compilación del código.
 
Finalmente, para compilar los programas de WW3, ejecutar lo siguiente:

    cd model/bin 
    ./w3_automake

Este paso creará los programas ejecutables en la carpeta /opt/WW3/model/exe. Para utilizar dichos programas desde cualquier ubicación en la terminal, es recomendable agregar lo siguiente a la variable de entorno **PATH**, que permite llamar comandos desde cualquier ubicación, siempre y cuando estas se encuentren dentro de dicha variable.

    export PATH=${PATH}:/opt/WW3/model/exe
    export PATH=${PATH}:/opt/WW3/model/bin

Esto puede hacerse permanente al agregar las líneas al archivo .bashrc y luego actualizar con el comando source.

### 2.1.6 Notas finales

A partir de este punto, WW3 estará listo para ejecutar los programas del directorio opt/WW3/model/exe. En la carpeta /opt/WW3/regtests se encuentran distintos directorios con ejemplos para diferentes escenarios, donde cada uno provee un archivo llamado **info** especificando cómo ejecutarlos. Cabe destacar que la ejecución de estos mediante el comando **run_tests** modificará la configuración según el ****switch seleccionado, en consecuencia modificando cómo los programas serán compilados para luego ser ejecutados con los datos de entrada que los directorios proveen.

## 2.2 Opción B: Instalación vía paquete semi-preparado .tar

A continuación, se especifican los pasos para una instalación desde el archivo comprimido .tar

### 2.2.1 Creación de la carpeta de instalación.

En este caso, por defecto se sugiere elegir directorio /opt/WW3. Para ello, se crea con el siguiente comando:

    sudo mkdir /opt/WW3
    cd /opt/WW3

### 2.2.2 Modificación de permisos de usuario en carpeta WW3.

Al igual que opción A, se debe modificar permisos para que el usuario acceda al directorio sin problemas.

    sudo chown -R user:user /opt/WW3

### 2.2.3 Descarga de archivo .tar.gz.

Una vez dentro de dicho directorio, se procede a descargar archivo .tar desde el siguiente enlace: 

    wget https://github.com/NOAA-EMC/WW3/releases/download/6.07/wwatch3.v6.07.tar.gz

Luego, dicho archivo se descomprime de la siguiente forma:

    tar -xf wwatch3.v6.07.tar.gz
 
### 2.2.4 Ejecución de script de instalación.

Para la decompresión y preparación de WW3 previo a compilar sus programas, se ejecuta el siguiente script que se encuentra en el directorio:

    ./install_ww3_tar


Esto generará el siguiente mensaje dentro de la terminal:

                 ===================================
             ------ Installing WAVEWATCH III  v.6 ------
                 =================================== 

                 Script for installing package from tar files. 
                 Requires files in same directory as script.

    Continue? [y|n] 

Para aceptar, ingrese **y**, y presione enter. Luego, le ofrecera elegir el directorio de instalacion. Por defecto instalar en el mismo directorio donde tiene el archivo .tar.

                 ===================================
              ------ Installing WAVEWATCH III  v.6 ------
                  ===================================
                                     from tar source 

    This installation requires a configuration file (wwatch3.env).

    This is not a new installation at this location.
    Existing local wwatch3.env will be used. Option to modify below...


     Installing in 
       /opt/WW3

       OK ? [y/n]

A continuacion, preguntará si desea configurar algunos parámetros de la instalación, de la misma manera que en la opción 1.
Los ajustes deben ser ajustados según los requisitos del usuario.

     Setting up environment variables. 
       Existing config file found: 
         /opt/WW3/model/bin/wwatch3.env 

     Current settings: 
          Printer (listings)       : printer 
          FORTRAN comp. (aux only) : gfortran 
          C Compiler (aux only)    : gcc 
          Scratch directory        : /opt/WW3/model/tmp 
          Save source code         : yes 
          Save listings            : yes 

     Update settings ? [y/n]

Finalmente pedirá confirmar la configuración:

     Keeping current configuration 

     Continue with actual implementation ? [y/n]

### 2.2.5 Compilar el código.

Finalmente, para compilar los programas de WW3, ejecutar lo siguiente:

    cd model/bin
    ./w3_automake

Este paso creará los programas ejecutables en la carpeta /opt/WW3/model/exe. Para utilizar dichos programas desde cualquier ubicación en la terminal, es recomendable agregar lo siguiente a la variable de entorno PATH, que permite llamar comandos desde cualquier ubicación, siempre y cuando estas se encuentren dentro de dicha variable.

    export PATH=${PATH}:/opt/WW3/model/exe
    export PATH=${PATH}:/opt/WW3/model/bin

Esto puede hacerse permanente al agregar las líneas al archivo .bashrc y luego actualizar con el comando source.

### 2.2.6 Notas finales

A partir de este punto, WW3 estará listo para ejecutar los programas del directorio opt/WW3/model/exe. En la carpeta /opt/WW3/regtests se encuentran distintos directorios con ejemplos para diferentes escenarios, donde cada uno provee un archivo llamado "info" especificando cómo ejecutarlos. Cabe destacar que la ejecución de estos mediante el comando **run_tests** modificará la configuración según el **switch** seleccionado, en consecuencia modificando cómo los programas serán compilados para luego ser ejecutados con los datos de entrada que los directorios proveen.
