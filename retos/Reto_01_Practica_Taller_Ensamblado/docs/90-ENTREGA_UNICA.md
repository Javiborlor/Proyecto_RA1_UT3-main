# 90 — ENTREGA ÚNICA (consolidado)

## Portada

- Alumno/a: Javier Borrueco Lorite_
- Puesto/Equipo asignado: _3_
- Fecha:_30/01/2026_
- Módulo: **Fundamentos de Hardware (1º ASIR)**
- Unidad: **UT3 — Ensamblado de equipos**
- Reto: **Reto 01 — Práctica de Taller**

## IndiceO

1. [Portada](00-portada.md)
2. [Instrucciones](02-instrucciones.md)
3. [Toma de datos en taller](10-toma_de_datos/plantilla_tabla_taller.md)
4. [Investigación técnica](20-investigacion_tecnica/plantilla_investigacion.md)
5. [Mercado y recambios](30-mercado_y_recambios/plantilla_recambios.md)
6. [Observaciones personales](40-observaciones/plantilla_observaciones.md)
7. [ENTREGA ÚNICA](90-ENTREGA_UNICA.md)
8. [Checklist](99-entrega_y_checklist.md)

## Toma de datos — resumen


| Componente                        | Marca / Fabricante | Modelo/Serie      | Características técnicas visibles       | Foto                                                              |
| :---------------------------------- | :------------------- | :------------------ | :------------------------------------------ | :------------------------------------------------------------------ |
| **Placa Base**                    | HP                 | SP# 437793-001    | Socket LGA775 / Chipset Q33               | ![placa](../assets/img/10_toma_de_datos/placa_base.jpg)           |
| **Microprocesador**               | Intel              | Core 2 Duo E6750  | 2.66GHz / 4M Cache / 1333 MHz FSB         | ![micro](../assets/img/10_toma_de_datos/microprocesador.jpg)      |
| **Memoria RAM**                   | ELPIDA             | EBE11UD8AGWA-6E-E | 1GB 2Rx8 PC2-5300U-555                    | ![ram](../assets/img/10_toma_de_datos/ram.jpg)                    |
| **Fuente de Alimentación**       | HP                 | DPS-240MB-1 A     | Potencia Máx: 240W / +12Vcpu: 11.5A      | ![fuente](../assets/img/10_toma_de_datos/fuente_alimentacion.jpg) |
| **Disco HDD/SSD**                 | Seagate            | ST3160815AS       | 160 GB / SATA / 7200 RPM                  | ![disco](../assets/img/10_toma_de_datos/disco_duro.jpg)           |
| **Tarjeta Expansión 1 (Vídeo)** | Silicon Image      | Orion ADD2-N      | Adaptador DVI (ADD2) / No es GPU dedicada | ![video](../assets/img/10_toma_de_datos/video.jpg)                |
| **Tarjeta Expansión 2 (Wi-Fi)**  | Belkin             | F6D3000v2         | Wireless G / Interfaz PCI                 | ![wifi](../assets/img/10_toma_de_datos/wifi.jpg)                  |
| **Ventilador**                    | ADDA               | AD0912UX-A7BGL    | 12V / 0.50A / Conector HP                 | ![ventilador](../assets/img/10_toma_de_datos/ventilador.jpg)      |

## Investigación técnica — resumen

### 1) Detalles del procesador

- Modelo exacto: Intel Core 2 Duo E6750
- **Núcleos/Hilos:** 2 Núcleos / 2 Hilos
- **TDP:** 65 W
  **Respuesta:** Es un procesador de la familia Conroe de 65nm. Al tener 2 núcleos físicos sin Hyper-Threading, el número de hilos es igual al de núcleos. Su TDP de 65W indica un consumo y generación de calor moderados.

### 2) Soporte de memoria (según placa base)

- Modelo exacto de placa: HP SP# 437793-001 (Chipset Q33)
- **Capacidad máxima RAM:** 8 GB
- **Velocidad máxima soportada:** 800 MHz (DDR2 PC2-6400)
  **Respuesta:** La placa base tiene 4 ranuras DIMM. Según las especificaciones oficiales del HP dc5800, admite módulos de máximo 2GB por ranura (4x2GB = 8GB total). Aunque la memoria instalada va a 667MHz, la placa soporta nativamente hasta 800MHz.

## Recambios — resumen

### Componente 1

- **Componente a sustituir:** Disco Duro Seagate Barracuda 7200.10 (160GB)
- **¿Existe el mismo modelo exacto en tiendas?** Solo segunda mano
- **Alternativa compatible (socket/ranura):** Seagate BarraCuda 1 TB (SATA III, 3.5 pulgadas)
- **Precio aproximado (€):** 59,90 €
- **URL:** [https://www.pccomponentes.com/seagate-barracuda-35-1tb-sata3](https://www.pccomponentes.com/seagate-barracuda-35-1tb-sata3)
- **Captura:** ![disco](../assets/img/30_mercado_y_recambios/disco.jpg)
- **Justificación breve:** Es compatible porque mantiene el formato físico de 3.5" y la interfaz SATA es retrocompatible (funcionará en la placa antigua sin problemas).

---

### Componente 2

- **Componente a sustituir:** Memoria RAM ELPIDA 1GB DDR2
- **¿Existe el mismo modelo exacto en tiendas?** Solo segunda mano
- **Alternativa compatible (socket/ranura):** Módulo 2GB DDR2 800MHz (PC2-6400)
- **Precio aproximado (€):** 13,00 €
- **URL:** [https://www.pccomponentes.com/v7-v764002gbd-ddr2-800-pc2-6400-2gb-cl6](https://www.pccomponentes.com/v7-v764002gbd-ddr2-800-pc2-6400-2gb-cl6)
- **Captura:** ![ram](../assets/img/30_mercado_y_recambios/ram.webp)
- **Justificación breve:** La placa base chipset Q33 soporta memoria DDR2 hasta 800MHz. Elegimos módulos de 2GB porque es la capacidad máxima admitida por ranura.

---

### Componente 3

- **Componente a sustituir:** Tarjeta Wi-Fi Belkin (PCI)
- **¿Existe el mismo modelo exacto en tiendas?** Solo segunda mano
- **Alternativa compatible (socket/ranura):** Tarjeta Wi-Fi TP-Link Archer T4E (PCI Express x1)
- **Precio aproximado (€):** 29,00 €
- **URL:** [https://www.pccomponentes.com/tp-link-archer-t4e-tarjeta-de-red-inalambrica-dual-band-ac1200](https://www.pccomponentes.com/tp-link-archer-t4e-tarjeta-de-red-inalambrica-dual-band-ac1200)
- **Captura:** ![wifi](../assets/img/30_mercado_y_recambios/wifi.webp)**Justificación breve:** Sustituimos la vieja interfaz PCI por una PCIe x1 (la placa tiene slots disponibles). Es necesario que incluya "perfil bajo" (Low Profile) para caber en la caja SFF.

## Observaciones — resumen

- Observación 1: **Fallo en la alimentación CMOS.** Tuvimos problemas persistentes con la pila de la placa base (CR2032). Fue necesario cambiarla y reajustarla hasta 4 veces.
- Observación 2: **Dificultad mecánica en el chasis.** El sistema de apertura lateral de la caja estaba atascado o deformado. Costaba mucho esfuerzo tanto retirar la tapa como volver a encajarla correctamente en sus guías.
- Observación 3: **Gestión de cableado y suciedad.** Al ser un equipo de formato reducido (SFF) con muchos años, el cableado de la fuente estorba el flujo de aire y se observa acumulación de polvo en las aspas del ventilador frontal, lo que podría provocar sobrecalentamiento.
