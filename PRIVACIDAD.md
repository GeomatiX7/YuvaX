# Privacidad · Privacy

*English below.*

**Vigente desde el 2026-11-27 (versión 0.7.4).**

YuvaX guarda todo en tu equipo. No tiene cuentas ni servidores propios, y no recoge estadísticas, analítica ni telemetría. El autor no recibe ningún dato tuyo.

## Qué se guarda y dónde

- **Tus páginas, bases de datos, archivos y ajustes** quedan en tu equipo:
  - En el programa de Windows, en `%APPDATA%\espacio-notas`.
  - En la versión web, en el almacenamiento de tu navegador.
  - **No van cifrados**: el PIN o la contraseña de YuvaX tapan la pantalla, pero no cifran los datos. Para protegerlos si te roban el equipo, activa el cifrado de dispositivo o BitLocker de Windows.
- **Las copias de seguridad** automáticas van a la carpeta que elijas (de entrada, `Documentos\YuvaX\Copias`; las versiones anteriores, con el nombre «Yuva», usaban `Documentos\Yuva\Copias`, y las copias pasan solas a la carpeta nueva) y **no van cifradas**, aunque uses PIN: quien abra esa carpeta, o su nube si se sincroniza, puede leerlas. Si esa carpeta está en OneDrive, Dropbox, Google Drive o iCloud, el programa te lo avisa una vez y te deja elegir otra. Solo la copia que descargas a mano con **Descargar copia cifrada** va cifrada con tu contraseña.
- **Desinstalar YuvaX no borra tus datos.** Si quieres borrarlos, elimina esa carpeta.

## Cuándo se conecta a internet

YuvaX solo se conecta en estos casos:

| Función | A dónde se conecta | Qué recibe ese servicio | Cuándo |
|---|---|---|---|
| Buscar actualizaciones | GitHub (`github.com/GeomatiX7/YuvaX/releases` y sus servidores de archivos, `*.githubusercontent.com`) | Tu dirección IP, la versión que pides y el nombre del programa que pregunta | 30 segundos después de abrirlo y cada 6 horas, mientras esté encendida en **Ajustes › Programa** |
| Mapas (vista Mapa) | OpenStreetMap (`tile.openstreetmap.org`) | Tu IP, la zona del mapa que miras y el nombre y la versión de YuvaX | Al abrir un mapa |
| Clima y búsqueda de lugares | Open-Meteo (`open-meteo.com`) | Tu IP y la ciudad o las coordenadas que eliges | Al usar el bloque de clima o la propiedad «Lugar» |
| Contenido incrustado (YouTube, Spotify, Vimeo…) | El servicio del enlace | Lo que ese servicio recoja al cargar su reproductor. Puede guardar cookies en tu equipo que se mantienen entre sesiones; vale para cualquier web que insertes | Al pegar o abrir un enlace incrustado |
| Calendarios en línea (ICS) | La dirección que tú escribas | Tu IP | Al sincronizar ese calendario |
| Imágenes, vídeos y audios por enlace en tus notas | El servidor de esa dirección | Tu IP | Al abrir una página que los lleve |
| YuvaX MCP (Claude) | Solo tu propio equipo (`127.0.0.1`) | — | Si lo activas en **Ajustes › Funciones**; viene apagado |

**Para apagarlo:**
- **Ajustes › Privacidad › Funciones con internet** apaga los mapas, el clima, los lugares, el contenido incrustado y los calendarios en línea. En el programa de Windows corta también las imágenes, vídeos y audios por enlace: la ventana no hace ninguna petición a internet.
- **Ajustes › Programa › Buscar actualizaciones solo** apaga la revisión de actualizaciones. Con esa opción apagada, solo se revisa cuando pulsas «Buscar ahora».

Cada servicio tiene su propia política de privacidad:
- [GitHub](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement)
- [OpenStreetMap](https://osmfoundation.org/wiki/Privacy_Policy)
- [Open-Meteo](https://open-meteo.com/en/terms)

## Contacto

Si tienes dudas, abre un *issue* en [github.com/GeomatiX7/YuvaX](https://github.com/GeomatiX7/YuvaX/issues).

---

# Privacy (English)

**Effective 2026-11-27 (version 0.7.4).**

YuvaX keeps everything on your device. It has no accounts and no servers of its own, and it collects no statistics, analytics or telemetry. The author receives no data about you.

**What is stored and where:**
- **Pages, databases, files and settings** stay on your device:
  - In the Windows app, in `%APPDATA%\espacio-notas`.
  - In the web version, in your browser's storage.
  - **They are not encrypted**: the YuvaX PIN or password covers the screen but does not encrypt your data. To protect it if your computer is stolen, turn on Windows device encryption or BitLocker.
- **Automatic backups** go to the folder you choose and **are not encrypted**, even with a PIN: anyone who opens that folder, or its cloud if it syncs, can read them. If that folder is in OneDrive, Dropbox, Google Drive or iCloud, the app tells you once and lets you pick another. Only the backup you download yourself with **Download encrypted backup** is encrypted with your password.
- **Uninstalling YuvaX does not delete your data.** To delete it, remove that folder.

**When YuvaX connects to the internet:**
- **Update check:** GitHub (`github.com/GeomatiX7/YuvaX/releases` and its file servers) receives your IP address, the requested version and the name of the program asking, 30 seconds after opening and every 6 hours while it is enabled in **Settings › Desktop app**.
- **Maps:** OpenStreetMap receives your IP, the map area you view and the YuvaX name and version.
- **Weather and place search:** Open-Meteo receives your IP and the city or coordinates you pick.
- **Embeds and online ICS calendars:** the linked service receives your IP, only when you use them. Embedded sites may store cookies on your device that persist between sessions.
- **Images, videos and audio linked in your notes:** that address's server receives your IP when you open a page that has them.
- **YuvaX MCP:** connects only to your own computer (`127.0.0.1`). It is off by default.

**To turn these off:**
- **Settings › Privacy › Online features** turns off maps, weather, places, embeds and online calendars. In the Windows app it also blocks linked images, videos and audio: the window makes no requests to the internet.
- **Settings › Desktop app › Check for updates automatically** turns off the update check.

**Questions:** open an issue at [github.com/GeomatiX7/YuvaX](https://github.com/GeomatiX7/YuvaX/issues).
