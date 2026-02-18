# Comandos tar - Notas Profesionales

## Descripción General

#linux #comandos #tar #compresion #archivos

`tar` sirve para compactar varios ficheros y directorios en un solo archivo.

Mediante opciones podemos comprimir el fichero utilizando distintos métodos de compresión.

### Sintaxis

```bash
tar [opciones] destino.tar datos
```

## Ejemplos Básicos

#ejemplos #gzip #compresion

### Ejemplo de compactar y extraer en gzip

- **Compactar:** `tar -czf fichero.tar.gz /etc/ /var/`
- **Extraer:** `tar -xzf fichero.tar.gz`

## Opciones Más Importantes

#opciones #parametros #tar-flags

- `-c` compacta
- `-x` expande (extrae)
- `-f` escribe o lee desde un fichero
- `-z` comprime/descomprime un gzip
- `-j` comprime o descomprime un bzip2 (proceso para usar en máquinas de escasos recursos)
- `-P` utiliza rutas absolutas (por defecto relativas)
- `-p` preserva los permisos del fichero originales
- `-r` añade elementos a un fichero compactado (no comprimido: compactado=.tar comprimido = .tar.gz)
- `-t` muestra la información que contiene un fichero tar

## Copias con Rutas Absolutas

#rutas-absolutas #backup #restauracion

### Hacer copia que se restaurará en las rutas originales

```bash
tar -cPjf copiaJA.tar.gz /var/log    # <--comprimir
tar -xPjf copiaJA.tar.gz /var/log    # <--descomprimir
```

## Comprimir Archivos Específicos

#archivos-especificos #wildcards #multiples-directorios

### Comprimir todas las fotos .gif, todo lo de personales/ y lo de /home/alumno/peliculas

```bash
tar -czf fotos.tar.gz *.gif personales/* /home/alumno/peliculas/
```

## Copias de Seguridad

#backup #copias-seguridad #estrategias

### Tipos de Copias de Seguridad

Hay 3 copias de seguridad:

1. **Total:** se copean todos los datos
2. **Diferenciales:** se copean solo los archivos que se han modificado desde una fecha indicada. Se utiliza la función `-N` seguido de la fecha
3. **Incremental:** se copia solo lo que se ha modificado desde la última copia. Se utiliza la función `-g` seguido de la ruta del fichero de registro

## Copia Diferencial

#diferencial #fecha #redirecciones

### Cómo hacer la copia de seguridad de un directorio de manera diferencial con fecha y utilizando redirecciones de comandos:

```bash
tar -czf $(date +%F)-D.tar.gz peliculas/ -N 2024-06-01
```

**Nota:** Aunque de esta manera si se crea otra copia usando la misma fecha de referencia en un día 2 se estaría creando con la información de la anterior copia, es decir, se estaría duplicando información.

## Copia Incremental

#incremental #log #duplicacion

### Ejemplo de hacer una copia de manera incremental para que no pase esto y no se duplique info:

```bash
tar -czf copia1.tar.gz peliculas/ -g copias.log
```

Al ser la primera vez que hacemos la copia de peliculas se realizará una copia total, sin embargo si realizamos una copia inmediatamente después de hacer esa se checará el `copias.log` y la copia que se realizará no tendrá nada.

## Estrategia de Copias de Seguridad

#estrategia #abuelo-padre-hijo #planificacion

### Estrategia empleada: Abuelo --> Padre --> Hijo

- Una copia total al mes
- Una copia diferencial cuando se inicia la semana
- Una copia incremental cada día de la semana