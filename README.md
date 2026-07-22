# Datathon Veraniega: Operación Chancla

Dataset sintético para una datathon de 3 horas sobre viajes de verano, maletas, turismo, cruceros y actividades.

## Contenido

| Archivo | Filas |
|---|---:|
| `01_paises_origen.csv` | 32 |
| `02_personas.csv` | 2,800 |
| `03_destinos.csv` | 64 |
| `04_viajes.csv` | 8,000 |
| `05_maletas.csv` | 9,245 |
| `06_items_maleta.csv` | 162 |
| `07_maleta_items.csv` | 85,894 |
| `08_actividades_viaje.csv` | 32,000 |
| `09_escalas_crucero.csv` | 3,499 |

Total aproximado de filas principales: 141,696.

## Relaciones recomendadas

- `paises_origen.id_pais_origen` 1 a n `personas.id_pais_origen`
- `personas.id_persona` 1 a n `viajes.id_persona`
- `destinos.id_destino` 1 a n `viajes.id_destino`
- `viajes.id_viaje` 1 a n `maletas.id_viaje`
- `maletas.id_maleta` 1 a n `maleta_items.id_maleta`
- `items_maleta.id_item` 1 a n `maleta_items.id_item`
- `viajes.id_viaje` 1 a n `actividades_viaje.id_viaje`
- `viajes.id_viaje` 1 a n `escalas_crucero.id_viaje`, filtrando viajes con `es_crucero = Sí`
