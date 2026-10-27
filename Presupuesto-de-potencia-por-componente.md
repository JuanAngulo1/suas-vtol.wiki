# Presupuesto de potencia por componente

## Supuestos

| Parametro | Valor | Origen |
|---|---|---|
| Masa total | 7.41 kg (16.3 lb, 3 baterias) | Objetivo de diseno |
| Densidad del aire (Tulsa, 43 C, 210 m) | 1.088 kg/m3 | Calculado |
| Motor + helice | T-Motor AT4120 KV500 + APC 16x8 | Tabla del fabricante corregida por densidad |
| Voltaje de bateria bajo carga | 21 V | Supuesto |
| Eficiencia regulador PM08 (bus avionica) | 88 % | Supuesto |
| Eficiencia de los UBEC | 90 % | Supuesto |
| Crucero | 18 m/s, L/D = 10, eficiencia helice x motor = 0.51, +10 % por giros | Supuesto |
| Mapeo y busqueda | 15 m/s, +15 % por giros | Supuesto |

Los consumos de avionica, Raspberry y servos son valores tipicos estimados. Reemplazarlos por mediciones cuando esten las pruebas de banco.

## Estados de vuelo

| Estado | Descripcion |
|---|---|
| Tierra | Bateria conectada, desarmado, todo encendido |
| Hover | Dron quieto en el aire |
| Subida vertical | Dron subiendo a 2.5 m/s |
| Transicion | Paso de dron a avion o al reves |
| Subida avion | Avion subiendo a 2 m/s |
| Crucero | Avion a 18 m/s en las vueltas |
| Mapeo | Avion a 15 m/s tomando fotos y detectando |
| Bajada vertical | Dron bajando a 1.5 m/s |

## 1. Motores (cada uno, incluye su ESC, a 21 V)

| Estado | Motor delantero izq. (W) | Motor delantero der. (W) | Motor trasero (W) | Corriente por motor delantero (A) | Corriente motor trasero (A) |
|---|---|---|---|---|---|
| Tierra | 0 | 0 | 0 | 0.0 | 0.0 |
| Hover | 394.7 | 394.7 | 394.7 | 18.8 | 18.8 |
| Subida vertical | 451.6 | 451.6 | 451.6 | 21.5 | 21.5 |
| Transicion | 434.4 | 434.4 | 434.4 | 20.7 | 20.7 |
| Subida avion | 271.0 | 271.0 | 0 | 12.9 | 0.0 |
| Crucero | 141.0 | 141.0 | 0 | 6.7 | 0.0 |
| Mapeo | 123.0 | 123.0 | 0 | 5.9 | 0.0 |
| Bajada vertical | 364.0 | 364.0 | 364.0 | 17.3 | 17.3 |
| Maximo (100 %, Tulsa) | 1249 | 1249 | 1249 | 58.1 | 58.1 |

En transicion se supone reparto igual entre los 3 motores; en la realidad los delanteros cargan mas. Confirmar con los logs.

## 2. Corriente por unidad de cada componente (A)

| Componente | Cant. | Voltaje (V) | Tierra | Hover | Transicion | Crucero | Mapeo |
|---|---|---|---|---|---|---|---|
| Pixhawk 6C | 1 | 5.3 | 0.30 | 0.30 | 0.30 | 0.30 | 0.30 |
| GPS M10 | 1 | 5.3 | 0.10 | 0.10 | 0.10 | 0.10 | 0.10 |
| SiK V3 (aire) | 1 | 5.3 | 0.10 | 0.10 | 0.10 | 0.10 | 0.10 |
| RP3 V2 | 1 | 5.3 | 0.06 | 0.06 | 0.06 | 0.06 | 0.06 |
| TF02-Pro | 1 | 5.3 | 0.20 | 0.20 | 0.20 | 0.20 | 0.20 |
| MS4525DO | 1 | 5.3 | 0.003 | 0.003 | 0.003 | 0.003 | 0.003 |
| Remote ID | 1 | 5.3 | 0.15 | 0.15 | 0.15 | 0.15 | 0.15 |
| Raspberry Pi 5 | 1 | 5.2 | 0.80 | 2.00 | 2.00 | 2.00 | 2.50 |
| Alfa AWUS036ACH | 1 | 5.2 | 0.60 | 0.60 | 0.60 | 0.60 | 0.60 |
| Camara IMX296 | 1 | 5.2 | 0.20 | 0.20 | 0.20 | 0.20 | 0.20 |
| Ventilador Raspberry | 1 | 5.2 | 0.10 | 0.10 | 0.10 | 0.10 | 0.10 |
| RDS3235 inclinacion | 2 | 7.2 | 0.05 | 0.30 | 1.00 | 0.20 | 0.20 |
| BLS-HV7132MG yaw | 1 | 7.2 | 0.05 | 0.60 | 0.50 | 0.05 | 0.05 |
| PDI-6221MG elevon | 2 | 6.0 | 0.02 | 0.10 | 0.30 | 0.30 | 0.30 |
| PDI-6208MG liberacion | 2 | 6.0 | 0.01 | 0.01 | 0.01 | 0.01 | 0.01 |

Liberacion: al abrir, un servo pide 1 A durante 1 s. Energia despreciable.
Corriente de bloqueo: RDS3235 2.3 A (fabricante); BLS-HV7132MG no publicada.

## 3. Potencia total por componente (W) = cantidad x voltaje x corriente

| Componente | Cant. | Tierra | Hover | Transicion | Crucero | Mapeo |
|---|---|---|---|---|---|---|
| Pixhawk 6C | 1 | 1.59 | 1.59 | 1.59 | 1.59 | 1.59 |
| GPS M10 | 1 | 0.53 | 0.53 | 0.53 | 0.53 | 0.53 |
| SiK V3 (aire) | 1 | 0.53 | 0.53 | 0.53 | 0.53 | 0.53 |
| RP3 V2 | 1 | 0.32 | 0.32 | 0.32 | 0.32 | 0.32 |
| TF02-Pro | 1 | 1.06 | 1.06 | 1.06 | 1.06 | 1.06 |
| MS4525DO | 1 | 0.02 | 0.02 | 0.02 | 0.02 | 0.02 |
| Remote ID | 1 | 0.80 | 0.80 | 0.80 | 0.80 | 0.80 |
| **Subtotal bus avionica 5.3 V** | | **4.84** | **4.84** | **4.84** | **4.84** | **4.84** |
| Raspberry Pi 5 | 1 | 4.16 | 10.40 | 10.40 | 10.40 | 13.00 |
| Alfa AWUS036ACH | 1 | 3.12 | 3.12 | 3.12 | 3.12 | 3.12 |
| Camara IMX296 | 1 | 1.04 | 1.04 | 1.04 | 1.04 | 1.04 |
| Ventilador Raspberry | 1 | 0.52 | 0.52 | 0.52 | 0.52 | 0.52 |
| **Subtotal bus Raspberry 5.2 V** | | **8.84** | **15.08** | **15.08** | **15.08** | **17.68** |
| RDS3235 inclinacion | 2 | 0.72 | 4.32 | 14.40 | 2.88 | 2.88 |
| BLS-HV7132MG yaw | 1 | 0.36 | 4.32 | 3.60 | 0.36 | 0.36 |
| **Subtotal bus servos 7.2 V** | | **1.08** | **8.64** | **18.00** | **3.24** | **3.24** |
| PDI-6221MG elevon | 2 | 0.24 | 1.20 | 3.60 | 3.60 | 3.60 |
| PDI-6208MG liberacion | 2 | 0.12 | 0.12 | 0.12 | 0.12 | 0.12 |
| **Subtotal bus servos 6.0 V** | | **0.36** | **1.32** | **3.72** | **3.72** | **3.72** |
| Motor delantero izq. | 1 | 0 | 394.7 | 434.4 | 141.0 | 123.0 |
| Motor delantero der. | 1 | 0 | 394.7 | 434.4 | 141.0 | 123.0 |
| Motor trasero | 1 | 0 | 394.7 | 434.4 | 0 | 0 |
| **Subtotal motores (6S)** | | **0** | **1184.1** | **1303.2** | **282.0** | **246.0** |

## 4. Uso de cada regulador

| Regulador | Voltaje | Capacidad | Corriente maxima esperada | Uso |
|---|---|---|---|---|
| PM08 (2 salidas) | 5.3 V | 6 A | 0.91 A | 15 % |
| UBEC 5A (Raspberry) | 5.2 V | 5 A | 3.40 A (mapeo) | 68 % |
| UBEC 12A #1 (servos altos) | 7.2 V | 12 A | 2.50 A (transicion) | 21 % |
| UBEC 12A #2 (servos bajos) | 6.0 V | 12 A | 0.62 A (crucero) | 5 % |

Si se agrega el Raspberry Pi AI HAT+ (unos 0.5 A mas), el UBEC 5A sube a cerca de 78 %.

## 5. Total desde la bateria

Cada bus se divide por la eficiencia de su regulador (0.88 o 0.90). Los motores ya estan medidos a la entrada del ESC.

| Bus | Tierra (W) | Hover (W) | Transicion (W) | Crucero (W) | Mapeo (W) |
|---|---|---|---|---|---|
| Avionica (4.84 / 0.88) | 5.50 | 5.50 | 5.50 | 5.50 | 5.50 |
| Raspberry (/ 0.90) | 9.82 | 16.76 | 16.76 | 16.76 | 19.64 |
| Servos 7.2 V (/ 0.90) | 1.20 | 9.60 | 20.00 | 3.60 | 3.60 |
| Servos 6.0 V (/ 0.90) | 0.40 | 1.47 | 4.13 | 4.13 | 4.13 |
| Motores | 0 | 1184.1 | 1303.2 | 282.0 | 246.0 |
| **Total (W)** | **16.9** | **1217.4** | **1349.6** | **312.0** | **278.9** |
| **Corriente de bateria a 21 V (A)** | **0.8** | **58.0** | **64.3** | **14.9** | **13.3** |

Otros estados (total desde la bateria):

| Estado | Total (W) | Corriente (A) |
|---|---|---|
| Subida vertical | 1388 | 66.1 |
| Subida avion | 572 | 27.2 |
| Bajada vertical | 1125 | 53.6 |
