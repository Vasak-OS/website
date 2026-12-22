---
Title: "Descargas"
seotitle: "Descargar VasakOS: ISO x86_64 y SHA256 | VasakOS"
description: "Descarga la ISO oficial de VasakOS para x86_64. Mirrors, checksum SHA256, requisitos mínimos y guía paso a paso para crear el USB booteable e instalar."
tags: [descargas, iso, vasakos iso, linux]
type: downloads
img: "/img/posts/download.svg"
date: "2022-03-19"
lastmod: "2026-12-10"
---

> **Es una versión Beta.** Se instala y se usa, con las funciones completas, pero todavía quedan errores por pulir y puede haber cambios entre compilaciones. Antes de reemplazar tu sistema principal, revisa el [estado del proyecto](/state/).

## Requisitos del sistema

VasakOS es una distribución **x86_64** (64 bits) basada en Arch Linux, con escritorio
Wayland. No hay versión de 32 bits ni para ARM.

| | Mínimo | Recomendado |
|---|---|---|
| Procesador | x86_64 de doble núcleo | Cuádruple núcleo o más |
| Memoria RAM | 4 GB | 8 GB o más |
| Disco | 20 GB libres | 40 GB en SSD |
| Gráficos | GPU con controlador KMS (Intel, AMD o NVIDIA) | GPU reciente con aceleración por hardware |
| Firmware | UEFI con Secure Boot desactivado | UEFI |

- El escritorio en reposo ocupa alrededor de **1 GB de RAM**. Con 4 GB el sistema anda, pero
  el navegador y varias aplicaciones a la vez van justas; con 8 GB se trabaja cómodo.
- Un **SSD** cambia por completo la experiencia: el arranque y la apertura de aplicaciones
  dependen mucho del disco. En un disco mecánico funciona, pero lento.
- La raíz necesita **20 GB** como mínimo; conviene dejar más para las actualizaciones y tus
  archivos.
- **Secure Boot** tiene que estar desactivado: VasakOS todavía no firma su kernel.

## Instalar paso a paso

1. **Descarga la ISO** desde cualquiera de los mirrors de arriba.
2. **Verifica el SHA256** con el comando de tu sistema. Si no coincide, la descarga se
   corrompió o el mirror está comprometido: no la uses.
3. **Crea el USB booteable.** Recomendamos [Ventoy](https://www.ventoy.net/) porque te deja
   copiar la ISO como un archivo más y conservar varias en el mismo pendrive. También
   sirven `dd`, [balenaEtcher](https://etcher.balena.io/) o Rufus.

   ```bash
   sudo dd if=vasakos-2026.10.04-x86_64.iso of=/dev/sdX bs=4M status=progress oflag=sync
   ```

   Reemplazá `/dev/sdX` por tu pendrive — `lsblk` te dice cuál es. **Escribir en el disco
   equivocado borra ese disco.**
4. **Arranca desde el USB.** En la mayoría de los equipos se entra al menú de arranque con
   F12, F11, F9 o Esc. Si tienes Secure Boot activado, desactívalo.
5. **Prueba en modo Live.** Antes de instalar, verifica que anden el wifi, el sonido, el
   brillo y la resolución de pantalla.
6. **Instala** desde el icono del instalador en el escritorio.

## Después de instalar

El repositorio de paquetes de VasakOS ya viene configurado en la ISO, así que las
actualizaciones llegan con:

```bash
sudo pacman -Syu
```

Si quieres usar las aplicaciones de VasakOS sobre una instalación de Arch Linux ya existente,
sigue la guía de [repositorio de paquetes](/docs/user/repository/).

## Si algo falla

Un reporte útil incluye el modelo del equipo, la placa de video, en qué paso falló y los
logs. La guía completa está en [reportar errores](/docs/user/reporte-errores/).