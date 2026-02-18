# Introducción a las expresiones regulares

## Caracteres especiales

### Caracteres de posición

- `^` (acento circunflejo): inicio de línea
- `$`: fin de línea
- `.`: cualquier carácter si se quiere quitar el significado especial se escapa con `\`

## Corchetes

Para indicar que en una posición determinada pueden aparecer un conjunto determinado de caracteres. Por ejemplo `[aeiou]` significa donde se encuentre puede haber cualquier vocal minúscula.

**Ejemplo:** `c[aei]s[ao]` => 'casa' cumpliría con la expresión regular 'cese' no

## Clases

Representan un conjunto predefinido de caracteres:

- `[:alnum:]` letras y dígitos
- `[:alpha:]` letras
- `[:blank:]` espacios en blanco
- `[:cntrl:]` caracteres de control
- `[:space:]` los espacios en blanco verticales y horizontales
- `[:graph:]` caracteres imprimibles, sin incluir el espacionen blanco
- `[:print:]` caracteres imprimibles incluyendo el espacio en blanco
- `[:digit:]` digitos
- `[:lower:]` letras minusculas
- `[:upper:]` letras mayusculas
- `[:punct:]` singos de puntuacion
- `[:xdigit:]` dígitos exadecimale

### Ejemplos de uso

Usuarios que inician con a:

```bash
grep ^a /etc/passwd
```

#grep

Palabras que acaban con o:

```bash
grep o$ /usr/share/dict/spanish
```

#grep

Expresión regular:

```bash
grep ^c[ari]s..[fgj]$ /usr/share/dict/spanish
```

#grep

## Exclusión

`[^]` se usa para indicar que en una posición puede encontrarse cualquier carácter EXCEPTO los que se encuentran entre corchetes.

**Ejemplo:** `c[^aei]s[^ao]` => cose y cusi cumplen y casa cese coso no

## Rangos

`[-]` se usa para indicar todos los valores intermedios entre un inicio y un final. Tienen que ser datos con una ordenación conocida, por ejemplo números o letras:

**Ejemplo:** `c[a-d]s[0-5]` seria igual a `c[abcd]s[012345]`

Las expresiones se pueden mezclar por ejemplo: `[3-8[:upper:]mty]` en esa posición valen números del 3 al 8 cualquier mayuscula o las minúsculas m, t, y

### Ejemplos de exclusión y rangos

```bash
grep 'c[^aei]s[^ao]' /usr/share/dict/spanish
```

#grep

```bash
grep '^m[a-g][^f-h].$'
```

#grep

## Repeticiones

Las regex se dividen en 2 nos centramos en las extendidas:

- `X*` lo que tiene a la izquierda se puede repetir 0 o muchas veces de la expresión regular que procede a X
- `X?` el signo de interrogación es que concuerde con 0 o una aparición de la expresión regular que le procede a X
- `X+` El signo mas concuerda con una o mas repeticiones de la expresión regular que le procede a X
- `X{n}` concuerda con n repeticiones exactas de X
- `X{n,}` concuerda con n o mas repeticiones de X
- `X{,n}` Concuerda con cero o a lo sumo repeticiones de X
- `X{n,m}` Concuerda con al menos n repeticiones de X, o como mucho m repeticiones

### Ejemplos expresiones regulares extendidos

Con grep es `-E` Con sed es `-r`

Palabras de 8 caracteres que todas deben estar entre la h y la q:

```bash
grep -E '^[h-q]{8}$' /usr/share/dict/spanish
```

#grep

Lo mismo pero no hay mínimo solo maximo:

```bash
grep -E '^[h-q]{,8}$' /usr/share/dict/spanish
```

#grep

Lo mismo pero no hay máximo solo minimo:

```bash
grep -E '^[h-q]{8,}$' /usr/share/dict/spanish
```

#grep

La segido de 0 o cuantos quiera caracteres alfanuméricos:

```bash
grep -E 'la[[alpha]]*' manos.txt
```

#grep

## Alternativa

Se puede usar el operador lógico OR (`|`) para dar por buena cualquiera de las dos expresiones regulares conectadas.

Que comienze con a tenga uno carácter seguido de 0 o muchos y acabe con t O comienze con e seguido de un carácter seguido de 0 o muchos caracteres y que acabe con x:

```bash
grep -E '^a.*t$|^e.*x$' /usr/share/dict/spanish
```

#grep

Que en la palabra existan dos c seguidas de vocales:

```bash
grep -E '(c[aeiou]){2}'
```

#grep

## Abreviaturas

- `\w` => cualquier carácter alfanumerico y el guion bajo
- `\W` => lo contrario que `\w`, solo signos de puntuación, espacios, etc

## Limites de palabra

No representan caracteres, sino limites estarían entre dos caracteres, normalmente entre un alfanumerico y uno de puntuación o separadores:

- `\<` inicio de palabra
- `\>` fin de palabra
- `\b` limite de palabra (inicio o fin)
- `\B` lo contrario a `\b` es decir entre medio wtf

### Ejemplos de límites de palabra

Debe de haber un inicio de palabra es decir que inicie con la luego nada o cualquier carácter:

```bash
grep -E '\<la[[alpha]]*' manos.txt
```

#grep

Les remplaza por | los limites de las palabras en un texto:

```bash
sed -r 's/\b/|/g' manos.txt
```

#sed

## Referencias

Podemos usar `\n` siendo n un numero entre 1 y 9 para hacer referencia a una agrupación dentro de la propia expresión regular.

**Ejemplo:** `([aei])s\1` => significa que el primer carácter puede ser a, e o i, luego una s y el `\1` haría referencia a que tiene que haber lo mismo que haya en el primer carácter.

**Ejemplo:** `([[:digit:]])([[:digit:]])0\2\1` expresa que tiene que haber dos números seguidos de un 0 y después el mismo numero que este en la segunda posición, seguido del mismo numero que este en la primera es decir, capicula como: 12031, 91019

(importante los paréntesis para hacer agrupación sino no se puede referenciar)

### Ejemplos de referencias

Cualquier carácter de letras luego una l después el mismo carácter que encontró anteriormente:

```bash
grep -E '([[:alpha:]])l\1' /usr/share/dict/spanish
```

#grep

Una vocal luego un carácter seguido de una l después la misma vocal encontrada antes seguido del mismo carácter encontrado antes:

```bash
grep -E '(aeiou)([[:alpha:]])l\1\2' /usr/share/dict/spanish
```

#grep

---

**Tags:** #regex #expresiones-regulares #grep #sed #linux #comandos