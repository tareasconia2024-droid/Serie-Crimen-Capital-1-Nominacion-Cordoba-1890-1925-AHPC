# AHPC – Índice Serie Crimen Capital (1890–1925)

Aplicación web Flask para consultar el inventario de expedientes del  
**Archivo Histórico de la Provincia de Córdoba**  
Serie Crimen Capital 1° Nominación · Poder Judicial · Juzgados del Crimen

---

## Estructura

```
app/
├── app.py               ← Servidor Flask (rutas, API, PDF)
├── ahpc_crimen.db       ← Base de datos SQLite (ya cargada)
├── requirements.txt
└── templates/
    ├── base.html
    ├── index.html
    ├── buscar.html
    ├── detalle.html
    └── estadisticas.html
```

---

## Instalación y uso

```bash
# 1. Instalar dependencias
pip install -r requirements.txt

# 2. Ejecutar
python app.py
```

Luego abrir: http://localhost:5001

---

## Funcionalidades

| Ruta | Descripción |
|------|-------------|
| `/` | Inicio con estadísticas generales |
| `/buscar` | Búsqueda por partes, causa, año, legajo o texto libre |
| `/detalle/<id>` | Ficha completa de un expediente |
| `/estadisticas` | Gráficos de causas, décadas y partes frecuentes |
| `/api/buscar` | API JSON con paginación (50 por página) |
| `/api/exportar-pdf` | Exporta resultados actuales a PDF |

---

## Carga de datos

La base de datos `ahpc_crimen.db` fue generada a partir del Excel original
`2_AHPC_PJ_Crimen1_Capital_1890a1925_Inventario_2025.xls`.

Contiene 3.430 expedientes con búsqueda de texto completo (FTS5).

Para regenerarla desde el Excel original, ejecutar:

```python
import pandas as pd, sqlite3
df = pd.read_excel('tu_archivo.xls', engine='xlrd', skiprows=4, header=None)
df.columns = ['n_inventario','fondo','subfondo','serie','anio','legajo','expediente','partes','causa']
df = df[df['partes'].notna() & (df['anio'].astype(str) != 'Año')]
df = df.reset_index(drop=True); df.index += 1; df.index.name = 'id'
conn = sqlite3.connect('ahpc_crimen.db')
df.to_sql('registros', conn, if_exists='replace', index=True)
conn.execute("CREATE VIRTUAL TABLE registros_fts USING fts5(partes, causa, content='registros', content_rowid='id')")
conn.execute("INSERT INTO registros_fts(rowid, partes, causa) SELECT id, partes, causa FROM registros")
conn.commit()
```
