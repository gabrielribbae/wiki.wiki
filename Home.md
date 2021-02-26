# Scripts de instalación WAVEWATCH-III

Repositorio que contiene dos scripts de ejemplo para instalar el marco de modelado WAVEWATCH-III de NOAA-EMC.

## 1. Script GNU

Script para instalar Wavewatch III con soporte para netCDF4 en un sistema Linux Ubuntu con compiladores GNU. Basado en script proporcionado por proyecto Wavewatch III (https://github.com/NOAA-EMC/WW3/wiki/FAQs-page#how-to-install-netcdf).

### 1.1 Características generales de la instalación:

- Instalación de compiladores GNU
- Instalación de netCDF4: /usr/local
- Instalación de Wavewatch III: /opt/WW3

#### 1.1.1 Detalles:

- Instalación con usuario root.
- Compilación con flags de configuración OpenMPI.
- Computación paralela MPI (autorizada para correr con usuario root mediante el uso de variables de entorno).
- netCDF4/HDF5 Fortran activado.
- Uso de HDF5 (HDF4 desactivado).
- Librerías compartidas.
- Variable de entorno configurada para que WW3 incluya soporte netCDF4 durante compilación de programas.
- Directorios de WW3 con ejecutables agregados a variable de entorno "PATH".

## 2. Script Intel

Script para instalar Wavewatch III con soporte para netCDF4 en un sistema Linux Ubuntu con compiladores Intel. Basado en script proporcionado por proyecto Wavewatch III (https://github.com/NOAA-EMC/WW3/wiki/FAQs-page#how-to-install-netcdf) y en manual de compilación Intel de cluster OBERON del centro de supercomputación en San Sebastián (http://dipc.ehu.es/mediawiki/index.php/Intel_compiling_guide).

### 2.1 Características generales de la instalación:

- Instalación de compiladores Intel
- Instalación de netCDF4: /usr/local/apps/netcdf4
- Instalación de Wavewatch III: /opt/WW3

#### 2.1.1 Detalles:

- Instalación con usuario root.
- Compilación con flags de configuración Intel MPI.
- Computación paralela MPI.
- netCDF4/HDF5 Fortran activado.
- Uso de HDF5 (HDF4 desactivado).
- Librerías estáticas y dinámicas.
- Variable de entorno configurada para que WW3 incluya soporte netCDF4 durante compilación de programas.
- Directorios de WW3 con ejecutables agregados a variable de entorno "PATH".


## 3. Instalación paso a paso
Para mayor información sobre el procedimiento general de instalación de WAVEWATCH-III, dirigirse a la sección Wiki (https://github.com/gabrielribbae/WW3-Install-Scripts/wiki/Descripci%C3%B3n-general-instalaci%C3%B3n-WAVEWATCH-III).

