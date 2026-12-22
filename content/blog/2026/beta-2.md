---
Title: "VasakOS Beta 2"
tags: [release, beta, vasakos, limine, snapshots, productividad, novedades]
date: "2026-12-21"
# TODO: reemplazar por la imagen de portada de Beta 2 (por ahora se reutiliza la de Beta 1, que sí existe)
img: "https://i.postimg.cc/4yNLXL7Y/image.png"
description: "Beta 2 de VasakOS: instantáneas arrancables con Limine para volver atrás desde el menú de arranque, y una suite de productividad real con Calendario, Correo y Contactos."
---

Llega la Beta 2, y trae lo que más nos pedían para animarse a usar VasakOS todos los días sin miedo: **si una actualización te rompe algo, volvés atrás desde el menú de arranque**. Además, varias aplicaciones que en la Beta 1 estaban en «lo que viene» —Calendario, Correo, Contactos, Prism, Store, Shot y Monitor— ahora existen, se instalan y se usan.

> Sigue siendo Beta: se instala, se usa todos los días, y vas a encontrar cosas incompletas. Los reportes son bienvenidos y son, literalmente, de dónde salió buena parte de esta lista.

## Lo primero que vas a notar

**El instalador ya no usa GRUB.** Ahora instala **Limine con instantáneas (snapshots) arrancables de btrfs**. En el menú de arranque aparece la lista de estados anteriores del sistema: si una actualización salió mal, elegís uno y arrancás ahí, como si nada hubiera pasado. Si instalás sobre ext4 o xfs, el instalador te avisa antes de formatear que esas opciones se quedan sin recuperación.

El instalador además frena **antes de borrar el disco** si no hay ningún espejo disponible o si el medio en vivo se quedó sin espacio. Y tu teclado elegido llega a la sesión en vivo al instante.

**El escritorio se adapta a vos.** El panel elige su tipo, su densidad y qué muestra, se puede esconder y aparece al rozar el borde; el menú de inicio tiene cuatro variantes y una búsqueda difusa que ordena por relevancia; el centro de control sumó luz nocturna, modo avión, brillo por monitor, perfiles de energía y micrófono. Las ventanas pueden tener bordes y botones estilo macOS, y el tamaño del texto se cambia para todo el escritorio de una vez.

## Una suite de productividad de verdad

- **Calendario.** Vistas de día, semana, año y agenda con grilla horaria; creás y editás eventos, los arrastrás para moverlos, ves quién viene y contestás invitaciones, y te unís a la videollamada con un botón. También hay tareas y **objetivos recurrentes** que se acomodan solos en los huecos de tu agenda.
- **Correo.** Firmás y cifrás con S/MIME y OpenPGP, ves de un vistazo si un mensaje viene firmado o cifrado, recibís avisos cuando el remitente parece falsificado o un enlace miente, podés posponer mensajes y armar reglas para el correo entrante.
- **Contactos.** Crear, editar, fusionar repetidos (de forma reversible), importar y exportar vCard y CSV, y compartir tu tarjeta con un código QR.
- **Cuentas en línea.** Se suman Microsoft, iCloud, Yahoo, Fastmail, cualquier servidor CalDAV/CardDAV y cuentas LDAP / Active Directory. Cada permiso se consiente por separado y las contraseñas quedan en el llavero.

Calendario, Correo y Contactos leen del mismo almacén local cifrado, así que lo que cambiás en uno lo ves en los otros.

## Las que dejaron de ser «lo que viene»

- **Prism**, el lanzador, con prefijos configurables para buscar en cada fuente.
- **Store**, con un daemon que ya no da por exitosa una operación si falló un gancho del sistema.
- **Shot** lee códigos QR de cualquier región de tu pantalla y, si es un Wi-Fi, te ofrece conectarte.
- **Monitor** muestra qué proceso ocupa cada puerto y cuánto GPU y VRAM usa cada cosa.

## Configuración creció (de 0.40 a 0.74)

Secciones nuevas para el menú de inicio, la pantalla de bloqueo, el clima, el cortafuegos por aplicación y el asistente. Un editor visual de fastfetch completo, un solo lugar para elegir el cursor, la posibilidad de **agregar idiomas del sistema que todavía no estaban instalados**, y en Tiempo de pantalla exportación a CSV/JSON y metas por aplicación. Salud suma recordatorios de pausa, hidratación y postura.

## Archivos y Galería

El gestor de archivos aprendió mucho: montar discos desde la barra lateral, papelera navegable, vista rápida con Espacio, renombrado por lotes, rehacer, tiempo restante en las copias y un treemap del uso de disco. Pedir la contraseña para copiar a un destino con privilegios ahora ocurre **una sola vez**, y una carpeta de fondos pasó de ocupar unos 700 MiB de memoria a unos 200 MiB.

La Galería suma búsqueda, detección de fotos duplicadas, vista de mapa con la ubicación GPS, soporte de HEIF/AVIF y RAW, y un panel con los datos EXIF.

## Privacidad y seguridad

- **Cortafuegos por aplicación**: bloqueás la red de una app, ves en vivo a dónde se conecta y bloqueás por dominio. Un registro opcional guarda qué se bloqueó.
- **Permisos** más finos: calendario y contactos pasan a «ver y cambiar», y una aplicación puede volver a pedir su permiso.
- **Llavero** que se recupera si cambia el identificador de la máquina, se vuelve a cifrar cuando cambiás la contraseña y exige su diálogo para desbloquearse por D-Bus.
- Varias correcciones de seguridad en el gestor de archivos, en las cuentas en línea y en el agente de permisos.

## Lince, tu asistente (si querés)

Llega **Vasak Assistant**, pero **no viene en la ISO**: lo instalás a demanda. Se configura desde Configuración (servicio, modelo, consentimiento por dominio), puede leer tu correo, calendario, contactos y archivos si le das permiso, y crear eventos, contactos o tareas **siempre con tu confirmación**. Nunca borra. Su memoria es una base cifrada aparte, **viene apagada**, y la podés ver y borrar recuerdo por recuerdo.

## Tu teléfono, conectado

**Vasak Connect** ahora parea tu teléfono con el escritorio por un canal cifrado: sincroniza batería y portapapeles, **recibe y envía archivos**, y deja controlar la música o bloquear y suspender la PC desde el celular. Y nace **Vasak Connect Mobile**, la app compañera, que ya descubre tu escritorio, se parea y sincroniza el portapapeles.

## Más liviano

Todas las ventanas del sistema consumen menos memoria, las que viven escondidas liberan sus procesos cuando no se usan, y ninguna parpadea en blanco al abrirse: recuerdan el tema entre arranques. Hay además una pantalla de inicio entre el arranque y el login.

## ¿Dónde la consigo?

En el [área de descargas](/downloads). El detalle completo, cambio por cambio y aplicación por aplicación, está en el [changelog oficial](/changelogs/20261221/).

## ¿Dónde reporto errores?

En [el grupo de Telegram](https://t.me/VasakOS) o directamente en los repositorios de [GitHub](https://github.com/Vasak-OS). Contar qué no funciona, en qué máquina y qué esperabas que pasara es la forma más concreta de empujar el proyecto: casi todo lo que arreglamos en este ciclo salió de ahí.
