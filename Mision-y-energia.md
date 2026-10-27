# Mision y energia

## Supuestos

Los mismos de [[Presupuesto de potencia por componente]], mas:

| Parametro | Valor |
|---|---|
| Vuelta | 3.22 km a 18 m/s, +10 % por giros = 3.28 min |
| Mapeo | Camara IMX296 + lente 6 mm a 50 m: 10 pasadas, unas 360 fotos, 5 min |
| Energia disponible | 3 x 99.9 Wh x 0.8 = 240 Wh |

## Fases de la mision (7 vueltas)

| # | Fase | Potencia | Tiempo | Energia |
|---|---|---|---|---|
| 1 | En tierra con bateria conectada | 18 W | 5.0 min | 1.5 Wh |
| 2 | Armado en tierra | 79 W | 0.5 min | 0.7 Wh |
| 3 | Despegue y subida vertical a 40 m | 1389 W | 0.3 min | 6.9 Wh |
| 4 | Transicion a avion | 1350 W | 0.25 min | 5.6 Wh |
| 5 | Subida como avion | 572 W | 0.5 min | 4.8 Wh |
| 6 | 7 vueltas de waypoints | 313 W | 23.0 min | 119.7 Wh |
| 7 | Mapeo | 279 W | 5.0 min | 23.3 Wh |
| 8 | Busqueda, deteccion y 2 entregas | 279 W | 3.0 min | 14.0 Wh |
| 9 | Regreso a la pista | 313 W | 1.0 min | 5.2 Wh |
| 10 | Transicion a dron | 1350 W | 0.25 min | 5.6 Wh |
| 11 | Bajada vertical y aterrizaje | 1126 W | 0.75 min | 14.1 Wh |
| | **Total** | | **39.5 min** | **201.4 Wh** |

Margen de energia: (240 - 201.4) / 240 = 16 %.

## Numero de vueltas

| Vueltas | Energia | Margen | Tiempo con bateria conectada | Tiempo libre de los 45 min |
|---|---|---|---|---|
| 5 | 167.2 Wh | 30 % | 32.9 min | 12.1 min |
| 6 | 184.3 Wh | 23 % | 36.2 min | 8.8 min |
| 7 | 201.4 Wh | 16 % | 39.5 min | 5.5 min |
| 8 | 218.5 Wh | 9 % | 42.8 min | 2.2 min |

El tiempo libre es lo que queda para desempacar y armar antes de conectar la bateria, despejar la pista y entregar la USB.

## Conclusiones

1. Plan: **7 vueltas**, con 6 de respaldo si el montaje toma mas de 5 min en los ensayos.
2. El hover dura unos 1.5 min pero consume cerca de 20 % de la energia (39 Wh).
3. El limite real es el tiempo, no la energia.
4. El parametro mas sensible es el **L/D**: con L/D = 8 el crucero sube 25 % y 7 vueltas ya no alcanzan. Medirlo en el primer vuelo.

## Puntos por vueltas

| Vueltas | Puntos (200 x (N/10)^2) |
|---|---|
| 5 | 50 |
| 6 | 72 |
| 7 | 98 |
| 8 | 128 |
