# Notas de Comandos Linux

#vim #tr #sed #linux #terminal #comandos

## Vim

Debemos presionar la tecla de escape cada que queramos hacer una acción.

Si presionamos 2 veces la letra `d` cortaremos la línea actual.

Con la letra `d` la pegaremos.

Si requerimos escribir presionamos la letra `i` para entrar en modo inserción y al terminar tecleamos escape.

Para salir aseguramos de modo normal con la tecla escape y damos `wq` para guardar y `q!` para salir sin guardar.

## Comando tr

Es como un remplazador de caracteres por ejemplo usas:

```bash
tr a e
```

Lo que hará es remplazar las `a` por `e` de la entrada que tu le des o si lo pones sin más te dejará escribir cosas por ejemplo:

```
casa | das a enter:
cese
```

```bash
echo casa > fichero.txt
```

O si le das de entrada un archivo:

```bash
tr ac en < fichero.txt
```

(sustituirá `a` por `e` y `c` por `n`)

### Rangos

Existen rangos `caracter_inicio-caracter_final`:

- `a-z` incluye todas las minúsculas

### Repeticiones

`[caracter*numero]`

- `[a*3]`

### Clases en tr

Representan un conjunto predefinido de caracteres por ejemplo:

- `[:alnum:]` letras y dígitos
- `[:alpha:]` letras
- `[:blank:]` espacios en blanco
- `[:cntrl:]` caracteres de control
- `[:space:]` los espacios en blanco verticales y horizontales
- `[:graph:]` caracteres imprimibles, sin incluir el espacio en blanco
- `[:print:]` caracteres imprimibles incluyendo el espacio en blanco
- `[:digit:]` dígitos
- `[:lower:]` letras minúsculas
- `[:upper:]` letras mayúsculas
- `[:punct:]` signos de puntuación
- `[:xdigit:]` dígitos hexadecimales

Por ejemplo podríamos sustituir todos los dígitos de un archivo por "X" de esta manera:

```bash
echo "Esto es una frase. Con algunas palabras! Sino quieres 15, no. 24" > fichero.txt
tr [:digit:] X < fichero.txt
```

O también para hacer a las minúsculas mayúsculas podría ser:

```bash
tr [:lower:] [:upper:] < fichero.txt
```

### Opciones

- `-d` eliminar el conjunto de caracteres que le especificamos
- `-s` eliminar los caracteres que están repetidos
- `-c` decirle que ese verán afectados todos los caracteres menos los que especificamos

Por ejemplo cuando queremos usar cut con delimitador " " pero hay columnas que se dividen con no solo 1 y se nos jode todo podemos ayudarnos con `tr -s " "` para que elimine esas repeticiones y así pasarlo a cut ahora sin problema.

## sed

### Sintaxis

```bash
sed [-n] [-e 'script'] [-f archivo] archivo1 archivo2
```

- `-n` indica que se suprima la salida estándar
- `-e` indica que se ejecute el script a continuación si se emplea la opción `-f` se puede omitir `-e`
- `-f` indica que las órdenes se tomarán de un archivo
- `-r` se utilizan expresiones regulares EXTENDIDAS
- `-i` para guardar lo que se solicita

### Sintaxis del script

```
[inicio_ubicacion[,fin_ubicacion]] instrucción [argumentos]
```

```bash
sed '2,5p' texto.txt
```

### Ubicación

Si no se especifica todas las líneas serán afectadas.

Se puede especificar de 2 formas:

1. **Mediante números**: especificamos los números de línea de principio y fin
    
    - `$` significa la última línea
2. **Mediante patrones de texto o expresiones regulares**: aquellas líneas que cumplan
    

Utilizando cualquiera de estos 2 métodos se pueden aplicar rangos indicando el inicio y fin por comas:

- `1,5` --> de la línea 1 a la 5
- `/pepe/,$` --> desde la línea que contiene la palabra pepe hasta la última

### Instrucciones

- `i\` insertar la línea antes de la línea actual
- `a\` insertar línea después de la línea actual
- `c\` sustituye la línea actual por la especificada a continuación
- `d` borrar la línea actual
- `p` imprimir la línea actual en la salida estándar
- `s` sustituir cadena en línea actual
- `!` aplicar instrucción a las líneas no seleccionadas por la condición
- `q` abandona el proceso cuando alcanza la línea especificada
- `g` para aplicar lo indicado en toda la línea y no solo en la primer ocurrencia

### Ejemplos con sed

Comando que suplanta las líneas que tengan una `h` por VACIO y que cuando encuentre Frisaba en alguna de sus líneas quite la lectura:

```bash
sed -e '/h/c\VACIO' -e '/Frisaba/q' quijote.txt
```

Suplanta todos los espacios por un `_` en toda la línea de todas las líneas:

```bash
sed -e 's/[[:space:]]/_/g' quijote.txt
```

Elimina de los empleados aquellos con correo .NET por despido y actualiza la extensión de los correos de los empleados con .co y .uk:

```bash
sed -e '/\.net;/d' -e 's/\.co\.uk/\.com/' empleados.csv
```

## Ejercicios trabajando en el archivo datos.csv

### Muestra el archivo sin letras mayúsculas

```bash
tr -d [:upper:] < datos.csv
```

### Borra las primeras 5 líneas

```bash
sed 1,5d datos.csv
```

### Muestra las líneas de la 5 a la 10

```bash
sed -n 5,10p datos.csv
```

### Eliminar el primer carácter de las líneas

```bash
sed -e 's/[[:alnum:]]//' datos.csv
```

### Insertar DATOS antes de la primer línea y FIN DATOS después de la última

```bash
sed -e '1i\DATOS' -e '$ a\FIN DATOS' datos.csv
```

### Sustituir ; por un tab

```bash
sed -e 's/;/\t/' datos.csv
```