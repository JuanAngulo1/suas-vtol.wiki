# Calculos de enlaces de radio

Peor caso en Tulsa: avion a **1.6 km** de la GCS.

## Formulas

**Perdida por distancia en espacio libre (FSPL):**

$$FSPL\ (\text{dB}) = 20\log_{10}(d_{km}) + 20\log_{10}(f_{MHz}) + 32.44$$

**Senal recibida:**

$$P_{rx}\ (\text{dBm}) = P_{tx} + G_{tx} + G_{rx} - FSPL - L_{cables}$$

**Margen:**

$$\text{Margen}\ (\text{dB}) = P_{rx} - \text{Sensibilidad}$$

| Margen | Interpretacion |
|---|---|
| Menor a 0 dB | No funciona |
| 0 a 10 dB | Funciona en el papel, se cae con facilidad |
| 10 a 20 dB | Bien |
| Mayor a 20 dB | Sobrado |

## FSPL a 1.6 km

| Enlace | Frecuencia (MHz) | 20 log(d) | 20 log(f) | Constante | FSPL (dB) |
|---|---|---|---|---|---|
| Telemetria | 915 | 4.08 | 59.23 | 32.44 | 95.8 |
| RC | 2440 | 4.08 | 67.75 | 32.44 | 104.3 |
| Datos | 5800 | 4.08 | 75.27 | 32.44 | 111.8 |

## Telemetria: SiK V3 a 915 MHz

| Termino | Valor | Origen |
|---|---|---|
| Ptx (SiK 100 mW) | +20 dBm | Fabricante |
| Gtx (antena del avion) | +2 dBi | Antena de fabrica |
| Grx (panel 900 MHz en tierra) | +9 dBi | Vendedor (8.9 dBi) |
| Lcables (cable N a RP-SMA y conectores) | -1 dB | Valor tipico |
| FSPL (1.6 km) | -95.8 dB | Calculado |
| **Prx** | **-65.8 dBm** | Calculado |
| Sensibilidad (64 kbps) | -100 dBm | Valor tipico, confirmar |
| **Margen** | **34.2 dB** | Calculado |

## Control manual: Boxer a RP3 V2 (ELRS 2.4 GHz)

| Termino | Valor | Origen |
|---|---|---|
| Ptx (Boxer a 100 mW) | +20 dBm | Supuesto conservador |
| Gtx (antena del Boxer) | +2 dBi | Antena de fabrica |
| Grx (antenas del RP3 V2) | +2 dBi | Antena de fabrica |
| Lcables | 0 dB | Sin cables de extension |
| FSPL (1.6 km) | -104.3 dB | Calculado |
| **Prx** | **-80.3 dBm** | Calculado |
| Sensibilidad (ELRS 250 Hz) | -108 dBm | Documentacion ExpressLRS |
| **Margen** | **27.7 dB** | Calculado |

## Datos pesados: Alfa a Alfa (WiFi 5.8 GHz)

| Termino | Valor | Origen |
|---|---|---|
| Ptx (Alfa AWUS036ACH) | +20 dBm | Supuesto, no publicado |
| Gtx (antena del Alfa en el avion) | +5 dBi | Fabricante |
| Grx (2 x Alfa APA-M25 en tierra) | +13 dBi | 10 dBi + 3 dB por usar dos antenas |
| Lcables | 0 dB | Antenas conectadas directo |
| FSPL (1.6 km) | -111.8 dB | Calculado |
| **Prx** | **-73.8 dBm** | Calculado |
| Sensibilidad (velocidad minima, 6.5 Mbps) | -82 dBm | Estandar 802.11ac, canal 20 MHz |
| **Margen** | **8.2 dB** | Calculado |

Con una sola APA-M25: Prx = -76.8 dBm y margen de 5.2 dB.

## Resumen a 1.6 km

| Enlace | Banda | Prx (dBm) | Sensibilidad (dBm) | Margen (dB) | Veredicto |
|---|---|---|---|---|---|
| Telemetria (SiK V3 + panel 9 dBi) | 915 MHz | -65.8 | -100 | 34.2 | Sobrado |
| Control manual (Boxer + RP3 V2) | 2.4 GHz | -80.3 | -108 | 27.7 | Sobrado |
| Datos (Alfa + 2 x APA-M25) | 5.8 GHz | -73.8 | -82 | 8.2 | Justo |

El enlace de datos solo hace falta sobre el area de busqueda. Si esa area queda a 1 km o menos de la GCS, el margen sube a 12.3 dB.

## Notas

- Estos calculos no incluyen perdidas por la zona de Fresnel (suelo u obstaculos entre antenas), inclinacion del avion ni interferencia. Por eso se pide margen de 10 a 20 dB.
- Antenas de tierra en tripode (maximo 15 ft) para despejar la zona de Fresnel.
- Validar con prueba de alcance: comparar la senal medida con Prx calculada.

| Enlace | Donde se mide la senal |
|---|---|
| SiK | Mission Planner, RSSI local y remoto |
| ELRS | Pantalla del Boxer, RSSI (dBm) y LQ (%) |
| WiFi | Raspberry: `iw dev wlan1 link` |
