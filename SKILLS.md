---
name: lead-generator
description: Generate qualified B2B leads by scraping Google Maps via Apify REST API. Use this skill whenever the user asks to generate leads, find businesses, scrape Google Maps, build a prospect list, or create a lead list for a specific niche/location. Handles the full workflow: reading the API token from .env, launching the Actor via REST API, polling for completion, filtering by city and category, deduplicating, prioritizing by rating/reviews, and ALWAYS outputting a clean CSV file ready to import into a CRM. Trigger this even when users phrase it casually like "necesito clientes potenciales", "buscá negocios en [zona]", "armá una lista de [nicho]", or "prospectame [categoría]".
---

# Lead Generator — Apify REST API

Sistema de generación de leads B2B usando Claude Code + Apify REST API directamente.
**Sin MCP. Sin dependencias externas. Solo la API.**

## Qué hace este skill

Dado un nicho y una ubicación:

1. Lee el `APIFY_TOKEN` del archivo `.env` de AIGrowth
2. Lanza el Actor `compass/crawler-google-places` vía REST API
3. Hace polling hasta que el run termina
4. Descarga el dataset JSON
5. Filtra, deduplica y prioriza los resultados
6. **SIEMPRE genera un CSV en `salidas/leads/`**

---

## Paso 0 — Leer el token de Apify

El token está en:
```
c:/Users/Admin/Desktop/⠀/'/Proyectos/Office-Control/AIGrowth/.env
```

Leer el archivo y extraer la línea `APIFY_TOKEN=...`. Guardar el valor como variable para usar en todos los pasos siguientes.

Si el archivo no existe o el token está vacío, avisar al usuario y detenerse.

---

## Paso 1 — Recolectar parámetros

Del mensaje del usuario, extraer:

- **Nicho** (ej: "hoteles", "estudios contables", "clínicas dentales")
- **Ubicaciones** (ej: "Bariloche" o lista de barrios)
- **Cantidad de leads** (default: 100 si no especifica)
- **Filtros opcionales:**
  - Rating mínimo (default: 3.5)
  - Reviews mínimas (default: 5)
  - Exclusiones de categorías

Si el nicho o la ubicación no están claros, preguntar antes de ejecutar.

**Inferir y guardar:**
- `country_code` (ej: "AR", "UY", "MX")
- `target_city_keyword` — palabra clave para filtrar ciudad (ej: "bariloche", "cordoba", "palermo") en minúsculas y sin tildes

---

## Paso 2 — Construir el input del Actor

Armar múltiples queries combinando nicho + ubicación. Ejemplo:

```json
{
  "searchStringsArray": [
    "hoteles Bariloche",
    "alojamiento Bariloche"
  ],
  "maxCrawledPlacesPerSearch": 60,
  "language": "es",
  "includeOpeningHours": false,
  "includeReviews": false,
  "includePeopleAlsoSearch": false,
  "exportPlaceUrls": true
}
```

**Cálculo de `maxCrawledPlacesPerSearch`:**
`ceil(cantidad_total / len(searchStringsArray)) + 20`

El +20 compensa duplicados y resultados fuera de área.

**Idioma:** `es` para países hispanos, `pt` para Brasil, `en` para angloparlantes.

---

## Paso 3 — Lanzar el Actor vía REST API

Generar y ejecutar un script Python que haga todo el flujo: lanzar, polling, descarga y procesamiento.

**Guarda el script en `c:/tmp/run_apify_leads.py`** y ejecutarlo con `py -3 c:/tmp/run_apify_leads.py`.

### Template del script Python:

```python
# -*- coding: utf-8 -*-
import sys, json, time, csv, re, unicodedata
sys.stdout.reconfigure(encoding='utf-8')
import urllib.request, urllib.parse

TOKEN = "REEMPLAZAR_CON_TOKEN"
ACTOR = "compass~crawler-google-places"

INPUT = {
    "searchStringsArray": ["REEMPLAZAR"],
    "maxCrawledPlacesPerSearch": 60,
    "language": "es",
    "includeOpeningHours": False,
    "includeReviews": False,
    "includePeopleAlsoSearch": False,
    "exportPlaceUrls": True
}

TARGET_CITY_KEYWORD = "REEMPLAZAR"   # ej: "bariloche" — sin tildes, minúsculas
RATING_MIN = 3.5
REVIEWS_MIN = 5
OUT_PATH = "REEMPLAZAR"              # ruta absoluta del CSV de salida

CATEGORIAS_EXCLUIDAS = {
    'bar', 'pizzería', 'pizzeria', 'restaurante', 'restaurant',
    'boutique', 'supermercado', 'farmacia', 'tienda', 'cafetería',
    'cafe', 'agencia de visitas turísticas'
}

def norm(s):
    """Quita tildes y pasa a minúsculas para comparación."""
    return ''.join(
        c for c in unicodedata.normalize('NFD', s.lower())
        if unicodedata.category(c) != 'Mn'
    )

def api(path, method='GET', body=None):
    url = f"https://api.apify.com/v2/{path}?token={TOKEN}"
    data = json.dumps(body).encode() if body else None
    headers = {'Content-Type': 'application/json'} if data else {}
    req = urllib.request.Request(url, data=data, headers=headers, method=method)
    with urllib.request.urlopen(req) as r:
        return json.loads(r.read())

# 1. Lanzar run
print("Lanzando Actor...")
run = api(f"acts/{ACTOR}/runs", method='POST', body=INPUT)['data']
run_id = run['id']
print(f"Run ID: {run_id} — esperando resultados...")

# 2. Polling
while True:
    time.sleep(15)
    status = api(f"actor-runs/{run_id}")['data']['status']
    print(f"  Estado: {status}")
    if status == 'SUCCEEDED':
        break
    if status in ('FAILED', 'ABORTED', 'TIMED-OUT'):
        print(f"ERROR: el run terminó con estado {status}")
        sys.exit(1)

# 3. Descargar dataset
dataset_id = api(f"actor-runs/{run_id}")['data']['defaultDatasetId']
items = api(f"datasets/{dataset_id}/items&format=json&limit=2000")['items']
print(f"Descargados {len(items)} resultados crudos")

# 4. Filtrar
def normalizar_tel(tel):
    if not tel: return None
    return re.sub(r'[\s\-\(\)\+]', '', str(tel))

def es_ciudad(item):
    city = norm(item.get('city') or '')
    addr = norm(item.get('address') or '')
    kw = norm(TARGET_CITY_KEYWORD)
    return kw in city or kw in addr

def prioridad(rating, reviews):
    if rating is not None and reviews is not None:
        if rating >= 4.5 and reviews >= 50: return 'Alta'
        if rating >= 4.0 and reviews >= 20: return 'Media'
    return 'Baja'

stats = {'total': len(items), 'otra_ciudad': 0, 'sin_tel': 0,
         'cat_invalida': 0, 'rating_bajo': 0, 'duplicados': 0}

filtrados = []
for item in items:
    if not es_ciudad(item):
        stats['otra_ciudad'] += 1; continue
    if not item.get('phone') and not item.get('phoneUnformatted'):
        stats['sin_tel'] += 1; continue
    cat = norm(item.get('categoryName') or '')
    if cat in {norm(c) for c in CATEGORIAS_EXCLUIDAS}:
        stats['cat_invalida'] += 1; continue
    rat = item.get('totalScore')
    rev = item.get('reviewsCount') or 0
    if (rat is not None and rat < RATING_MIN) or rev < REVIEWS_MIN:
        stats['rating_bajo'] += 1; continue
    filtrados.append(item)

# Dedup por teléfono
seen = {}
for item in filtrados:
    tel_norm = normalizar_tel(item.get('phone') or item.get('phoneUnformatted'))
    if tel_norm in seen:
        if (item.get('reviewsCount') or 0) > (seen[tel_norm].get('reviewsCount') or 0):
            seen[tel_norm] = item
        stats['duplicados'] += 1
    else:
        seen[tel_norm] = item

leads = sorted(seen.values(),
               key=lambda x: (x.get('totalScore') or 0, x.get('reviewsCount') or 0),
               reverse=True)

# 5. Escribir CSV
import os
os.makedirs(os.path.dirname(OUT_PATH), exist_ok=True)
with open(OUT_PATH, 'w', newline='', encoding='utf-8-sig') as f:
    w = csv.writer(f, delimiter=';', quoting=csv.QUOTE_MINIMAL)
    w.writerow(['nombre','categoria','telefono','email','website',
                'direccion','barrio','ciudad','rating','reviews',
                'prioridad','estado','notas','google_maps_url'])
    for item in leads:
        rat = item.get('totalScore')
        rev = item.get('reviewsCount') or 0
        notas = []
        if item.get('hotelStars'): notas.append(f"{item['hotelStars']} estrellas")
        if rev >= 200: notas.append('Alto volumen de reviews')
        if rat and rat < 3.8 and rev > 50: notas.append('Rating bajo con muchas reseñas')
        if item.get('temporarilyClosed'): notas.append('Temporalmente cerrado')
        w.writerow([
            item.get('title',''),
            item.get('categoryName',''),
            item.get('phone') or item.get('phoneUnformatted') or '',
            '',
            item.get('website') or '',
            item.get('address') or '',
            item.get('neighborhood') or '',
            item.get('city') or '',
            rat if rat is not None else '',
            rev,
            prioridad(rat, rev),
            'Nuevo',
            '; '.join(notas),
            item.get('url') or ''
        ])

from collections import Counter
prios = Counter(prioridad(i.get('totalScore'), i.get('reviewsCount') or 0) for i in leads)

print(f"\n=== RESUMEN ===")
print(f"Total scrapeado:     {stats['total']}")
print(f"Otra ciudad:         {stats['otra_ciudad']}")
print(f"Sin teléfono:        {stats['sin_tel']}")
print(f"Categoría inválida:  {stats['cat_invalida']}")
print(f"Rating/reviews bajo: {stats['rating_bajo']}")
print(f"Duplicados:          {stats['duplicados']}")
print(f"LEADS VÁLIDOS:       {len(leads)}")
print(f"  Alta: {prios['Alta']}  Media: {prios['Media']}  Baja: {prios['Baja']}")
print(f"\nCSV guardado en: {OUT_PATH}")
```

---

## Paso 4 — Ejecutar el script

Antes de ejecutar, reemplazar en el template:
- `TOKEN` → el valor leído del `.env`
- `INPUT["searchStringsArray"]` → las queries del Paso 2
- `INPUT["maxCrawledPlacesPerSearch"]` → el valor calculado
- `TARGET_CITY_KEYWORD` → keyword de ciudad en minúsculas sin tildes
- `OUT_PATH` → ruta absoluta del CSV de salida

Ejecutar con:
```
py -3 c:/tmp/run_apify_leads.py
```

El script imprime el estado del polling y el resumen final.

---

## Paso 5 — Resumen al usuario

Después de que el script termine, presentar al usuario:

```
✓ CSV generado: salidas/leads/leads_[nicho]_[zona]_[fecha].csv

Resumen:
- Total scrapeado: X
- Descartados (otra ciudad): A
- Descartados (sin teléfono): B
- Descartados (categoría): C
- Descartados (rating/reviews bajo): D
- Duplicados: E
- Leads válidos finales: Y (Alta: N / Media: N / Baja: N)
```

---

## Convenciones de nombre del CSV

**Carpeta:** `salidas/leads/` (relativa al directorio de trabajo del proyecto)

**Nombre:** `leads_[nicho-slug]_[zona-slug]_[YYYY-MM-DD].csv`

Ejemplos:
- `leads_hoteles_bariloche_2026-04-27.csv`
- `leads_estudios-contables_palermo-ba_2026-04-27.csv`

Si el archivo ya existe, agregar `_HH-MM` al nombre.

---

## Manejo de errores frecuentes

| Error | Causa | Solución |
|---|---|---|
| `FAILED` en el run | Input inválido o cuota excedida | Reducir volumen; verificar token en apify.com |
| 0 leads tras filtros | City keyword demasiado estricto | Ampliar keyword o revisar campo `city` en los datos crudos |
| `UnicodeEncodeError` en print | Terminal sin UTF-8 | El template ya incluye `sys.stdout.reconfigure(encoding='utf-8')` |
| CSV todo en una columna en Excel | Usar `;` como delimiter | El template ya usa `delimiter=';'` |
| Leads de otras ciudades | Keyword no matchea | Revisar exactamente cómo aparece la ciudad en los datos con un `print(item.get('city'))` de los primeros 5 items |

---

## Límites de memoria de Apify

- Máximo total: 8192 MB
- Por run: 4096 MB por defecto
- → **Máximo 2 runs simultáneos**

Si necesitás scraping de múltiples ciudades, lanzarlas **secuencialmente** (esperar que una termine antes de lanzar la siguiente).

---

## Checklist antes de terminar

- [ ] Token leído del `.env` (no hardcodeado en el historial)
- [ ] Script generado en `c:/tmp/run_apify_leads.py`
- [ ] Script ejecutado con `py -3`
- [ ] CSV existe en `salidas/leads/`
- [ ] CSV usa `;` como separador y encoding UTF-8 BOM
- [ ] Resumen presentado al usuario con contadores
