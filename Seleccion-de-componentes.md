# Seleccion de componentes

Componentes escogidos (opcion 1). Los precios y links completos estan en el Excel `lista_general_vtol_suas.xlsx`.

## Dentro del VTOL

| Componente | Referencia | Cant. en uso | Peso unit. (g) | Por que |
|---|---|---|---|---|
| Bateria | Ovonic Roam 6S 4500 mAh 150C XT90-S | 3 | 612 | 99.9 Wh (menos de 100 Wh, +75 pts), liviana, XT90-S antichispa |
| Motor | T-Motor AT4120 Long Shaft KV500 | 3 | 305 | 5.3 kg de empuje en Tulsa con 16x8; serie para VTOL ala fija |
| ESC | T-MOTORHOBBY AT75A 2-6S | 3 | 80 | Barato y liviano; margen 1.29x en Tulsa. Sin DShot (PWM) |
| Helice | APC 16x8E (x2) y 16x8EP (x1) | 3 | 51.9 | Mejor hover que la 15x8 con el mismo paso para crucero |
| Controlador de vuelo | Holybro Pixhawk 6C (plastica, sin PM) | 1 | 34.6 | Estandar, 16 salidas, 2 CAN, conectores con seguro |
| Modulo de potencia | Holybro PM08-CAN 14S 200A | 1 | 185 | 200 A continuos, DroneCAN, 2 salidas 5.3 V |
| GPS | Holybro M10 | 1 | 32 | Suficiente para la tolerancia de 30 m |
| Remote ID | Holybro Remote ID | 1 | 27.5 | Reglamento FAA |
| Pitot | Holybro MS4525DO | 1 | por medir | Velocidad del aire para transicion y crucero. Cable I2C corto y sensor a la sombra |
| Telemetro | Benewake TF02-Pro | 1 | 50 | 13.5 m sobre asfalto, aguanta 100000 lux |
| Servo inclinacion | DSServo RDS3235 doble eje | 2 | 60 | Doble eje para la horquilla; 35 kg.cm; max 7.4 V |
| Servo yaw | JX BLS-HV7132MG | 1 | 71 | Brushless, rapido (0.07 s/60), trabaja sin parar en hover |
| Servo elevones | JX PDI-6221MG (120 grados) | 2 | 68 | 20.3 kg.cm a 6 V; max 6.0 V (no HV) |
| Servo liberacion | JX PDI-6208MG (120 grados) | 2 | 62 | 8.2 kg.cm a 6 V; max 6.0 V (no HV) |
| BEC servos | Holybro UBEC 12A | 2 | 47.8 | Uno en 7.2 V y otro en 6.0 V |
| BEC Raspberry | Holybro UBEC 5A | 1 | 6.7 | 5.2 V, 5 A continuos |
| Radio telemetria | Holybro SiK V3 915 MHz 100 mW (par) | 1 | 23.5 | Barato; se compensa la falta de cifrado con NetID y firma MAVLink |
| Receptor RC | RadioMaster RP3 V2 ELRS 2.4 GHz | 1 | 4.6 | Diversidad de 2 antenas |
| Enlace de datos | Alfa AWUS036ACH | 1 | por medir | WiFi 5 GHz para fotos |
| Camara | InnoMaker GS Camera IMX296 Color | 1 | por medir | Obturador global; disparo externo |
| Lente | Waveshare 6 mm CS | 1 | 53 | 2.9 cm/px a 50 m con el IMX296 |
| Computador | Raspberry Pi 5 | 1 | por medir | Deteccion, mapeo y envio de fotos |

Peso de lo que va en el VTOL (sin estructura, sin camara, sin Raspberry): 4057.2 g segun el Excel.
Cableado y proteccion: 818 g aproximados (ver [[Cableado y proteccion]]).

## En tierra

| Componente | Referencia | Cant. |
|---|---|---|
| Radio del piloto | RadioMaster Boxer ELRS | 1 |
| Radio telemetria tierra | SiK V3 (viene en el par) | 1 |
| Antena telemetria | Panel 900 MHz 9 dBi (Antenna World, conector N) | 1 |
| Cable antena | N macho a RP-SMA macho | 1 |
| Enlace de datos tierra | Alfa AWUS036ACH | 1 |
| Antena 5 GHz | Alfa APA-M25 | 2 |

## Decisiones descartadas y por que

| Opcion | Motivo |
|---|---|
| T-Motor MN601-S | Motor de multirrotor: velocidad de paso de 15.4 m/s, no sirve para crucero |
| APD 120F3 | Mejor (DShot) pero mas caro; se escogio el AT75A |
| T-Motor AT115A | 182 g cada uno, demasiado peso |
| RFD900x | Mejor (AES, 1 W) pero cuesta 199.87 USD cada uno |
| Waveshare CF35-12 | Servo de bus serial (no PWM), torque nominal de 8.7 kg.cm |
| Raspberry Pi HQ Camera | Obturador rolling: deforma las fotos a 15 m/s |
| Ubiquiti LiteBeam | Haz demasiado angosto para seguir al avion |
| Yagi 13 dBi para 900 MHz | Haz de 30 a 40 grados, no cubre todo el campo |
