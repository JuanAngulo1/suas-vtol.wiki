# Reglamento resumido (lo que afecta a electronica)

Fuente: handbook SUAS 2026 de RoboNation. Revisar la version vigente para la competencia que corresponda.

## Vuelo

| Regla | Valor |
|---|---|
| Altura permitida | 150 a 400 ft AGL (45.7 a 121.9 m). Solo se baja de 150 ft al despegar o aterrizar |
| Despegue exitoso | Por encima de 150 ft AGL |
| Waypoints | Pasar a menos de 100 ft (30.5 m); umbral configurado en el autopiloto |
| Vuelta | Hasta 15 waypoints, aprox. 2 millas (3.22 km) |
| Radio de giro | 150 ft (45.7 m) o menos |
| Angulo de subida y bajada | 20 grados |
| Pistas | Pista 1: 40 x 500 ft (VTOL y HTOL). Pista 2: 40 x 40 ft (solo VTOL) |
| Arboles en el area | Hasta 100 ft AGL (30 m) |
| Terreno | 633 a 748 ft MSL; pista a unos 690 ft MSL |
| Salirse del poligono o de la altura | Terminacion de la mision |

## Tiempo

| Regla | Valor |
|---|---|
| Tiempo de mision | 45 min, incluye montaje (no se puede encender nada antes) |
| Exceso de tiempo | -0.5 % de los puntos de demostracion por segundo |
| Desmontaje | 10 min |
| Cambio de baterias en mision | No permitido (salvo pausa por trafico o clima) |

## Puntaje relevante

| Tarea | Puntos | Formula |
|---|---|---|
| Vueltas | 200 | 200 x (N/10)^2 |
| Despegue y aterrizaje (al menos uno) | 20 | |
| Todos los despegues y aterrizajes autonomos | 30 | |
| Operadores | 200 | 200 x min(1, (4 - O)/2) |
| Peso | 50 | 50 x min(1, (35 - W)/20), W en lb |
| Volumen plegado | 50 / 25 / 10 | Personal / carry-on / check-in |
| Armado sin herramientas | 25 | En menos de 3 min, maximo 4 personas |
| Baterias de menos de 100 Wh cada una | 75 | Cada pack por separado |
| Mapa | 150 | Calidad tipo Google Maps, entregado en USB dentro del tiempo |
| Entregas | 2 x 100 | 20 sobrevive + 50 a menos de 50 ft + 30 objetivo correcto |

## Penalizaciones

| Falla | Penalizacion |
|---|---|
| Pieza que se cae en vuelo | -10 % por pieza |
| Choque o colision | -50 % |
| Operacion insegura | -50 % |
| Toma de control manual | Reinicia la vuelta |

## Requisitos del vehiculo (5.3)

- Peso maximo 35 lb.
- Registro FAA y numero visible en el avion.
- **Remote ID** con al menos ID unico y posicion.
- Piloto de seguridad con certificado TRUST.
- Diseno congelado al enviar el video de vuelo: no cambiar propulsion ni avionica, ni mas de 5 % de peso o tamano.
- Solo baterias (sin combustible). Baterias de color llamativo y removibles sin desarmar.
- **RTL o RTH autonomo y terminacion de vuelo**, activables por el piloto y por el operador de GCS.
- Las funciones de seguridad no pueden depender de internet ni de la nube.
- **Nadie cerca de las helices con bateria conectada.** El desarmado por software no basta: debe haber corte fisico.
- Operar hasta 110 F (43 C). Viento promedio en Tulsa en septiembre: 14 mph.

## Radiofrecuencia (5.3.12)

- Cumplir FCC. Los jueces usan 462 MHz.
- No hay gestion de espectro: cualquiera puede usar cualquier banda.
- Recomendado: cifrado, antenas direccionales, filtros, salto de frecuencia.
- **Obligatorio: no permitir conexiones invalidas** (que otro equipo se conecte a su autopiloto).

## Baterias (5.2.2)

- Entregar especificaciones, MSDS y procedimiento de disposicion del fabricante.
- Copia impresa en sitio.
- Bolsas LiPo safe.
- Inspeccion diaria (hinchazon, calor, fugas).
- Siempre alguien vigilando la carga.
- Bateria danada: en bolsa LiPo, dentro de un balde con arena.

## Seguridad en sitio (5.2)

- EPP: guantes, gafas, proteccion auditiva.
- Botiquin, extintor, listas de chequeo, radios.
