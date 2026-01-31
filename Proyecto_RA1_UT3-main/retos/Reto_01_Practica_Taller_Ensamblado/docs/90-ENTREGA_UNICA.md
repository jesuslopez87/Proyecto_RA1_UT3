# 90 — ENTREGA ÚNICA (consolidado)

# 00 — Portada
- Alumno/a: **Jesús López Carrasco**
- Puesto/Equipo asignado: **Equipo del grupo 4**
- Fecha: **30/01/2026**
- Módulo: **Fundamentos de Hardware (1º ASIR)**
- Unidad: **UT3 — Ensamblado de equipos**
- Reto: **Reto 01 — Práctica de Taller**
![Portada](../assets/portada.png "Portada")

# 01 — Índice
1. [Portada](00-portada.md)
2. [Instrucciones](02-instrucciones.md)
3. [Toma de datos en taller](10-toma_de_datos/plantilla_tabla_taller.md)
4. [Investigación técnica](20-investigacion_tecnica/plantilla_investigacion.md)
5. [Mercado y recambios](30-mercado_y_recambios/plantilla_recambios.md)
6. [Observaciones personales](40-observaciones/plantilla_observaciones.md)
7. [ENTREGA ÚNICA](90-ENTREGA_UNICA.md)
8. [Checklist](99-entrega_y_checklist.md)

---
# 10 — Toma de datos (taller)


| Componente                  | Marca/Fabricante   | Modelo/Serie                  | Características técnicas visibles | Foto                                          |
| ----------------------------- | -------------------- | ------------------------------- | ------------------------------------- | ----------------------------------------------- |
| **Placa base**              | HP                 | P30490C9VV9RAL                | 4 Slots de RAM                      | ![mb](../assets/placa.png "Placa base")    |
| **Microprocesador**         | Intel              | Core (TM)2 DUO<br />CPU E6750 | 2667 GHz                            | ![cpu](../assets/cpu.png "cpu")            |
| **Memoria RAM**             | ELPIDA             | EBE11UD8AGWA-6E-E             | Capacidad: 1GB<br />Tipo: DDR2      | ![ram](../assets/ram.png "RAM")            |
| **Disco HDD/SSD**           | SEAGAETE BARRACUDA | 6RX1FPMH<br />ST3160815AS     | Capacidad: 160GB<br />Tipo: SATA 2  | ![hdd](../assets/hdd.png "Almacenamiento") |
| **Fuente de alimentación** | HP                 | DPS-240MB-1 A                 | 240W                                | ![psu](../assets/fuente.png "PSU")         |
| **Otros (GPU/Tarjetas)**    | GPU: Silicon Image | GPU: Sill364                  | GPU: x16                            | ![otros](../assets/otros.png "Otros")      |

# 20 — Investigación técnica (posterior)

## 1) Detalles del procesador
- Modelo exacto: Intel Core (TM)2 DUO CPU E6750
- **Núcleos/Hilos:** 2
- **TDP:** 65W
**Respuesta:** Es un procesador de doble núcleo nativo (sin Hyper-Threading) bajo la arquitectura Conroe de 65nm. Cuenta con una velocidad de reloj de 2,66 GHz, un bus frontal (FSB) de 1333 MHz y 4 MB de caché L2. Utiliza la arquitectura Socket 775 y formó parte de la arquitectura “Conroe”.

## 2) Soporte de memoria (según placa base)
- Modelo exacto de placa: HP P30490C9VV9RAL 
- **Capacidad máxima RAM:**  8 GB (4 ranuras x 2GB)
- **Velocidad máxima soportada:** 800 MHz 
**Respuesta:** Esta placa base utiliza memoria DDR2. Aunque el chipset Q33 teóricamente podría soportar más, la documentación oficial de HP para este modelo limita el soporte a 8 GB totales.

# 30 — Mercado y recambios

> Imagina que el equipo falla. Selecciona **tres** componente para recambio.

- **Componente a sustituir:**  Memoria RAM
- **¿Existe el mismo modelo exacto en tiendas?** Solo segunda mano
- **Alternativa compatible (socket/ranura):** Kit 2x2GB DDR2 800MHz PC2-6400 DIMM
- **Precio aproximado (€):** 20€
- **URL:** [URL](https://www.amazon.es/800MHz-Unbuffered-Non-ECC-Memoria-Escritorio/dp/B08BXJL6DS/ref=sr_1_1_sspa?__mk_es_ES=%C3%85M%C3%85%C5%BD%C3%95%C3%91&crid=TMYEFMPBFS3S&dib=eyJ2IjoiMSJ9.jqcrNkucpSjyR9wguwnLMyU1u9gVyZYjQYlRIxEuvwbp-afctZI6OsRRIYcU8UhBcEJW7sshySRCuPQJSc-xH96dCZUUwaPs4bjOQ72OSG_C8Q_1ZJmCCv39LbV1aikDFDMoxjiKsWpI9x0jqITqZHSzXBQW6kBrmaycqlDfmPJjr3CeVXyXzYhFyNx5sHxTo9XZq7o_vHbAcR2MTnuHu-mJG_b4wLE3Q75Frb5KvqOwVx1-Zf5x1hcDn1O99NRY6PsIZhpxkKo7gPG1jMddHcQPgkYeO6SldRoYJcm_xZg.ZfbKaXpG5mLuaShrLjkS39yXwHeuB8A0pQm6yF_6KaI&dib_tag=se&keywords=2x2GB%2Bddr2%2B800MHZ&qid=1769863113&sprefix=2x2gb%2Bddr2%2B800mhz%2Caps%2C238&sr=8-1-spons&aref=Y19TisZT8B&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGY&th=1https:/)
- **Captura:** 
![RAM](../assets/recambioram.png "Recambio RAM")

**Justificación breve:** La placa base HP P30490C9VV9RAL tiene 4 ranuras DIMM y soporta un máximo de 8GB DDR2. Pasar de 1GB a 4GB es vital para que el sistema operativo funcione fluido.

- **Componente a sustituir:**  HDD
- **¿Existe el mismo modelo exacto en tiendas?** Solo segunda mano
- **Alternativa compatible (socket/ranura):** Kingston A400 240GB SSD SATA 2.5
- **Precio aproximado (€):** 59€
- **URL:** [URL](https://www.pccomponentes.com/disco-duro-kingston-a400-240gb-disco-ssd-sata3-500mb-s)
- **Captura:** 
![SSD](../assets/ssdrecambio.png "Recambio SSD")

**Justificación breve:** La placa tiene puertos SATA. Un SSD es compatible y es 10 veces más rápido que el HDD mecánico antiguo, eliminando los tiempos de carga lentos del sistema.

- **Componente a sustituir:**  GPU
- **¿Existe el mismo modelo exacto en tiendas?** No
- **Alternativa compatible (socket/ranura):** GeForce GT 710 2GB Low Profile PCIe x16
- **Precio aproximado (€):** 56€
- **URL:** [URL](https://www.pccomponentes.com/msi-geforce-gt710-2gb-ddr3-low-profile?srsltid=AfmBOordhEn5u79iNOSuUVUbKxb2pT2g0AKchiJD-mhRNR5t7Jlp6_KR)
- **Captura:** 
![GPU](../assets/gpurecambio.png)

**Justificación breve:** El pc necesita una tarjeta "Low Profile" (bajita) para que quepa en la caja. Esta gráfica permite ver vídeos en HD y usar HDMI, algo que gpu actual no puede hacer bien.

# 40 — Observaciones personales

- Observación 1: La gestion de caables es mejorable, ya que hay cables que no estan conectados y estan dentro de la caja empeorando la gestion misma y el flujo de aire, habria que quitar cables sueltos y gestionarlos con bridas.
- Observación 2: El interior del ordenador no se aprecia mucho en la foto, pero tenia algo de polvo y las tipicas pelusas que se forman en un equipo sin limpienza ni mantenimiento.
- Observación 3: Aunque el equipo sea viejo y no tenga un mantenimiento periodico, la placa base y los componentes parecen estar en buen estado y el ordenador arranca perfectamente.