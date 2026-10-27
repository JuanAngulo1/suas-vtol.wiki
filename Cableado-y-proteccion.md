# Cableado y proteccion

## Supuestos

- ESC montados en cada gondola junto a su motor (fijos, no basculan). Solo las 3 fases cruzan la bisagra.
- Distancia de motor a motor delantero: 1550 mm (775 mm a cada lado del centro).
- Motor trasero a 300 mm del centro del fuselaje.
- Largos con 20 a 30 % extra por el recorrido. Pesos tipicos de cable de silicona.

## Cables

| Calibre | Para que / donde | Metros en el avion | Peso (g/m) | Peso total (g) |
|---|---|---|---|---|
| 8 AWG | Tronco: salida del PM08 a la PCB (47 A hover, hasta 175 A pico) | 1 | 95 | 95 |
| 10 AWG | Arnes paralelo de 3 baterias (ramales iguales de 15 cm) y lazo del arming plug | 2 | 62 | 124 |
| 12 AWG | PCB a cada ESC: 1.0 m a cada gondola delantera, 0.4 m a la cola (+ y -) | 5 | 41 | 205 |
| 14 AWG | Fases que cruzan la bisagra de la gondola (15 cm por fase, 3 motores) | 2 | 26 | 52 |
| 18 AWG | Entradas y salidas de los BEC y alimentacion de la Raspberry | 3 | 11 | 33 |
| Servo 20 AWG (3 hilos) | Servos de inclinacion (0.9 m c/u) y yaw (0.4 m) | 3 | 21 | 63 |
| Servo 22 AWG (3 hilos) | Senal de los 3 ESC (sin hilo rojo), elevones (0.7 m c/u), liberacion (0.2 m c/u) | 4 | 15 | 60 |
| **Subtotal cables** | | | | **632** |

Caida de voltaje en el ramal delantero de 12 AWG: 0.15 V en hover (16 A), 0.55 V a 58 A.

## Proteccion y conectores

| Elemento | Especificacion | Donde | Cant. | Peso total (g) |
|---|---|---|---|---|
| Arming plug | Lazo XT90-S | Solo rama de motores | 1 | 20 |
| Conector XT90 (mitades) | Macho / hembra | Arnes paralelo y entrada PCB | 6 | 30 |
| Conector XT60 (pares) | 60 A | Uniones ala izq., ala der. y cola | 3 | 18 |
| Conector multipin de senales (pares) | MPX 6 pines o similar | Uniones ala izq., ala der. y cola | 3 | 15 |
| Fusible mini 10 A | Accion lenta | Entrada de cada UBEC 12A | 2 | 2 |
| Fusible mini 5 A | | Entrada del UBEC 5A | 1 | 1 |
| Portafusible mini | Para PCB | PCB de distribucion | 3 | 6 |
| Diodo TVS | Standoff 28 a 30 V, 3000 W o mas | Bus 6S en la PCB | 1 | 1 |
| Condensador ESC | 470 a 1000 uF, 35 V o mas, baja ESR | Entrada de cada ESC | 3 | 18 |
| Condensador bus de servos | 1000 a 2200 uF, 10 a 16 V | Bus 7.2 V y bus 6.0 V | 2 | 10 |
| PCB de distribucion | 2 capas, cobre 2 a 4 oz + barra de cobre | Fuselaje | 1 | 40 |
| Termoretractil, pasacables, amarres | | Todo el avion | 1 lote | 25 |
| **Subtotal** | | | | **186** |

**Total cableado y proteccion: 818 g (1.80 lb), aproximado.**

## Criterios

- **Sin fusible ni breaker en la rama de motores.** Si actua en vuelo, el avion cae. Los ESC tienen sus propias protecciones.
- **Fusibles en las ramas auxiliares.** Si un BEC hace corto, el fusible lo aisla y los motores siguen.
- **Sin diodos en serie en la potencia.** Un diodo de 0.5 V a 50 A disipa 25 W. Los XT90 ya evitan la polaridad invertida, y la Pixhawk 6C ya elige entre POWER1 y POWER2.
- **TVS en el bus 6S.** Absorbe picos por cables largos y por el freno del ESC trasero (necesario para plegar la helice).
- **Condensadores en la entrada de cada ESC** por los cables largos.
- **PCB:** por el bus de motores pasan hasta 175 A de pico. No depender solo de la pista: soldar barra de cobre o cable grueso encima. Dimensionar con IPC-2152 y probar con carga.

## Protecciones mecanicas

| Que | Por que |
|---|---|
| Pasacables de goma donde los cables crucen fibra de carbono | El carbono corta el aislante y conduce: corto |
| Termoretractil en toda soldadura | Evitar cortos |
| Cables sujetos cada pocos centimetros | La vibracion rompe soldaduras |
| Trenzar los pares de potencia | Menos ruido magnetico en la brujula |
| Potencia lejos del GPS y la Pixhawk | Misma razon |
| Etiquetas de color en los dos UBEC | No confundir 7.2 V con 6.0 V |

## Protecciones por software (ArduPilot)

| Proteccion | Parametro | Accion |
|---|---|---|
| Bateria baja | BATT_LOW_VOLT + BATT_FS_LOW_ACT | RTL |
| Bateria critica | BATT_CRT_VOLT + BATT_FS_CRT_ACT | Aterrizar |
| Perdida de RC | THR_FAILSAFE | RTL |
| Perdida de GCS | FS_GCS_ENABL | RTL |
| Geocerca | FENCE_* | Poligono del campo + 46 a 122 m |
| Terminacion de vuelo | AFS_* | Desde el radio y desde la GCS |
