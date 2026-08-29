# 🔗 AnimeLink

Juego diario estilo **Connections** (NYT) enfocado en anime y personajes. Encontrá los 3 grupos de 3 elementos que comparten una categoría oculta. Un puzzle nuevo cada día.

> **Repo showcase público.** Acá se muestra la cara pública del proyecto (descripción, gameplay, capturas y stack). El código fuente no se publica.

🌐 **Jugar:** [animelink.lat](https://www.animelink.lat)

Proyecto hermano de [Animedle](https://animedle.lat): comparten la misma base de datos (colecciones de animes y personajes).

---

## 🎮 Cómo se juega

- Grilla de **9 casilleros** (3x3) con logos de anime o perfiles de personajes.
- Objetivo: agruparlos en **3 grupos de 3** que comparten una categoría secreta.
- Seleccionás 3 casilleros y presionás **Conectar** para verificar.
- Si es correcto, el grupo se revela con su categoría y un color distintivo.
- Si es incorrecto, perdés una vida. Tenés **4 esferas del dragón**: al perderlas todas, se revela la solución.
- Sistema de cercanía: si 2 de los 3 elegidos pertenecen al mismo grupo, se muestra "2/3".
- Podés **deseleccionar** y **mezclar** los casilleros restantes.
- Una **pista** por partida que marca 2 items de un mismo grupo.

### Modos

| Modo | Elementos |
|------|-----------|
| Anime | Logos de animes |
| Personaje | Perfiles de personajes |

### Archivo y estadísticas

- Cada día queda un puzzle por modo, con **historial** para rejugar días anteriores.
- Estadísticas: jugadas, % de victorias, racha actual y máxima, y distribución de victorias por cantidad de errores.

---

## 🖼️ Capturas

| | |
|---|---|
| ![screen1](./screenshots/screen1.png) | ![screen2](./screenshots/screen2.png) |
| ![screen3](./screenshots/screen3.png) | ![screen4](./screenshots/screen4.png) |
| ![screen5](./screenshots/screen5.png) | |

---

## 🏗️ Stack

- **Frontend:** React 18, Vite 5, React Router 6, iconos de `lucide-react`.
- **Backend:** Express (ESM), Mongoose, `helmet`, `cors`, `express-rate-limit`.
- **Base de datos:** MongoDB (colecciones propias + catálogo de Animedle).
- **Assets:** imágenes servidas desde Cloudflare R2 en producción.
- **Internacionalización:** ES / EN / PT, autodetección por `navigator.language`.
- **Tema:** oscuro por defecto, con modo claro y modo de rendimiento.

Proyecto personal. Los nombres, logos e imágenes de anime y personajes pertenecen a sus respectivos autores y estudios.
