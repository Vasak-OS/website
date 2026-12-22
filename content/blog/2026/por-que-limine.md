---
Title: "Por qué elegimos Limine"
tags: [limine, arranque, btrfs, snapshots, vasakos, opinion]
date: "2026-11-14"
# TODO: reemplazar por una imagen propia del artículo (por ahora se reutiliza una existente)
img: "https://i.postimg.cc/4yNLXL7Y/image.png"
description: "Por qué VasakOS arranca con Limine y no con GRUB o systemd-boot: instantáneas de btrfs desde el menú, BIOS y UEFI, y una configuración legible."
---

El gestor de arranque es la primera pieza que corre cuando enciendes el equipo, y casi nadie piensa en él hasta que algo sale mal. Justamente por eso lo elegimos con cuidado. VasakOS arranca con [Limine](https://limine-bootloader.org), y este artículo explica por qué, qué ganamos y qué nos cuesta.

## La razón decisiva: instantáneas de btrfs en el menú

Queríamos que, si una actualización rompe algo, no tuvieras que reinstalar ni buscar un pendrive de rescate. La idea es simple: antes de cambios importantes, el sistema guarda una instantánea (snapshot) de btrfs, es decir, una foto del estado del sistema en ese momento. Si después algo falla, eliges en el menú de arranque un estado anterior y arrancas ahí, con el sistema tal como estaba.

Limine puede arrancar esas instantáneas directamente. Eso fue lo que inclinó la balanza, porque es la base de la recuperación que llega con la [Beta 2](/changelogs/20261221/). Un gestor de arranque que no sepa leer esas instantáneas obliga a armar parches alrededor; con Limine, la recuperación forma parte natural del arranque.

## Otras razones

- **Está mantenido activamente.** Es un proyecto moderno y vivo, con correcciones y mejoras frecuentes. Para una pieza que toca el arranque, eso importa.
- **Funciona en BIOS y en UEFI.** Algunos equipos viejos solo arrancan en modo BIOS (legacy) y los nuevos usan UEFI. Con Limine, la misma ISO sirve para ambos, y no dejamos atrás a quien reutiliza una computadora antigua.
- **Su configuración es simple y legible.** Un archivo de texto con entradas claras, que se entiende al leerlo. En GRUB, la configuración final sale de una cadena de scripts que genera otro archivo; es enredada y frágil, y un cambio pequeño puede romper el arranque sin avisar.

## ¿Y las alternativas?

**GRUB** es el estándar de siempre, está en todas partes y tiene años de documentación. Pero su configuración es la que describimos arriba, y armar un menú con instantáneas es posible, aunque más trabajoso.

**systemd-boot** es sencillo y rápido, pero funciona solo con UEFI, así que dejaría fuera a los equipos con BIOS. Además, no arma las entradas de instantáneas con la misma facilidad.

## El precio de la elección

Sería deshonesto decir que Limine no tiene contras. Es más joven y menos ubicuo que GRUB: hay menos tutoriales, menos foros con la respuesta exacta a tu problema y menos gente que ya lo conoce. Si algo falla de una manera rara, es más probable que tengas que consultarnos a nosotros que encontrar la solución en una búsqueda rápida.

Aun así, para lo que VasakOS necesita del arranque, las ventajas pesan más. Y si en algún momento otra opción resuelve mejor lo mismo, lo volveremos a evaluar.

## ¿Dónde reporto errores?

En [el grupo de Telegram](https://t.me/VasakOS) o directamente en los repositorios de [GitHub](https://github.com/Vasak-OS). Si el arranque se comporta raro en tu equipo, cuéntanos el modelo y si usa BIOS o UEFI: es el dato que más ayuda.
