# Notas Linux - Misceláneo de Varias Áreas

## Variables de Sistema

### Usuario Actual

```bash
cat "El usuario mio $USER"
```

## Visualización de Archivos

### less

Para ver contenido de archivos de texto más cómodamente

### head y tail

- **head**: `-n(numero líneas a ver)` - muestra las primeras líneas
- **tail**: `-n(numero líneas a ver)` - muestra las últimas líneas
- **tail -f**: tiempo real modificaciones, muy útil cuando debugueas o miras un archivo de error log

## Búsqueda y Filtrado

### grep

Opciones disponibles:

- `-r`: recursivo
- `-w`: palabra completa
- `-l`: listado
- `-i`: no importa mayúsculas/minúsculas
- `-A`: indicar las líneas **después** de la solicitada
- `-B`: indicar las líneas **antes** de la solicitada
- `--color`: colorea los resultados

**Uso con patrones:** También se puede añadir un `^` → `grep ^a` por ejemplo

### cut

- `-d`: delimitador
- `-f1`: campo 1 (se pueden poner más campos como `,7`)

**Ejemplo:**

```bash
cut -d ":" -f1 /etc/passwd
```

Para sacar el nombre de los usuarios

## Redirección de Salida

### Redirección Básica

- `>`: redirige salida de texto
- `>>`: sobreescribe si está el documento ya, es decir mantiene y añade al final

### Redirección de Errores

- `2>`: para errores - cualquier error que pudo generar la operación en texto se escribe
- `2>>`: para errores con append
- `&`: todo lo mete al archivo

## Tuberías (Pipes)

Representadas con el símbolo `|`

Básicamente es pasarle la salida de TEXTO de un comando e iniciar otro recibiendo esa salida en el mismo comando, es para combinar comandos.

**Ejemplo:**

```bash
echo "hola mundo" | wc
```

(donde `wc` opera con texto y es para contar renglones, palabras y caracteres)

## Ordenamiento y Manipulación de Datos

### sort

Ordena de forma alfanumérica

**Opciones:**

- `-r`: de manera inversa
- `-n`: de manera numérica
- `-k`: indica qué columna va a modificar
- `-t`: le podemos indicar el carácter separador (por defecto interpreta un tab como carácter separador)
- `-u`: elimina líneas duplicadas

### uniq

Elimina las líneas duplicadas

**Opciones:**

- `-u`: muestra solo las líneas que no están duplicadas
- `-c`: muestra la cantidad de repeticiones
- `-i`: ignora mayúsculas y minúsculas

## Comando Complejo de Ejemplo

Un comando interesante para ver los ficheros de una carpeta con muchas cosas:

```bash
ls -lR ficheros | grep "\." | cut -d"." -f2 | sort | uniq -c
```

**Desglose del comando:**

- `ls -lR ficheros`: muestra todo lo que hay de manera recursiva en una carpeta
- `| grep "\."`: se queda solo con las que tienen punto
- `| cut -d"." -f2`: de limitador usa el punto y corta con f2, agarra la columna a la derecha del punto
- `| sort`: ordena todo
- `| uniq -c`: muestra la cantidad de repeticiones manteniendo solo 1 aparición en texto

## Conteo y Análisis de Texto

### wc

Cuenta líneas, palabras y bytes respectivamente

**Opciones:**

- `-l`: muestra solo la cantidad de líneas
- `-w`: la cantidad de palabras
- `-c`: cantidad de bytes
- `-m`: cantidad de caracteres

### rev

rev	invierte el orden de los caracteres

*podría servir para listar los nombres de los directorios de esta forma:*

```
ls -lR ficheros | grep '/' | grep -v '^l' | rev | cut -d"/" -f1 | rev
```

*Comando que ordena por magnitudes lo tamaños de los ficheros:*

sudo du -sh /usr/* | cut -f1 | sort -h 

```
sort -h 
```
no olvidar que es formato human que significa que toma en cuenta las magnitudes