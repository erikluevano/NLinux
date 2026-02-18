# Comandos Linux - file, ln, du, df

## Comando file

#file #tipo-archivo #mime

El comando `file` se utiliza para determinar el tipo de un archivo basándose en su contenido, no en la extensión.

### Opciones principales:

- `-b` - muestra solo la descripción del archivo
- `-i` - muestra el tipo MIME del archivo
- `-f (lista)` - lee los nombres de los archivos desde un fichero

---

## Comando ln

#ln #enlaces #hardlink #softlink #symlink

Crea un enlace a un elemento del sistema de ficheros. Sin opciones crea un enlace duro y con `-s` un enlace simbólico.

### Diferencias entre enlaces:

- **Enlace duro**: Es un puntero a la información del disco
- **Enlace simbólico (blando)**: Se sustituye por la ruta del fichero original

### Consideraciones importantes:

- A los directorios siempre se crearán enlaces simbólicos
- Hay que tener cuidado con las rutas relativas en los enlaces simbólicos, ya que si lo movemos ya no funcionará
- El comando `stat` nos puede mostrar más información sobre el elemento

### Ejemplo práctico - Enlaces duros:

```bash
# Supongamos que tenemos el directorio peliculas con pelicula.mov y birria.mp4
ln pelicula.mov birriesita.mov
```

```
-rw-rw-r-- 1 kali kali    5 Jul  3 16:44 birria.mp4
-rw-rw-r-- 2 kali kali   13 Jul  3 16:44 birriesita.mov
-rw-rw-r-- 2 kali kali   13 Jul  3 16:44 pelicula.mov
```

El número después de los permisos indica el número de enlaces duros del sistema para ese archivo:

- `birria.mp4`: 1 enlace
- `birriesita.mov` y `pelicula.mov`: 2 enlaces

### Características de los enlaces duros:

- Son solo apuntadores, la información no se duplica
- Si borramos el primer fichero, no pasa nada porque hay más apuntando a esa información
- Podemos cambiar de archivo "original" mientras se tenga por lo menos 1 enlace duro
- La información no desaparecerá hasta que no quede ningún enlace duro

### Comando stat para más información:

```bash
stat birriesita.mov
```

```
  File: birriesita.mov
  Size: 13              Blocks: 8          IO Block: 4096   regular file
Device: 8,1     Inode: 3035074     Links: 2
Access: (0664/-rw-rw-r--)  Uid: ( 1000/    kali)   Gid: ( 1000/    kali)
Access: 2025-07-03 16:44:12.035659005 -0400
Modify: 2025-07-03 16:44:12.035659005 -0400
Change: 2025-07-03 16:45:59.433218593 -0400
 Birth: 2025-07-03 16:44:12.035659005 -0400
```

**Comando útil**: `ls -i` nos da el inodo de los archivos

### Enlaces débiles (simbólicos):

Un enlace débil es un tipo de apuntador que si es borrado el destino, se perderá el apuntador.

```bash
echo "director" > carta-al-director.txt
ln -s carta-al-director.txt director
```

**Problema**: Si movemos `director` a un directorio atrás, ya no retornará la palabra "director".

**Solución**: Para hacer un enlace débil que siempre funcione, crearlo con la ruta absoluta:

```bash
ln -s /home/eri/documentos/carta-al-director.txt cartaenlacedebil.txt
```

---

## Comando du

#du #uso-disco #espacio-disco

Indica el uso de disco que está ocupando un elemento o elementos en el sistema. Si le pasamos un directorio, nos mostrará de manera recursiva el tamaño de los archivos en su interior.

### Opciones principales:

- `-h` - muestra el tamaño en formato humano
- `-s` - muestra el total de todo el contenido de un directorio sin desglose

### Ejemplo útil - Ver los más pesados del sistema:

```bash
du -sh /* 2> /dev/null | sort -h | tail
```

---

## Comando df

#df #particiones #espacio-libre #filesystem

Nos da información de las particiones del sistema: espacio total, usado y libre.

### Opciones principales:

- `-h` - nos dará el tamaño en formato legible
- `-T` - nos dará el tipo de sistema de archivos

### Alternativa recomendada:

```bash
sudo apt install dfc
```

`dfc` es básicamente lo mismo que `df` pero más entendible y bonito.

---

## Tags relacionados

#linux #comandos #filesystem #enlaces #archivos #disco #particiones