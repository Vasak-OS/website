---
title: "Vasak Store no carga: error IncludePath de pacman"
description: "Soluciona el error IncludePath de pacman que deja Vasak Store vacía: desactiva el repositorio mal configurado y comprueba las actualizaciones."
weight: 36
img: "https://i.postimg.cc/hQSDpy0x/03-desactivar-repositorio.jpg"
---

Si **Vasak Store no carga absolutamente nada**, se ve vacía o no muestra aplicaciones, y al
usar pacman aparece el siguiente error, esta guía te muestra cómo recuperarla:

```text
error: config file IncludePath could not be read: No such file or directory
```

En este caso, un **repositorio mal configurado** apunta mediante `Include` a una lista de
réplicas que no existe. Pacman no puede leer esa configuración y la tienda deja de cargar.
En las capturas, el repositorio aparece como `repo-name` y muestra los valores de ejemplo
`ServerName` e `IncludePath`; en tu equipo el nombre y la ruta pueden ser diferentes.

![Terminal con el error de pacman que indica que no puede leer IncludePath porque el archivo no existe](https://i.postimg.cc/sGVjw6JD/01-error-pacman.jpg)

## 1. Abre la sección Repositorios

Abre **Vasak Store** y selecciona **Repositorios** en la barra superior.

![Vasak Store con la pestaña Repositorios marcada en la barra superior](https://i.postimg.cc/y3V1vQTR/02-abrir-repositorios.jpg)

## 2. Desactiva el repositorio mal configurado

Busca el repositorio que contiene la ruta `Include` incorrecta. En este ejemplo es
`repo-name`. Apaga su interruptor para desactivarlo y escribe tu contraseña cuando el
sistema te la pida para autorizar el cambio. Tiene que quedar como **Inactivo**.

Desactiva únicamente el repositorio relacionado con el error. **No se desinstala ningún
paquete ni aplicación**: el repositorio sólo deja de ofrecer sus paquetes y actualizaciones.

![Repositorio repo-name desactivado en Vasak Store, con sus datos ServerName e IncludePath](https://i.postimg.cc/hQSDpy0x/03-desactivar-repositorio.jpg)

## 3. Comprueba las actualizaciones de nuevo

Entra en **Actualizaciones** y pulsa **Comprobar de nuevo**. Espera a que termine la
comprobación: después de eso, la tienda ya debería volver a mostrar su contenido.

![Sección Actualizaciones de Vasak Store con el botón Comprobar de nuevo marcado](https://i.postimg.cc/fkZRzyQ5/04-comprobar-actualizaciones.png)
