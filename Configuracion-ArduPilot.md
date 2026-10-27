# Configuracion ArduPilot

Firmware: ArduPilot Plane en modo QuadPlane, tri-motor con inclinacion.

Esta pagina se va llenando a medida que se configure el avion. Anotar el valor final y la fecha.

## Puertos

| Puerto | Equipo | Parametros |
|---|---|---|
| TELEM1 | SiK V3 | SERIAL1_PROTOCOL = 2 (MAVLink2) |
| TELEM2 | Raspberry Pi 5 | SERIAL2_PROTOCOL = 2, SERIAL2_BAUD = 921 |
| TELEM3 | RP3 V2 (CRSF) | SERIAL3_PROTOCOL = 23 |
| GPS1 | GPS M10 | |
| GPS2 | TF02-Pro | SERIALx_PROTOCOL = 9, RNGFND1_TYPE = 27, RNGFND1_ORIENT = 25, RNGFND1_MAX = 13.5, RNGFND_LANDING = 1 |
| CAN1 | PM08-CAN | |
| CAN2 | Remote ID | |
| I2C | MS4525DO | ARSPD_TYPE (MS4525) |

Confirmar el numero de SERIALx de cada puerto en la documentacion de la Pixhawk 6C.

## Salidas

| Salida | Funcion |
|---|---|
| FMU (AUX) | 3 ESC (PWM, calibrar los 3) |
| MAIN (IO) | Servos de inclinacion, yaw, elevones (SERVOn_FUNCTION 77 y 78), liberacion |

- Inclinacion: ajustar SERVOn_MIN y SERVOn_MAX para que coincidan con 0 y 90 grados (RDS3235 gira 180 grados con 500 a 2500 us).
- Q_TILT_ENABLE, Q_TILT_MAX, Q_TILT_RATE_UP, Q_TILT_RATE_DN: por definir.
- Yaw en crucero por diferencia de empuje de los motores delanteros: probar primero en SITL.

## Transicion y velocidad

| Parametro | Valor | Nota |
|---|---|---|
| ARSPD_FBW_MIN | por definir | Velocidad minima como avion |
| Q_ASSIST_SPEED | por definir | |
| Q_LAND_FINAL_ALT | 6 m (por defecto) | Bajar a 3 o 4 m si se usa TFmini-S |

## Filtro de vibracion

INS_HNTCH_MODE = 1 (por acelerador), porque los AT75A no tienen DShot bidireccional.

## Failsafes

| Parametro | Valor |
|---|---|
| BATT_LOW_VOLT / BATT_FS_LOW_ACT | por definir / RTL |
| BATT_CRT_VOLT / BATT_FS_CRT_ACT | por definir / aterrizar |
| THR_FAILSAFE | RTL |
| FS_GCS_ENABL | activado |
| FENCE_* | poligono del campo, 46 a 122 m AGL |
| AFS_* | terminacion de vuelo desde radio y GCS |
| Q_M_SPIN_MAX | 0.95 (por defecto) |

## Camara

CAM_* para disparo por distancia desde la Pixhawk usando la entrada de disparo externo de la camara InnoMaker.
