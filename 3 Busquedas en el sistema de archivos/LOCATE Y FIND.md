# Comandos de Búsqueda en Linux

## Comando locate

Se utiliza normalmente para buscar archivos cuando no sabemos donde están basándonos en el nombre consulta una base de datos no fichero a fichero esta base de datos se va actualizando periódicamente pero para actualizarla manual se usa el comando `updatedb`

### Sintaxis:
#locate
```bash
locate [opciones] [patron]
```

### Opciones:

- `-i` ignorar mayús o minús
- `-c` cuenta repeticiones
- `-n` limita número de resultados
- `-r` usar expresiones regulares

### Ejemplo:

```bash
locate -i "sources.list"
```

**Nota:** expresión regular `$` se usa para decir así termina

---

## Comando find
#find
Comando de búsqueda potente y útil busca de forma recursiva todos los elementos que cumplan ciertas condiciones por lo general muestra la ruta

### Sintaxis:

```bash
find [ruta] [opciones] [accion]
```

### Búsqueda por nombre

#### -name

Esta expresión permite especificar patrones para los nombres de los ficheros a buscar diferencia entre mayús y minús si queremos que no haga eso usamos `-iname`

También se pueden usar patrones

#### -type \<tipo>

Permite acotar el tipo de archivo a buscar:

- `d` para directorios
- `f` para ficheros
- `l` para enlaces simbólicos
- `b` para dispositivos de bloque
- `c` para dispositivos de carácter
- `p` para tuberías
- `s` para sockets

#### Ejemplo:

Para buscar los ficheros que contengan carta en su nombre en ficheros:

```bash
find ficheros -iname "*carta*" -type f
```

### Búsqueda por tamaño

#### -size [+/-]\<n>

Permite indicar el tamaño máximo y/o mínimo de los ficheros a buscar

Por defecto el tamaño se expresa en 512 bytes pero se puede expresar las magnitudes por un carácter:

- `c` se referirá a bytes
- `k` a kilobytes
- `M` a megabytes
- `G` a gigabytes

#### Ejemplos:

- `-size +50M` (debe pesar más de 50 megabytes)
- `-size -100G` (debe pesar menos de 100 gigabytes)

```bash
sudo find -size +10M -size -20M
```

### Búsqueda por permisos

#### -perm [-|/] \<modo>

Permite referirse a aquellos ficheros cuyos permisos sean los expresados exactamente `modo` (expresando número) incluya todos los de `modo` (signo `-`) o incluya alguno de los de `<modo>` (signo `/`)

- Si no pongo nada mira los 0 de los permisos
- `-` : con un menos miro todos los 1 de los permisos
- `/` : si pongo barra mira alguno de los 1

#### Ejemplos:

```bash
find . -perm -606 -type d
```

Este retornaría solo los directorios que tienen permisos de lectura y escritura para el usuario y para otros

```bash
find . -perm /606 -type d
```

Este retornaría los directorios que tienen permiso para el usuario de lectura y escritura o los que tienen esos permisos para otros

### Búsqueda por usuario y grupo

#### -user \<usuario>

Especifica el usuario propietario del fichero

#### -group \<usuario>

Especifica el grupo propietario del fichero

#### Ejemplos:

```bash
find . -user Kali
find . -group Kali
```

**Nota:** Para cambiar el propietario y grupo de algún fichero se puede aplicar este comando:

```bash
chown <usuario>:<grupo> fichero/directorio
```

### Filtrar por tiempo de modificación

#### -mmin[+/-]

Los datos del fichero fueron modificados por la última vez hace n minutos

#### -mtime[+/-]

Los datos del fichero fueron modificados por última vez hace nX24

#### Ejemplos:

Archivos modificados hace menos de 5 minutos:

```bash
find . -mmin -5
```

Archivos modificados hace más de 10 días:

```bash
find . -mtime +10
```

### Limitar niveles de búsqueda

#### -maxdepth\<niveles>

Desciende como mucho niveles de directorios debajo de los argumentos de la línea de órdenes

#### Ejemplo:

```bash
find . -maxdepth 3 -iname "*.txt"
```

### Modificadores de find

#### -not

Niega la condición que pongamos a continuación

#### -o

Es el OR lógico se puede cumplir cualquiera de las dos opciones que tiene a la izquierda y derecha

#### -a

Es la opción por defecto, se tienen que cumplir las dos opciones que une

#### Ejemplos:

Imágenes jpg o jpeg:

```bash
find ficheros -iname "*.jpg" -o -iname "*.jpeg"
```

Muéstrame las que no son imágenes jpg:

```bash
find ficheros -not -iname "*.jpg"
```

Muéstrame los ficheros que sean jpg y que se hayan modificado hace menos de 5 días:

```bash
find ficheros -iname "*.jpg" -a -mtime -5 -type f
```

### Acciones con find

#### -ls

Lista con detalles los elementos encontrados

#### -delete

Eliminar todo lo que encuentre

#### -exec\<comando>

Permite definir un comando a ejecutarse para cada resultado de la búsqueda. La cadena `{}` se sustituye por el nombre de los ficheros encontrados el carácter `;` permite indicar la finalización del comando

(`;` tiene que ir entre comillas o con contrabarras para evitar que sea interpretado por el shell)

#### -ok

Funciona igual, pero solicitará confirmación para cada elemento

#### Ejemplos:

Copia todos los ficheros de configuración que pesen menos de 1 megabyte de etc a los documentos de eri:

```bash
find /etc/ -iname "*.conf" -size -1M -exec cp '{}' /home/eri/documents ';'
```

Borra todos los ficheros de mi directorio personal que pesen más de 2G:

```bash
find ~ -size +2G -exec rm '{}' ';'
```

Con confirmación:

```bash
find /etc/ -iname "*.conf" -size -1M -ok cp '{}' /home/eri/documents ';'
```