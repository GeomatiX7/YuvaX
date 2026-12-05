<p align="center">
  <img src="docs/logo.svg" width="96" height="96" alt="Logo de YuvaX">
</p>

<h1 align="center">YuvaX</h1>

<p align="center">
  <strong>Notas, documentos, tareas y bases de datos. En tu equipo, sin cuenta y sin internet.</strong><br>
  <em>Your local-first workspace for notes, docs, tasks and databases. In English and Spanish, no account needed.</em>
</p>

<p align="center">
  <a href="../../releases/latest">Descargar para Windows</a> ·
  <a href="https://geomatix7.github.io/YuvaX/">Probar en el navegador</a> ·
  <a href="#qué-trae">Qué trae</a> ·
  <a href="#privacidad">Privacidad</a> ·
  <a href="CAMBIOS.md">Cambios</a> ·
  <a href="#english">English</a>
</p>

---

«YuvaX» significa *nido* y también *hogar* en turco: un lugar propio para pensar y organizarte.

YuvaX es un espacio de trabajo con páginas anidadas, un editor de bloques y bases de datos con varias vistas. **Todo se guarda en tu equipo**: no hay cuentas ni servidores, y funciona sin conexión. Está en **español e inglés** (Ajustes › Preferencias › Idioma; por defecto, el del sistema).

<p align="center">
  <img src="docs/capturas/es-inicio.png" alt="Inicio de YuvaX: saludo, accesos rápidos y puesta a punto" width="49%">
  <img src="docs/capturas/es-centro.png" alt="Plantilla Centro de mando con indicadores" width="49%">
  <img src="docs/capturas/es-tareas.png" alt="Base de datos de tareas en vista de tabla" width="49%">
  <img src="docs/capturas/es-proyecto.png" alt="Cronograma de hitos de un proyecto" width="49%">
</p>

## Descargar

1. Descarga YuvaX **solo** desde la página de **[Releases](../../releases/latest)** de este repositorio: `YuvaX-X.Y.Z-instalador.exe` (Windows 10 y 11, 64 bits). Nunca de otra página, de un espejo ni de un enlace que te envíen.
2. Antes de abrirlo, comprueba su SHA-256. En PowerShell, en la carpeta donde lo descargaste:

   ```powershell
   Get-FileHash .\YuvaX-<versión>-instalador.exe -Algorithm SHA256
   ```

   Compara el resultado con el SHA-256 que publica esa versión en sus notas de Releases. Si no coincide, no lo abras y avísame en [Issues](../../issues).
3. Ábrelo. Se instala solo para tu usuario, sin permisos de administrador. El instalador todavía no tiene firma digital de editor, así que Windows puede mostrar «Windows protegió su PC»: si el SHA-256 coincidió, pulsa **Más información › Ejecutar de todas formas**.

**¿Sin instalar nada?** Pruébala en el navegador: **[geomatix7.github.io/YuvaX](https://geomatix7.github.io/YuvaX/)**. Es la misma app; tus notas quedan en ese navegador y no llegan a ningún servidor. Para usarla en serio, mejor el programa de Windows: guarda en una carpeta tuya, hace copias diarias y avisa de los recordatorios aunque cierres la ventana.

**Actualizaciones:** YuvaX revisa esta página de Releases y, cuando hay una versión nueva, te avisa. Antes de instalarla comprueba que el archivo sea exactamente el publicado y, desde la 0.7.4, que lleve la firma del autor. La revisión automática se puede apagar en **Ajustes › Programa**.

## Qué trae

- **Páginas y editor de bloques:** menú `/`, atajos de Markdown, columnas, avisos, tablas, código con colores, ecuaciones (KaTeX), diagramas (Mermaid), menciones con `@` y enlaces a bloques.
- **Bases de datos:** vistas de tabla, tablero, lista, galería, calendario, cronograma, agenda, gráfico, mapa, feed y formulario. Filtros, ordenación, agrupación, cálculos al pie, relaciones, resúmenes, fórmulas y botones. **Gráficos animados**, con estilo 3D en columnas y dona.
- **Tableros personales:** paneles de reloj, pomodoro, progreso, clima y sonidos para concentrarte, indicadores, portadas generativas y temas por página.
- **12 plantillas listas**, como Gestor de tareas, Proyecto, Biblioteca de lectura, Hábitos, Presupuesto, Revisión semanal o Centro de mando, con datos de ejemplo.
- **Recordatorios** con notificaciones de Windows, aunque cierres la ventana.
- **Diario, historial de versiones, papelera y búsqueda** con `Ctrl+K`.
- **Copias de seguridad** automáticas en una carpeta (van sin cifrar), copia cifrada con contraseña cuando la descargas a mano, y bloqueo con PIN.
- **Importar** un .zip exportado de otra app de notas (HTML o Markdown con CSV), Markdown, CSV, HTML, Evernote, Trello, OPML, Word, PDF y correos `.eml`. **Exportar** a Markdown, HTML, CSV o un ZIP con todo.
- **YuvaX MCP:** si lo activas, Claude (Claude Desktop o Claude Code) puede buscar, leer y escribir en tus páginas a través de una conexión local, con modo de solo lectura y un registro de lo que hizo.

## Privacidad

Política completa: [PRIVACIDAD.md](PRIVACIDAD.md).

- Tus páginas viven en tu equipo, en `%APPDATA%\espacio-notas`. Desinstalar YuvaX no las borra.
- No hay cuentas, analítica ni telemetría.
- Algunas funciones usan internet solo cuando las usas tú:
  - Mapas: OpenStreetMap.
  - Clima y búsqueda de lugares: Open-Meteo.
  - Contenido incrustado: YouTube, Spotify, etc.
  - Calendarios ICS en línea.
  - Revisar si hay actualizaciones: GitHub.

  Todo se apaga en **Ajustes › Privacidad** y **Ajustes › Programa**.

## Licencia

- YuvaX es **gratis**: úsalo en los equipos que quieras y comparte el instalador oficial sin cambios. No se permite modificarlo ni venderlo. Texto completo: [LICENSE](LICENSE).
- Desde la versión 0.7.4 el código no es público. Las versiones 0.7.0 a 0.7.3 se publicaron con código abierto (Apache 2.0) y siguen con esa licencia.
- El nombre «YuvaX» y su logo son del autor ([MARCA.md](MARCA.md)).
- YuvaX usa librerías y datos de terceros con sus propias licencias: [AVISOS-DE-TERCEROS.txt](AVISOS-DE-TERCEROS.txt).

## Ayuda y sugerencias

¿Algo no funciona o le falta algo? Escríbelo en [Issues](../../issues). Las novedades de cada versión están en [CAMBIOS.md](CAMBIOS.md) y en [Releases](../../releases).

## Autor

Creada por **GeomatiX**, con **Claude** (Anthropic) como asistente de desarrollo.

---

## English

<p align="center">
  <img src="docs/capturas/en-inicio.png" alt="YuvaX home screen in English" width="49%">
  <img src="docs/capturas/en-proyecto.png" alt="Project template with indicators" width="49%">
</p>

**YuvaX** (Turkish for *nest* and *home*) is a local-first workspace for Windows and the web: nested pages, a block editor, databases with table, board, calendar, timeline, animated (and 3D) chart and map views, templates, reminders, encrypted backups and an optional local MCP server so Claude can work with your notes.

- Everything stays on your device: no account, no telemetry, and it works offline.
- Available in English and Spanish (it follows your system language; change it in Settings › Preferences › Language).
- Download the installer only from this repository's [Releases](../../releases/latest) page, or try it in your browser at [geomatix7.github.io/YuvaX](https://geomatix7.github.io/YuvaX/). The installer is not code-signed yet, so before running it check `Get-FileHash .\YuvaX-<version>-instalador.exe -Algorithm SHA256` against the SHA-256 published in that release's notes; if it matches and Windows SmartScreen warns you, choose More info › Run anyway.
- Privacy policy: [PRIVACIDAD.md](PRIVACIDAD.md) (Spanish and English). The app updates itself from this repository's Releases and checks every download (SHA-512 and, from 0.7.4, the author's signature).
- License: free to use and to share unchanged; no modifying or selling ([LICENSE](LICENSE), Spanish and English). From 0.7.4 the source code is not public; versions 0.7.0–0.7.3 were released under Apache-2.0 and keep that license. The "YuvaX" name and logo are reserved ([MARCA.md](MARCA.md)).
- Changelog: [CAMBIOS.md](CAMBIOS.md). Questions and suggestions: [Issues](../../issues).
