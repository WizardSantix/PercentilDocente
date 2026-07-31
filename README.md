# Percentil de horas asignadas — Centro de Idiomas EAFIT

Herramienta para buscar un docente (de cualquier sede) y ver dónde queda
su carga horaria semanal respecto al resto del Centro: percentil general,
percentil dentro de su grupo (Solo Niños y Jóvenes / Solo Adultos /
Ambos), y el desglose de esas horas por cada sede en la que dicta.

## Estructura

```
percentil-docente/
├── index.html         ← el front. No cambia casi nunca.
├── data/
│   └── data.json       ← la "base de datos". Esto es lo que actualizas cada semestre.
├── build_data.py        ← script que genera data.json a partir del Excel de Asignación Docente.
└── README.md
```

El front (`index.html`) carga `data/data.json` con `fetch()` en tiempo de
ejecución — nunca tiene los datos incrustados en el código. Eso significa
que puedes actualizar `data.json` sin tocar una sola línea de `index.html`.

## Publicarlo en GitHub Pages (una sola vez)

1. Crea un repositorio en GitHub (puede ser privado o público — si el Centro
   prefiere que los nombres/horas no sean públicos, créalo **privado** y
   activa GitHub Pages solo si tu plan de GitHub lo permite para repos
   privados; si no, usa un repo público sin datos sensibles, o revisa la
   sección "Privacidad" más abajo).
2. Sube esta carpeta completa:
   ```bash
   cd percentil-docente
   git init
   git add .
   git commit -m "Version inicial"
   git branch -M main
   git remote add origin https://github.com/<tu-usuario>/percentil-docente.git
   git push -u origin main
   ```
3. En GitHub: **Settings → Pages → Source → Deploy from branch → main → / (root)**.
4. En un par de minutos queda disponible en:
   `https://<tu-usuario>.github.io/percentil-docente/`

## Actualizar la base de datos (cada vez que cambie la asignación)

**Fuente de datos:** el export oficial "NI005 - Programación Académica" de
PeopleSoft (nombre típico de archivo: `EA_PROGRAMACION_ACADEMICA-XXXXXXXX.xlsx`).
Esta es la fuente más confiable porque viene directo del sistema académico,
no de una copia de trabajo.

1. Descarga el export de Programación Académica más reciente.
2. Corre el script (necesitas Python 3 y `openpyxl`):
   ```bash
   pip install openpyxl --break-system-packages   # solo la primera vez
   python3 build_data.py "EA_PROGRAMACION_ACADEMICA-XXXXXXXX.xlsx"
   ```
3. Esto reescribe `data/data.json`. El script:
   - Ignora clases sin docente asignado (vacantes).
   - Deduplica clases cuyo horario quedó partido en varios tramos de fecha
     (para no contar las mismas horas semanales dos veces).
   - Clasifica cada docente como Solo NyJ / Solo Adultos / Ambos usando el
     campo "Nombre de la sesión" del export (más confiable que adivinar
     por el nombre del curso).
4. Sube el cambio:
   ```bash
   git add data/data.json
   git commit -m "Actualiza datos — semestre 2026-2"
   git push
   ```
5. Listo — la página publicada se actualiza sola (GitHub Pages sirve
   siempre el contenido más reciente de `main`).

### Si PeopleSoft cambia el formato del export

Las columnas se referencian por posición (número de columna) en el
diccionario `COL` al inicio de `build_data.py`. Si un día el export trae
columnas en otro orden, ajusta esos números ahí — el resto del script no
necesita cambios.

## Privacidad

`data.json` contiene nombres completos y horas asignadas de cada
docente. Si el repositorio es público, esa información es pública.
Opciones si te preocupa:
- Usar un repo **privado** + GitHub Pages con un plan que lo soporte, o
- Publicar solo internamente (por ejemplo, servir estos mismos archivos
  desde OneDrive/SharePoint del Centro en vez de GitHub Pages — el
  `index.html` funciona igual, solo cambia dónde vive `data.json`), o
- Anonimizar (quitar apellidos, usar solo iniciales) antes de subir si
  el uso previsto no requiere identificar a cada persona.

## Personalización rápida

- Colores y tipografía: variables CSS al inicio de `index.html` (bloque `:root`).
- Método de clasificación NyJ/Adultos/Ambos: función `classify_session()`
  en `build_data.py` (usa el campo "Nombre de la sesión").
- Qué cuenta como "horas": función `duration_hours()` en `build_data.py`
  (hoy es `(Hora Fin − Hora Inicio) × N días`, sumado en todas las sedes,
  deduplicando tramos de fecha repetidos de una misma clase).
