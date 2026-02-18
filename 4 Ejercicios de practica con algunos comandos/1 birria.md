# Comandos Linux - Práctica

## Ver archivos de log modificados recientemente

```bash
sudo find /* -iname "*.log" -a -mmin -11 | tail -n5
```

**Descripción:** Busca todos los archivos .log modificados en los últimos 11 minutos y muestra los últimos 5.

**Tags:** #find #sudo #tail #logs #mmin

---

## Listar directorios más pesados del sistema

```bash
sudo du -h /* | tail -n5 | head -n3
```

**Descripción:** Muestra los 3 directorios más pesados de todo el sistema de archivos.

**Tags:** #du #sudo #tail #head #size

---

## Guardar directorios de usuarios del grupo Kali

```bash
ls -l /home | cut -d" " -f3-4 | grep " kali" | cut -d" " -f1 > nuevos_directorios.txt
```

**Descripción:** Extrae los nombres de directorios personales de usuarios del grupo "kali" y los guarda en un archivo.

**Tags:** #ls #cut #grep #redirection #home

---

## Mostrar archivos .h con "sys" en el nombre

```bash
sudo find /* -iname "*.h" -a -iname "*sys*" | tail -n30 | rev | cut -d"/" -f1 | rev
```

**Descripción:** Busca archivos .h que contengan "sys" en el nombre, toma los últimos 30 y extrae solo el nombre del archivo.

**Tags:** #find #sudo #tail #rev #cut #iname

---

## Ver directorios con permisos de escritura

```bash
sudo find /* -perm /222 -a -type d
```

**Descripción:** Busca directorios que tengan al menos un permiso de escritura para cualquiera de los 3 grupos (propietario, grupo, otros).

**Tags:** #find #sudo #perm #type #permissions

---

## Buscar archivos con contenido específico

```bash
find . -type f -size +1k -exec grep "\.$" {} ';'
```

**Descripción:** Busca archivos mayores a 1KB y ejecuta grep para encontrar líneas que terminen con punto.

**Tags:** #find #type #size #exec #grep

---

## Encontrar la imagen más pesada

```bash
find ficheros \( -iname "*.jp*" -o -iname "*.png" -o -iname "*.gif" \) -exec du -h {} ';' | sort -hr | head -n1
```

**Descripción:** Busca archivos de imagen (jpg, png, gif) en la carpeta "ficheros", calcula su tamaño y muestra el más pesado.

**Tags:** #find #iname #exec #du #sort #head #images

---

## Crear enlace simbólico (débil)

```bash
ln -s /home/kali/Documents/cursitoLinux/seccion13/ficheros/fotos/logo-ubuntu.gif ../../documentos/enlace
```

**Descripción:** Crea un enlace simbólico. Es importante usar rutas absolutas en la referencia para que funcione correctamente.

**Tags:** #ln #symlink #absolute-path #links