# SUAS VTOL - Electronica

Wiki del subsistema de electronica del VTOL tri-motor del equipo para la competencia SUAS (RoboNation).

## El avion en una linea

VTOL tri-motor basculante (dos motores delanteros que se inclinan de 0 a 90 grados y un motor trasero con servo de yaw), ala con dos elevones y cola en V fija. Vuela autonomo con ArduPilot (QuadPlane), mapea un area con una camara de obturador global y suelta dos cargas sobre objetivos detectados.

## Numeros clave

| Parametro | Valor |
|---|---|
| Masa objetivo | 7.41 kg (16.3 lb) con 3 baterias |
| Baterias | 3 x 6S 4500 mAh (99.9 Wh cada una) en paralelo |
| Energia usable | 240 Wh (80 % de 299.7 Wh) |
| Motores | 3 x T-Motor AT4120 KV500 + APC 16x8 |
| Potencia en hover | 1217 W (58 A) |
| Potencia en crucero | 312 W (15 A) a 18 m/s |
| Mision planeada | 7 vueltas: 201.4 Wh, 39.5 min con bateria conectada |

## Paginas

- [[Reglamento resumido]]: lo que afecta a electronica.
- [[Arquitectura de potencia]]: diagrama de buses y niveles de voltaje.
- [[Presupuesto de potencia por componente]]: corriente, voltaje y potencia de cada componente por estado de vuelo.
- [[Mision y energia]]: fases de la mision, tiempos y energia.
- [[Calculos de propulsion]]: empuje, potencia, helice, L/D y acelerador.
- [[Seleccion de componentes]]: que se escogio y por que.
- [[Cableado y proteccion]]: calibres, fusibles, TVS, arming plug.
- [[Comunicaciones]]: los tres enlaces de radio.
- [[Configuracion ArduPilot]]: parametros.
- [[Pruebas]]: registro de pruebas de banco y de vuelo.

## Convencion para los datos

Cada numero de esta wiki debe indicar su origen:

- **Fabricante**: sale de la hoja de datos o de la tienda.
- **Calculado**: sale de una formula o estimacion (ver supuestos de cada pagina).
- **Medido**: sale de una prueba propia (enlazar a [[Pruebas]]).

Cuando un valor calculado se mida, se actualiza y se cambia la etiqueta.
