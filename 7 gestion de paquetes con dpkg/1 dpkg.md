# Administración de Paquetes con dpkg
#dpkg
## Descripción General

`dpkg` es una herramienta fundamental que administra los paquetes de nuestro sistema sin usar repositorios. Permite instalar, remover, consultar y gestionar paquetes .deb directamente.

## Comandos Principales

### Instalación de Paquetes

#dpkg-i

- **Comando**: `dpkg -i`
- **Función**: Instala un paquete
- **Requisito**: Necesita la ruta completa del fichero .deb a instalar
- **Ejemplo**: `dpkg -i htop_2.0.2-1_amd64.deb`

### Remoción de Paquetes

#### Remoción Básica

#dpkg-r

- **Comando**: `dpkg -r`
- **Función**: Borra un paquete pero deja los ficheros de configuración
- **Ejemplo**: `dpkg -r htop`

#### Remoción Completa

#dpkg-P

- **Comando**: `dpkg -P`
- **Función**: Borra un paquete incluyendo todos los ficheros de configuración
- **Ejemplo**: `dpkg -P htop`

### Consulta de Información

#### Estado de Paquetes Instalados

#dpkg-s

- **Comando**: `dpkg -s`
- **Función**: Muestra información y el estado de un paquete instalado
- **Ejemplo**: `dpkg -s htop`

#### Información de Archivos .deb

#dpkg-I

- **Comando**: `dpkg -I`
- **Función**: Muestra información de un archivo .deb
- **Ejemplo**: `dpkg -I htop_2.0.2-1_amd64.deb`

#### Listado de Paquetes

#dpkg-l

- **Comando**: `dpkg -l`
- **Función**: Lista los paquetes que coincidan con un patrón determinado
- **Ejemplo**: `dpkg -l apache*`

#### Archivos Instalados por un Paquete

#dpkg-L

- **Comando**: `dpkg -L`
- **Función**: Muestra todos los ficheros que ha instalado un paquete
- **Ejemplo**: `dpkg -L htop`

#### Búsqueda de Paquetes por Archivo

#dpkg-S

- **Comando**: `dpkg -S`
- **Función**: Muestra los paquetes que contienen ficheros que coincidan con el patrón indicado
- **Ejemplo**: `dpkg -S mount*`

**Caso de uso práctico**: Se suele usar porque hay veces en las que por ejemplo requerimos `ifconfig` y no está instalado en una máquina y no nos sabemos el nombre, podríamos averiguarlo con ese comando (obviamente desde una máquina que sí tiene el `ifconfig`).

## Herramientas Complementarias

### Reconfiguración de Paquetes

#dpkg-reconfigure

- **Comando**: `dpkg-reconfigure`
- **Función**: Usado para reconfigurar un paquete instalado en el sistema
- **Ejemplo**: `dpkg-reconfigure nslcd`

### Búsqueda en Repositorios

#apt-search

- **Comando**: `apt search`
- **Función**: Para buscar un repositorio se usa este comando
- **Ejemplo**: `apt search webmin`

