# Shell Scripting

## ¿Qué es un shellscript?

Un archivo de texto que contiene varios comandos para Shell (intérprete) los ejecute seguidos.

Su principal objetivo es automatizar tareas repetitivas o conseguir objetivos que un solo comando no puede.

**Requisitos:**

- Debe contener instrucciones o estructuras que entienda el intérprete (bash)
- Debe utilizar correctamente la sintaxis de comandos, variables y estructuras de control
- Tiene que ser un fichero con permisos de ejecución

## Estructura de un primer script

```bash
#!/bin/bash
# Este script ejecuta la frase hola mundo en pantalla

echo Hola mundo
```

La primera línea indica la ruta del intérprete, que será el encargado de ejecutar las instrucciones del script. Se debe empezar la línea con los caracteres `#!`

Se suele usar la extensión `.sh` para los scripts

**Proceso de ejecución:**

1. Metemos eso en un `hola.sh`
2. Damos permisos: `chmod +x hola.sh` #chmod
3. Se ejecuta poniendo punto, barra y el nombre: `./hola.sh`

## Parámetros

Un script puede recibir información mediante parámetros, que serán cadenas de texto que pondremos después del nombre del script.

Estarán separados por espacios.

Dentro del script podremos acceder a ellos mediante variables predefinidas del sistema:

- `$n` - La información de un parámetro en concreto, siendo n un número del parámetro
- `$*` - Todos los parámetros. Se presentan en una sola cadena de caracteres
- `$@` - Todos los parámetros. Es una lista con un elemento por cada parámetro recibido
- `$#` - El número de parámetros con los que se ha invocado el script. Será una cifra

```bash
#!/bin/bash
echo El primer parámetro es $1
echo El número de parámetros ha sido $#
echo todos los parámetros fueron: $@
```

## Variables

Es un lugar donde se guarda información y poder acceder a ella después.

Para referirnos a ellas utilizaremos un identificador que está compuesto por caracteres alfanuméricos o guión bajo, más no pueden comenzar por un número.

Se distingue entre mayúsculas y minúsculas. `$VAR` no es igual a `$var`

### Lectura/escritura de variables

Sin signo de dólar solo asignamos valor:

```bash
variable="Hola"
```

**(IMPORTANTE todo junto sin espacios)**

Y para ver su contenido usamos el signo de dólar `$`:

1. `echo $variable` #echo
2. `echo ${variable}` #echo

**Ejemplos:**

```bash
#!/bin/bash
v1="Hola"
echo $v1 Mundo!
```

```bash
#!/bin/bash
v1="Hola"
v2="Mundo!"
echo $v1 ${v2}
```

### Más variables predefinidas

Además de las variables para consultar los parámetros, disponemos de algunas similares pero que contienen otro tipo de información:

- `$0` → El nombre del script
- `$$` → PID del proceso que se le ha asignado al script en ejecución
- `$?` → Resultado devuelto por el último proceso ejecutado
- `$SHELL` -> El interprete que se usa para correr ese comando

### Variables de entorno

Son variables que están definidas en el sistema y que podemos usar si las necesitamos.

Son usadas por el propio sistema para su funcionamiento, por ejemplo `$PATH`.

Podemos ver las disponibles con el comando `printenv` #printenv

## ARRAYS

Es una variable estructurada que permite almacenar secuencialmente un conjunto de datos del mismo tipo relacionados.

Para acceder a los elementos individuales de un array se necesita un índice.

### Definición

```bash
miarray=(dato1 dato2 dato3)
```

### Lectura

```bash
${miarray[indice]} → echo ${miarray[0]} ${miarray[1]} ${miarray[-1]}
```

_(se puede acceder con negativos comenzando por el último)_

### Otros métodos

- **Mostrar todos los elementos:** `${miarray[*]}` o `${miarray[@]}`
- **Mostrar la cantidad de elementos que contiene:** `${#miarray[@]}`
- **Mostrar todos los índices:** `${!miarray[@]}`
- **Eliminar posición:** `unset miarray[indice]` #unset

### Ejemplo completo

```bash
nano arrays.sh
```

#nano

```bash
#!/bin/bash
mia=(dato1 dato2 dato3)
echo ${mia[0]}
echo ${mia[1]}
echo ${mia[2]}
echo ${mia[-1]}
echo ${mia[@]}
echo la cantidad de elementos son ${#mia[@]}

echo los índices disponibles son ${!mia[@]}
unset mia[1]
echo DESPUÉS DE BORRAR..
echo nos quedan los elementos: ${mia[@]}
echo la cantidad de elementos es ${#mia[@]}
echo los índices disponibles son ${!mia[@]}
```

## Uso de comillas simples

```bash
#!/bin/bash
v1="hola"
echo "el contenido de v1 es $v1"
```

**Resultado:** el contenido de v1 es hola

```bash
#!/bin/bash
v1="hola"
echo 'el contenido de v1 es $v1'
```

**Resultado:** el contenido de v1 es $v1

Las comillas simples hacen que no se interprete nada, son solo caracteres.

Igualmente al pasarle argumentos al script, si el argumento va con espacios debemos meterlo entre comillas dobles/simples.

**Ejemplo:**

```bash
./birriesita "hola y adios"
```

## Orden READ

```bash
#!/bin/bash
read var1
echo el valor introducido fue $var1
```

#read

Al poner `read` pide una cadena en consola al usuario que ejecuta.

### READ con múltiples variables

```bash
#!/bin/bash
read var1 var2 var3
echo el valor introducido para var1 $var1
echo el valor introducido para var2 $var2
echo el valor introducido para var3 $var3
```

En este caso al separar por espacios en la consola que pide la cadena, por cada espacio se tomará como una variable aparte.

**Ejemplo:** si digitamos:

```
Hola Nuevo Mundo
```

La salida será:

```
el valor introducido para var1 Hola
el valor introducido para var2 Nuevo
el valor introducido para var3 Mundo
```

En cambio, si ponemos una cadena que no se divida exactamente en el número de variables, lo que pasará es que el sobrante con espacios incluidos se asignará a la última variable así:

**Entrada:** `mi quieres o no mi quieres` **Salida:**

```
el valor para v1 es mi
el valor para v2 es quieres
el valor para v3 es o no mi quieres
```

### READ con mensaje personalizado

Para poner un mensaje sencillo e indicar qué debe poner al usuario:

```bash
#!/bin/bash
read -p "Introduzca su nombre señor don chingón: " nombre apellido apellido2
echo usted mi chingón se llama $nombre $apellido $apellido2
```

---

**Tags:** #bash #shell #scripting #echo #chmod #nano #printenv #unset #read