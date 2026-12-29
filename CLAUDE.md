# CLAUDE.md — Sitio web académico de Javier Feinmann

Documento de contexto persistente. Se carga automáticamente al abrir el proyecto.
**Mantenerlo actualizado**: cada vez que hagamos un cambio estructural o tomemos una
decisión, agregarla acá (sobre todo en "Registro de sesiones" y "Decisiones tomadas").

---

## 1. Qué es el proyecto

Sitio web académico personal, estático, publicado en **GitHub Pages**.

- **URL en vivo:** https://javierfeinmann.github.io/JavierFeinmann/
- **Repo:** https://github.com/javierfeinmann/JavierFeinmann (rama `main`)
- **Local:** `C:\Users\Javier Feinmann\jfeinmann Dropbox\javier feinmann\website\JavierFeinmann`
  (ojo: vive **dentro de Dropbox**, ver §6)

Sin build, sin `npm`, sin framework. Solo HTML + CSS + JS vanilla, con **Bootstrap 5.2.0-beta1
por CDN**. Se publica haciendo push a `main`; GitHub Pages sirve el repo tal cual.

Para previsualizar en local basta abrir `index.html` en el navegador. Si algo depende de
`fetch()` (los JSON, ver §2), hace falta un servidor: `python -m http.server 8000`.

---

## 2. Arquitectura (importante)

**Todo el sitio es una sola página**: `index.html`. La navegación son anclas (`#research`,
`#teaching`, `#data`), no páginas separadas. *Antes* fue multipágina (`pages/research.html`,
`pages/teaching.html`); esos archivos ya no existen.

El contenido de investigación **no está hardcodeado en el HTML**. `js/main.js` lo inyecta en
tiempo de ejecución leyendo tres JSON de la raíz:

| Archivo | Sección que alimenta | Contenedor en el HTML |
|---|---|---|
| `wp.json` | Working Papers (acordeón **con** figura) | `#accordionPanelsStayOpenPapers` |
| `progress.json` | Working Progress (**lista simple**, sin desplegable) | `#listProgress` |
| `policy.json` | Policy Report (lista simple) | `#listPolicy` |
| `events.json` | Events (tarjetas de próximas charlas) | `#listEvents` |

> **Para agregar o editar un paper se toca el JSON, nunca el HTML.**

### Esquema de `wp.json`

```json
{
  "title":     "Título del paper",
  "coauthors": [{ "name": "Nombre", "url": "https://..." }],
  "subtitle":  "New!",
  "bullets":   ["Premio o nota corta", "Se renderizan como chips"],
  "link":      "./files/research/working_papers/archivo.pdf",
  "img":       1,
  "id":        "Papers-One",
  "text":      "Abstract completo."
}
```

- `img` es un **número**: `main.js` arma la ruta `./img/research/working_papers/{img}.webp`.
  La imagen debe existir en `.webp` (los `.jpg`/`.png` originales quedan como respaldo).
- `id` debe ser **único** — se usa para los `id` de Bootstrap del acordeón. Si se repite, el
  acordeón se rompe (dos paneles abren juntos).
- `url: ""` en un coautor lo renderiza como texto plano, sin link. Es válido y se usa.
- `coauthors` (array) es el formato actual. `main.js` todavía soporta un campo viejo
  `coauthor` (string) como fallback, pero no se usa.
- Se permite HTML dentro de `bullets` y `text` (ej. `<i>`, `<a>`).
- **El orden del array define el orden en pantalla.**

### Esquema de `progress.json`

Desde el 2026-11-06 se renderiza como **lista simple** (estilo página de Damian Vergara), no como acordeón:
cada ítem es `Título (with A, B, and C) [Slides]`. Campos que se usan: `title`, `coauthors`, `slides` y `type`
(etiqueta del link, ej. `"[Slides]"`; vacío → "Slides"). `subtitle`, `bullets` y `text` **ya no se muestran**
(quedan en el JSON pero se ignoran). `id` ya no es necesario para el render.

### `policy.json`

Mínimo: solo `title` y `link`.

### Esquema de `events.json`

```json
{
  "date":      "2026-11-03",
  "endDate":   "2026-11-05",
  "event":     "IIPF Annual Congress",
  "kind":      "Conference",
  "location":  "Lisbon, Portugal",
  "paper":     "Tax Progressivity and Inequality in Brazil",
  "link":      "https://...",
  "linkLabel": "Paper"
}
```

Solo `date` y `event` son necesarios; el resto es opcional y se omite si está vacío.

**Reglas de comportamiento (implementadas en `main.js`):**

- **Las fechas van en formato ISO `YYYY-MM-DD`.** `main.js` las parsea a mano en vez de
  usar `new Date(string)`, porque este último las interpreta como UTC medianoche y en husos
  con offset negativo el evento se muestra un día antes.
- **Los eventos pasados se ocultan solos.** El corte usa `endDate` (o `date` si no hay), así
  que un congreso de varios días **sigue visible mientras transcurre** y desaparece recién el
  día después de terminar.
- **Se ordenan solos por fecha ascendente.** El orden del array *no* importa (a diferencia de
  `wp.json`).
- **Sin fecha = TBC.** Si `date` está vacío o mal escrito, el evento se muestra al final con
  el badge `TBC` y **nunca se auto-oculta**. Modo de falla deliberado: ante un typo el evento
  queda visible en vez de desaparecer sin aviso.
- **Si no queda ningún evento futuro, la sección entera y su link del menú se eliminan del
  DOM**, para no dejar un encabezado "Events" vacío.
- Rangos dentro del mismo mes se colapsan en el badge (`Nov 3-5`). Si el rango cruza meses,
  el badge muestra la fecha de inicio y el rango completo aparece como línea aparte.
- `linkLabel` por defecto es `"Slides"` si hay `link` pero no etiqueta.

---

## 3. Estructura de carpetas

```
index.html          # toda la página
css/style.css       # estilos propios (encima de Bootstrap)
js/main.js          # inyecta los JSON en el DOM + toggles de carpetas
wp.json             # working papers
progress.json       # work in progress
policy.json         # policy reports
sitemap.xml         # solo la URL raíz
img/
  home/             # perfil (.jpg/.webp), logo, iconos email/address
  research/working_papers/   # figuras 1-8, en .jpg/.png + .webp
  data&codes/       # iconos de carpeta + figuras de educación
files/
  home/             # CV en PDF (2 versiones)
  research/         # drafts y slides en PDF
  data&codes/       # el Open Data Project (~440 MB, ver §5)
```

---

## 4. Perfil académico (para redactar textos)

Economista de finanzas públicas. Actualmente **Postdoctoral Research Fellow en la Paris School
of Economics (PSE)** y el **EU Tax Observatory**. **En 2027 se incorpora a Sciences Po
(Department of Economics) como Assistant Professor.** Doctorado en Berkeley.

- Contacto público: `jfeinmann@berkeley.edu` · Office R4-14, PSE, ENS Campus Jourdan
- Temas: evasión y colusión fiscal (*payments under the table*), progresividad tributaria,
  desigualdad, educación superior y movilidad social, mercados de crédito.
- Contextos empíricos: sobre todo **Brasil** (datos administrativos), más Uruguay, República
  Dominicana y un proyecto comparado LatAm.
- Coautor recurrente: **Roberto Hsu Rocha** (en 5 de los 8 papers).
- Docencia: GSI en Berkeley Haas (MBA) y en la Universidad Torcuato Di Tella.

---

## 5. Open Data Project

La sección `#data` publica microdatos agregados **a nivel clase (universidad × carrera)** del
sistema de educación superior brasileño, en `.csv` y `.dta` (duplicados a propósito, para
usuarios de R y de Stata).

- `graduates` y `new_students`, cohortes **2010–2015**
- `co_escola`: egresados de secundaria que rindieron el **ENEM**, cohortes 2009–2014
- Confidencialidad: **solo clases con ≥10 estudiantes**. No hay datos individuales.
- Cita requerida: *"Inequality and Higher Education: The Role of Elite Public Colleges"*,
  Feinmann & Hsu Rocha (título nuevo del paper desde 2026-09-29; antes "Social Mobility and ...").

### Segundo proyecto: Higher Education around the World (desde 2026-09-29)

Bloque debajo del de Brasil en `#data`: párrafo + una figura (`img/data&codes/education/higher_education_world_prices.webp`:
cada universidad de la muestra QS 2027 por reputación académica, precio / PIB per cápita por país; se genera con
`python scripts/build_slide_institutions.py --web --sample qs2027_ar` en el proyecto de investigación) + dos carpetas (Visualisation & Documentation / Data). Todo lo demás vive en
`files/data&codes/higher_education_world/`: `index.html` (visualización interactiva completa, página standalone),
`documentation.html`, `data/*.csv` y el `.zip` de la versión.

- **Esos archivos NO se editan a mano.** Se generan en el proyecto de investigación
  (`social_mobility_and_higher_education_in_Brazil/claude/elite_he_claude`) con
  `python scripts/build_release.py <versión> "<Mes Año>"` → `releases/<versión>/`, y se copian acá.
- **Al publicar una versión nueva:** copiar `index.html`, `documentation.html`, `data/*.csv` y el zip nuevo; regenerar la figura (`build_slide_institutions.py --web --sample qs2027_ar`) y convertirla a `.webp` en la ruta de la figura; en `index.html` actualizar los números del párrafo
  (países, instituciones) y el nombre del zip / la etiqueta "Data (vX, Mes Año)".
- Cita requerida: la misma que el proyecto de Brasil.

### ⚠️ Riesgo con el límite de GitHub

| Archivo | Tamaño |
|---|---|
| `high_school_graduates_cohort_2009_2014_ENEM.csv` | **89,1 MB** |
| `high_school_graduates_cohort_2009_2014_ENEM.dta` | 43,3 MB |

GitHub **rechaza el push de cualquier archivo >100 MB**. Ese CSV está a ~11 MB del tope.
Hoy funciona, pero **si esa extracción se actualiza con más cohortes o variables, el push va a
fallar**. En ese momento hay que migrar a **Git LFS** *antes* de commitear.
El repo tampoco tiene `.gitignore`.

---

## 6. Entorno y setup de git

- **Git for Windows 2.55.0** en `C:\Program Files\Git\cmd\git.exe`, ya en el PATH del sistema.
- También hay un git viejo (2.53) empaquetado dentro de GitHub Desktop 3.6.5. **No usarlo**:
  su ruta incluye la versión (`app-3.6.5\...`) y se rompe en cada actualización de la app.
- **Gotcha:** si Claude Code arrancó *antes* de instalar git, la sesión hereda el PATH viejo y
  `git` a secas no resuelve. Solución: reiniciar Claude Code, o llamar al ejecutable por ruta
  completa.
- **Autenticación / push (¡ojo!):** `credential.helper = manager` está configurado a nivel
  *system*, **pero eso no significa que haya un token guardado**. Al 2026-09-09 la única
  credencial en el Administrador de Credenciales de Windows es
  `LegacyGeneric:target=GitHub - https://api.github.com/javierfeinmann`, que es la de **GitHub
  Desktop**. Git Credential Manager busca otra entrada (`git:https://github.com`) que no
  existe, así que **`git push` desde Claude Code falla** con:
  `fatal: could not read Username for 'https://github.com': terminal prompts disabled`.
  - **Workaround inmediato:** pushear desde **GitHub Desktop** (botón "Push origin").
  - **Arreglo permanente:** correr `git push` una vez desde una terminal normal de Windows
    (fuera de Claude Code); GCM abre el login del navegador y guarda el token. A partir de
    ahí el push desde acá funciona solo. **Verificar si ya se hizo antes de prometer un push.**
- **Identidad:** la config *local* del repo pisa a la global. Los commits salen como
  `javierfeinmann <jfeinmann@berkeley.edu>`, consistente con todo el historial. La global
  (que puso GitHub Desktop) usa el email `@users.noreply.github.com` — **no** es la que se usa.
- **Dropbox:** el repo está dentro de Dropbox. Los comandos de git que recorren el working tree
  pueden tardar **más de 2 minutos** por los ~440 MB de datos. Si un `git commit` parece
  colgado, casi seguro terminó igual: verificar con `git log` antes de reintentar.
- **Fin de línea:** los archivos del repo usan **CRLF**. Al reescribir un archivo entero,
  escribirlo con CRLF; si no, el diff sale como "archivo entero modificado" y es ilegible.

---

## 7. Trampas conocidas del sitio

1. **GitHub Pages distingue mayúsculas de minúsculas** (Linux); Windows no. Una ruta con
   `.PNG` cuando el archivo es `.png` **funciona en local y se rompe en producción**.

   > **La fuente autoritativa del nombre real es `git ls-files`, NO `Get-ChildItem`.**
   > El 2026-09-09 se "arregló" `wages_degree_distribution.PNG` → `.png` basándose en un
   > listado de PowerShell que lo mostraba en minúscula, cuando git lo tenía en **mayúscula**.
   > El resultado fue romper en producción una imagen que funcionaba. Se corrigió renombrando
   > el archivo en git a minúscula (dos `git mv` pasando por un nombre temporal, porque en un
   > filesystem case-insensitive un rename de solo-mayúsculas no se detecta).

   Hay un script de auditoría case-sensitive de todas las referencias del sitio en
   `scratchpad/audit_case.py` (compara `index.html` + los JSON contra `git ls-files`).
   Vale la pena volver a correrlo después de tocar rutas o agregar archivos.
2. Las imágenes de perfil y logo están en `img/home/`, **no** en `img/`. Es un error fácil de
   repetir en los metatags.
3. El sitio es de **una sola página**: no agregar URLs de subpáginas al `sitemap.xml`.
4. Hay dos figuras sin usar en `img/data&codes/education/`: `public_sector_degree.png` y
   `wages_entrepreneurship_degrees.png`.
5. **Caché de GitHub Pages.** Sirve los assets con `Cache-Control: max-age=600`. Como
   `index.html` cambia de contenido, el navegador lo vuelve a bajar, pero `main.js` y
   `style.css` conservan la misma URL y **se siguen leyendo desde caché**. Síntoma típico:
   el HTML nuevo aparece pero el JS no corre — p. ej. la sección Events se ve con título y
   bajada pero **con la lista vacía**. No es un bug del código.
   Por eso `index.html` los referencia como `css/style.css?v=20261106` y
   `js/main.js?v=20261106`.
   > **Al modificar `js/main.js` o `css/style.css` hay que subir esa fecha en las dos
   > referencias de `index.html`.** Si no, los visitantes que ya estuvieron en el sitio
   > siguen viendo la versión vieja.

---

## 8. Decisiones tomadas

- Usar **Git for Windows**, no el git de GitHub Desktop (§6).
- Los arreglos de rutas van en **un solo commit** por ser un cambio coherente.
- **No hacer push sin confirmación explícita de Javier**, porque el push publica en el sitio
  en vivo. Commitear en local está OK.
- El link muerto al `.xls` de RAIS se **eliminó** en vez de comentarse; si aparece el archivo,
  se vuelve a agregar (está en el historial de git).

---

## 9. Pendientes abiertos

- **Figura de `Papers-Eight`**: sigue siendo `img/research/working_papers/8.webp`, que era la
  del paper anterior. Javier confirmó el 2026-10-10 que **se queda así**.
- **Título del Factor R en dos archivos**: desde el 2026-10-10 `wp.json` y `events.json` usan
  el **mismo título completo**, *"Who Qualifies? Firm Responses and Selection into Preferential
  Tax Regimes"* (ya no hay forma corta en los eventos; lo eligió Javier). Si se renombra el
  paper hay que tocar los dos archivos.
- **Git LFS**: migrar antes de que el CSV de 89 MB crezca (§5).

---

## 10. Registro de sesiones

### 2026-09-09 — Setup inicial + arreglo de rutas

**Contexto:** primera sesión. Se exploró el repo completo y se instaló git.

**Setup:** no había git en el PATH. Se instaló Git for Windows 2.55.0 vía
`winget install --id Git.Git -e --source winget`. Se verificó identidad, credenciales y remote.

**Auditoría:** se encontraron 6 rutas rotas, 3 de ellas invisibles en local porque solo fallan
en el Linux de GitHub Pages.

**Commit `b3c55a4` — `fix broken asset paths and stale sitemap entries`:**
- `itemprop` thumbnailUrl/image/imageUrl apuntaban a `img/perfil.jpg` (inexistente) →
  `img/home/perfil.jpg`. Rompía la vista previa al compartir el link.
- Se eliminaron `og:image` e `itemprop image` duplicados en el `<head>`.
- Favicon: `img/logo.png` → `img/home/logo.png`.
- `wages_degree_distribution.PNG` → `.png` (rompía en producción).
- Se quitó el link muerto a `RAIS_vinculos_layoutmicrodados2017.xls`.
- `sitemap.xml`: se sacaron `pages/research.html`, `pages/teaching.html` y la entrada duplicada
  `index.html`; se actualizó `lastmod`.

**Verificación:** se comprobó por script que las 100% de las rutas locales de `index.html`, las
8 figuras `.webp` de `wp.json` y los 7 PDFs referenciados en los JSON existen en disco.

**Estado al cierre:** commiteado en local, **sin push** (pendiente de confirmación).

### 2026-09-09 — Nueva sección "Events"

Javier pidió una cuarta sección para listar seminarios y conferencias futuras.

**Decisiones (elegidas por él):**
- Posición en el menú: primero se puso después de Research, pero Javier la **movió al final**
  ese mismo día → **Home · Research · Teaching · Data & Codes · Events**. Motivo: con 9
  seminarios la lista es larga y partía la página al medio.
- Eventos pasados: **se ocultan automáticamente** por fecha.
- Formato: **tarjetas con la fecha destacada** en un badge navy a la izquierda.

**Implementación** — se siguió el patrón existente (JSON + render en `main.js`):
- `events.json` nuevo (ver esquema en §2).
- `js/main.js`: bloque `=== Events ===` con `parseLocalDate`, filtrado, orden y render.
- `index.html`: link en el navbar + `<section id="events">`.
- `css/style.css`: bloque `====== Events ======` al final.

**Verificación:** como no hay Node en la máquina, se portó la lógica de fecha a un script de
Python y se corrió contra `events.json` simulando cuatro "hoy" distintos más casos borde
(congreso a caballo de dos meses, fecha vacía, fecha mal escrita). Confirmado: los rangos
sobreviven mientras transcurren, el orden es correcto y la sección se elimina si queda vacía.

**Preview local:** `python -m http.server 8000` en la raíz → http://localhost:8000
(hace falta servidor, no alcanza con abrir el archivo: `main.js` usa `fetch`).

**Agenda real cargada:** 9 seminarios entre sep-2026 y mar-2027 (Dublin, Barcelona, San Andrés,
UdelaR, FGV-SP, FGV-RJ, PUC-Rio, CAF, CREST-ENSAE). 6 de los 9 presentan el mismo paper,
*"The Margins of Firm Tax Incentives"* — **ese título no existe en `wp.json`** (ver §9).

**Normalizaciones aplicadas a los datos que pasó Javier** (avisadas, revertibles):
"Universita" → "Universitat de Barcelona"; acentos en San Andrés, República y São Paulo;
espacio final y formato en "CREST-ENSAE, Institut Polytechnique de Paris".

**Caso `"paper": "TBD"`:** dos seminarios lo tienen. `main.js` detecta `TBD`/`TBA`/`TBC`
(case-insensitive) y lo renderiza como "Paper to be confirmed" en gris y sin itálica, para que
no parezca un paper titulado "TBD".

Los archivos usan **UTF-8 sin BOM**; combinado con `<meta charset="UTF-8">` los acentos
renderizan bien. Cuidado: PowerShell 5.1 los muestra mal en consola (`AndrÃ©s`), pero es un
artefacto de la terminal, no del archivo.

### 2026-09-09 — Paper del Factor R actualizado

Javier subió `files/research/working_papers/FactorR_draft_09092026.pdf` y borró
`slides_FactorR.pdf`. Se actualizó la entrada `Papers-Eight` de `wp.json`:

- **Título:** *Income Shifting vs. Real Responses in Simplified Tax Regimes* → *The Margins of
  Firm Tax Incentives: Behavior, avoidance, and selection of small firms*.
- **`link`** al PDF nuevo, **`text`** con el abstract real del draft.
- `coauthors` (Bressan, Bachas, Hsu Rocha), `img: 8`, `subtitle: "New!"` e `id` sin cambios:
  el orden de autores del PDF ya coincidía con el del JSON.

**Cómo se sacó el abstract:** no hay `pdftoppm` en la máquina, así que la herramienta Read no
puede renderizar PDFs. Sí está **`pypdf`** instalado en el Python del sistema:

```powershell
python -c "from pypdf import PdfReader; print(PdfReader(r'ruta.pdf').pages[0].extract_text())"
```

Ojo: el texto extraído viene con guiones de corte de línea (`re-sults`, `frame-work`) que hay
que unir a mano antes de meterlo en el JSON.

**Cómo se editó `wp.json`:** con un script que hace reemplazo sobre el **texto crudo**, no con
`json.dump`, para no perder la indentación ni las líneas en blanco entre entradas. El script
verifica que cada valor viejo aparezca exactamente una vez antes de tocar nada y revalida el
JSON al final. Queda en `scratchpad/update_wp.py` como plantilla para la próxima.

### 2026-09-22 — Dos eventos nuevos

Commit `662354d` (pusheado por Javier desde GitHub Desktop). Se agregaron a `events.json`:
- **NBER Economic Analysis of Business Taxation, Fall 2026** — Conference, 2026-10-23,
  Cambridge, MA. `link` a la página oficial de NBER con `linkLabel: "Program"` (el programa
  detallado se publica en esa misma URL).
- **SkiPE Workshop 2027** — Workshop, 2027-01-09 a 2027-01-11, Lenzerheide, Suiza. Paper `TBD`.

Se usó "Cambridge, MA" (no solo "Cambridge") para evitar confusión con Cambridge, UK.
Las entradas se insertaron en orden cronológico en el archivo por legibilidad, aunque
`main.js` ordena solo.

### 2026-09-29 — Open Data: "Higher Education around the World"

Sin commitear (Javier revisa y pushea). Cambios:
- `index.html`: bloque nuevo en `#data` debajo del de Brasil (párrafo, figura 3×3 enlazada a la visualización,
  carpetas "Visualisation & Documentation" y "Data (v1.0, September 2026)"). Cita del bloque de Brasil actualizada al
  título nuevo del paper. Editado sobre texto crudo preservando CRLF.
- Archivos nuevos: `files/data&codes/higher_education_world/` (visualización, documentación, 6 CSV, zip v1.0;
  ~3,5 MB en total) e `img/data&codes/education/higher_education_world_grid.webp`.
- Generado con `build_release.py v0.1` del proyecto de investigación (ver §5). No se tocó `css/` ni `js/`, así que no
  hace falta subir el `?v=`.
- Verificado con `python -m http.server`: todas las rutas nuevas devuelven 200, nombres en minúscula tal como están
  en disco (correr la auditoría case-sensitive después de `git add` si se quiere doble chequeo).

### 2026-09-29 (tarde) — Higher Education around the World v2.0

Sin commitear (Javier revisa y pushea). Release v2.0 del proyecto de investigación: tres muestras (QS 2027 top 5 por
rank general, QS 2027 top 5 por reputación académica, QS 2024), 328 instituciones. Se reemplazaron en
`files/data&codes/higher_education_world/` la visualización (ahora con selector de muestra, `?sample=`), la documentación y
los 6 CSV; se agregó `higher_education_world_v2.0.zip` (el zip v1.0 queda en la carpeta). La figura del sitio ahora es la
muestra QS 2027 por rank general. En `index.html` se actualizó el párrafo (muestras, 328 instituciones), la etiqueta
"Data (v2.0, September 2026)" y el link al zip.

### 2026-10-01 — Higher Education around the World v2.2

Sin commitear (Javier revisa y pushea). Release v2.2 del proyecto de investigación (`build_release.py v0.5`), que incluye
lo de v2.1 (nunca publicada por separado): precios más recientes (2025/26) junto a los de 2023/24, 63 países y
376 instituciones; y, para la muestra QS 2027 por reputación académica (308 instituciones), variables de admisión
(postulantes, admitidos, ingresantes, vacantes, régimen de admisión) y reglas formales de equidad en la admisión
(cupos, puntos extra, etc.), con fuentes y chequeo independiente. Se reemplazaron en
`files/data&codes/higher_education_world/` la visualización, la documentación y los CSV, y se agregaron 9 CSV nuevos
(price_sources, price_verification, admissions_sources, admissions_verification, equity_by_type, equity_by_country,
equity_country_correlates, equity_by_gdp_tercile, equity_by_gini_tercile) y `higher_education_world_v2.2.zip` (los zips
v1.0 y v2.0 quedan). La figura `higher_education_world_prices.webp` se regeneró con precios recientes (muestra por
reputación académica). En `index.html`: párrafo (63 países, 376 instituciones, precios 2025/26, admisión y equidad),
etiqueta "Data (v2.2, October 2026)", cuatro links nuevos en la lista de datos y link al zip v2.2. Editado sobre bytes
preservando CRLF. No se tocó `css/` ni `js/`.

### 2026-10-07 — PUT Brasil: R&R en AEJ: Economic Policy

Sin commitear. `Papers-One` de `wp.json`: `subtitle` vacío → `"R&R, <i>AEJ: Economic Policy</i>"` (forma corta, elegida por Javier
en vez de "Revise & Resubmit, American Economic Journal: ..."; se renderiza en negrita sobre los chips de premios). Draft, abstract y premios sin cambios.
Nota: los commits `fce2d97`/`4570132` (2026-09-29) ya habían cambiado `Papers-Three` a *"Cash Wage Payments, Tax Evasion,
and Informality"*, con abstract nuevo y PDF propio `paper_fininc_short_2.pdf`.

### 2026-10-10 — Factor R: título nuevo "Who Qualifies?"

Sin commitear (Javier revisa y pushea). Javier reemplazó `FactorR_draft_09092026.pdf` por
`FactorR_draft_10102026.pdf`. `Papers-Eight` de `wp.json`:

- **Título:** *The Margins of Firm Tax Incentives: Behavior, avoidance, and selection of small
  firms* → *Who Qualifies? Firm Responses and Selection into Preferential Tax Regimes*.
- **`link`** al PDF nuevo, **`text`** con el abstract del draft nuevo (extraído con `pypdf`).
- Coautores, `subtitle: "New!"`, `img: 8` e `id` sin cambios.

`events.json`: las 7 entradas de ese paper (Dublin, Barcelona, NBER, San Andrés, FGV-SP, FGV-RJ,
PUC-Rio) pasan de la forma corta al **título completo nuevo**, por decisión de Javier.

Nota de entorno: `python` a secas no resuelve en esta máquina (alias de la Microsoft Store);
usar **`py`** (Python 3.14, con `pypdf` instalado).

### 2026-10-14 — Pensiones: título nuevo "Insuring Widows"

Sin commitear (Javier revisa y pushea). `Papers-Six` de `wp.json`:

- **Título:** *Survivorship Pension: Labor Supply and Optimal Insurance* → *Insuring Widows:
  Theory and Evidence*.
- **Coautor nuevo:** Antoine Ferey (https://sites.google.com/site/fereyantoine), antes de Hsu
  Rocha (orden alfabético, como en la página de Roberto).
- **Sin link principal** (`link: ""`, no se renderiza "[Working paper]"). El draft actual
  (`pensions_brazil_JF_RHR.pdf`) queda enlazado dentro del `subtitle`:
  *"New version coming soon (old version here)"*, con "here" como link. Imita el formato de la
  página de Roberto. Cuando salga el draft nuevo: volver a poner `link` y simplificar el `subtitle`.

### 2026-11-06 — Varios: CREST, subtitles, Working Progress

Sin commitear (Javier revisa y pushea).
- `events.json`: CREST-ENSAE pasa de 2027-03-02 a **2027-06-01**.
- `wp.json`: `Papers-Five` (Tax Progressivity) y `Papers-Seventh` (Labor Lawsuits) → `subtitle: "New version coming soon"`;
  `Papers-Eight` (Who Qualifies?) → `subtitle` vacío.
- `index.html`: encabezado "Advanced Work in Progress" → **"Working Progress"** (texto elegido por Javier).
- `progress.json`: `Progress-Three` renombrado a *"Measuring Alternative Outsourcing Contracts: Tax and Labor
  Implications"* (mismos coautores y subtitle); nuevo `Progress-Four` *"Wage Spillovers and Collective Bargaining"*
  (Hsu Rocha, Damian Vergara). **Todos los work in progress van sin abstract** (`text: ""`).
- `Progress-Three` (Outsourcing): coautores → **solo Rafael Bressan** (sin website).
- **Work in progress pasa a lista simple** (sin acordeón), como la página de Damian Vergara: `main.js`, `index.html`
  (`<ul id="listProgress">`), `style.css` (bloque `Work in Progress`). Cache-busting subido a `?v=20261106`.
- CV: el commit `359c5e7` (ya pusheado) reemplazó los CV viejos por `files/home/Feinmann_CV.pdf` (+ `.docx`).

### 2026-12-29 — Correcciones de texto y dos eventos

- `index.html`: "the Sciences Po's" → "Sciences Po's"; "ENS Campus Jordan" → "ENS Campus Jourdan".
- `progress.json`: coautora "Ana Paula France" → "Ana Paula Franco".
- `wp.json`: `Papers-Two` suma el chip "IIPF Young Economists Award (2025)".
- `events.json`: nuevo seminario en Aix-Marseille School of Economics (2027-04-08, paper `TBD`);
  SkiPE 2027 pasa de `TBD` a *"Who Qualifies? ..."* (título completo).
