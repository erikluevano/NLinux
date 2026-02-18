# Gestión de Usuarios y Permisos en Linux

## Archivo /etc/passwd
#/etc/passwd
El archivo `/etc/passwd` es donde se guardan los usuarios del sistema. Tiene varios campos delimitados por ":" y esta es una descripción:

```
usuario:x:UID:GID:datos_personales:directorio_home:shell
```

## Añadir Usuario

#useradd

Para añadir un usuario sería:

```bash
useradd [opciones] nombre_usuario
```

Crea un usuario con las opciones por defecto o con las definidas por las opciones:

- `-d` directorio home
- `-m` crea el directorio home
- `-g` grupo principal
- `-G` grupo/s secundario/s
- `-s` intérprete de comandos
- `-k` directorio de plantilla

**Nota importante:** Si en la parte de intérprete de comandos se tiene un `/bin/false`, es que ese usuario no tiene ningún intérprete de comandos asignado, es decir que no es un usuario normal, es uno que usa un programa o servicio o el mismo sistema para funcionar al 100%.

## Archivo /etc/shadow

El archivo `/etc/shadow` es el fichero donde se guardan las contraseñas cifradas de los usuarios y la información relacionada a su validez. Guarda cuántos días son válidas las contraseñas y cuándo se pusieron.

## Comando passwd

#passwd

Cuando catamos el shadow y nos sale en el apartado para la contraseña un '!' significa que no tiene una contraseña asignada, así que para ponérsela si queremos es:

```bash
passwd 'nombre_de_usuario'
```

Para deshabilitar a un usuario podemos poner:

```bash
passwd -l 'nombre_usuario'
```

Esto lo que hace es básicamente añadirle un ! al principio del hash de su contraseña, así el sistema interpretará que no tiene y no dejará acceder.

Para volver a habilitar al usuario podemos poner:

```bash
passwd -u 'nombre_usuario'
```

## Comando chage

#chage

```bash
chage [usuario]
```

Opciones:

- `-d` cambia el último día de cambio de contraseña
- `-E` establece la fecha de caducidad
- `-I` deshabilita la cuenta después de x días de caducidad
- `-l` muestra la información de la cuenta
- `-m` mínimo número de días antes de cambiar la contraseña
- `-M` número máximo de días antes de cambiar la contraseña
- `-w` días de aviso de expiración

## Archivo /etc/group

El archivo `/etc/group` es el fichero donde se guardan los grupos y quién pertenece a ellos de forma secundaria:

```
wireshark:x:133:kali
```

Primera línea: nombre, segundo campo: contraseña gshadow, 3: GID, lista de nombres de usuario que pertenecen al grupo de forma secundaria.

## Directorio /etc/skel/

El directorio `/etc/skel/` es el directorio por defecto el cual cuyo contenido se copia al directorio personal de los usuarios si es que no se especifica nada con "k" al crearlo.

## Comando getent

#getent

Comando para obtener información de los usuarios, grupos, contraseñas, etc. Ejemplos:

```bash
getent passwd alumno
getent group clase1
```

## Gestión de Grupos

### Borrar Grupo

#groupdel

```bash
groupdel
```

Para borrar un grupo.

### Modificar Grupo

#groupmod

```bash
groupmod
```

Modifica un grupo.

## Gestión de Usuarios

### Modificar Usuario

#usermod

```bash
usermod
```

Modifica un usuario. Si se modifica un usuario y se quiere añadir un grupo secundario nuevo se debe poner `-aG`, de lo contrario los subgrupos a los que pertenece se perderán y solo se mantendrá el nuevo que pongamos.

### Borrar Usuario

#userdel

```bash
userdel
```

Borra un usuario. Con `-r` borra su `/home/` y su email.

**Nota:** Podemos borrar un grupo mientras no haya un usuario que pertenezca a él de manera principal.

## Cambio de Propietario y Grupo

### Cambiar Grupo

#chgrp

```bash
chgrp
```

Cambia de grupo de un elemento (fichero directorio).

### Cambiar Usuario y Grupo

#chown

```bash
chown
```

Cambia el usuario el grupo de uno o más elementos. Con `-R` hace que sea recursivo.

Puede usarse independientemente de este modo:

```bash
chown usuario elemento    # solo cambiar el usuario
chown :grupo elemento     # cambiar el grupo solo
```

### Cambiar Grupo Principal

#newgrp

```bash
newgrp
```

Con `newgrp` podemos cambiar el grupo principal de nuestro usuario de los que pertenezcamos en secundario.

## Sudo

#sudo

El sudo permite que los usuarios que no son root ejecutar comandos con permisos de administrador.

### Comando visudo

#visudo

```bash
visudo
```

El comando que lanza el editor por defecto del sistema y al guardar comprueba la sintaxis.

### Reglas de acceso en sudoers

**Sintaxis:** `usuario_destino host=(usuario:grupo) comando/s`

Podemos usar alias para agrupar usuarios, grupos, comandos, etc. Si queremos hacer referencia a todos usamos `ALL`.

### Convertir usuario en sudoer

Para convertir a un usuario en sudoer debemos editar el visudo como root y añadir la línea de:

```
nombre_usuario ALL=(ALL:ALL) ALL
```

O de manera temporal como root le añadimos el grupo sudo al usuario:

```bash
usermod -aG sudo nombre_usuario
```

Y en usuario:

```bash
newgrp sudo
```

### Ejemplo de alias en visudo

En la edición del archivo visudo haremos un ejemplo de cómo añadir un alias de usuarios:

```
# User alias specification
User_Alias DELEGADOS=usuario1,usuario2
.
.
.
# Allow members of group sudo to execute any command
DELEGADOS ALL=(ALL:ALL) ALL
```

## Comandos de Identificación

### Cambiar Usuario

#su

```bash
su
```

Este comando se utiliza para cambiar de usuario.

### Ver Usuarios Conectados

#who

```bash
who
```

Indica quién está identificado en el sistema.

### Ver Usuarios y Actividad

#w

```bash
w
```

Muestra quién hay y qué está ejecutando.

## Permisos Especiales

### SetUID

**SetUID** - El programa que lo tenga activado se ejecutará con los permisos del usuario propietario del fichero y no con los permisos de quien invoca al programa. Es representado con la letra "s" como permiso de ejecución.

### SetGID

**SetGID** - Igual que setUID pero con los permisos del grupo. En caso de ser directorio, los elementos creados pertenecerán al grupo del directorio y no al grupo del usuario que crea el elemento.

**Nota:** Si vemos la letra "s" en el grupo de los usuarios entonces es SetUID y si está en el lugar de los grupos entonces es SetGID. Si está en mayúscula significa que no tiene permisos de ejecución y si es minúscula sí.

### Sticky Bit

**Sticky bit** - El directorio que tenga activado este sus ficheros que contenga solo podrán ser borrados por sus propietarios. Se representa por "t" en el permiso de ejecución de "los otros".

## Otorgar Permisos Especiales

#chmod

Para otorgar estos permisos sería:

- **SetUID** - `chmod u+s`
- **SetGID** - `chmod g+s`
- **Sticky Bit** - `chmod o+t`

## Ejemplos Prácticos

### Ejemplo de Creación de Grupo de Trabajo

Como root creamos un directorio de ejercicios para el grupo clasesita, le cambiamos el grupo propietario y damos permisos de escritura SetGID, añadimos 2 alumnos a ese grupo creándolos y probamos:

```bash
cd /home
mkdir ejercicios
groupadd clasesita
chown :clasesita ejercicios
chmod g+w ejercicios
useradd -g clasesita pepe
useradd -g clasesita julia
su pepe
```

Es correcto, nos deja escribir en ese directorio pero ahora existe un problema y es que tanto julia como pepe se pueden borrar los trabajos entre sí, aquí es cómo solucionarlo:

Como root nos vamos al directorio `/home/` y aplicamos el sticky bit:

```bash
chmod o+t ejercicios/
```

Y así con sticky bit ningún alumno podrá borrar un archivo que no sea suyo.

### Permisos Especiales con Formato Numérico

Para añadir permisos especiales con el formato 000 es colocándolos en un cuarto dígito que sería el primero x000. Ejemplo todos los permisos especiales:

```bash
7000
```