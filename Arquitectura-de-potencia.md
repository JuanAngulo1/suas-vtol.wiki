# Arquitectura de potencia

## Diagrama

```text
BATERIAS 3 x 6S 4500 mAh en paralelo (18.0 a 25.2 V)
 |  Arnes paralelo 3 a 1 (10 AWG)
 |
 +- PM08-CAN (mide V e I total) ---------------> CAN1 Pixhawk
      |
      +-> 5.3 V (2 salidas del PM08) -> BUS AVIONICA
      |     +- Pixhawk 6C (POWER1 + POWER2)
      |     +- GPS M10 ............ GPS1
      |     +- TF02-Pro ........... GPS2
      |     +- SiK V3 (aire) ...... TELEM1
      |     +- RP3 V2 ............. TELEM3
      |     +- MS4525DO ........... I2C
      |     +- Remote ID .......... CAN2
      |
      +-> PCB DE DISTRIBUCION 6S (8 AWG)
            |  TVS 28-30 V + condensador
            |
            +-> RAMA MOTORES (sin fusible)
            |     +- ARMING PLUG XT90-S (corte fisico, reglamento)
            |           +- ESC AT75A #1 (+cond.) -> Motor delantero izq. (16x8E)
            |           +- ESC AT75A #2 (+cond.) -> Motor delantero der. (16x8EP)
            |           +- ESC AT75A #3 (+cond.) -> Motor trasero (16x8E)
            |
            +-> RAMAS AUXILIARES (siempre encendidas)
                  +- Fusible 10 A -> UBEC 12A #1 (7.2 V) -> BUS SERVOS ALTOS
                  |                     +- RDS3235 inclinacion izq.
                  |                     +- RDS3235 inclinacion der.
                  |                     +- BLS-HV7132MG yaw trasero
                  |
                  +- Fusible 10 A -> UBEC 12A #2 (6.0 V) -> BUS SERVOS BAJOS
                  |                     +- PDI-6221MG elevon izq.
                  |                     +- PDI-6221MG elevon der.
                  |                     +- PDI-6208MG liberacion 1
                  |                     +- PDI-6208MG liberacion 2
                  |
                  +- Fusible 5 A -> UBEC 5A (5.2 V) -> BUS RASPBERRY
                                        +- Raspberry Pi 5 -- TELEM2 Pixhawk (solo TX/RX/GND)
                                              +- Alfa AWUS036ACH (USB 2.0, 5 GHz)
                                              +- Camara IMX296 + lente 6 mm (CSI)
                                              +- Ventilador
```

## Niveles de voltaje

| Nivel | Voltaje | Fuente | Alimenta |
|---|---|---|---|
| Potencia | 18.0 a 25.2 V | Baterias | 3 ESC -> 3 motores |
| Servos altos | 7.2 V | UBEC 12A #1 | Inclinacion x2 + yaw |
| Servos bajos | 6.0 V | UBEC 12A #2 | Elevones x2 + liberacion x2 |
| Raspberry | 5.2 V | UBEC 5A | Pi 5 + Alfa + camara |
| Avionica | 5.3 V | PM08 | Pixhawk y perifericos |

## Reglas de diseno

1. **La rama de motores no lleva fusible.** Si un fusible se funde en vuelo, se pierde un motor y el avion cae.
2. **El arming plug va solo en la rama de motores.** Asi la avionica, los servos y las comunicaciones quedan encendidos para revisar sin que los motores puedan recibir potencia.
3. **Dos buses de servos con voltaje distinto.** Los RDS3235 y el BLS-HV7132MG tienen maximo 7.4 V. Los PDI-6221MG y PDI-6208MG tienen maximo 6.0 V (no son HV).
4. **Los dos buses de servos nunca se unen.** Los servos del bus de 6.0 V reciben senal y tierra de la Pixhawk, pero su cable rojo se alimenta por un arnes aparte desde el UBEC #2. Todas las tierras si van unidas.
5. **Quitar el cable rojo de los 3 ESC.** El AT75A tiene un BEC interno de 5 V que no se usa.
6. **Raspberry y Pixhawk por TELEM2: solo TX, RX y GND.** No unir los 5 V de las dos fuentes.
7. **Verificar cada UBEC con multimetro** antes de conectar servos. UBEC #1 en 7.2 V (nunca 8.0 V). UBEC #2 en 6.0 V; si mide mas de 6.1 V, reemplazarlo por un BEC con salida de 5.2 V (los servos del bus bajo funcionan desde 4.8 V).
8. **Raspberry Pi 5:** agregar `usb_max_current_enable=1` en `config.txt`. Sin esto limita los USB a 600 mA y el Alfa se desconecta.
