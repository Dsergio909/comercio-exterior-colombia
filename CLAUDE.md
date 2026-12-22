# comercio-exterior-colombia

Exportaciones de Colombia con los microdatos del DANE: carga y controles en SQL (DuckDB), tablero en Power BI y flujos de n8n con una IA local.

## Cómo se corre
```
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
.venv\Scripts\python scripts\pipeline.py todo      # carga, valida y exporta
.venv\Scripts\python scripts\graficas.py           # gráficas del README (necesita matplotlib)
.venv\Scripts\python scripts\servidor.py           # servidor que usa n8n (puerto 5688)
```

## Cómo se prueba
```
.venv\Scripts\python -m pytest                       # con datos ficticios
.venv\Scripts\python scripts\revisar_publicacion.py  # qué se publica y si cuadra con el boletín
```
Cada cifra del README tiene su prueba en `tests/test_readme_cifras.py`. Si cambia una cifra, se cambia en los dos idiomas.

## Qué no tocar
- **Los microdatos del DANE no se suben.** La licencia no permite volver a publicarlos. Van en `datos/crudos/` (ignorado). Se publican solo el código y los agregados.
- **Ninguna fila publicada sale de menos de 3 registros** (reserva del DANE). El pipeline no exporta nada si alguna no cumple.
- **Nada de NIT ni razón social.** El cargador no lee esas columnas.
- La fuente se cita siempre: «Fuente: DANE, www.dane.gov.co».
- La descarga del DANE tiene captcha y se hace a mano. n8n solo vigila la página y avisa.
- Puertos: n8n 5678 (broker 5698), pipeline 5688.
