# Comunicaciones

## Los tres enlaces

| Enlace | Avion | Tierra | Banda | Para que |
|---|---|---|---|---|
| Telemetria | SiK V3 -> Pixhawk TELEM1 | SiK V3 + cable N a RP-SMA + panel 900 MHz -> portatil (USB) | 900 MHz | Datos del avion y comandos: mision, modos, RTL, terminacion |
| Control manual | RP3 V2 -> Pixhawk TELEM3 (CRSF) | RadioMaster Boxer en manos del piloto | 2.4 GHz | Control manual y failsafes del piloto |
| Datos pesados | Alfa AWUS036ACH -> Raspberry (USB 2.0) | Alfa AWUS036ACH + 2 x APA-M25 -> portatil (USB) | 5 GHz fijo | Fotos, detecciones, video |

La Raspberry tambien se conecta por cable a la Pixhawk (TELEM2, solo TX/RX/GND) para sacar la posicion de cada foto y mandar las ordenes de liberacion.

En vuelo autonomo el avion lo mueve la Pixhawk siguiendo la mision. El radio del piloto sirve para tomar el control manual y activar failsafes. El reglamento exige que piloto y operador de GCS puedan activar RTL y terminacion: son dos caminos independientes.

## Distancias

| Caso | Distancia |
|---|---|
| Area de vuelo | 1.1 x 1.1 km |
| Distancia tipica GCS - avion | 1.2 km |
| Peor caso | 1.6 km |

### Telemetria (915 MHz)

$$FSPL = 20\log_{10}(d_{km}) + 20\log_{10}(f_{MHz}) + 32.44 = 95.8\ \text{dB a 1.6 km}$$

$$P_{rx} = 20 + 2 + 9 - 95.8 = -64.8\ \text{dBm}$$

Holybro da 300 a 500 m con antenas de fabrica (muy conservador). Con la panel de 9 dBi en tierra deberia alcanzar. Confirmar con prueba real a 1.5 km.

### Datos 5 GHz (con 1 APA-M25 de 10 dBi)

| Distancia | Senal recibida |
|---|---|
| 500 m | -66.7 dBm |
| 1 km | -72.7 dBm |
| 1.6 km | -76.8 dBm (al limite) |

Solo hace falta mientras se toman fotos sobre el area de busqueda. Con 2 APA-M25 se gana 3 dB.

## Configuracion

### SiK V3: NetID unico

Mission Planner: Initial Setup -> Optional Hardware -> SiK Radio -> Load Settings. Cambiar NetID (0 a 255, distinto al de fabrica), igual en los dos radios. Save Settings. Se puede bajar AIR_SPEED (por ejemplo a 32 kbps) para ganar alcance.

### Firma MAVLink 2

Mission Planner: Config -> MAVLink Signing. Generar clave y enviarla a la Pixhawk. La Pixhawk solo acepta comandos firmados. No cifra los datos, pero nadie mas puede comandar el avion.

### WiFi 5 GHz

- Canal fijo de 5 GHz (por ejemplo 149 a 165). Desactivar 2.4 GHz: si no, interfiere con el RP3 V2.
- Red con WPA2 (AES). Transferencia de fotos con rsync por SSH (cifrada y reanuda si se corta).
- Alfa en puerto USB 2.0 de la Raspberry: el USB 3.0 genera ruido cerca de 2.4 GHz y afecta GPS y receptor RC.
- Driver: el AWUS036ACH usa RTL8812AU; puede requerir driver aparte en la Raspberry. Probar apenas llegue. Alternativa: AWUS036ACHM (MediaTek, soportado en Linux).
- Raspberry Pi 5: `usb_max_current_enable=1` en `config.txt`.

## Antenas

- Avion: omnidireccionales (el avion gira). Tierra: direccionales (la GCS esta quieta).
- Polarizacion vertical en las dos puntas.
- Antenas de tierra en tripode, maximo 15 ft (4.6 m) por reglamento.
- No encender el SiK sin antena conectada.
- Separar las antenas del avion entre si al menos 10 a 15 cm.
- GPS lejos de la Raspberry y del Alfa.

## Fuselaje de fibra de carbono

El carbono bloquea la radio (tambien GPS y Remote ID).

- Opcion 1: ventanas de fibra de vidrio, kevlar o plastico impreso (PETG o ASA) donde van las antenas.
- Opcion 2: antenas por fuera (puntas del RP3, SiK vertical bajo el fuselaje, antenas del Alfa con extensiones, GPS en mastil).
- Separar las antenas del carbono y probar el alcance con el fuselaje real.

## Pruebas obligatorias

1. Todo encendido a la vez (motores, Alfa transmitiendo, Boxer): revisar satelites del GPS y calidad del enlace ELRS.
2. Alcance de los tres enlaces a 1.5 km.
3. Failsafe: apagar el Boxer con el avion armado sin helices y verificar RTL. Repetir desconectando la telemetria.
