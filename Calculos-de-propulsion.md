# Calculos de propulsion

Procedimiento usado para escoger motor, helice y para estimar potencias. Ejemplo con masa de 15 lb salvo que se indique otra cosa.

## Paso 0: unidades

$$m = 15\ \text{lb} \times 0.4536\ \tfrac{\text{kg}}{\text{lb}} = 6.80\ \text{kg}$$

| Unidad | Equivale a |
|---|---|
| 1 lb | 0.4536 kg |
| 1 ft | 0.3048 m |
| 1 in | 0.0254 m |
| 1 mi | 1609 m |
| 1 nudo | 0.5144 m/s |

## Paso 1: densidad del aire en Tulsa

$$p = 101325\left(1 - 2.2558\times10^{-5}\, h\right)^{5.256} \qquad \rho = \frac{p}{R\,T}$$

Con h = 210 m, T = 316.5 K (43 C), R = 287.05 J/(kg K): p = 98830 Pa y **rho = 1.088 kg/m3** (aire normal: 1.225).

## Paso 2: empuje por motor en hover

$$T_{motor} = \frac{m\,g}{3}$$

15 lb: 22.2 N (2268 g). 16.3 lb (7.41 kg): 24.2 N (2470 g).

## Paso 3: potencia en hover (teoria de momento)

$$A = \frac{\pi D^2}{4} \qquad P_{ideal} = \frac{T^{3/2}}{\sqrt{2\,\rho\,A}} \qquad P_{elec} = \frac{P_{ideal}}{FM \cdot \eta}$$

FM (figura de merito) entre 0.6 y 0.75; eta (motor + ESC) entre 0.8 y 0.85. Se uso FM x eta = 0.52. Validado con la tabla de T-Motor: da 0.54 a 0.57.

## Paso 4: corriente

$$I = \frac{P}{V} \qquad V \approx 21\ \text{V bajo carga}$$

## Paso 5: corregir la tabla del fabricante a Tulsa

$$T = C_T\,\rho\,n^2 D^4 \qquad P = C_P\,\rho\,n^3 D^5$$

1. Empuje a buscar en la tabla: T_tabla = T_real x (rho0/rho) = T_real x 1.126
2. Potencia real: P_real = P_tabla x (rho/rho0) = P_tabla x 0.888
3. Empuje maximo en Tulsa: T_max x 0.888

## Paso 6: relacion empuje/peso

$$\frac{T}{W} = \frac{3\,T_{max}}{m\,g}$$

Minimo recomendado para VTOL: 1.6 a 2.

## Paso 7: helice para crucero (velocidad de paso)

$$\text{RPM} \approx KV \cdot V \cdot k \qquad V_{paso} = \frac{\text{RPM}\cdot p}{60} \qquad V_{crucero} \lesssim 0.65\,V_{paso}$$

k (RPM real / RPM sin carga) sale de la tabla: 0.75 a 0.79 en estatico.

## Paso 8: crucero

$$T_{crucero} = \frac{m\,g}{L/D} \qquad P_{crucero} = \frac{T_{crucero}\cdot V}{\eta_{helice}\,\eta_{motor}}$$

## Paso 9: energia

$$E = P \cdot t \qquad E_{disp} = n_{packs} \times 99.9\ \text{Wh} \times 0.8$$

## Datos del motor escogido: AT4120 KV500 + APC 16x8 (fabricante, nivel del mar)

| Acelerador | Empuje (g) | Corriente (A) | Potencia (W) | RPM | g/W |
|---|---|---|---|---|---|
| 40 % | 1518 | 8.73 | 195.81 | 4294 | 7.75 |
| 50 % | 2123 | 13.87 | 309.84 | 5071 | 6.85 |
| 60 % | 2979 | 22.03 | 489.30 | 5927 | 6.09 |
| 70 % | 3885 | 32.72 | 720.93 | 6715 | 5.39 |
| 80 % | 4742 | 45.23 | 986.96 | 7405 | 4.80 |
| 90 % | 5801 | 62.33 | 1342.79 | 8035 | 4.32 |
| 100 % | 5967 | 65.44 | 1406.23 | 8108 | 4.24 |

## Comparacion 15x8 contra 16x8 (KV500, Tulsa, 15 lb)

| | APC 15x8 | APC 16x8 |
|---|---|---|
| Acelerador en hover | 65 % | 55 % |
| Potencia en hover (3 motores) | 1119 W | 1047 W |
| Empuje maximo por motor | 4190 g | 5300 g |
| T/W a 15 lb | 1.85 | 2.34 |
| T/W a 20 lb | 1.38 | 1.75 |
| Corriente maxima por motor | 49 A | 65 A |
| Velocidad de paso a 100 % | 27.6 m/s | 27.5 m/s |

Se escogio la **16x8**: mas margen de control, cumple el criterio de 20 lb y gasta menos en hover para el mismo empuje.

## Acelerador estimado por fase

| Fase | Acelerador | Corriente total |
|---|---|---|
| Despegue vertical | 60 % | 55 A |
| Subida vertical estable | 55 a 58 % | 50 A |
| Transicion | 60 a 75 % | 60 a 80 A (pico) |
| Subida como avion | 65 a 70 % | 30 A |
| Crucero | 50 a 60 % | 11 a 12 A |
| Aterrizaje vertical | 50 % | 45 A |

En crucero el acelerador es parecido al del hover pero la corriente es mucho menor: el acelerador fija las RPM, y en crucero la helice va descargada.

## L/D (depende del avion, no de la helice)

$$C_L = \frac{2\,m\,g}{\rho\,V^2\,S} \qquad C_D = C_{D0} + \frac{C_L^2}{\pi\,e\,AR} \qquad \frac{L}{D} = \frac{C_L}{C_D}$$

$$\left(\frac{L}{D}\right)_{max} = \frac{1}{2}\sqrt{\frac{\pi\,e\,AR}{C_{D0}}}$$

Ejemplo (b = 2.0 m, c = 0.30 m, AR = 6.7, e = 0.8, CD0 = 0.04): L/D maximo de 10.2 a 15.8 m/s; 9.9 a 18 m/s.
