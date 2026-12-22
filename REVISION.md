# Qué se revisó y qué se corrigió

Resumen de las revisiones de este proyecto. La primera versión es del 4 y 5 de noviembre de 2026 y la última revisión, del 22 de diciembre. Las cifras salen de los datos y de los controles del repo.

## Qué se revisó

- **Totales contra la fuente:** 13 cifras contra los boletines técnicos del DANE, con diferencias entre 0,0 % y 0,46 % ([`control_vs_boletin.csv`](datos/agregados/control_vs_boletin.csv)).
- **Lectura de los archivos:** los CSV contra los archivos de Stata del mismo .zip. Los 93 meses cuadran al centavo (`scripts/verificar_con_dta.py`).
- **Cifras del README:** cada una contra los datos publicados, en español y en inglés (`tests/test_readme_cifras.py`).
- **Reserva del DANE:** ninguna fila publicada sale de menos de 3 registros, y restar un archivo de otro tampoco deja ver 1 o 2 envíos (`scripts/revisar_restas.py`, 12 restas).
- **Flujos de n8n:** de punta a punta, con datos reales y ficticios. Una corrección con un número inventado no se publicó.
- **Copia limpia:** clonar el repo, correr las pruebas y cargar la muestra ficticia.

## Lo que traen los archivos del DANE y no está documentado

| Qué | Cuánto | Qué se hizo |
|---|---|---|
| Los CSV no tienen un solo formato | 41 de 93 meses separan con «,» y punto decimal; 52, con «;», coma decimal y punto de miles | Se detecta el separador y un lector propio lee los números |
| El .zip de febrero de 2026 trae metidos agosto y septiembre | US$9.877,3 millones contados dos veces (2026 quedaría 23 % inflado) | Solo se lee el primer nivel de cada mes. Una regla falla si un mes se repite |
| El código numérico de país cambia (Estados Unidos: 249 en 2019 y 840 en 2026) | Todos los años | Se usa el código ISO de 3 letras |
| País de destino vacío o dudoso | 8,1 % del valor en 2022 y 32,9 % en 2024 | Control `control_pais_dudoso`. Los meses con 1 % o más no llevan lista de destinos en el resumen |
| La vía de transporte cambia de código desde 2022 | Sin modo claro: 0,0 % en 2021 y 53,7 % en 2023 | Control `control_via`. Los modos solo se comparan entre 2019 y 2021 |
| Departamento «0» | Todo es petróleo (capítulo 27) | Se etiqueta «Petróleo y derivados (sin departamento)» |

## Errores que se encontraron y se corrigieron

| Error | Corrección |
|---|---|
| **El README decía que el oro subió «por precio, no por volumen».** El cálculo usaba todo el capítulo 71 (oro, piedras y joyas). En 2026 el oro en bruto es el 96,4 % del valor de ese capítulo, pero solo el 21,1 % de los kilos (22-dic) | Vista `a_oro_bruto`, solo con la subpartida 7108120000. De enero a septiembre, de 2025 a 2026: precio por kilo +49,6 %, cantidad +30,1 %, valor +94,7 %. El oro aporta 7,9 puntos; los 8,0 de antes eran del capítulo completo |
| Las capturas de destinos y productos decían «(2026)», pero suman de 2019 a septiembre de 2026 (22-dic) | Título corregido y explicado en el README |
| 56 filas comparaban contra un año que no era el anterior, porque ese país no había comprado nada en el medio | La variación solo sale si la fila anterior es el año inmediatamente anterior. Con prueba |
| El README decía «petróleo, carbón y oro» en una cifra que también suma otros minerales, como el níquel | Dice «minería y energía», en los dos idiomas y en la gráfica |
| Un capítulo que caía a cero desaparecía de la contribución al crecimiento | Sale con su caída y la suma da la variación total. Con prueba |
| La validación devolvía `NaN` en las cifras sin dato y n8n la rechazaba | Devuelve `null`. Con prueba |
| La IA local decía que un producto «no tuvo exportaciones» cuando el valor se redondeaba a 0,0 | Ya no recibe valores menores a US$0,05 millones y el control rechaza esa frase |

## La reserva del DANE

La primera versión tenía filas armadas con 1 o 2 registros. Ahora esas filas pasan a «Otros» o no se publican, y si un mínimo es menor que 3 el pipeline no exporta nada. El detalle de cada archivo está en [`reserva.csv`](datos/agregados/reserva.csv).

También se podía llegar a un solo envío restando dos archivos. Por eso el capítulo del arancel quedó solo en la tabla de logística, y cada tabla manda a «Otros» lo que haga falta para que ninguna resta deje 1 o 2 registros. Así quedaron las tablas de Power BI:

| Tabla | Una fila por | Filas | Valor en «Otros» |
|---|---|---|---|
| `destinos` | mes y país | 10.990 | 0,5 % |
| `departamentos` | mes y departamento | 2.504 | 0,7 % |
| `logistica` | mes, vía y capítulo | 32.425 | 0,2 % |

## Qué falta

- **Tablero:** que las páginas 2 a 4 abran en 2026 o digan el periodo, y que la de productos muestre el precio por kilo del oro en bruto. Hoy muestra el del capítulo 71.
- **Boletín de 2021:** se comparó aparte (US$41.224,0 millones en el boletín y 41.390,0 en el cálculo, 0,4 % más). Falta sumarlo a la tabla del cuadre.
- **Importaciones:** esta versión solo trae exportaciones. El esquema ya está preparado; faltan los archivos.
- **Control de la IA:** revisa los números, no el sentido de las frases. Por eso cada resumen lo aprueba una persona.
