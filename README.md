# Nexlund: sitio en tres idiomas

Esta carpeta contiene los archivos del sitio publicado en Vercel desde GitHub. Subí **el contenido de esta carpeta** a la raíz del repositorio conectado al proyecto de Vercel (no la carpeta `nexlund-web` como tal).

| URL | Archivo |
| --- | --- |
| `https://nexlund.tech/` | `index.html` (alemán) |
| `https://nexlund.tech/es/` | `es/index.html` (español) |
| `https://nexlund.tech/en/` | `en/index.html` (inglés) |

**Importante:** conservá del repositorio actual `Images/Logo Nexlund.png`. El archivo pegado hacía referencia a ese logo, pero no lo incluía. Las tres páginas lo necesitan. Si tu logo tiene otro nombre o ubicación, cambiá la ruta `/Images/Logo Nexlund.png` en `assets/site.js` y en los tres HTML.

Las páginas usan un único `assets/site.js` y `assets/site.css`, más tres imágenes compartidas. Cada HTML contiene el contenido principal en su idioma para que pueda leerse sin esperar al JavaScript. Los enlaces de idioma llevan a URLs reales. Cada página declara su `lang`, título, descripción, canonical, `hreflang` y metadatos sociales. `sitemap.xml` y `robots.txt` señalan las tres URLs.

En GitHub: abrí el repositorio del sitio, elegí **Add file → Upload files**, arrastrá los archivos y carpetas que están dentro de `nexlund-web`, y confirmá con **Commit changes**. Reemplazá el `index.html` anterior. Si el repositorio está conectado a Vercel, un cambio en la rama de producción inicia una nueva publicación. En el proyecto de Vercel, comprobá en **Settings → Domains** que `nexlund.tech` esté configurado.

Después de la publicación, abrí las tres URLs y comprobá el logo, los enlaces de idioma y el botón de reserva. También podés enviar `https://nexlund.tech/sitemap.xml` a Google Search Console. El cambio de URLs puede tardar en reflejarse en los resultados de búsqueda.

---

## Actualización del 27/10/2026 — página de Martin y botón de FitLink

**Archivos nuevos**

| URL | Archivo |
| --- | --- |
| `https://nexlund.tech/ueber-mich/` | `ueber-mich/index.html` (alemán) |
| `https://nexlund.tech/es/sobre-mi/` | `es/sobre-mi/index.html` (español) |
| `https://nexlund.tech/en/about/` | `en/about/index.html` (inglés) |

Son páginas **estáticas**, sin React: usan `/assets/site.css` y un bloque de
estilos propio. Cada una lleva canonical, los tres `hreflang`, Open Graph de
tipo `profile` y datos estructurados `ProfilePage` + `Person`.

**Archivos modificados**

- `assets/site.js` — enlace a la página de Martin en el menú (escritorio y
  móvil) y en la columna «Empresa» del pie, más el botón **Proud partner of
  FitLink** encima de la línea final del pie. Ojo: este bundle hace
  `createRoot().render()`, así que **reemplaza todo `#root`**. Cualquier cambio
  de contenido hay que hacerlo acá *y* en los tres `index.html`.
- `assets/site.css` — estilos de `.partner-badge` y `.partner-mark`.
- `index.html`, `es/index.html`, `en/index.html` — el mismo marcado que genera
  React, para que lo lean los buscadores, más datos estructurados
  `Organization` + `Person` + `WebSite`.
- `sitemap.xml` — ahora tiene las 6 URLs.
- `Images/Logo Nexlund.png` — copiado a la carpeta local para poder previsualizar
  el sitio sin GitHub. Es el mismo archivo que ya está en el repo.

### Foto de Martin (mismo día)

- `assets/martin-saldano-krogslund.webp` (800×800, 19 KB) — el retrato que se ve
  en la tarjeta de las tres páginas de bio, en lugar del monograma «MS».
- `assets/martin-saldano-krogslund.jpg` (800×800, 48 KB) — el mismo retrato en
  JPEG, para el campo `image` del schema `Person`. No se muestra en ninguna
  página; está porque algunos buscadores todavía prefieren JPEG.
- `assets/martin-og.jpg` (1200×630, 54 KB) — la tarjeta que aparece al compartir
  las páginas de bio por WhatsApp, LinkedIn o X. Reemplaza al logo, y el
  `twitter:card` pasó de `summary` a `summary_large_image`. Es una sola imagen
  para los tres idiomas: solo lleva nombres propios.
- `assets/site.css` — se agregó `.portrait`.

El original sin recortar no está en esta carpeta. Si hace falta rehacer los
recortes, pedírselo a Martin de nuevo.

### Logo de FitLink en el botón (29/10/2026)

El botón del pie ya no usa el cuadradito «FL»: ahora lleva el wordmark real.

- `assets/fitlink-wordmark.webp` (667×64, 5,8 KB) — solo la palabra FITLINK,
  recortada de `FitLink/fitlink-website-new/assets/logo-wordmark.png` dejando
  fuera «GLOBAL SOLUTIONS», que a 18 px de alto no se leía. Color sand `#DCC49C`,
  fondo transparente.
- El texto perdió la palabra FitLink, porque ahora la pone el logo: «Stolzer
  Partner von», «Orgullosos socios de», «Proud partner of». El `alt` del logo es
  «FitLink Global Solutions», así que un lector de pantalla dice la frase entera.
- `assets/site.css` — `.partner-mark` se reemplazó por `.partner-logo`.

**Los assets ahora van versionados:** los seis HTML piden `site.css?v=2` y
`site.js?v=2`. Sin eso, quien ya había visitado el sitio seguía viendo el CSS
viejo y el logo le aparecía gigante. **Cada vez que cambies `site.css` o
`site.js`, subí el número de versión en los seis HTML.**

### Textos nuevos y tipografías locales (31/10/2026)

- El menú dice **«Über uns / Sobre nosotros / About us»**, ya no «Über Martin».
- Las tres páginas de bio se regeneran con `build_about_v2.py` + `copy_v2.py`.
  Los textos viven en `copy_v2.py`, uno por idioma: si hay que cambiar una
  frase, se cambia ahí y se vuelve a generar, no se edita el HTML a mano.
- Secciones: «Quién soy» (la brecha entre tecnología y negocio, qué hace
  Nexlund, la IA como potenciador responsable), las tres convicciones, y una
  sección nueva «Cómo trabajo» (el gusto por el resultado, la independencia
  frente a proveedores, el trabajo en remoto desde Berlín).
- Los chips de la tarjeta se apilan en columna y llevan verbo.

**Tipografías: ya no se cargan desde Google.** `assets/fonts/inter-latin.woff2`
y `inter-latin-ext.woff2` (Inter variable, SIL OFL 1.1, 134 KB entre las dos)
se sirven desde el propio dominio, con `@font-face` al principio de `site.css`
y un `preload` del archivo latin en los seis HTML.

**Por qué importa:** cargar Google Fonts desde los servidores de Google
transmite la IP del visitante a Google. Es la base de la sentencia del LG
München I del 20/01/2022 y de la ola de Abmahnungen que vino después. Con las
tipografías locales el sitio **no hace ninguna petición a terceros**.

**No hay banner de cookies, y es a propósito:** el sitio no usa cookies ni
local storage, así que el § 25 TDDDG no exige consentimiento. Un banner que
pide permiso para nada no es cumplir la ley, es ruido. La sección 7 de la
Datenschutzerklärung lo declara expresamente, y la sección 4 ahora describe
las tipografías locales. **Si en el futuro se agrega analítica, un mapa, un
vídeo incrustado o el widget de Calendly, eso cambia: ahí sí haría falta
consentimiento previo.**

### Aviso de cookies propio (26/11/2026)

El pie tiene ahora **tres** documentos legales en vez de dos: «Impressum»,
«Datenschutzerklärung» y **«Cookies»**, en los tres idiomas. El tercero abre el
mismo modal que los otros, con un texto que dice en una línea lo que antes
estaba enterrado en la sección 7 de la Datenschutzerklärung: *esta web no usa
cookies, por eso no hay banner*. Siete apartados: por qué no hay banner (§ 25
TDDDG), sin analítica ni píxeles, sin contenidos de terceros, qué sí procesa
Vercel en los logs, qué pasa al salir hacia Calendly o FitLink, el control del
visitante, y el compromiso de pedir consentimiento si algún día se agrega
analítica o un widget.

**Enlaces profundos.** El modal ahora se puede abrir desde una URL, cosa que
antes no se podía:

| Alemán | Español | Inglés |
| --- | --- | --- |
| `/#cookies` | `/es/#cookies` | `/en/#cookies` |
| `/#impressum` | `/es/#aviso-legal` | `/en/#imprint` |
| `/#datenschutz` | `/es/#privacidad` | `/en/#privacy` |

Sirve para linkearlo desde fuera (firma de mail, perfiles, un formulario) y
para que las tres páginas de bio —que son HTML estático, sin React— puedan
enlazar al aviso en vez de llevar solo a la portada. Al cerrar el modal el hash
se limpia con `history.replaceState`, así que la URL no queda sucia.

**Archivos modificados**

- `assets/site.js` — claves `cookies` y `cookiesSub` en los tres diccionarios
  i18n; el texto del aviso en el diccionario `y` de los tres idiomas; el tercer
  botón en la columna «Rechtliches» del pie; el modal acepta un tercer estado; y
  la función `$hm()` traduce el hash a modal, tanto al cargar como en
  `hashchange`.
- `index.html`, `es/index.html`, `en/index.html` — el mismo `<button>Cookies</button>`
  en el pie pre-renderizado.
- `ueber-mich/index.html`, `es/sobre-mi/index.html`, `en/about/index.html` — la
  columna legal pasa de dos enlaces a tres, y los tres apuntan al hash en vez de
  a la portada pelada.
- Los seis HTML piden **`?v=6`**.

**Lo que no cambió:** el sitio sigue sin cookies, sin local storage y sin una
sola petición a terceros. Verificado otra vez en vivo antes y después.

### Páginas legales con URL propia (08/12/2026)

Impressum, Datenschutzerklärung y Cookies dejaron de ser solo un modal: cada
uno tiene su propia página estática (sin React), en los tres idiomas.

| Alemán | Español | Inglés |
| --- | --- | --- |
| `/impressum/` | `/es/aviso-legal/` | `/en/imprint/` |
| `/datenschutz/` | `/es/privacidad/` | `/en/privacy/` |
| `/cookies/` | `/es/cookies/` | `/en/cookies/` |

- Los enlaces viejos (`/#impressum`, `/es/#privacidad`, `/en/#cookies`…)
  **siguen funcionando**: `site.js` los redirige a la página nueva.
- El pie de las seis páginas existentes enlaza a las URLs nuevas.
- `sitemap.xml` tiene ahora 15 URLs.
- Los HTML piden **`?v=7`**.
- Los textos legales siguen viviendo en el diccionario `y` de `site.js`. Las
  páginas se generan con `../nexlund-web-tools/build_legal.py` a partir de
  `legal_content.json`: si cambia un texto legal, hay que cambiarlo en el JSON
  y volver a generar.
