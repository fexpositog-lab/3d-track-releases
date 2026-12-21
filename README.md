

<div align="center">

<img src="assets/icon-192.png" alt="3D Track" width="84" height="84" />

# 3D Track

### Convierte tus rutas GPX y fotos geolocalizadas en vídeos 3D cinematográficos y tarjetas postales.

Importa archivos `.gpx`, `.csv`, `.zip` o actividades de **Strava**, añade tus fotografías con auto-curaduría inteligente, elige cámara (*Dron*, *Helicóptero* o *Dinámico*) y exporta vídeos **MP4 en 720p o 1080p HD** con telemetría en vivo, pulso cardíaco, relieve 3D real y banda sonora.

<br/>

<a href="https://github.com/fexpositog-lab/3d-track-releases/releases/latest/download/3D-Track.apk">
  <img src="assets/btn-download-android.svg" alt="Descargar 3D Track APK para Android" width="340" />
</a>

<br/>

<a href="https://github.com/fexpositog-lab/3d-track-releases">
  <img src="assets/btn-star.svg" alt="¿Te gusta? Deja una estrella en GitHub" width="210" />
</a>

<br/>

Android 10+ &nbsp;·&nbsp; GPX / Strava / CSV &nbsp;·&nbsp; MP4 720p / 1080p HD &nbsp;·&nbsp; Sin root

<a href="#video-demo">Vídeo demo</a> &nbsp;·&nbsp; <a href="#capturas">Capturas</a> &nbsp;·&nbsp; <a href="#caracteristicas">Características</a> &nbsp;·&nbsp; <a href="#instalacion">Instalación APK</a> &nbsp;·&nbsp; <a href="https://github.com/fexpositog-lab/3d-track-releases/releases">Versiones</a>

<br/>

<a href="https://github.com/fexpositog-lab/3d-track-releases/stargazers">
  <img src="https://img.shields.io/github/stars/fexpositog-lab/3d-track-releases?style=flat&logo=github&label=Star&color=FFD60A&labelColor=1F2937" alt="GitHub Stars" />
</a>
<a href="https://github.com/fexpositog-lab/3d-track-releases/releases">
  <img src="https://img.shields.io/github/downloads/fexpositog-lab/3d-track-releases/total?style=flat&label=downloads&color=22C55E&labelColor=1F2937" alt="Total Downloads" />
</a>
<a href="https://github.com/fexpositog-lab/3d-track-releases/releases/latest">
  <img src="https://img.shields.io/github/v/release/fexpositog-lab/3d-track-releases?style=flat&label=version&color=FB923C&labelColor=1F2937" alt="Latest Release" />
</a>

<img src="https://img.shields.io/badge/Android-10%2B-3DDC84?style=flat&logo=android&logoColor=white&labelColor=1F2937" alt="Android 10+" />
<img src="https://img.shields.io/badge/Export-MP4_1080p_HD-38BDF8?style=flat&labelColor=1F2937" alt="Export MP4 1080p HD" />
<img src="https://img.shields.io/badge/Privacidad-IndexedDB_Local-64748B?style=flat&labelColor=1F2937" alt="Privacidad Local" />

<br/><br/>

<a id="video-demo"></a>
<a href="https://fexpositog-lab.github.io/3d-track-releases/">
  <img src="assets/video-demo-poster.jpg" alt="Ver vídeo demostrativo de 3D Track (MP4)" width="100%" />
</a>

<sub>Pulsa la imagen o <a href="https://fexpositog-lab.github.io/3d-track-releases/">Ver demo (MP4)</a> para reproducir el vídeo en streaming (Ruta Torrelles · 1:03 · 8,7 MB) sin descargarlo.</sub>

</div>

---

<a id="capturas"></a>
## Capturas de pantalla

<div align="center">

| Estudio 3D (9:16 + pulso) | Historial y modo Fantasma | Mapas, estilos y privacidad |
| :---: | :---: | :---: |
| <img src="assets/screenshots/01-estudio-3d.jpg" alt="Estudio 3D" width="240" /> | <img src="assets/screenshots/02-historial.jpg" alt="Historial de Rutas" width="240" /> | <img src="assets/screenshots/03-mapas-estilos.jpg" alt="Mapas y estilos" width="240" /> |

| Exportación MP4 1080p HD | Nuevo Track e importación | Perfil e invitaciones (+2 vídeos) |
| :---: | :---: | :---: |
| <img src="assets/screenshots/04-exportacion-mp4.jpg" alt="Exportación MP4" width="240" /> | <img src="assets/screenshots/05-nuevo-track.jpg" alt="Nuevo Track" width="240" /> | <img src="assets/screenshots/06-invitaciones.jpg" alt="Perfil e invitaciones" width="240" /> |

</div>

---

<a id="instalacion"></a>
## Instalación en Android (APK)

1. Pulsa el botón **Descargar para Android APK** de arriba (o ve a la [última release](https://github.com/fexpositog-lab/3d-track-releases/releases/latest)).
2. Abre el archivo `3D-Track.apk` descargado desde tu navegador o gestor de archivos.
3. Si Android lo solicita, activa *Permitir instalar aplicaciones de fuentes desconocidas* para tu navegador.
4. La aplicación incluye un **comprobador automático de actualizaciones** integrado en *Ajustes* para mantenerla al día sin buscar archivos manualmente.

---

<a id="caracteristicas"></a>
## Características principales

### Motor 3D y cartografía real
- **Relieve 3D y satélite:** MapLibre GL con DEM Copernicus / AWS Terrarium, capas satélite (*Esri World Imagery*, *PNOA España*, *Híbrido* y *EOX*) y edificios 3D urbanos.
- **Detección inteligente de desfiladeros:** Evalúa automáticamente ambos flancos del terreno para elegir la cámara óptima sin chocar con laderas.
- **Estilos de trazado:** *Clásico* (amarillo de alto contraste), *Pendiente* (`<5%` cian, `5–8%` amarillo, `8–12%` ámbar, `>12%` carmesí) y *Pulso* (frecuencia cardíaca en vivo).
- **Presets de cámara y giro orbital:** Alterna entre *Dron*, *Helicóptero* y *Dinámico* con giro orbital de `180°` en la cima.
- **Carrera Ghost 3D:** Compara dos rutas simultáneamente sobre el relieve.

### Estudio 3D y exportación MP4
- **Calidad seleccionable:** Exporta vídeos reales en **MP4 `720p` o `1080p HD`** en formatos **9:16** (Reels/TikTok/Stories), **1:1** (Instagram) y **16:9** (YouTube).
- **Telemetría en vivo:** Distancia, tiempo, perfil de elevación y **pulso cardíaco interpolado** con diseño adaptativo según la relación de aspecto.
- **Mesa de luz e hitos personales:** Auto-curaduría inteligente de fotografías geolocalizadas (modo pausa *Ken Burns* o tarjeta flotante) e hitos vectoriales en ruta.
- **Banda sonora integrada:** Pistas incluidas o tu propio archivo `.mp3` con *fade-out* automático.
- **Tarjetas postales 2D:** Generación instantánea de postales cuadradas listas para compartir.

### Rutas, nube e invitaciones
- **Múltiples fuentes:** Archivos `.gpx`, `.csv`, `.zip`, importación directa desde **Strava** (incluyendo stream de pulso), grabación GPS en segundo plano y ruta demo *Plaza Cataluña – Tibidabo* siempre gratuita.
- **Historial sincronizado:** Copia en la nube con Firebase Auth (Google o correo) y Cloud Firestore con caché local offline.
- **Invita amigos (+2 vídeos gratis):** Comparte tu código único aleatorio desde *Perfil y Cuenta*; tanto tú como tu amigo recibís **+2 vídeos gratis** (hasta 10 amigos / 20 vídeos).

---

<a id="privacidad"></a>
## Privacidad y almacenamiento local

- **Fotografías 100% locales:** Las fotos geolocalizadas se comprimen y almacenan exclusivamente en tu dispositivo mediante **IndexedDB**, sin subirse a servidores de nube.
- **Zona de privacidad configurable:** Oculta los primeros y últimos `0 m`, `250 m` o `500 m` del trazado en la vista 3D, las miniaturas y los vídeos exportados.
- **Portabilidad total:** Exporta e importa copias de seguridad `.json` en cualquier momento desde *Perfil y Cuenta*.
- **RGPD integrado:** Centro de Privacidad y Aviso Legal accesibles directamente dentro de la app.

---

## Autor y soporte

Desarrollado por **Paco Expósito**.

Si te resulta útil **3D Track** y quieres apoyar su desarrollo continuo:
[Invitar a un café en Ko-fi](https://ko-fi.com/fexpositog)
