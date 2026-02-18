# Alias y Sustitución de Comandos

## Alias

#alias #linux #comandos #bash

Los alias son una forma de nombrar algún comando que queramos y ahorrar un poco de tiempo.

### Sintaxis

```bash
alias nombre_del_alias='comando'
```

### Ejemplo

```bash
alias ll='ls -la'
```

### Gestión de Alias

- **Ver todos los alias del sistema**: Para saber los alias que tiene el sistema ponemos `alias` y damos enter
- **Hacer alias permanente**: Para tener el alias permanentemente hay que ponerlo en `~/.bashrc`
- **Borrar alias**: Para borrar uno es `unalias nombre_alias`

## Sustitución de Comandos

#sustitucion #comandos #bash #linux

La sustitución de comandos permite ejecutar un comando y usar su salida como entrada para otro comando.

### Métodos de Sustitución

Se puede hacer usando:

- **Comillas invertidas** ` `` `
- **Sintaxis con paréntesis** `$(comando)`

### Características

- Siempre que se respete la sintaxis de los comandos se pueden anidar sin limitación
- Al utilizar `$()` se pueden escribir los comandos de forma mucho más clara que con comillas invertidas

### Ejemplos Básicos

```bash
echo estoy trabajando en $(pwd)
echo hoy es $(date)
```

### Ejemplo Práctico

Un ejemplo más útil sería al crear archivos seguidos. Imaginemos que en un mismo segundo se crean unos 5 y los queremos nombrar automáticamente por la fecha podríamos pasarle como argumento:

```bash
> $(date +%s-%N)
```

Este comando nombra por fecha con nanosegundos.

---

#fecha #automatizacion #creacion-archivos #timestamp