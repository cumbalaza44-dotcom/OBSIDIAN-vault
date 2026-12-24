---
created: 2026-12-21
updated: 2026-12-22
source: "Mr. Jair — Telegram + flyer del curso"
tags: [datacenter, capacitacion, siemon, cableado-estructurado, certificacion]
---

# 🎓 Curso Presencial CI | CIDC — Instalador Certificado (Siemon)

> Nota viva del curso. Los apuntes se van agregando día a día.
> Marcas: `[V]` visto/escuchado en clase · `[D]` dicho por el instructor · `[?]` por confirmar.

**Índice**
- [[#📝 Día 1 — Lunes 21/12]] · [[#📝 Día 2 — Martes 22/12]] · [[#📝 Día 3 — Miércoles 23/12]]
- [[#🎯 Notas para el examen]] · [[#🌀 Notas de Ley de Murphy aplicadas al cableado y DC]] · [[#🗂️ Glosario rápido]]

## Introducción — ¿Qué tienen de diferente las redes de IA? `[V: diapositiva 1, día 1]`

![[fotos/dia1-01-redes-de-ia-que-tienen-de-diferente.png]]

- **Consumo de energía mucho mayor**
  - Efecto: los gabinetes de servidores multiplican su potencia y requieren espacios diferentes → más EoR/MoR frente a TOR.
- **Requisitos de ancho de banda muy altos: ¡100G, 200G, 400G y 800G en el servidor!**
  - Efecto: cantidades muy altas de fibra o nuevos factores de forma AOC/DAC, además de mayor uso de MTP/APC.
  - Utilización de protocolos **InfiniBand** (frente a "únicamente Ethernet").
  - Efecto: el cableado de fibra es el mismo que Ethernet, pero los DAC/AOC deben ser **IBTA**.
- **Requisitos de baja latencia**
  - Efecto: los DAC/AOC son buenas opciones y usar fibra **ULL** (Ultra Low Loss).

## Datos del curso

![[fotos/flyer-curso-siemon.png]]

- **Dicta:** The Siemon Company — Nelson Farfán, Siemon: Manager LATAM, RCDD, ATS DCDC/CDCD `[D: flyer]`
- **Fechas:** 21, 22 y 23 de diciembre de 2026 (3 días) `[D: flyer]`
- **Horario:** 8:00 a.m. – 5:00 p.m. `[D: flyer]`
- **Lugar:** CI 85B #42-34, San Fernando, Itagüí, Antioquia `[D: flyer]`
- **Contacto:** maria_herrera@siemon.com `[D: flyer]`
- **Enfoque:** capacitación teórico-práctica — diseño, instalación y nuevas arquitecturas de conectividad para centros de datos `[D: flyer]`

## Programa (6 temas del flyer)
1. Sistemas de cableado estructurado y mejores prácticas de instalación
2. Terminaciones de cobre y fibra óptica
3. Estándares y arquitecturas de conectividad para Data Centers
4. Tecnologías de alta velocidad: Infiniband, RoCE, DAC, AEC, ACC y AOC
5. Arquitecturas de referencia y configuraciones para Inteligencia Artificial
6. Sistemas Plug & Play, MPO/MTP, pruebas y garantías Siemon

---

## 📝 Día 1 — Lunes 21/12

### Cableado estructurado — mejores prácticas
- El **cableado estructurado** (cableado fijo/horizontal) se valida como **enlace permanente**: se certifica sin los jumpers. `[V: clase día 1]`
  - **Enlace permanente** = cableado fijo (backbone + horizontal) hasta el patch panel / outlet, sin patch cords.
  - **Jumpers** (patch cords / latiguillos) = tramo flexible que se agrega al final; se miden aparte y forman el **canal** junto con el enlace permanente.
  - ✅ Resuelto en las diapositivas 28–29 (día 1): **enlace permanente 90 m**, **canal 100 m** (incluye jumpers), **jumpers ≤ 5 m combinados** (3.12).

### Terminaciones de cobre
- *(Sin láminas propias en el día 1; el tema 2 del programa se desarrolla en el día 2: jack blindado Cat 6A, MPTL, Z-PLUG, limpieza y pruebas.)*

### Diapositivas 2–5 — bloque intermedio sin captura (reconstruido) `[D: deck fuente — no fotografiado en clase]`

> No se tomaron fotos de las láminas 2–5 entre la introducción (1) y la energía por bastidor (6). Se reconstruye su contenido con la **misma presentación del instructor**: «Cómo actualizar su Data Center para interconexión de equipos de IA», Nelson Farfán, Siemon (deck BICSI CALA 2025, https://bicsi-cala.org/wp-content/uploads/2025/11/4_SIEMON_Como-Actualizar-su-Data-Center-para-interconexion-de-equipos-de-AI.pdf). `[?]` El orden exacto y los números de lámina pueden variar respecto al salón.

#### Terminología en IA

- **GPU** = unidad de procesamiento de gráficos (el acelerador; en Gaudi 3 hay 8 por nodo).
- **Nodo** = servidor con **varias GPU** instaladas.
- **HCA** = *Host Channel Adapter* — la «NIC» del servidor que acepta transceptores o conexiones DAC/AOC (InfiniBand).
- **CPU / TPU / ALU** — procesador general / unidad de tensor / unidad aritmético-lógica.
- **IBTA / UEC** — InfiniBand Trade Association / Ultra Ethernet Consortium (dos consorcios que empujan los protocolos de la red de cómputo).
- **RDMA / RoCE** — acceso directo a memoria remota / RDMA sobre Ethernet convergente.
- **NPU / SoC** — unidad de procesamiento neuronal / sistema en chip.
- `[criterio]` Para el cableado lo que importa: la **HCA** es quien «ve» el transceptor; si el HCA es IB, el DAC/AOC debe ser **IBTA**; si es Ethernet, RDMA (RoCE).

#### InfiniBand — protocolos y velocidades

| Nombre de la aplicación | Nombre de la tasa | Velocidad por lane | Enlace 4× |
|---|---|---|---|
| Single Data Rate | **SDR** | 2.5 Gb/s | 10 Gb/s |
| Double Data Rate | **DDR** | 5 Gb/s | 20 Gb/s |
| Quad Data Rate | **QDR** | 10 Gb/s | 40 Gb/s |
| Fourteen Data Rate | **FDR** | 14 Gb/s | 56 Gb/s |
| Enhanced Data Rate | **EDR** | 25 Gb/s | 100 Gb/s |
| Higher Data Rate | **HDR** | 50 Gb/s | 200 Gb/s |
| Next Data Rate | **NDR** | 100 Gb/s | 400 Gb/s |
| Extended Data Rate | **XDR** | 200 Gb/s | 800 Gb/s |
| Global Data Rate | **GDR** | 400 Gb/s | 1.6 Tb/s |

- Nota de la lámina: también existe **enlace 2×** (p. ej. HDR 100G, NDR 200G).
- `[criterio]` La columna «4×» es el puerto típico de cómputo (4 lanes por enlace); el **XDR 4× = 800G** es el mismo 800G que aparece en Gaudi 3 con **OSFP 800GbE** → el cableado de fibra es el mismo entre InfiniBand y Ethernet.

#### Estándares dedicados a Data Center

- **ANSI/TIA-942-C** — infraestructura de telecomunicaciones para data centers (tiers I–IV).
- **ISO/IEC 24764** — cableado genérico para instalaciones de data centers.
- **ISO 22237 (2018/2021, 7 secciones)** — instalaciones e infraestructuras del data center.
- **ICREA-131-2023** (rev. 2025) — norma internacional para la construcción de centros de proceso de datos.
- **ANSI/BICSI-002** — mejores prácticas de diseño e implementación del data center (ed. 2024).
- **ANSI/TIA-5017** — *Telecommunications Physical Network Security Standard*.
- También se menciona el **Ethernet Alliance Roadmap** (hoja de ruta de velocidades Ethernet) y la velocidad creciente de los servidores de IA.

#### Cableado de datos y distribución eléctrica

- El cableado se puede instalar **por la parte superior** (bandejas, facilita el acceso) o **bajo piso** (facilita la operación).
- `[criterio]` En IA manda la **distribución eléctrica**: cada gabinete pasa de 5–10 kW clásicos a 40–100+ kW con refrigeración líquida; de ahí que la lámina anterior (6) hable de **KW máx. por bastidor** y de más EoR/MoR.

### Energía y refrigeración — KW máx. por bastidor (chips NVIDIA) `[V: diapositiva 6, día 1]`

![[fotos/dia1-02-kw-max-por-bastidor-nvidia.png]]

| NVIDIA Roadmap | 2024 — GB200 NVL36/72 | 2025 — GB300 NVL72 | 2026 — R100 | 2027 — Rubin Ultra |
|---|---|---|---|---|
| Accelerator | Blackwell | Blackwell | Rubin | Rubin |
| Peak Rack Density (kW) | **132** | **163** | **303** | **819** |
| % de volumen en formato rack-scale | 67% | 69% | — | — |
| Total MWs shipped with highest density SKU | — | — | — | — |

- Lectura: la densidad por bastidor casi se **sextuplica** en 4 años (132 → 819 kW) → la refrigeración (líquido) y la energía del cuarto son el límite, no el cableado. `[V: diapositiva]`
- Implicación para conectividad: más potencia y más densidad aprietan el tendido interno → fibra externa corta, gestión térmica, radio de curvatura.

### Refrigeración de chips — dos maneras de enfriamiento `[V: diapositiva 7, día 1]`

![[fotos/dia1-03-dos-maneras-enfriamiento-chips.png]]

- **Air Cooled** — disipador + flujo de aire (torre/ventilador sobre el chip).
- **Water Cooled** — *Thermal Conduction Modules* (TCM): placa fría/líquido conductor montada directamente sobre el chip.
- Relación con la diapositiva anterior: a 132 kW/bastidor ya se justifica agua; a 303–819 kW el aire no alcanza. `[? conexión hecha por mí]`

### Liquid cooling server `[V: diapositiva 8, día 1]`

![[fotos/dia1-04-liquid-cooling-server.png]]

- **85–90% del calor se elimina con enfriamiento por agua**; el resto se maneja con aire acondicionado estándar de la sala de IT. `[V: diapositiva]`
- Temperaturas de entrada permitidas para el agua: **hasta 45 °C (113 °F)**. A esa temperatura, en muchos casos el agua se enfría con aire ambiente y/o agua fría (chilled water) **sin necesidad de intercambiador de calor**. `[V: diapositiva]`
- Lo que se ve en la foto: bandeja de servidor con bloques fríos (cold plates) y tubería de agua/manifold sobre los componentes.

### Alcance de soluciones — desde ENI hasta EDA `[V: diapositiva 9, día 1]`

![[fotos/dia1-05-soluciones-eni-hasta-eda.png]]

- Esquema por zonas: **ENI → MDA → IDA** (dos filas con enlaces cruzados en línea punteada = redundancia / caminos alternos). `[V: diapositiva]`
  - **ENI** (rojo): entrada de red externa / borde del cuarto.
  - **MDA** (azul): Main Distribution Area — distribución principal.
  - **IDA** (amarillo): Intermediate Distribution Area — distribución intermedia.
  - Falta ampliar siglas con el instructor: qué significa exactamente ENI y EDA en la terminología Siemon `[?]`.
- Soluciones mostradas en la lámina:
  - **Lightverse 384F** — gabinete/ODF de alta densidad de fibra.
  - **Ultra High (144F/U)** — alta densidad: 144 fibras por unidad de rack (1U).
  - **Bundled trunk** — troncales agrupados.
  - Detalles de gabinete: *Easy Access*, *Maximum Capacity*, *Protective Cable Entry*.
  - Jumpers/trunks con conectores MPO/MTP y breakout (fan-out) a LC.

### Topología e interconexiones — Redes front-end y back-end: 4 cuadrantes `[V: diapositiva 10, día 1]`

![[fotos/dia1-07-redes-front-end-back-end-4-cuadrantes.png]]

- **Front-end tradicional** (Spine-Leaf, tráfico **North-South**): spine 400G → nivel medio 200/400G → leaf 100/200G → servidores **CPU-Based** y **Storage Array**. `[V: diapositiva]`
- **Back-end de IA** (Spine-Leaf, tráfico **East-West**): spine **800G** (4 switches) → nivel 800G/400G → **GPU-Based Nodes (8x GPU)** agrupados en **Pod**. `[V: diapositiva]`
- Los **4 cuadrantes** de interconexión (leyenda al pie de la lámina):
  1. Front-end **switches a switches** (spine↔leaf)
  2. Front-end → servidores / storage
  3. Back-end **switches a switches** (spine↔leaf)
  4. Back-end → **GPU nodes**
- Punto clave: el enlace rojo entre los dos dominios muestra el cruce front-end ↔ back-end; el back-end de IA usa 800G y es donde más fibra/alta densidad se consume.

### Muestra práctica — conector MPO/MTP `[V: muestra en mano, día 1]`

![[fotos/dia1-06-conector-mpo-mtp-muestra.png]]

- Conector **MPO/MTP** en fibra **amarilla → single-mode (OS2)**, cubierta **verde → pulido APC (angled)** y lengüeta/pestillo azul de extracción (push-pull). `[V: foto]`
- Se ve la cara frontal con la guía de alineación y el cuerpo con el pestillo para bloquear en el adaptador; el cable es un multi-fibra (troncal).
- Por confirmar: número de fibras del conector (12/24) y si es MTP (marca Siemon/US Conec) vs MPO genérico `[?]`.

### Pérdidas y sumatoria por todo el tramo — single-mode (Siemon vs competencia) `[V: diapositiva 11, día 1]`

![[fotos/dia1-08-perdidas-single-mode-siemon-vs-competencia.png]]

**LC Jumper Connector** (dB por conector)

| Clase | Siemon | Competidor 1 | Competidor 2 | Competidor 3 |
|---|---|---|---|---|
| Standard | 0.60 | 0.67 | N/A | N/A |
| Low Loss | N/A | 0.45 | 0.75 | 0.75 |
| Ultra Low Loss (ULL) | **0.20** | 0.25 | 0.25 | 0.50 |

**MPO Trunk Connector**

| Clase | Siemon | Competidor 1 | Competidor 2 | Competidor 3 |
|---|---|---|---|---|
| Standard | 0.60 | 0.67 | N/A | N/A |
| Low Loss | N/A | 0.45 | 0.75 | 0.75 |
| Ultra Low Loss (ULL) | **0.30** | 0.35 | 0.35 | 0.50 |

**MPO-to-LC Module**

| Clase | Siemon | Competidor 1 | Competidor 2 | Competidor 3 |
|---|---|---|---|---|
| Standard | 1.0 | N/A | N/A | 0.75 |
| Low Loss | N/A | 1.05 | 1.0 | N/A |
| Ultra Low Loss (ULL) | **0.50** | 0.60 | 0.60 | N/A |

- **Idea del tramo:** la pérdida total del enlace es la **sumatoria** de todas las conexiones y empalmes a lo largo del canal (jumper + trunk + módulo + adaptadores, ida y vuelta). Cada 0.05–0.10 dB que ahorra un conector se multiplica por el número de puntos → la ganancia real está a nivel de **presupuesto de enlace (link loss budget)**. `[V: clase]`
- Lectura: en ULL Siemon va **0.05–0.10 dB mejor por conexión** que el competidor (LC 0.20 vs 0.25; MPO 0.30 vs 0.35; módulo 0.50 vs 0.60). En un tramo con ~6–8 conexiones la diferencia suma ~0.5–0.8 dB. `[? cálculo de ejemplo]`

### Interconexión entre puertos SFP — 3 tipos `[V: diapositiva 12, día 1]`

![[fotos/dia1-09-interconexion-puertos-sfp-3-tipos.png]]

- Escenario: **Switch (Side A) → Server (Side B)** por puerto SFP. "No todas las opciones de conexión son iguales; algunos ofrecen más valor."
- **1) DAC** — Direct Attach Copper: cable de cobre directo con transceivers integrados en los extremos (sin módulos externos).
- **2) AOC** — Active Optical Cable: cable de fibra con los transceptores ópticos integrados en los extremos.
- **3) Módulo transceptor + jumper de fibra** — transceiver extraíble (SFP/QSFP/OSFP) en cada puerto y un jumper de fibra entre ellos.
- Diferencias por comparar (pendiente de ampliar en clase): alcance, costo, consumo, latencia, si el transceiver es reutilizable o queda "atado" al cable. `[?]`

### Tipos de transceptores: SFP, QSFP-DD (dual density) y OSFP `[D: normas — ampliación]`

**Idea central:** el factor de forma define cuántos carriles eléctricos lleva el módulo, su ancho en la jaula del switch y cuánto calor puede disipar. A igual velocidad por carril, más carriles = más velocidad total, pero también más consumo y necesidad de disipador.

| Familia | Sigla | Carriles | Ancho típico | Uso típico |
|---|---|---|---|---|
| **SFP** | Small Form-factor Pluggable | 1 carril (1x) | ~14.5 mm | 1G/10G (SFP/SFP+), 25G (SFP28) |
| **SFP DD** | SFP Double Density | **2 carriles (2x)** en la misma jaula de un SFP | ~14.5 mm | 50G (SFP56-DD: 2×25G), 100G (SFP56-DD 2×50G PAM4) |
| **QSFP** | Quad SFP | 4 carriles (4x) | ~18.35 mm | 40G/100G (QSFP28), 200G (QSFP56) |
| **QSFP DD** | QSFP Double Density | **8 carriles (8x)** en una jaula QSFP | ~18.35 mm | 400G (4×100G o 8×50G), **800G** (8×100G) |
| **OSFP** | Octal SFP | **8 carriles (8x)** | ~22.58 mm, más alto y largo (~107 mm) | 400G (8×50G), **800G** (8×100G), **1.6T** (8×200G PAM4) |

- **SFP DD (dual density en formato SFP):** duplica los lanes dentro del ancho de un SFP → 100G donde antes cabía un 25G/50G, sin cambiar la densidad frontal del switch.
- **QSFP-DD (dual density en formato QSFP):** sucesor de QSFP28; mantiene las jaulas existentes y suma la segunda fila de contactos → 400G/800G con la misma anchura frontal.
- **OSFP (octal):** formato nuevo, más grande, diseñado desde cero para 800G/1.6T; mayor volumen y disipador (IHS/RHS visto en la diapositiva 15) → mejor margen térmico, hasta ~15 W por módulo y camino claro a 1.6T (8×200G).
- **QSFP224 / QSFP-DD224:** variantes de 224G por carril (PAM4) para 1.6T en formato QSFP-DD; la foto de la diapositiva 15 los cita como RHS/QSFP224 en breakouts 1:2 y 1:4.

**Cómo elegir en IA** `[criterio de diseño]`
- **400G:** QSFP-DD u OSFP (según jaula del switch/NIC).
- **800G:** QSFP-DD u OSFP, ambos 8 carriles; decide la **jaula instalada** y el **presupuesto térmico/faceplate**.
- **1.6T:** OSFP (8×200G) es la ruta dominante en NICs/GPU; QSFP-DD224 compite donde mandan las jaulas QSFP.
- **Regla práctica:** no se mezclan formatos — la jaula del puerto del switch/NIC manda; el cableado (DAC/AOC/transceptor+jumper) debe ser del mismo factor de forma en ambos extremos o con breakout declarado.

### Mejores prácticas en diseños de cableado para IA utilizando Plug & Play (P&P) `[V: diapositiva 13, día 1]`

![[fotos/dia1-10-mejores-practicas-diseno-cableado-ia-pnp.png]]

Fuente de la lámina: *NVIDIA Interconnect Cabling Requirements for IB NDR and 400G ETH Solutions, August 2024*.

Esquema izquierdo (dos casos de interconexión):
- **Multifibra (arriba)**: switches InfiniBand NDR 400G (QSFP/OSFP) con **trunk MPO APC/APC** y breakouts MPO→OSFP de nodo de cómputo (p. ej. QSFP112, 2x400G); los extremos del trunk quedan en paneles de patch P&P con MPO/APC.
- **Single-mode (abajo)**: enlaces OSFP/QSFP112 single-mode con trunk **MPO APC/APC single-mode** y breakouts.
- Notas de longitud del esquema: el trunk entre switches/paneles; los **trunk cables** son de longitud fija (el diagrama indica "trunk cable length 40m" en el caso superpuesto de self-contained) `[? leer con más detalle en la foto]`.

**Tabla de requisitos** (componente → parámetro):

| Parámetro | MPO MM Patch/Trunk | MPO SM Patch/Trunk | LC SM Patch/Trunk |
|---|---|---|---|
| Tipo y grado | MPO low loss o MTP Elite, **Green Tab** | MPO low loss o MTP Elite, **Green Tab** | LC low loss grado B (IEC 61753-1), housing azul |
| **IL máx.** | 0.35 dB | 0.35 dB | 0.25 dB |
| **RL máx.** | -35 dB | -60 dB | -55 dB |
| Género | Hembra para patch, macho para trunk | Hembra para patch, macho para trunk | N/A |
| Pulido (end face) | APC | APC | UPC |
| Cumplimiento | IEC 61754-7 / EIA-TIA-604-5 (FOCIS-5) | IEC 61754-7 / EIA-TIA-604-5 (FOCIS-5) | IEC 61754-20 / TIA 604-10-A (LC) |
| Grado fibra | OM3 ≤30 m; OM4 30 m < L ≤ 50 m | OS2 | OS2 |
| Atenuación | 3 dB/km | 0.4 dB/km | 0.4 dB/km |
| Cumplimiento fibra | ITU-T G.651.1 | ITU-T G.652D y G.657.A1 | ITU-T G.652D y G.657.A1 |

- **Conclusión de la lámina:** *"El cableado estructurado (paneles de conexión) requiere componentes ULL"* → para IA se exige **Ultra Low Loss** en patch/trunk/paneles; en ULL los troncos van en APC y el presupuesto de pérdida se hace con IL máx. desde el diseño.
- Regla práctica: **MM solo hasta ≤50 m** (OM3/OM4); a distancias mayores del tramo de IA se usa **SM OS2**.

### Efficient Cabling Scale-Out — Leaf Switch a Spine Switch `[V: diapositiva 14, día 1]`

![[fotos/dia1-11-efficient-cabling-scale-out-leaf-spine.png]]

- **Arquitectura**: 4 spines de **800G** interconectados en malla completa con las hojas (leaf) que sirven a **2 GPU Pods** (~400G GPU Nodes); el spine-lo hoja es el "scale-out".
- **Cableado estructurado MPO/MTP** — single/multimode:
  - Trunks de **128 fibras MTP(A/P) a MTP(A/P) Base-8 Type B OS2 ULL** (dos troncales en la lámina) que llegan a **adapter plates de 8 puertos Type-A MPO/MTP**.
  - Breakouts **8 Fiber MTP(A/U) a MTP(A/U) Base-8 Type B OS2** (jumpers) desde cada adapter plate hacia los puertos de los switches (16 por lado) y hacia cada nodo.
  - Orden: switch → jumper 8F → adapter plate → trunk 128F → adapter plate → jumpers → nodo/leaf.
- Partes citadas en la lámina: `2x LVM3-MPO-DN-A` (adapter plate 8 puertos Type-A) y `16 x C2P2FF-xx-B` (jumper 8F MTP(A) a MTP(A), Base-8 Type B, OS2) `[? part numbers leídos de la foto — verificar]`.
- Idea: con P&P el tendido se arma como **estructurado** (trunk fijo + jumpers cortos) y se escala agregando jumpers/trunks sin rehacer todo; la ventaja es en despliegue y mantenimiento, no solo en pérdida.

### Roadmap HIS — OSFP 1.6T (200G por lane, PAM4) `[V: diapositiva 15, día 1]`

![[fotos/dia1-12-roadmap-his-osfp-1.6t.png]]

**Largos máximos por tipo (200G por lane, PAM4)** — importante:
- **DAC (cobre pasivo): 1.5 m** → máximo 1.5 m, no 2 m.
- **Active Copper (ACC, cobre activo): 3 m**.
- **AOC (fibra activa): > 30 m**.

**Roadmap**: `up to 800G AOC/XOC/XCR` y `LPO/XPO/XLR` lanzados en **2025H2**; **1.6T Copper Products** en **2026H1 (TBD)**; **1.6T Fiber Products** en **2026H2 (TBD)**.

**Configuraciones de breakout (Ethernet y XDR):**
- 1:1 — OSFP-HIS/RHS 1.6T → CR8/SR8 a CR8/SR8.
- 1:2 — OSFP-IHS 1.6T → CR8/SR8 a **CR4/SR4** (OSFP-RHS o QSFP224) **800G**.
- 1:4 — OSFP-IHS 1.6T → CR8/SR8 a **CR2/SR2** (OSFP-RHS o QSFP224) **400G**.

**Siglas**: `IHS` = Integrated Heatsink · `RHS` = Riding Heatsink (Flat Top).

### Requisitos de cableado de interconexión NVIDIA — Max Channel IL = 2 dB `[V: diapositiva 16, día 1]`

![[fotos/dia1-13-requisitos-cableado-interconexion-nvidia-max-il-2db.png]]

Fuente: *NVIDIA Interconnect Cabling Requirements for InfiniBand NDR/XDR and 400/800G ETH Solutions, June 2025*.

**Qué significa:** NVIDIA especifica que el **canal óptico completo** (de transceptor a transceptor) no puede pasar de **2 dB de pérdida de inserción (IL)** para NDR/XDR y 400/800G. Es un presupuesto (budget) que se reparte entre fibra + todas las conexiones.

**Requisitos NVIDIA end-to-end:**

| Parámetro | MPO MM Patch/Trunk | MPO SM Patch/Trunk | LC SM Patch/Trunk |
|---|---|---|---|
| Máx. interfaces (conectores) en el enlace | 4 → **2 pares mated MPO** | 4 → **2 pares mated MPO** | 4 → **2 pares mated LC** |
| Adaptador MPO/MTP (patch panel) | **Type A (Key Up – Key Down)**, GR-1435 | **Type A (Key Up – Key Down)**, GR-1435 | A-B per TIA-568 |
| Largo máximo | **50 m** | **500 m** | **2 km** |
| IL máx. del canal | **2 dB** | **2 dB** | **2 dB** |

- **"4 interfaces = 2 pares mated"**: cada par mated (un adaptador/panel o un acople de troncales) suma 2 conectores. 4 interfaces = 2 acoples en todo el tramo → el diseño admite **dos puntos de conexión** (p. ej. panel + panel), no más.
- **Nuevos límites máximos de canales**; **Siemon Ultra-Low-Loss proporciona margen**.

**Ejemplo de presupuesto** `[cálculo propio sobre los datos de la lámina]`:

| Canal                                | Fibra   | 2 pares ULL | Total       | Margen sobre 2 dB    |
| ------------------------------------ | ------- | ----------- | ----------- | -------------------- |
| MPO MM 50 m (3 dB/km)                | 0.15 dB | 0.60 dB     | **0.75 dB** | 1.25 dB              |
| MPO SM 500 m (0.4 dB/km)             | 0.20 dB | 0.60 dB     | **0.80 dB** | 1.20 dB              |
| LC SM 2 km (0.4 dB/km)               | 0.80 dB | 0.40 dB     | **1.20 dB** | 0.80 dB              |
| LC SM 2 km con LC estándar (0.60 dB) | 0.80 dB | 1.20 dB     | **2.00 dB** | 0.00 dB ← sin margen |

- Lectura: con **ULL** hay margen de sobra (0.8–1.25 dB), y con componentes estándar en LC a 2 km se **consume todo el presupuesto** (2.00 dB). Cada panel extra (par mated) o cada conector standard se come el margen → por eso NVIDIA exige ≤2 pares mated y por eso ULL no es opcional en IA.

### Fiber Shuffle 8-Plane — Mapeo doble de fibra 4x4 (ruta 200G) `[V: diapositiva 17, día 1]`

![[fotos/dia1-14-fiber-shuffle-8-plane-mapeo-4x4.png]]

- **Configuración usada para Vera Rubin NVL72**: 4 trays con **GPU 1/1** y 4 trays con **GPU 1/2**; cada tray sale a **800G**. Cada GPU tiene **dos puertos CX-9 (ConnectX-9) NIC**.
- **Shuttle 1** (trays 1–4) → **Planos 1–4**; **Shuttle 2** (trays 1–4) → **Planos 5–8** → 8 planos en total, con 64 puertos 1.6T LEAF por rail (Rail 1 de 4).
- **Mapeo 4x4 (doble fibra)**: cada tray se reparte entre 4 planos/hojas distintos → **4 enlaces por tray**, 200G por ruta.
- **Por qué conviene (idea del instructor)**: `[V: clase]`
  - **Performance**: se suman los 4 caminos en paralelo (4 × 200G = 800G por tray) → más ancho de banda agregado.
  - **Redundancia**: si se **daña 1 de los 4 enlaces**, no se pierde el total — se cae a **3/4 de la capacidad (75%)**; el tráfico sigue por los otros tres. Degradación parcial, no caída total.
  - ¿Y si falla el switch/plano completo? Cada tray tiene presencia en 4 planos distintos → sobrevive con los otros 3 planos.
- Nota de la lámina: *"everything from the same GPU will be on the same switch 'Rail'"* → los dos puertos CX-9 de una misma GPU van al mismo rail.

### Siemon DSX Ready Products (NVIDIA AI Factory) — módulos por panel `[V: diapositiva 18, día 1]`

![[fotos/dia1-15-siemon-dsx-ready-nvidia-ai-factory.png]]

- **Ultra alta densidad** por panel (la lámina muestra una bandeja con 8 módulos verdes insertables).
- **Capacidad de 3456 F (MMC16)** → 3456 / 16 = **216 conectores MMC16** de 16 fibras. `[cálculo]`
- **Capacidad de 576 F (MPO8)** → 576 / 8 = **72 conectores MPO8** de 8 fibras. `[cálculo]`
  - Relación entre ambas capacidades: 3456/576 = **6×** (misma bahía con MMC16 vs MPO8).
- **Inserción/retirada de módulos por panel, frontal y posterior** (acceso por ambos lados).
- **Gestores de cables opcionales** delanteros y traseros.
- Pendiente: cuántos módulos exactos trae el panel (la imagen muestra 8) y si las cifras 3456 F / 576 F son **por panel** o por **gabinete completo** `[?]`.

### Bulk I/O Rollable Ribbon Fiber — fibra óptica de alta densidad de hilos `[V: diapositiva 19, día 1]`

![[fotos/dia1-16-bulk-io-rollable-ribbon-fiber.png]]

- **Ribbon enrollable IBR de 200 µm en base 16** (fibras en cinta enrollable, 16 fibras por ribbon).
- Capacidades: **864, 3456 y 6912 fibras**.
- Fibra **ITU-T G.657.A1 o A2** (curvatura reducida — bending insensitive, ver gráfico de radio de curvatura vs fibra G.652).
- **I/O OFNR, LS0H** (jacket plenum / low smoke zero halogen).
- Composición del cable (ejemplo 3456 F): **12 × 288F sub-units** = 12 × (18 ribbons × 16F) → 3456 fibras `[cálculo]`:
  - Elementos: *Sub-unit jacket*, *Ribbon*, *Strength member*, *Wrapping tape*, *Central strength member*, *Outer sheath*, *Strength member*, *Ripcord*.
  - Chaqueta exterior amarilla (single-mode).

### Encima del panel de parcheo del rack — ARPP / CTR `[V: diapositiva 20, día 1]`

![[fotos/dia1-17-arpp-encima-patch-panel-rack.png]]

- **Siemon CTR** = rack de bandeja para cables montado **encima del patch panel del rack (ARPP = Above Rack Patch Panel)**. Solución para racks con poco espacio: el patch panel sale del rack y va arriba, en la bandeja.
- **Evita colectores de refrigeración líquida y PDUs** dentro del rack (libera esos espacios).
- **Crea un entorno de rack**:
  - SCS instalado y **probado antes** de que el equipo se instale.
  - Actualizaciones más eficientes.
  - **Alimentación y refrigeración desde abajo; SCS desde arriba** (flujo separado).
  - Crea **longitudes repetibles** para los cables de los equipos (jumpers idénticos, fáciles de reemplazar).
- Disponible en **2U, 4U y 6U**; opciones de montaje versátiles.
- Idea: al sacar el patcheo del rack, se gana espacio vertical para GPUs/PDUs/manifolds y el tendido queda ordenado por arriba.

### Longitudes máximas de Canal y Enlace Permanente — Longitud de Canal `[V: diapositiva 21, día 1]`

![[fotos/dia1-18-longitudes-maximas-canal.png]]

- Aplica a **Cat 5e (Clase D), Cat 6 (Clase E), Cat 6A (Clase EA), Cat 7 (Clase F) y Cat 7A (Clase FA)**.
- **Longitud máxima del canal: 100 m (328 pies)**.
- **Cat 8.1 (Clase I) y Cat 8.2 (Clase II): máximo 30 m**.
- Diagrama: **FD** (floor distributor / patch panel) → *horizontal cabling* → **TO** (outlet) → *equipment cord*. El **canal** = el enlace permanente + los cords de equipo y de patch.
- Enlace permanente: **90 m máx.** (ver *Longitud del cableado horizontal* más abajo; el canal suma 100 m con los cords).

### Especificaciones de Fibra Óptica (ficha técnica) `[V: diapositiva 22, día 1]`

![[fotos/dia1-19-especificaciones-fibra-optica.png]]

| Categoría | Long. onda (nm) | Atenuación máx. (dB/km) | Ancho de banda modal sobrecargado mín. (MHz·km) | Ancho de banda modal efectivo mín. (MHz·km) |
|---|---|---|---|---|
| **Multimodo OM1** 62.5/125 µm | 850 | 3.5 | 200 | No requerido |
| | 1300 | 1.5 | 500 | No requerido |
| **Multimodo OM2** 50/125 µm | 850 | 3.5 | 500 | No requerido |
| | 1300 | 1.5 | 500 | No requerido |
| **Multimodo OM3** 50/125 µm | 850 | 3.5 | 1500 | 2000 |
| | 1300 | 1.5 | 500 | No requerido |
| **Multimodo OM4** 50/125 µm | 850 | 3.5 | 3500 | 4700 |
| | 1300 | 1.5 | 500 | No requerido |
| **Multimodo OM5** 50/125 µm | 850 | 3.0 | 3500 | 4700 |
| | 953 | 2.3 | 1850 | 2470 |
| | 1300 | 1.5 | 500 | No requerido |
| **Monomodo OS1a** | 1310 | 1.0 | — | — |
| | 1550 | 1.0 | — | — |
| **Monomodo OS2** | 1310 | 0.4 | — | — |
| | 1383 | 0.4 | — | — |
| | 1550 | 0.4 | — | — |

- Lecturas clave: MM **850 nm** es la ventana de trabajo (3.5 dB/km; OM5 nuevo 3.0 dB/km y **953 nm** extra para WDM); SM **1310/1550 nm a 0.4 dB/km** (OS2) vs OS1a 1.0 dB/km → de ahí el presupuesto de 2 km en LC SM.
- OM3→OM4→OM5 sube el ancho de banda efectivo (2000 → 4700 MHz·km); OM1/OM2 no declaran ancho efectivo.

### Conectividad — tipos de conectores (LC, SC, MPO/MTP) `[V: diapositiva 23, día 1]`

![[fotos/dia1-20-conectividad-lc-sc-mpo-mtp.png]]

- **SC Connector** (Fig. 2-7): conector **push-pull cuadrado**, férula de 2.5 mm; en la foto, **dúplex** (dos SC unidos por clip) con housing azul (UPC) sobre fibra amarilla SM.
- **LC Connector** (Fig. 2-8): conector **pequeño** (Small Form Factor), férula de 1.25 mm, con pestillo tipo clip/Latch; en la foto **dúplex** con housing azul (UPC).
- **MPO/MTP Connector** (Fig. 2-9): conector **multi-fibra** rectangular con pestillo y housing **verde (APC)**; una sola férula para 8/12/16/24 fibras; el MTP es la versión mejorada de US Conec/Siemon del MPO.
- Detalle por confirmar: en la foto el SC/LC son **SM azul = UPC** (no APC verde) — coherencia con la tabla de requisitos `[?]`.

### 🎯 Tipos/Métodos de Pulido — puntas de conectores (NOTA DE EXAMEN) `[V: diapositiva 24, día 1]`

> 🎯 **Nota de examen:** distinguir PC/UPC vs APC y el ángulo de 8°.

![[fotos/dia1-21-tipos-metodos-pulido.png]]

- **PC (Physical Contact)** y **UPC (Ultra Physical Contact)**: pulido plano; se usan ampliamente en conectores **multimodo y monomodo**. Housing típico **azul**.
- **APC (Angled Physical Contact)**: pulido **angulado, típicamente 8°**; se usa en conectores **monomodo** en **telecomunicaciones, video, PON y DAS** para mejorar el **RL (Return Loss / pérdida por retorno)**. Housing típico **verde**.
- **Todo conector MTP monomodo viene pulido APC** (dato de examen).

### 🎯 Código de colores de conectores (NOTA DE EXAMEN) `[V: diapositiva 25, día 1]`

> 🎯 **Nota de examen:** color del housing = tipo de fibra + pulido.

![[fotos/dia1-22-codigo-colores-conectores.png]]

- **Multimodo**
  - **Beige** → OM1 / OM2
  - **Aqua** → OM3 / OM4
  - **Erica Violet** → OM4
  - **Verde Lima** → OM5
- **Monomodo PC & UPC** → **Azul**
- **Monomodo APC** → **Verde**

(Fig. 2-12: LC connectors codificados por color.)

### Topología — estrella con distribuidor de piso (FD/HC) `[V: diapositiva 26, día 1]`

![[fotos/dia1-23-topologia-estrella-distribuidor-piso.png]]

> 3.2 La topología física del cableado horizontal deberá estar configurada como **topología de estrella**, con cada salida/conector de telecomunicaciones (**TO**) conectada a un **distribuidor de piso (FD/HC)**.

- Jerarquía del diagrama: **BD/MC** (distribuidor de edificio / main cross-connect) → *backbone cabling* → **FD/HC** (floor distributor / horizontal cross-connect) → *horizontal cabling* → **TO** (outlet).
- **CP opcional** (consolidation point) entre FD/HC y los TO: punto de consolidación con varios TO agrupados.
- Líneas punteadas entre FD/HC y entre BD/MC = enlaces de backbone/redundancia entre distribuidores.
- Regla: cada TO va **directo (en estrella)** a su FD/HC — sin cascadas ni derivaciones entre outlets.

### 🎯 Derivaciones punteadas y empalmes (NOTA DE EXAMEN) `[V: diapositiva 27, día 1]`

![[fotos/dia1-24-derivaciones-punteadas-empalmes.png]]

- **3.7** No se permite el uso de **derivaciones punteadas (bridged taps)** en el cableado horizontal (ej.: splitter, sangrado).
- **3.8** **No se usan empalmes** en cableado horizontal de **par trenzado balanceado** (cobre).
- **3.9** Fibra óptica: por el uso de terminaciones con pigtails, **máximo 2 empalmes** en cableado horizontal entre transmisor y receptor. **Con punto de consolidación (CP): hasta 4 empalmes**, siempre que la pérdida total quede dentro del presupuesto aceptado.
- El diagrama muestra el CPE → FD/HC → TO(s) **sin derivación** (el TO doble está tachado) y los empalmes por fusión (foto de la derecha).

### Longitud del cableado horizontal (enlace permanente) `[V: diapositiva 28, día 1]`

![[fotos/dia1-25-longitud-cableado-horizontal.png]]

- **3.10** La longitud del cable entre la **TO** (salida/conector de telecomunicaciones) y el **FD/HC** no debe exceder **90 m (295 ft)**, independientemente del medio (**cobre o fibra**).
- **3.11** Para el sistema **Siemon Z-MAX Cat 6A TERA 1000 y 2000**, se soporta una distancia **mínima de 3 m (10 ft)** entre FD/HC y la TO.
- Diagrama: **Permanent Link — Maximum length 90 m**, "3 m min supported".
- **Nota de la lámina:** para **cobre**, si la temperatura ambiente del edificio es **> 20 °C**, el cableado debe **reducirse** según el requisito de la norma aplicable (derating por temperatura).
- Cierra el pendiente: **enlace permanente = 90 m máx.** → **canal = 100 m máx.** (los 10 m restantes son los cords).

### Longitud de jumpers / patch cords y cordones de equipo `[V: diapositiva 29, día 1]`

![[fotos/dia1-26-longitud-jumpers-patch-cords.png]]

- **3.12** La longitud **combinada** de los cordones (par trenzado balanceado o fibra óptica) usados para formar el **Distribuidor de Piso / Cross-connect Horizontal**, **incluyendo el cable del equipo**, **no excederá 5 m (16 ft)** en la instalación del cross-connect.
- Diagrama: FD/HC → *Cross-connect facility patch/equipment cords or fibre jumper **5 m max*** → (TO) → *equipment cord*; en el caso inferior hay dos patch panels (cross-connect) y el jumper cuenta junto con los cords.
- Lectura: el tope de 5 m es **patch cord + cordón de equipo en el lado del FD/HC**; el otro extremo (work area) sigue bajo la regla del canal de 100 m.

### Principios de cableado — oficina abierta (MUTOA) `[V: diapositiva 30, día 1]`

![[fotos/dia1-27-principios-cableado-oficina-abierta-mutoa.png]]

- **3.22** El **MUTOA** (Multi-User Telecommunications Outlet Assembly) debe ser **etiquetado con la distancia máxima permitida** para el cordón de equipo/área de trabajo.
- **3.23** El MUTOA se ubica en **lugares permanentes y totalmente accesibles**: columnas de edificios, muros permanentes.
- Diagrama: **TR (Telecommunication Room)**: FD/HC → *Horizontal Cross-connect* → cable horizontal (**H**) → **MUTOA** → *Work Area Cables* (**W**) → equipos; **C** = largo del work area cable, **máx. 20 m** en el MUTOA (etiqueta "20m Max").
- Idea: en oficina abierta los outlets se agrupan en un MUTOA (punto multiusuario) y los work area cords llegan a los puestos; por eso se etiqueta el máximo y se ubica en sitio fijo accesible.

### Punto de consolidación (CP) — qué se conecta y qué no `[D: norma — ANSI/TIA-568.1-E / TIA-569]`

- **Qué es:** un **conector fijo opcional** dentro del subsistema horizontal (Subsystem 1), **pasivo**, que sirve un racimo de áreas de trabajo (máx. **12 work areas**).
- **Sí se puede:**
  - Terminar el **cable horizontal** (par trenzado balanceado; fibra según TIA-568.3) en **jacks, panel de parcheo o bloque de conexión** (conector tipo **hembra** de interconexión).
  - Conectar **interconexión** aguas abajo hacia el **MUTOA / EO / TO** del área de trabajo (cable horizontal CP→TO, **mín. 5 m**) con los componentes de TIA-568.2/568.3.
  - Ubicarlo en **columna de edificio o muro permanente**, totalmente accesible (se admite en cielo falso o piso técnico si es registrable); opcionalmente en mobiliario **fijado** a la estructura.
- **No se puede:**
  - **Cross-connect / patch cords** dentro del CP: la conexión debe ser **interconexión**, no cruzada.
  - **Equipo activo** (switches, extenders, inyectores PoE) ni conectar **dispositivos directamente** al conector del CP (CP → MUTOA/EO → equipo).
  - **Más de un CP** en el mismo tramo horizontal (`no more than one CP connector in the same link`).
  - Mezclar **CP + punto de transición (TP)** ni **CP + HCP** (cross-connect horizontal del TR) en el mismo enlace.
  - **Cable backbone** ni derivar a otras áreas ajenas al racimo; no sirve de distribuidor.
  - Ubicarlo en **mueble móvil**, áreas obstruidas o lugares sin acceso; **< 15 m** desde el FD/HC (distancia mínima para evitar NEXT/return loss por conexiones cercanas en cobre).
- **Conteo de conexiones:** el CP es una de las **4 conexiones máx.** del canal (TO + CP + FD/panel …) y se prueba como enlace permanente; con MPTL no se usa CP.
- **Regla de oro:** CP = **interconexión pasiva**, **un solo CP por enlace**, **≥15 m del distribuidor**, **≤12 áreas de trabajo**; si necesita flexibilidad de cambios frecuentes → MUTOA; si es reconfiguración ocasional → CP.

### Diseño de Fibra Óptica Centralizada `[V: diapositiva 31, día 1]`

![[fotos/dia1-28-diseno-fibra-optica-centralizada.png]]

- Es una **alternativa al sistema distribuido** (cross-connects + equipo activo en cada cuarto): aquí el **equipo activo está centralizado en el cuarto de equipo (ER)** y la fibra llega directa al área de trabajo.
- **Restringido al interior del edificio** (no se usa entre edificios).
- Se permite una **interconexión o empalme** en la sala de telecomunicaciones entre el segmento **backbone intrabuilding** y el **horizontal** → da flexibilidad, manejabilidad y facilidad de migración a un sistema distribuido.
- Diagrama: ER (equipment cabinet, *equipment cord or cross-connect equipment*) → **backbone cable** → TR → **horizontal cable** → TO → work area cord → equipo. La leyenda marca **Channel cabling — maximum length 100 m including cords**; `[?]` la etiqueta "cable backup" del ER no es legible.

### Cordones de Fibra Óptica (área de trabajo) `[V: diapositiva 32, día 1]`

![[fotos/dia1-29-cordones-fibra-optica.png]]

- **3.31** Los cordones de fibra óptica en el área de trabajo deben ser:
  - **Construcción dúplex** (Ethernet 100 Mbps, 1 Gbps, 10 Gbps, 25 Gbps…).
  - **Del mismo tipo de fibra que el cableado**.
  - **Clasificados para el ambiente** donde se implementan: interior, interior/exterior u **OSP** (outdoor).
- **3.32** El sistema de cableado Siemon exige que los cordones de equipo de fibra en el área de trabajo usen **conectores dúplex con posicionador de polaridad**: **estilo LC** y **estilo SC**.
- Fotos: cordones dúplex LC/SC (colores azul/verde) y el kit de posicionador de polaridad.

### Salida de Fibra Óptica (TO) `[V: diapositiva 33, día 1]`

![[fotos/dia1-30-salida-fibra-optica.png]]

- **3.38** La salida de fibra debe:
  - **Proteger el cable** de fibra óptica.
  - Proveer mecanismo que asegure un **radio mínimo de curvatura de 25 mm (1 in)**.
  - **Almacenar al menos 1 m (3 ft)** de dos fibras de tubo apretado, con o sin forro, para efectos de terminación.
- Fotos: caja/outlet de fibra con guía de curvatura y espiral de almacenamiento (izq.) y caja abierta con gestor de holgura (der.).

### Empalmes en Fibra Óptica — presupuesto de atenuación `[V: diapositiva 34, día 1]`

![[fotos/dia1-31-empalmes-fibra-optica-atenuacion.png]]

- **3.51** Los empalmes de fibra óptica usados en un sistema de **Backbone** se limitan a un número aceptable que se basa en un **presupuesto aceptable de atenuación de enlace**.
- **Valores típicos por empalme:**
  - **Empalme por fusión: 0.04 – 0.08 dB** (typical) — foto: empalme de fusión y fusionadora.
  - **Empalme mecánico: 0.1 – 0.2 dB** (typical).
- Lectura: el mecánico cuesta ~2–3× más pérdida que la fusión; con presupuesto de 2 dB, 4 empalmes de fusión (0.16–0.32 dB) casi no pesan, mientras 4 mecánicos (0.4–0.8 dB) ya se comen hasta el 40% del presupuesto.

##### Inventario de atenuación e hilos (dictado del instructor) `[V: clase día 1]`

- **Inventario de atenuación**: cada tramo de backbone lleva su **hoja de presupuesto** con lo que ya está gastado en dB: fibra (km × dB/km) + empalmes (fusión 0.05 dB o mecánico 0.15 dB típico) + conectores (LC/MPO ULL) → **lo que queda de los 2 dB** es lo que puede consumir el resto del enlace.
  - Sin ese inventario no se puede decidir cuántos empalmes adicionales aguanta el tramo → por eso 3.51 dice "número aceptable según presupuesto aceptable".
- **Inventario de hilos**: contar **fibras del cable** (12/16/24/…) y cuántas quedan **libres** tras asignar las del enlace; la reserva es lo que permite crecer o reponer un hilo dañado sin tender cable nuevo. Cada hilo usado y cada empalme quedan registrados en el plano/etiqueta.

**Ejemplo de hoja** `[cálculo propio de ejemplo; valores típicos de la lámina]`:

| Tramo SM | Fibra | Empalmes | Conectores (2× LC ULL) | Total | Margen de 2 dB |
|---|---|---|---|---|---|
| 500 m, 2 fusiones | 0.20 dB | 0.10 | 0.40 dB | **0.70 dB** | 1.30 dB |
| 500 m, 4 fusiones | 0.20 dB | 0.20 | 0.40 dB | **0.80 dB** | 1.20 dB |
| 500 m, 4 mecánicos (0.15) | 0.20 dB | 0.60 | 0.40 dB | **1.20 dB** | 0.80 dB |
| 2 km, 2 fusiones | 0.80 dB | 0.10 | 0.40 dB | **1.30 dB** | 0.70 dB |

- En **hilos**: cable de 12F con 1 enlace dúplex → **2 usados, 10 de reserva** (16F → 14 libres; 24F → 22 libres). `[cálculo]`

### Cables Reconocidos en la Red de Backbone (soportados por Siemon) `[V: diapositiva 35, día 1]`

![[fotos/dia1-32-cables-reconocidos-red-backbone.png]]

Tipos de cable soportados por el Sistema de Cableado Siemon en **backbone**:
- **Par trenzado balanceado de 100 Ω de 4 pares**.
- **Multipar*** de par trenzado no blindado (**UTP**) de 100 Ω — **solo voz**.
- **Fibra óptica multimodo: OM3, OM4 y OM5**.
- **Fibra óptica monomodo: OS1 y OS2**.

(Nota: OM1/OM2 no aparecen en la lista de backbone → el backbone MM arranca en OM3.)

### Ubicación de los Espacios de Telecomunicaciones `[V: clase día 1 — lámina sin número]`

![[fotos/dia1-34-ubicacion-espacios-telecomunicaciones.png]]

- **3.64 — Lejos de fuentes EMI:** los espacios de telecomunicaciones deben ubicarse **lo más lejos posible** de cables y transformadores de energía, balastos electrónicos, fuentes y transmisores RF, motores grandes y generadores, radiotransmisores, equipos de Rayos X, radares, etc.
- **3.23 — Centro del piso y acceso público:** para optimizar la topología en estrella del cableado horizontal y evitar cuartos adicionales, el cuarto de telecomunicaciones se ubica **cerca del centro geográfico del piso** que atiende y debe ser **accesible desde áreas públicas**.
- **3.65 — Agua:** no se ubican **por debajo del nivel del agua** salvo con medidas preventivas contra filtración; no deben contener **tuberías o ductos de agua** salvo los necesarios para el soporte de los equipos de la sala.
- **Altura por inundaciones** `[V: dictado del instructor]` `[?]`: ubicar a **altura suficiente por encima de las últimas inundaciones — hasta 80 años en el pasado**. Confirmar el número exacto que dio el instructor (80 años).
- Fotos: sala inundable/al lado de tanques (izq.) y cuarto con tuberías de agua (der.) — ejemplos de lo que se debe evitar.

#### Referencia: niveles Tier I–IV (TIA-942 / Uptime Institute) `[D: norma]`

> **TIA-942** (Telecommunications Infrastructure Standard for Data Centers) define **4 tiers** de disponibilidad y seguridad de la infraestructura; a mayor tier, mayor disponibilidad. `[D]`

| Tier | Nombre | Topología / redundancia | Disponibilidad | Caída máx./año |
|---|---|---|---|---|
| **I** | Basic Capacity | 1 ruta, sin componentes redundantes (UPS/generador opcionales) | 99.671 % | ~28.8 h |
| **II** | Redundant Capacity | 1 ruta, componentes críticos **N+1** | 99.741 % | ~22.0 h |
| **III** | Concurrently Maintainable | **2 rutas**; mantenimiento sin apagar el IT | 99.982 % | ~1.6 h |
| **IV** | Fault Tolerant | **2 rutas activas** independientes; tolera cualquier falla | 99.991 % | ~0.4 h |

- Disponibilidad/caídas según **Uptime Institute**; TIA-942 (Anexo G) maneja la misma escala de 4 niveles (algunas fuentes citan 99.995 % para Tier IV). `[D]`
- Relación con la lámina: los datos de **ubicación** (lejos de EMI, centro del piso, fuera de riesgo de agua, altura de inundación) son requisitos de **infraestructura del sitio** que alimentan el tier del DC; `[?]` falta este cuadro en la clase para confirmar cómo lo enmarca el instructor.

#### Referencia: ANSI/BICSI 002 — Data Center Design and Implementation Best Practices `[D: norma]`

- **BICSI 002** es la norma de **mejores prácticas** para el diseño e implementación de data centers: cubre **selección del sitio, arquitectura, eléctrico, mecánico, protección contra incendios, seguridad, cableado y operaciones** (requisitos + prácticas recomendadas). Ediciones: 2010, 2014, 2019, 2024. `[D]`
- Define **5 clases de disponibilidad (Class 0 a Class 4)** y **5 clases de confiabilidad (F0 a F4)**; se elige la clase con un método de 4 pasos (nivel operacional — horas al año para mantenimiento programado, disponibilidad operacional — caída anual permitida, impacto de la caída, y topología). `[D]`

| Clase disponibilidad | Topología / redundancia |
|---|---|
| **Class 0** | Ruta única; no cumple los requisitos de Class 1 o superior |
| **Class 1** | Ruta única, **sin redundancia** |
| **Class 2** | Ruta única con **componentes redundantes** (N+1) |
| **Class 3** | **Concurrently maintainable** (mantenimiento sin apagar el IT) |
| **Class 4** | **Fault tolerant** (tolera fallas, rutas independientes) |

- Equivalencia práctica con TIA-942: **Class 1 ≈ Tier I, Class 2 ≈ Tier II, Class 3 ≈ Tier III, Class 4 ≈ Tier IV** (no son idénticas: BICSI añade Class 0 y separa la clasificación de confiabilidad F0–F4). `[D]`
- Clases de confiabilidad F0–F4 (rangos de disponibilidad aproximados según BICSI): F0 >99.00 % · F1 99.00–99.90 % · F2 99.90–99.99 % · F3 99.99–99.999 % · F4 99.999–99.9999 %. `[D — cifras de referencia, confirmar con la tabla de clase]`

### Acceso/Funcionalidad del cuarto de telecomunicaciones `[V: clase día 1 — lámina sin número]`

![[fotos/dia1-35-acceso-funcionalidad-cuarto-telecom.png]]

- **3.66** El cuarto de telecomunicaciones debe estar **dedicado a la función de telecomunicaciones** (no se comparte con otros usos del edificio).
- **3.67** El acceso se permite **sólo al personal de servicio autorizado**; no debe compartirse con servicios del edificio que puedan interferir con los sistemas de telecomunicaciones ni usarse para servicios de mantenimiento del edificio.
- Fotos: cuarto invadido por cables/cajas/alacena (izq. — ejemplo de lo prohibido) y el carro de aseo (der. — mantenimiento del edificio no debe entrar ni guardar cosas allí).

### Cuarto de Equipos — piso medio y expansión `[V: clase día 1 — lámina sin número]`

![[fotos/dia1-36-cuarto-de-equipos-piso-medio.png]]

- En un edificio de varios pisos, el **Cuarto de Equipos** se recomienda **lejos de áreas que limiten su expansión**: ascensores, paredes fijas de soporte, áreas mecánicas.
- Cuando sea práctico, ubicarlo en el **piso medio** y **cerca de las canalizaciones** que comunican con los cuartos de telecomunicaciones de los otros pisos → facilita el acceso y la expansión. `[V: dictado del instructor]`
- Foto: gabinete de equipos en sala dedicada.

### Espacios de Telecomunicaciones — canalizaciones y cortafuegos `[V: diapositiva 36, día 1]`

![[fotos/dia1-33-espacios-telecomunicaciones-cortafuegos.png]]

**Regulaciones, códigos y estándares**
- **3.60** Se deben cumplir todos los estándares, códigos y regulaciones aplicables.

**Canalizaciones**
- **3.61** Las **mangas, ranuras y perforaciones** no deben dejarse abiertas, salvo durante la instalación del cable; se usan **sistemas cortafuego** adecuados según los estándares/códigos/reglamentos, de tal forma que puedan **reabrirse y sellarse sin dañar la planta de cableado** instalada.
- **3 tipos de materiales de aislamiento recinto a recinto (protección contra incendios)** `[V: dictado del instructor — falta precisar cuáles 3]` `[?]` → se anota: se pasan de un recinto a otro con sellos/aislamientos cortafuego; falta el nombre de los 3 materiales (candidatos típicos: espuma/masilla intumescente, almohadillas o cojines, collarines/cinta).
- Fotos: peinado de cables en rack (izq.) y paso de bandejas por muro con **barrera cortafuego roja** en la penetración (der.).

### Cableado Backbone — resumen de lo visto `[V: día 1]`

- **Medios reconocidos (Siemon):** par trenzado balanceado 100 Ω 4 pares; multipar UTP 100 Ω (solo voz); fibra MM **OM3/OM4/OM5**; fibra SM **OS1/OS2**.
- **Empalmes (3.51):** en backbone el número se limita al que aguante el **presupuesto de atenuación del enlace** — fusión **0.04–0.08 dB** vs mecánico **0.1–0.2 dB** típicos.
- **Inventario:** hoja de atenuación (fibra + empalmes + conectores contra el presupuesto de 2 dB) y conteo de **hilos usados/reserva** del cable.
- **Transceptores:** el presupuesto lo fija NVIDIA/el estándar: **≤2 dB por canal**, ≤4 interfaces (2 pares mated), MM 50 m / MPO SM 500 m / LC SM 2 km.
- **Pendiente de ver en clase:** distancias máximas propias del backbone (ED→FD, FD→BD) y requisitos de backbone en fibra de un solo modo `[?]`.

### Cableado SPE para edificios inteligentes (Single Pair Ethernet) `[D: normas — ampliación]`

**Qué es:** Ethernet sobre **un solo par trenzado** (en vez de 4 pares). Permite **datos + alimentación (PoDL)** por el mismo par, con cable y conector más pequeños → ideal para sensores y dispositivos de edificio.

**Estándares base** `[D]`
- **IEEE 802.3bw — 100BASE-T1** (100 Mb/s, corto alcance ~15 m) · **802.3bp — 1000BASE-T1** (1 Gb/s, hasta ~40 m).
- **IEEE 802.3cg — 10BASE-T1L** (10 Mb/s, **hasta 1000 m**) y **10BASE-T1S** (bus multipunto).
- **IEEE 802.3bu — PoDL** (Power over Data Lines): potencia por el mismo par.
- **ANSI/TIA-568.5** (feb-2022): canales **SP1-1000** (AWG18, 1000 m) y **SP1-400** (AWG23, 400 m), 0.1–20 MHz; también en **ISO/IEC 11801-1 AMD1**.
- **ISO/IEC 11801-6** (servicios distribuidos del edificio): iluminación, CCTV, control de acceso, DAS, alarmas.

**Aplicaciones del edificio inteligente (las que nombró el instructor)** `[V: dictado]`
- **Iluminación PoE** — luminarias alimentadas por el mismo par (DALI/0-10V + PoDL).
- **CCTV** — cámaras IP con datos + energía por un par.
- **Control de acceso y puertas** — cerraduras electromagnéticas, lectores, controladoras.
- **Detección/evacuación y alarma contra incendios** — sensores y estaciones (segmentos de bajo consumo).
- **DAS (sistema de antena distribuida)** — remotos de antena en el edificio.
- **LAN** — puntos de red de baja velocidad (10BASE-T1L/T1S, 100BASE-T1).
- **Sistemas de localización** — RTLS, sensores de presencia/ocupación.

- Ventaja de diseño: unificas servicios del edificio en **cableado estructurado de 1 par** (más barato, más delgado, longitudes largas con T1L) en vez de buses propietarios; `[?]` pendiente que el instructor pase la lámina de SPE para marcarla `[V]` y agregarla al repaso.

### Tierras y puesta a tierra — todo equipo y rack aterrizado `[V: dictado del instructor]`

**Por qué importa (objetivo):**
- **Seguridad de personas y equipos** ante falla o contacto con energía.
- **Referencia estable de tensión** y retorno correcto de corrientes → evita daños en electrónica, datos erráticos y resets.
- **Drenaje de ruido/EMI** (blindajes, bandejas, armaduras) y protección ante **rayos/transitorios** y **bucles de tierra**.
- **Cumplimiento**: NEC/NFPA 70 Art. 250, **ANSI/TIA-607** (bonding & grounding de telecomunicaciones), TIA-942, ISO/IEC 30129, BICSI. `[D: norma]`

**Infraestructura de tierra `[D]`**
- **TMGB / PBB** (primary bonding busbar) en el cuarto de entrada/equipo; **TGB** en cada cuarto de telecomunicaciones (barra de cobre con perforaciones).
- **Conductores**: cable de cobre aislado **verde**, continuo, sin empalmes; tamaño según tabla (típico 6 AWG / 13.3 mm² para **rack bonding conductor**).
- **Racks y gabinetes**: cada rack unido a la barra (**rack bonding conductor**, RBC) — nunca en cadena/"daisy chain", con terminales y **torque** correctos.
- **Equipos**: el chasis queda aterrizado por el conductor de la PDU/cordón con tierra + el bonding del rack; **bandejas, canaletas, patch panels y armadura de fibra** también se bonded a la barra.
- **DC**: cada fila/rack atado a la barra de fila → barra principal → sistema de tierra de la edificación; verificar **continuidad y resistencia** en preventivo.
- **Criterio eléctrico:** resistencia máxima **≤ 5 Ω** entre cualquier par de puntos del sistema de grounding/bonding (TIA-607/BICSI TDMM); se mide con telurómetro/milli-ohmímetro. `[D]`

- **Mensaje del instructor** `[V: dictado]`: **ningún** equipo ni rack se deja sin tierra; un equipo sin aterrizaje es un riesgo de seguridad y de falla. `[?]` pendiente la lámina de tierra para foto/`[V]`.

### Fibre Channel Speeds — velocidades por generación `[V: diapositiva, día 1]`

![[fotos/dia1-37-fibre-channel-speeds.png]]

Cierra el bloque del día 1 sobre lanes/velocidad por carril (diapositivas 12–15: DAC/AOC/transceptor, 200G por lane PAM4).

| Gen | Product Naming | # de fibras | T11 Spec Complete* | Market Availability* |
|---|---|---|---|---|
| 3 | 10GFC (ISL2) | 2 | 2003 | 2009 |
| 4 | 8GFC | 2 | 2006 | 2008 |
| 5 | 16GFC | 2 | 2009 | 2011 |
| 6 | 32GFC | 2 | 2013 | 2016 |
| **6P** | **128GFC (ISL)** | **8** | 2014 | 2016 |
| 7 | 64GFC | 2 | 2017 | 2020 |
| **7P** | **256GFC (ISL)** | **8** | 2018 | 2020 |
| 8 | 128GFC | 2 | 2022 | 2024 |
| 9 | 256GFC | 2 | 2025 | Market Demand |

- **P = paralelo (ISL)**: 6P 128GFC = 4×32G por 8 fibras; 7P 256GFC = 4×64G por 8 fibras. Sin "P" (2 fibras) = 1 lane dúplex.
- **Gen 9 (256GFC)** ya logra 256G en **2 fibras** → mismo ancho de banda que 7P pero con la cuarta parte de fibras (menos fibras por puerto, más densidad).
- **Compatibilidad hacia atrás:** cada velocidad mantiene compatibilidad con **al menos las dos generaciones anteriores** (ej. 32GFC es compatible con 16GFC y 8GFC).
- `*` Fechas futuras estimadas. Generaciones marcadas en rojo en la lámina: 6P y 7P (los "paralelos").

### Nomenclatura de Fibre Channel (< 64GFC) `[V: diapositiva, día 1]`

![[fotos/dia1-38-nomenclatura-fibre-channel.png]]

Formato: **`800-SM-LC-S`** = Velocidad – Medio – Transceiver – Distancia.

- **GFC = Gigabit Fibre Channel** (velocidad de la generación en Gb/s): **8GFC = 8 Gb/s**, **16GFC = 16 Gb/s**, **32GFC = 32 Gb/s**, 64GFC, 128GFC, 256GFC. En el nombre del producto se escribe con la velocidad en Mbps/Gbps: `800` = 8GFC, `1600` = 16GFC, `3200` = 32GFC. `[?]` confirmar si el instructor definió también **ISL** (Inter-Switch Link) e **ISL2** de la fila 10GFC (ISL2).

**1) Velocidad de aplicación**
- **3200** = 32GFC · **1600** = 16GFC · **800** = 8GFC

**2) Medio (media)**
- **M6** = OM1 · **M5** = OM2 · **M5E** = OM3 · **M5F** = OM4 · **SM** = single-mode

**3) Transceiver** (tipo de láser)
- **SN** = Short wave LASER (850 nm)¹
- **SA** = Short wave LASER (850 nm)
- **LC** = Long wave LASER (1310 nm)¹˒²
- **LL** = Long wave LASER (1310 nm)¹
- ¹ With limiting optical receiver · ² Cost reduced

**4) Distancia**
- **S** = Short (**≤ 70 m**)
- **I** = Intermediate (**≤ 2 km**)

- Ejemplo leído: `800-SM-LC-S` = **8GFC**, fibra **monomodo**, láser **long wave 1310 nm** con receptor limitante, alcance **corto ≤ 70 m**.

### Brocade — directores X7 y switches de 7.ª generación `[V: diapositiva, día 1]`

![[fotos/dia1-39-brocade-x7-directores-switches-gen7.png]]

- **Directores Brocade X7**: hasta **(512) puertos 64G**.
  - **Tres generaciones de compatibilidad** para conectividad con productos **8G, 16G y 32G** Fibre Channel.
  - Admite **blades de mezcla y combinación** → se pueden instalar blades **Gen 6 y Gen 7** en el mismo chasis.
- **Switches de 7.ª generación**:
  - Hasta **(64) puertos de 64G en 1U**.
  - **(48) puertos SFP+ de 64G** + **(8) puertos SFP-DD de doble densidad de 2×64G** (= 16 puertos lógicos extra en 8 jaulas).
  - Lectura: con SFP-DD (dual density) el switch suma 64G adicionales por puerto físico, alineado con la densidad del día 1 (SFP DD 2 carriles).
- Fotos: chasis de director de alta capacidad y switches 1U/2U.

### Introducción a RoCE (RDMA over Converged Ethernet) `[V: diapositiva, día 1]`

![[fotos/dia1-40-roce-introduccion.png]]

- **RDMA a través de Ethernet convergente**.
- Mejora rendimiento y eficiencia de las aplicaciones mediante la **descarga del movimiento de datos** y **mayor disponibilidad de recursos de CPU** para la aplicación.
- Se beneficia de las capacidades de **RDMA** sin abandonar el **sistema de gestión de red y transporte de Ethernet**.
- Módulo 3: Data Center Applications & Technologies (`www.siemon.com/CDCI`).

### ¿Cómo funciona el RoCE? `[V: diapositiva, día 1]`

![[fotos/dia1-41-como-funciona-roce.png]]

- **RDMA** (Remote Direct Memory Access) = acceso directo a memoria remota: mueve datos entre servidores con **poca participación de la CPU**.
  - Datos tradicionales: **TCP/IP**, muchas copias y sobrecarga significativa de CPU.
  - RDMA: **lectura o escritura directa en la memoria de una aplicación** con un **controlador especializado**.
  - La descarga de hardware mueve los datos **más rápido y con sobrecarga mucho menor** → la CPU trabaja en otras aplicaciones.
- **Disponible a todas las velocidades de Ethernet**.
- Latencia servidor-a-servidor de **menos de microsegundos** → reduce los tiempos de espera.
- Diagrama (lectura): *tradicional* = Application → Buffer → Sockets → Buffer → Transport Protocol Driver → NIC driver → NIC (varios saltos/copias); *RoCE* = Application → Buffer → **RoCE NIC Driver → RoCE NIC** (camino directo, initiator ↔ target).

### Notas sueltas
- **Fibra externa en zona interna: máximo 15 m** `[? dato dictado en clase — falta contexto: ¿aplica a AOC/DAC activos, jumpers o fibra troncal dentro del cuarto?]`
  - Texto literal del apunte: "tengo datos de fibra externa máximo 15 mts en zona interna". Por ampliar con el instructor.

### ❓ Preguntas — Día 1
> Se nutre con cada diapositiva agregada. Marcar con ✅ cuando se responda.
- [ ] ¿Qué significan exactamente **ENI** y **EDA** en la terminología Siemon? (diapositiva 9)
- [ ] Fibra externa en zona interna máximo **15 m** — ¿aplica a AOC/DAC activos, jumpers o fibra troncal? (dictado en clase)
- [ ] Muestra MPO/MTP: ¿cuántas fibras (12/24) y es **MTP** o MPO genérico? (diapositiva fotos)
- [ ] En el esquema P&P (diapositiva 13): ¿cuál es la longitud exacta de los trunks y qué significa "trunk cable length 40 m, self-contained"?
- [ ] Confirmar part numbers de la lámina 14: `LVM3-MPO-DN-A` y `C2P2FF-xx-B`.
- [ ] Roadmap HIS: los 1.6T (cobre H1-2026, fibra H2-2026) están **TBD** — ¿qué fechas maneja Siemon/NVIDIA?
- [ ] Los 200 G/lane PAM4: ¿aplica igual a Ethernet y a XDR (NVLink)?
- [ ] 3 tipos de interconexión SFP: ¿regla práctica de cuándo usar DAC vs AOC vs transceptor+jumper (alcance, costo, consumo)?
- [ ] IL máx. canal 2 dB: ¿el mismo límite rige para XDR y para 800G Ethernet?
- [ ] DSX Ready (diapositiva 18): ¿cuántos módulos trae el panel (la imagen muestra 8) y si 3456 F (MMC16) / 576 F (MPO8) son por panel o por gabinete completo?


---

---

## 📝 Día 2 — Martes 22/12

### Estándares y arquitecturas para Data Centers
- Bloque del **día 2**: las láminas de esta sesión están abajo (ubicaciones, canalizaciones, tierras, polaridad, pruebas, transceptores, VSFF, Gaudi 3 y estándares ANSI/TIA-568.3-E-2022).
- Normas citadas: **ANSI/TIA-568.3-E-2022** (fibra: componentes y polaridad) · **TIA-607** (tierras) · **TIA-568.2-D** (cobre/MPTL).

### Tecnologías de alta velocidad (Infiniband, RoCE, DAC, AEC, ACC, AOC)
| Sigla | Qué es | Notas |
|---|---|---|
| INFINIBAND | Red InfiniBand (IBTA): alto rendimiento, baja latencia, RDMA nativo; en IA el cableado de fibra es el mismo que Ethernet pero los DAC/AOC deben ser **IBTA** | `[V: día 1, introducción]` |
| RoCE | **RDMA over Converged Ethernet**: RDMA sobre Ethernet convergente; descarga la CPU, latencia < 1 µs | `[V: día 1, láminas RoCE]` |
| DAC | *Direct Attach Copper*: cable de cobre pasivo, corto (1.5 m en 200G/lane) | `[V: día 1]` |
| AEC | *Active Electrical Cable*: cobre con electrónica activa (retime/amplificación), más largo que el DAC | `[dato de industria]` |
| ACC | *Active Copper Cable*: cobre activo, típico 3 m en 200G/lane | `[V: día 1]` |
| AOC | *Active Optical Cable*: fibra con transceptores integrados, alcances > 30 m | `[V: día 1]` |

### Ubicaciones húmedas y mojadas `[V: diapositiva, día 2]`

![[fotos/dia2-01-ubicaciones-humedas-mojadas.png]]

- **5-16:** todos los cables deben ser **adecuados para el entorno** en el que están instalados.
- Los cables **LSOH, Riser y plenum NO son adecuados para ubicaciones húmedas**, y también pueden verse afectados si se colocan **directamente sobre pisos de concreto sin tratar**.
- Los diseños de edificio **"losa a nivel"** con ducterías **bajo tierra** o en losas de concreto vertidas **en contacto directo con el suelo** se consideran **lugares húmedos**.
- **5-20:** el cable de fibra de **tubo apretado (tight buffer) interior/exterior** puede instalarse en **conductos exteriores** con humedad o agua temporal, siempre que cumpla los requisitos de clasificación **interior**.
- Lectura: se acabó la idea de "riser/plenum sirve para todo" — agua o losa en contacto con suelo exige cable calificado para húmedo (interior/exterior).

### Radio de curvatura y tensión de tracción `[V: diapositiva, día 2]`

![[fotos/dia2-06-radio-curvatura-tension-traccion.png]]

| Cable | Radio mínimo sin carga | Radio mínimo bajo tracción máx. | Tracción máx. |
|---|---|---|---|
| **Fibra horizontal** (2 y 4 hilos / núcleo) | **25 mm (1 in)** | **50 mm** | **222 N (50 lbf)** |
| **Fibra troncal** (edificio/campus) | **10 × Ø exterior** (o el del fabricante) | **20 × Ø exterior** | **2670 N (600 lbf)** (generalmente) |

- **5.27:** fibra horizontal de 2 y 4 hilos/núcleo → radio mínimo **25 mm** en condiciones sin carga; bajo carga de tracción máxima de **222 N (50 lbf)** el radio mínimo sube a **50 mm**.
- **5.28:** fibra troncal de edificio/campus → el radio que recomiende el **fabricante**; si no lo da, **10× el diámetro exterior** sin carga y **20×** bajo tracción hasta la clasificación del cable, **generalmente 2670 N (600 lbf)**. `[?]` la lámina tapa parte de la cifra; confirmar 600 lbf con el instructor.
- **Cobre: radio de curvatura mínimo = 4 × su diámetro** `[V: tip de examen — el instructor lo remarcó]`. Fibra: 25 mm horiz. / 10×Ø troncal. Al jalar, medir con dinamómetro y no exceder la tracción — una fibra estirada no vuelve a su atenuación original.

### Pisos de concreto — recomendaciones `[V: diapositiva, día 2]`

![[fotos/dia2-05-pisos-de-concreto.png]]

**Lo que dice la lámina (5-16, continuación de Ubicaciones húmedas):**
- Los cables **no deben colocarse directamente sobre pisos de concreto** que estén o puedan estar mojados o húmedos.
- Si el piso se moja o humedece se producen **interacciones térmicas negativas** entre la cubierta del cable y el concreto → **degradación del cable**.

**Recomendaciones prácticas** `[criterio de diseño]`
- **Nunca cable en contacto directo con la losa**: usar bandeja, escalerilla, soportes tipo puente o canaleta elevada (mín. 50–100 mm de aire) y fijar con anclajes, no apoyar.
- **Barrera de humedad**: si el piso puede humedecerse (losa a nivel, sótano, cuarto de aseo, zonas de riego), aplicar sellador/epóxico o lámina de polietileno bajo la canalización antes de tender.
- **Cable interior/exterior (LSZH/OSP o tight-buffer I/E)** cuando no se puede evitar la zona húmeda; ver 5-16/5-20: riser, plenum y LSOH **no** califican para húmedo.
- **Respetar el radio de curvatura** en el paso del piso a la bandeja (fibra 25 mm; cobre ≥ 4× diámetro) — la curva del "piso a pared" es donde más se dobla.
- **Sellado y paso cortafuegos** en penetraciones de losa con sistema reabrible/resellable (3.61, visto el día 1).
- **Concreto nuevo o recién vertido**: esperar curado antes de tender; la losa libera humedad durante semanas → timed release. `[criterio]`
- **Inspección**: humedad = papel/aluminio (papel de baño) sellado 24 h sobre la losa; si se oscurece, hay vapor y hay que aislar antes de tender.

### Canalización en cielos falsos `[V: diapositiva, día 2]`

![[fotos/dia2-02-canalizacion-cielos-falsos.png]]

**Lo que exige la lámina (cielo falso suspendido, bandeja sobre el cielo raso):**
- **Fill ratio máximo 50 %**: el área ocupada por los cables no debe superar la mitad del área de la canalización. `[V: dictado del instructor]`
- **75 mm (3 in)** de espacio libre entre la bandeja y el **cielo falso suspendido** (clearance above suspended ceiling).
- **150 mm (6 in)** máximo de **apilamiento** en altura (stacking high).
- **300 mm (12 in)** de espacio libre de la parte superior al **techo estructural**.

**Análisis — por qué cada número:**
- **50 % de ocupación:** deja la otra mitad para crecimiento futuro (agregar/mover cables sin rehacer la bandeja) y para que el aire circule; un tendido al 100 % sobrecalienta (la atenuación del cobre sube con la temperatura) y hace casi imposible retirar un cable sin empujar el resto.
- **150 mm de apilamiento:** evita columnas altas de cables que se comprimen en la base, aplastan pares (retorno de pérdida y NEXT) y pesan sobre los soportes; capas bajas y anchas disipan mejor.
- **75 mm sobre el cielo falso:** que el peso y la presión no recaigan sobre las láminas; permite mover paneles y trabajar sin desarmar el cielo.
- **300 mm al techo estructural:** paso de aire, acceso para inspección y que corrugado/ducha no golpee ni moje la bandeja; los sprinklers deben quedar despejados.
- **Ambiente plenum:** si el cielo falso se usa como cámara de retorno de aire, todo cable allí debe ser **plenum-rated** (ver *Ubicaciones húmedas*: riser/LSOH no califican para plenum). `[criterio de diseño]`

**Cálculo de ejemplo** `[cálculo]` — bandeja de 300 mm de ancho con 150 mm de apilamiento máximo:
- Sección ocupada = 300 × 150 = **45 000 mm²** → al 50 % el tendido efectivo es **22 500 mm²**.
- Cable Cat 6A de Ø 7,5 mm ≈ 44 mm² por cable → **~510 cables** en esa bandeja; si se agota el 50 %, la siguiente decisión es **más bandeja o bandeja más ancha**, no más apilamiento.

**Checklist práctico para inspección:**
- Medir la altura del tendido (≤ 150 mm) y que la bandeja esté a ≥ 75 mm del cielo raso y ≥ 300 mm del techo estructural.
- Que el cableado no toque las láminas ni los sprinklers; soportes sin doblar el radio mínimo de curvatura (fibra: 25 mm en la salida; cobre: ≥ 4× el diámetro del cable).
- Separación de energía vs. datos (bandejas distintas o barrera según código); pasos cortafuego sellados si la bandeja atraviesa muros.
- Cableado trenzado sin cinchar; abrazaderas **velcro** (no bridas apretadas).

- `[?]` Confirmar con el instructor si el 50 % de fill se aplica igual a **bandejas** (tipo malla/charola) y a **ductos/conductos**, o sólo a conductos según TIA-569; y si la altura de 150 mm es del túmulo de cables o de la bandeja.

### Seguridad al trabajar con fibra óptica `[V: diapositiva, día 2]`

![[fotos/dia2-03-seguridad-trabajo-fibra-optica.png]]

- **Gafas de seguridad con protección lateral** siempre; deben cumplir los requisitos y normativas pertinentes.
- **Nunca mirar directamente al extremo de la fibra** salvo que se tenga certeza de que no hay señal peligrosa (láser invisible: 850/1310/1550 nm).
- **Trozos de fibra desnuda** (pelusa/vidrio del corte y empalme) → desechar en **contenedor seguro y marcado**, según regulaciones locales (no a la basura común).
- **No comer, beber ni fumar** cerca del área de trabajo: las partículas de fibra pueden ser dañinas si se ingieren.
- Foto: técnica con gafas y kit de trabajo (cortadora, limpiadores, alcohol).

### Requisitos de autorización — distancias de servicio `[V: diapositiva, día 2]`

![[fotos/dia2-04-requisitos-autorizacion-distancias-1.2m.png]]

- **5-4:** los **bastidores, gabinetes y cierres (enclosures) de equipos** deben instalarse de manera que los **espacios libres** sean los requeridos por las normas, códigos y regulaciones aplicables.
- Se recomienda que las **distancias de servicio no sean inferiores a 1,2 m (4 pies)** donde se requiera acceso de personas y equipos. `[V: dictado]`
- Diagrama: planta con 3 filas de gabinetes y pasillos de acceso; cotas en pies — **10.80** (ancho de pasillo/espacio libre), **32.40** de ancho total y **14.03** de frente a respaldo; cuadrícula = 1 ft por celda. `[cálculo: 10.80 ft = 3.29 m; 14.03 ft = 4.28 m]`

### Jack modular blindado Cat 6A de campo — cómo es por dentro `[V: muestra en mano, día 2]`

![[fotos/dia2-07-jack-blindado-abierto.png]]

![[fotos/dia2-08-jack-blindado-rj45-cable.png]]

![[fotos/dia2-09-jack-blindado-interior-idc.png]]

- **Conjunto blindado de campo (field-terminable):** cuerpo en **zamak niquelado** con alas articuladas que abren/cierran el jack; se monta sin herramienta de impacto.
- **Foto 1 — abierto:** alas con bisagras y el bloque interior a la vista; el cordón flexible sostiene la posición de trabajo.
- **Foto 2 — cerrado (cara RJ45):** clip de retención y entrada del cable **azul S/FTP Cat 6A**; el **hilo de drenaje del blindaje** se conecta al cuerpo metálico → continuidad del blindaje a tierra (enlace con el tema de tierras, TIA-607).
- **Foto 3 — interior del bloque IDC:** pieza blanca con **8 posiciones IDC** (2 filas de 4), guía de pares con flechas, y una **placa metálica central** que separa los pares (apantallamiento par-a-par, reduce NEXT/diáfonia); a un costado la palanca de cierre y al otro la cuna de alivio de tensión.
- **Qué debe hacer el instalador:** destrenzar lo mínimo (≤ 13 mm por par), respetar el código de color B (T568B) de la leyenda, asentar los hilos hasta el fondo de cada ranura, cerrar las alas en orden y verificar **continuidad del blindaje** y pruebas de categoría.
- `[?]` Confirmar referencia exacta del jack (parece Siemon **Z-MAX** blindado 6A) si el instructor la nombró. `[criterio]`

### Polaridad óptica y codificación de colores `[V: diapositiva, día 2]`

![[fotos/dia2-10-polaridad-optica-codificacion-colores.png]]

- **5-43:** las terminaciones de fibra se realizan usando **posicionamiento de par inverso** (*reverse pair positioning*): el par dúplex va en las posiciones **1 (Odd)** y **2 (Even)**; en un extremo el **Odd** queda arriba y en el otro **invertido** (Odd abajo) — así el **Tx de un lado llega al Rx del otro** (A↔B). No se cruzan hilos: se invierte la posición/llaveado del conector. `[V: dictado]`
- El diagrama de abajo muestra el resultado: el hilo azul y el naranja **se "cruzan"** de vista, aunque cada uno sigue en su posición normativa en cada extremo.

**Código de colores de fibra (TIA-598, 1–12)** `[D: norma]`

| Hilo | Color | Hilo | Color |
|---|---|---|---|
| 1 | **Azul** (Blue) | 7 | **Rojo** (Red) |
| 2 | **Naranja** (Orange) | 8 | **Negro** (Black) |
| 3 | **Verde** (Green) | 9 | **Amarillo** (Yellow) |
| 4 | **Café** (Brown) | 10 | **Violeta** (Violet) |
| 5 | **Pizarra** (Slate) | 11 | **Rosa** (Rose) |
| 6 | **Blanco** (White) | 12 | **Aqua** (Aqua) |

- El ciclo se repite cada **12 hilos** (también por tubos en cables multifibra); en un dúplex el **1–2** (azul/naranja) es el par base: 1 = transmite (Tx), 2 = recibe (Rx). `[criterio]`
- Relación con lo visto: los conectores **LC/SC dúplex** llevan el posicionador de polaridad (3.32, día 1); en **MPO** la polaridad se maneja con método A/B/C (cables Type A/B/C del día 1) — `[?]` confirmar si el instructor enlazó 5-43 con los métodos de MPO.

### Polaridad de la Fibra — inversión de pares dúplex entre paneles (Método A) `[V: diapositiva, día 2]`

![[fotos/dia2-11-polaridad-fibra-metodo-a-pares-alternados.png]]

**Lectura del diagrama (panel A ↔ cable ↔ panel B, 6 hilos = 3 pares dúplex):**
- Orden de colores en el **reverso del panel A**: 1 Blue · 2 Yellow · 3 Red · 4 White · 5 Green · 6 Violet.
- En el **reverso del panel B** cada pareja queda **invertida**: 2 Yellow · 1 Blue · 4 White · 3 Red · 6 Violet · 5 Green.
- **Frente de cada panel:** las posiciones **pares** (2, 4, 6) tienen la llave/posición **invertida** (recuadro negro, símbolo B) respecto a las impares (1, 3, 5 — símbolo A) → *pares alternados frente a frente*.
- **Cordones:** en panel A los pares van A en la 1 y B en la 2 (y así 3/4, 5/6); en panel B se invierte (B en la 1, A en la 2) para que el **Tx quede con el Rx** del lado opuesto.

**Qué significa para la instalación:**
- Cada **par dúplex (1-2, 3-4, 5-6)** debe quedar **invertido de extremo a extremo**: se logra **key up / key down** (posicionador de polaridad) en el conector LC/SC, no cruzando los hilos dentro del panel.
- Si **todos** los pares van con la misma orientación en ambos extremos → el enlace no transmite (Tx-Tx); si se invierte **un** par y no el otro → dúplex cruzado.
- Es la misma lógica de **5-43 (reverse pair positioning)** del día 2: la polaridad vive en el conector y en el orden de las posiciones del panel, y debe **respetarse en cada panel intermedio**; en un enlace con 2 patch panels, cada cruce cuenta (par = 1 inversión por extremo).
- `[?]` Confirmar si el instructor lo nombró como **Método A** (pares alternados) y si mencionó los métodos B/C con MPO trunk (Type A/B/C del día 1).

### Métodos de conexión — A y B (dúplex y paralelo) `[V: diapositivas, día 2]`

#### Método A – Dúplex

![[fotos/dia2-21-metodo-a-duplex.png]]

- **Regla de la lámina:** *«Cordones dúplex de polaridad diferente en cada extremo»*.
- **Cable:** **Type-A-1-1 array connector cable** (MPO/array Type A) — el array queda en **A** en ambos extremos (posición 1 arriba, 12 abajo en los dos).
- **Cordones de parcheo:** en un extremo **A-to-B** (arriba, Rx/Tx invertido) y en el otro **A-to-A** (abajo) → **diferente polaridad en cada extremo**.
- **Acoples al transceptor:** *Key up mated connection* (key up con key up) en ambos; en el panel *key up to key up* en un lado y *key up to key down* en el otro.
- El cruce se resuelve en el **cordón dúplex**, no en el cable.

#### Método B – Dúplex

![[fotos/dia2-22-metodo-b-duplex.png]]

- **Regla de la lámina:** *«Módulos de polaridad diferente en cada extremo»*.
- **Cable:** **Type-B-1-1 array connector cable** (array Type B: posición 1 vs 12 invertida en el extremo opuesto).
- **Cordones:** **A-to-B en ambos extremos**; acoples *key up* arriba y *key down* abajo; módulos/cassettes en rojo = polaridad distinta en el módulo de cada lado.
- *Example optical path*: la ruta óptica se traza punteada.

#### Método B – Paralelo

![[fotos/dia2-23-metodo-b-paralelo.png]]

- **Regla de la lámina:** *«Todos los componentes del canal tienen la misma polaridad»*.
- **Cable y cordones:** **Type-B-1-1** en todo: *array connector cable* + *array connector patch cord* (arriba y abajo); todas las conexiones *key up to key up*.
- La inversión ocurre **una sola vez** (en el cable Type B), no en los cordones.
- **Resumen de consistencia:** Método A → cordones **A-to-B** en un extremo y **A-to-A** en el otro (no mezclar); Método B → todo **Type B** y clave **key up** en todos los acoples; un canal debe ser **consistente en todo su recorrido** — si cambia el método en el camino, se rompe la polaridad.
- `[criterio]` En campo: antes de instalar, verificar el **código tipo** del cable (Type A/B/C) y así elegir método sin adivinar; las etiquetas suelen traer la letra.

### Limpieza del conector / adaptador `[V: diapositiva, día 2]`

![[fotos/dia2-12-limpieza-conector-adaptador.png]]

- **5-44:** una vez terminadas las terminaciones de fibra, los **puertos adaptadores no utilizados** deben tener **tapas protectoras** puestas, y también el **extremo del conector** terminado. (polvo y suciedad = la primera causa de IL/RL malos)
- **5-45:** antes de instalar cualquier conector de fibra en los puertos del adaptador, **tanto el extremo del conector como el adaptador deben limpiarse adecuadamente**.
- **5-46:** los métodos de **limpieza en seco** deben usar **bastoncillos de limpieza que minimicen la estática**, diseñados para el extremo de la fibra, disponibles para conectores **MTP multifibra**, así como **LC y SC**, y para adaptadores de **extremo de conector y de módulos**.

![[fotos/dia2-13-limpieza-en-seco-baston-5-46.png]]

- Foto: bastoncillos/limpiadores de un solo clic (one-click) en azul; punta de espuma para puerto y para extremo de conector.
- Foto: micrografía de férula sucia (restos azules/rojos = polvo y pelusa) frente al conector de limpieza (one-click) y conectores LC/APC verdes.

**Tips de limpieza (alineados con la lámina)** `[criterio]`
- **Inspeccionar antes de conectar**: microscopio de 200×–400×; si no hay scope, linterna + buena luz, pero el scope es la única prueba real.
- **Conector (macho):** limpiador **one-click** (limpieza seca) o **paño libre de pelusa** con alcohol isopropílico **99 %**, en un solo movimiento; dejar secar; nunca reutilizar el paño.
- **Adaptador (hembra):** limpiador de puerto (stick/pen de espuma); no usar hisopo que deje pelusa; soplar con aire filtrado o bombita solo si no hay limpiador.
- **Siempre los dos extremos**: limpiar conector y adaptador — si solo limpia uno, el polvo del otro pasa al enlace.
- **Al terminar:** tapa en el conector y en todo puerto del adaptador sin uso (5-44); **nunca tocar la férula** con los dedos.
- **No reusar tapas** guardadas en bolsillos (traen pelusa); tapas nuevas o limpias.
- **Cada vez** que se desconecta y reconecta: limpiar de nuevo antes de conectar.
- Gold tip: en proyectos, limpiar **y documentar** con scope antes de pruebas; la falla de "IL de 1 dB fantasma" suele ser suciedad, no fibra. `[criterio]`

### Limpieza de la fibra óptica (8.24–8.25) `[V: diapositiva, día 2]`

![[fotos/dia2-26-limpieza-fibra-optica-8-24-8-25.png]]

- **8.24:** los métodos de **limpieza en seco** deben usar **bastoncillos que minimicen la estática**, especialmente diseñados para limpiar las **caras de los extremos** de fibra, disponibles para conectores **LC, SC y también MPO/MTP**.
- **8.25:** para terminales **muy contaminadas** se utilizan métodos con **solventes "húmedos"**: sus propiedades **estáticas de ruptura de enlace** no dejan residuos → herramienta ideal para contaminación persistente.
- **Nota de la lámina:**
  - Antes de **probar o utilizar** los conectores, asegurarse de que las **caras de la fibra** en los conectores estén limpias.
  - Si se usan solventes "húmedos", **terminar con el método de limpieza "en seco"** — un proceso **"húmedo" → "seco"** es el más efectivo.
- Foto: limpiador one-click (arriba) y bastones azules de limpieza; kit con solventes y paños.

#### Contaminación cruzada y qué limpiar cuando falla la prueba `[V: dictado + práctica, día 2]` `[criterio]`

- **¿Un conector MPO sucio ensucia el puerto?** **Sí.** Al acoplar, el polvo/aceite de la cara del conector **se transfiere al adaptador y al otro conector** (y de ahí a todo lo que se conecte después) — la contaminación es reversible en ambos sentidos. Por eso nunca se acopla sin inspeccionar/limpiar, y tras una prueba fallida **no se re-acopla el mismo conector sucio** contra el puerto limpio.
- **Si la prueba falla: ¿limpiar uno o ambos?** **Ambos**, siempre: los **dos extremos** del enlace (o de los cordones de prueba) **y** el adaptador/puerto. La pérdida alta puede venir de cualquiera de las dos caras, y si limpia una sola, la sucia vuelve a contaminar a la otra al acoplar.
- **Secuencia recomendada:**
  1. Retirar cordones de prueba y limpiar **extremo del enlace A y B** (húmedo→seco si hay contaminación persistente, 8.24/8.25).
  2. Limpiar **ambos cordones de prueba** (los del certificador también se contaminan y dan falsos fallos en todos los hilos siguientes).
  3. Limpiar el **adaptador/puerto** con limpiador MPO específico (bastoncillo de anchо correcto; no reutilizar).
  4. **Inspeccionar** con videomicroscopio (IEC 61300-3-35) y solo entonces **re-probar**.
  5. Si sigue fallando tras limpiar ambos y el adaptador → sospechar **férula dañada, polaridad/tipo equivocado o presupuesto de atenuación**, no seguir limpiando.
- **Regla rápida de piso:** *"un conector sucio ensucia todo lo que toca"* → limpiar **antes de cada acople**, y tras cada **falla** limpiar **los dos lados + el adaptador**.

### Conjuntos de cables troncales — medición de la longitud `[V: diapositiva, día 2]`

![[fotos/dia2-14-conjuntos-cables-troncales.png]]

- Un **trunk (conjunto troncal)** es un cable prefabricado **MPO/MTP** de varios hilos (en la imagen: fibra amarilla SM con conectores verdes **APC**) que interconecta dos gabinetes/paneles (Side A ↔ Side B) desde fábrica, con terminaciones probadas.
- **Cómo se mide la longitud (lectura del diagrama):**
  - **A-1 / B-1** = altura de la trayectoria dentro del gabinete, desde el punto de conexión del panel hasta la salida/base.
  - **A-2 / B-2** = tramo horizontal dentro del gabinete (del panel hasta la bajada por la pared/lateral).
  - **A-3 / B-3** = curva/paso por la **canalización del piso** o bandeja inferior.
  - **X** = distancia horizontal entre gabinetes (eje de los dos racks).
- **Regla práctica:** la longitud del trunk se pide por la **ruta completa instalada**, no por la distancia en línea recta: **A-1 + A-2 + A-3 + X + B-3 + B-2 + B-1**, más margen de servicio (no tirado "exacto", el MPO no se puede alargar). `[criterio]`
- **Consecuencia de la Ley de Murphy:** un troncal 10 cm corto es un troncal perdido — se mide la ruta con guía/cinta antes de pedir, considerando radios de curvatura y holguras de bandeja.
- **Limpieza antes de conectar** (5-46, lámina anterior): todo MTP se limpia con bastoncillo antiestático antes de acoplar; los conectores del trunk vienen con tapa y se mantienen tapados hasta la instalación. `[V: diapositiva 5-46]`
- Lectura del esquema: cables azules dentro del gabinete = cordones/troncales de fibra entre el panel y la base; la etiqueta roja sobre Side B marca el extremo con conectores MPO.

#### Instalación del cable troncal `[V: diapositiva, día 2]`

![[fotos/dia2-15-instalacion-cable-troncal.png]]

- **5-48:** el proceso de instalación de cables troncales es **similar a la instalación típica de cables**; salvo que se debe tener **especial cuidado para evitar daños en los conectores de los extremos de los trunks**.
- **5-49:** las **vías para distribuir los conjuntos troncales** deben tener tamaño suficiente para que haya espacio para el **agarre de tracción** y el paso sin dañar los conectores.
- **Longitud del pedido**: debe cumplir la distancia entre los puntos de **origen (A)** y **destino (B)** más una **cantidad mínima de holgura** para almacenar. **Holgura excesiva** es muy difícil de almacenar y crea dificultades para administrar el cable adicional.
- **Práctica** `[criterio]`: jalar siempre por el **agarre de tracción/ojal** del trunk, nunca por el conector MPO; un solo jalón con el conector doblado arruina varios hilos y no se repara en campo; la holgura mínima va en el gabinete (una vuelta de servicio), no "20 m de más por si acaso".

### Acometida y cuartos — circuito de puesta a tierra (TBB, TIA-607) `[V: diapositiva, día 2]`

![[fotos/dia2-16-acometida-cuartos-circuito-tierra-tbb.png]]

**Ejemplo ilustrativo — edificio grande de varios pisos** (lámina "Acometida y Cuartos de Telecomunicaciones", título tapado en parte por el encabezado del proyector).

| N.º | Elemento (inglés) | Qué es |
|---|---|---|
| 1 | **Secondary bonding busbar (SBB)** | Barra secundaria de bonding en cada cuarto de distribución (FD) — recibe el bonding de racks/bandejas del piso. |
| 2 | **Primary bonding busbar (PBB)** | Barra primaria en el **cuarto de entrada de telecomunicaciones (TER)** — punto central. |
| 3 | **Telecommunications bonding conductor (TBC)** | Conductor que une el PBB al sistema de tierra de la edificación. |
| 4 | **Grounding electrode conductor** | Conductor del cuarto eléctrico al **electrodo de tierra**. |
| 5 | **Grounding electrode system** | Sistema de electrodos de tierra de la edificación (varillas/loop). |
| 6 | **Backbone bonding conductor (BBC)** | Conductor de bonding del troncal (acometidas/elevadores/canalizaciones). |
| 7 | **Telecommunications bonding backbone (TBB)** | **Columna vertebral de bonding**: conducto de cobre continuo que baja por los pisos uniendo los **SBB** de cada cuarto con el **PBB** del TER. |

**Lectura del diagrama (de arriba abajo):**
- Cada *distributor room* (piso) tiene su **SBB (1)**; los pisos se conectan entre sí en vertical por el **TBB (7)** hasta el **PBB (2)** del cuarto de entrada de telecomunicaciones (**TEF**).
- El PBB (**2**) queda bonded al **TBC (3)** → **grounding electrode conductor (4)** → **grounding electrode system (5)** del cuarto eléctrico.
- El **BBC (6)** cubre el bonding del troncal de edificio/acometida.
- Es el "circuito de tierra" de telecomunicaciones: **SBB → TBB → PBB → TBC → electrodo**; cada nivel es aditivo (estrella por piso, no daisy-chain).
- Enlace con el día 1: **TIA-607**, TMGB/PBB, TGB/SBB, rack bonding conductor ~6 AWG, **≤ 5 Ω** entre puntos del sistema. `[V: día 1 — tierras]`

### Canalizaciones metálicas — bonding y puesta a tierra `[V: diapositiva, día 2]`

![[fotos/dia2-17-canalizaciones-metalicas-tierra.png]]

- **6.6:** cada **Cuarto de Telecomunicaciones** deberá contener su **Barra de Puesta a Tierra de Telecomunicaciones (SBB)**.
- **6.8:** **todas las canalizaciones dedicadas a telecomunicaciones** deberán estar **unidas a un SBB o PBB**.
- **6.9:** **todas las secciones de la bandeja de cables** deben estar **unidas a un SBB o PBB** (puentes de continuidad entre tramos — perno/abrazadera de bonding).
- Fotos: uniones de bandeja con **puente de cobre verde** entre secciones (izq.), **conector/abrazadera de bonding tipo perno partido** (centro), y **bandeja de malla/wire mesh con puentes de bonding** (der.).
- **Por qué** `[V: dictado del instructor]`: la canalización metálica se aterriza para que, si **una fase entra en contacto** con la bandeja o tubería, la corriente tenga camino a tierra y **dispare el breaker** (protección) en vez de quedar la canalización energizada y matar a quien la toque o dañar el cableado.
- `[criterio]` La continuidad no es opcional: cada tramo, curva y unión de bandeja cuenta (el puente entre secciones mantiene la conductividad); medir continuidad ≤ 5 Ω por el sistema y no confiar en que el tornillo de montaje hace contacto eléctrico.

#### Unión adecuada de los conductores de puesta a tierra `[V: diapositiva, día 2]`

![[fotos/dia2-18-uniones-puesta-tierra-exotermica-crimpado.png]]

Dos métodos aceptados (TIA-607/NEC):
- **Soldadura exotérmica** (*exothermic welding*, "por fundición"): unión molecular de los conductores de cobre mediante reacción química en molde. Es **permanente, imposible de aflojar** y de baja resistencia; requiere molde, cartucho y permiso de trabajo en caliente. Ideal en **enterrado, externo y puntos críticos (electrodos, TBB)**.
- **Crimpado mecánico** (*mechanical crimp*, "a presión"): conector de compresión tipo **C** (o perno partido) con matriz y prensa; el esquema muestra **dos conductores de cobre** unidos con la pieza de compresión (marcaje **UL 467**). Rápido, sin fuego, reparable/desmontable; exige **torque/herramienta calibrada**, apriete periódico y verificación de continuidad. Ideal en **cuartos y bandejas**, no enterrado.
- `[criterio]` No usar soldadura blanda (estaño) ni conectores sueltos: se aflojan/oxidan y abren el circuito de tierra. Cualquiera de los dos métodos debe quedar accesible para inspección y medido (≤ 5 Ω).
- Foto: unión exotérmica de 3 vías (arriba) y conector de compresión tipo C con dos conductores (abajo).

### Equipamiento y Paneles de Conexión — bonding de racks (Ejemplos A, B, C) `[V: diapositiva, día 2]`

![[fotos/dia2-19-equipamiento-paneles-conexion-rbb.png]]

**Elementos comunes (rótulos de la lámina):**
- **TBC** (*Telecommunications equipment bonding conductor*): conductor que va al **PBB/SBB**, con **conector de apriete irreversible** (clamp) — en la imagen sale por arriba hacia la izquierda.
- **Rack bonding conductor (RBC)**: conductor del rack; *todos los conductores van ruteados al PBB/SBB*.
- **Individual equipment bonding conductors**: de cada equipo al conductor/barra de bonding del rack.
- **Rack bonding conductor extendido al fondo del rack** para **crecimiento futuro** (Ej. A).
- **Rack isolation pads** (si aplica): aislantes en la base.

**Los tres arreglos:**
- **Ejemplo A — RBC directo:** un conductor de bonding baja por el rack (extendido hasta abajo), los equipos se unen a él con conductores individuales.
- **Ejemplo B — RBB montado arriba (*top-mounted RBB*):** barra de bonding de rack en la parte superior, con **unit bonding conductors** que bajan a cada unidad/equipo.
- **Ejemplo C — RBB montado verticalmente:** barra de bonding vertical en el costado del rack, con **terminal de tierra de cada equipo** y conductores de unidad a lo largo de la barra.

- **Regla:** cada equipo del rack debe tener su **individual equipment grounding terminal** enlazado al **RBB/RBC** del rack → y ese al **SBB/PBB**; nunca en cadena entre equipos.
- `[ ]` **PENDIENTE (Jair):** confirmar cómo están realmente puestas las tierras en el **DC de hardware** (TBB/PBB/SBB, barra del rack, conductor del equipo, continuidad ≤ 5 Ω).

### MPTL — Modular Plug Terminated Link (y su diferencia con el patch cord de cobre) `[V: clase, día 2]` `[D: TIA-568.2-D]`

**Qué es:** enlace permanente **terminado con jack en un extremo y conector modular (plug) en el otro**. Sustituye el par "panel + outlet + cordón" por un **conector de campo directo al dispositivo** (cámara IP, AP Wi-Fi, luminaria PoE, sensor).

| | **Enlace permanente (jack–jack)** | **MPTL (jack–plug)** | **Patch cord / cordón** |
|---|---|---|---|
| Extremos | Jack – jack | Jack – **plug RJ45 de campo** | Plug – plug (flexible) |
| Cable | Sólido, fijo | Sólido, fijo | Estrandado, flexible |
| Largo máx. | **90 m** | **90 m** (es un permanent link) | **≤ 5 m** combinados (3.12) |
| Canal | 100 m incl. cordones | 100 m incluido el cordón del extremo activo | — |
| Dónde termina | En el outlet/TO | **Directo en el equipo** | Entre panel y switch, o equipo |
| Certificación | Permanent link | Permanent link **con adaptador plug (margen MPTL)** | Patch cord test |

**Puntos clave:**
- **MPTL = permanent link** según **TIA-568.2-D** (y en ISO/IEC 11801 con configuración equivalente): se prueba con el mismo límite de 90 m, pero **con la configuración de prueba de plug** (no confundir con probar un canal).
- **Ventaja:** elimina 2 puntos de conexión (outlet + cordón) en sitios de difícil acceso o fijos (CCTV, AP, IoT, LED) → menos conectores donde fallar, menos costo y menos espacio.
- **Riesgo / diferencia con el patch cord:** un plug de campo mal crimpado en cable sólido es el punto débil (peor NEXT/RL que un jack); exige conector **certificado para cable sólido** (no el RJ45 de cordón) y herramienta de campo adecuada.
- El **patch cord** de cobre es el cordón flexible de **≤ 5 m** que va del panel al switch o del outlet al equipo (3.12, día 1) — no una alternativa a MPTL, sino el otro extremo del enlace.
- **Diferencia vital (dictado del instructor):** el **cable rígido/sólido** (el del MPTL y del enlace permanente) se usa para **dispositivos que casi no se conectan y desconectan** (fijo, terminal atornillado o AP fijo); el **cable flexible** (patch cord) es para conexiones que se mueven o se desconectan con frecuencia (switch, PC, laptop, pruebas). Conectar/desconectar repetido un cable sólido con plug de campo fatiga el conductor y termina en falla. `[V: dictado]`
- **Además trae circuito impreso (PCB) para automatización y Power over Ethernet** `[V: dictado]`: el conector de campo lleva una **tarjeta/PCB interna** que hace la terminación y el contacto de forma automatizada (sin punzado manual de cada hilo) y soporta **PoE** — por eso sirve para alimentar por el mismo cable CCTV, AP, luminaria o sensor. `[?]` Confirmar con el instructor la referencia exacta del conector con PCB (Siemon) y su clasificación PoE (tipo IEEE 802.3af/at/bt).
- `[criterio]` Para MPTL en sitio húmedo/exterior usar el conector de campo adecuado y la protección IP del dispositivo; `[?]` confirmar si el instructor mostró el adaptador/estándar de prueba MPTL en el día 2.

**Práctica de ponchado Z-Plug + MPTL** `[V: dictado — clase en curso]`
- A continuación: **ponchado de Z-Plug con conector MPTL** (prueba práctica). `[ ]` PENDIENTE: incluir la imagen de la práctica cuando llegue.
- Longitudes `[V: dictado]`: **máximo 100 m por canal**; **mínimo 15 m** por el **retorno** (reflexión/eco de la señal); la **electrónica pasiva del conector** puede reducir ese mínimo a **5 m**. `[?]` Confirmar el nombre técnico del límite mínimo de 15 m y la condición exacta (¿mínimo de canal con jerarquía de enlace / auto-negociación?).

### Arquitectura Leaf-Spine — Fat-Tree (revisión) `[V: diapositiva, día 2]`

![[fotos/dia2-20-arquitectura-leaf-spine-fat-tree.png]]

- **Título:** *Arquitectura de Fabric de Switches Fat-Tree (Leaf-Spine)* — **ejemplo de conexión servidor a servidor** (tráfico **Este-Oeste**, East-West).
- **Niveles de la lámina (de arriba abajo):**
  - **MDA (Main Distribution Area):** **Interconnection Switch** = los **spine** (2 en el dibujo), interconectados en malla.
  - **HDA o EDA:** **Access Switch** = los **leaf** (4 en el dibujo) — cada leaf conecta a **todos** los spines (malla completa).
  - **EDA:** **Servers** (8 en el dibujo) — cada servidor cuelga de un leaf con un enlace corto.
- **Conexiones:**
  - **Azul** = conexiones **activas switch a switch** (fibra óptica) — leaf-spine y spine-spine.
  - **Rojo** = conexiones de **servidores** (usualmente **tramos cortos** — DAC/cordón corto).
- **Lectura:** cada paquete servidor-a-servidor sube **1 salto** hasta su leaf, cruza **1 spine**, baja al leaf destino y al servidor → **latencia predecible** y **varias rutas** (si cae un spine/enlace, el tráfico toma otro). Es la misma idea del *scale-out leaf-spine* del día 1 (diapositiva 14), ahora con los nombres de las áreas (MDA/HDA/EDA).
- `[criterio]` Por qué fibra en switch-switch y cobre corto en servidor: la fibra da el alcance/velocidad entre pisos y salas, el DAC/cordón resuelve el último tramo a corta distancia y menor costo.

### Tamaño de gabinetes y ancho de pasillos `[V: diapositiva, día 2]`

![[fotos/dia2-24-tamano-gabinetes-ancho-pasillos.png]]

- **7.2:** la distancia **entre gabinetes, marcos y racks** a través de un **pasillo frío/caliente** **no debería ser inferior a 1,2 m**.
- **7.4:** para dar espacio adecuado a la organización del cableado y distribuidores de potencia, considerando las crecientes **profundidades de los equipos**, los gabinetes y racks **deberían ser de 1200 mm (48 in) de profundidad** para instalaciones nuevas.
- **7.5:** para adaptarse a la organización del cableado y **evitar el enrutamiento de cables detrás de los escapes del equipo** donde pueden obstruir el flujo de aire, se recomienda que los gabinetes sean **superiores a 600 mm (24 in) de ancho**.
- Foto: pasillo de gabinetes vistos desde arriba (pasillo de servicio, luminaria central).

### Prueba de canal de par trenzado `[V: diapositiva, día 2]`

![[fotos/dia2-25-prueba-canal-par-trenzado.png]]

- **8.12:** los resultados de las pruebas para **Modelo de Canal** (cableado horizontal o backbone) deben ser **tomados/almacenados usando la configuración de Canal en el equipo de certificación**.
- Diagrama: **Channel Link** = *Patch Lead* → **Outlet** → *Horizontal Cable* → **Outlet** → *Patch Lead*; en cada extremo un **Certifier Tester** (equipo de certificación).
- Es decir: el **canal** incluye los **cordones** (patch leads) de ambos extremos + el cable horizontal + los outlets; por eso se prueba en modo **Canal**, no en modo enlace permanente (que excluye cordones). `[criterio]`
- `[?]` Confirmar si la lámina nombró el modelo/equipo del certificador (aparece "Certifier Tester") y si aplica también al MPTL.

### Conectores metalizados para alta durabilidad `[V: muestra en mano, día 2]`

![[fotos/dia2-27-conector-metalizado-cordones-referencia-fluke.png]]

![[fotos/dia2-28-conector-metalizado-detalle.png]]

![[fotos/dia2-29-conector-metalizado-par-referencia-om3.png]]

- **Qué son:** conectores de fibra con **cuerpo metálico** (en vez de plástico) para uso intenso — **alta durabilidad** y resisten más ciclos de **conectar/desconectar** y más torque.
- **En las fotos:** **cordones de referencia Fluke Networks** *Encircled Flux Test Reference Cord* **OM3 50/125 µm**, con un extremo de conector **metálico** (fijación de clip, cuerpo de acero) y otro **SC** (beige/red boot) o **LC**; etiquetas "PIE" / "FLE" / "AAM" para identificar el cordón de referencia.
- **Detalle de las 3 fotos:** cuerpo totalmente **metálico** (férula en housing de acero + clip de enganche) frente al conector **SC de plástico beige** con boot rojo; el cordón **AAM** de la foto 3 trae **los dos extremos metálicos** y el lazo de identificación. `[?]` confirmar con el instructor si el conector metálico es tipo **FC** o **ST** (el clip/rosca no se distingue bien en la foto).
- **Por qué metálico aquí:** los cordones de referencia se conectan y desconectan muchas veces durante la calibración y las pruebas de certificación → el conector de plástico se desgasta (férula se mueve, IL sube); el cuerpo metálico mantiene la geometría y la repetibilidad. `[criterio]`
- **Uso:** son el **cordón de referencia (TRC)** del certificador para pruebas **monomodo/multimodo optimizadas** (Encircled Flux para MM), no cableado del cliente; los cordones "desechables" de campo son los de plástico.
- `[?]` Confirmar si el instructor los presentó como "conector metalizado para alta durabilidad" en el bloque de pruebas (día 2/3) y la norma de referencia (IEC 61300 durability: cientos de ciclos de acoplamiento).

### Prueba de troncales MPO/MTP `[V: diapositiva, día 2]`

![[fotos/dia2-30-prueba-troncales-mpo-mtp.png]]

- **Texto de la lámina:** el manual describe procedimientos de **prueba de campo** para los enlaces de fibra en arreglos, incluidos los conectores **MPO / MTP**. Este tipo de conectividad se adopta cada vez más en el **centro de datos**, con el fin de implementar **troncales de fibra multifibra** entre gabinetes, troncales capaces de admitir protocolos ópticos **paralelos y dúplex de alta velocidad** (ej.: **40GBASE-SR, 100 a 800G**).
- **Esquema de la prueba:**
  - **Test cord n.1** y **Test cord n.2** (cordones de prueba) desde cada **tester/certificador** al enlace.
  - **Link under test** = el troncal (cable MPO/MTP); en cada extremo se muestra el adaptador **"Female"** (férula hembra del acoplamiento) del que conecta el test cord.
  - Dos equipos midiendo **pérdida de inserción por hilo** (y longitud/retardo) — resultado **por fibra**, no un único valor.
- **Qué implica en campo** `[criterio]`:
  - Un troncal MPO de 12/16/24 fibras se certifica **hilo por hilo**: bajar el reporte completo de las N fibras y marcar las que queden fuera de presupuesto (no rechazar por promedio).
  - Usar **cordones de prueba MPO con polaridad y tipo de conector correctos** (macho/hembra, Type A/B) y **herramientas de limpieza MPO** (5-46, 8.24) antes de cada medición.
  - El presupuesto de atenuación del día 1 (2 dB de canal, 16) manda sobre el criterio de aceptación; la lámina del 16 muestra máximo 4 interfaces = 2 pares acoplados.
- `[?]` Confirmar si el instructor nombró el estándar de prueba (IEC 61280-4-1/4-2, TIA-526-14/7) y el máximo de pérdida por conector del lado MPO.

### Límites de desempeño — Atenuación (8.32–8.34) `[V: diapositivas, día 2]`

![[fotos/dia2-31-limites-atenuacion-pruebas-100-ventanas.png]]

- **8.32 — fibra multimodo horizontal:** todos los enlaces deben someterse a prueba de atenuación del **100 % de los hilos** a **850 nm o 1300 nm**, en **al menos una dirección**, con un equipo de prueba de pérdida óptica (**OLTS**).
- **8.33 — backbone monomodo o multimodo:** prueba del **100 %** a **850 nm y 1300 nm** (multimodo) o **1310 nm y 1550 nm** (monomodo), en **al menos una dirección**, con **OLTS**.
- **El backbone se prueba en ambas ventanas** (dos λ): *"Backbone requires testing at both windows"*.

![[fotos/dia2-32-limites-atenuacion-calculo-tolerancia.png]]

- **8.34:** la **tolerancia de atenuación del enlace** se calcula como:
  - **Link attenuation = cable attenuation + connector insertion loss + splice insertion loss**
- **Ejemplo de la lámina** (OM3, 100 m, 2 conectores, 2 empalmes):
  - Cable loss (OM3 100 m) = **0.35 dB**
  - Connector loss = 2 × 0.75 = **1.50 dB**
  - Splice loss = 2 × 0.30 = **0.60 dB**
  - **Total = 0.35 + 1.50 + 0.60 = 2.45 dB**
- **Lectura / contraste con el día 1:** ese ejemplo da **2.45 dB** — ya **supera** el presupuesto de **2 dB de canal** de la diapositiva 16 (NVIDIA June 2025): con la regla de 0.75 dB por conector se sopla el tope; de ahí la necesidad de **componentes ULL** (IL 0.35/0.25 dB por interfaz) y de **fusiones** (0.04–0.08 dB) en vez de empalmes mecánicos (0.1–0.2 dB) para entrar en 2 dB. `[cálculo/criterio]`
- Nota de prueba: el cálculo de tolerancia es el **límite teórico** contra el que se compara el OLTS (medido en una dirección con 2 cordones de referencia, 1 jumper reference method).

### Conectores Z-PLUG — macho y hembra, salida de 90° y/o 45° `[V: muestra en mano, día 2]`

![[fotos/dia2-33-zplug-cat6a-blindado-lengueta.png]]

![[fotos/dia2-34-zplug-siemon-boot-rojo.png]]

![[fotos/dia2-35-zplug-45-90-grados-laptop.png]]

- **Qué es:** conector modular de campo **Siemon Z-PLUG** — disponible en versión **macho** (plug RJ45) y **hembra** (acoplamiento), con **salida recta, a 90° y/o a 45°** según la referencia.
- **Fotos:** macho **blindado Cat 6A** (rótulo "CAT 6A 26-316" en el cuerpo metálico) con **lengüeta/clip** de retención y cable **violeta**; cara con el **logo Siemon** y **boot rojo**; la foto 3 muestra el conector **en ángulo contra el borde del portátil** (salida a 90°/45° según la versión) — evita doblar el cable al conectar en espacios estrechos.
- **Para qué sirve el ángulo:** en tomas de pared, equipos pegados al muro, gabinetes poco profundos o patch panels, la salida recta obliga a un radio de curvatura apretado; la salida a 45°/90° deja el cable salir paralelo a la superficie → **respeta el radio de curvatura** (fibra/cobre).
- **Relación con MPTL:** el Z-PLUG es el conector de campo que se poncha en cable sólido para MPTL (jack en un extremo, plug en el otro); la variante con **PCB interno** es la que se mencionó en la sección MPTL. `[criterio]`
- `[?]` Confirmar referencias exactas Siemon: hembra vs macho, grados (90°/45°) y categoría (Cat 6A blindado).

### Soluciones de módulos UHD `[V: diapositiva, día 2]`

![[fotos/dia2-36-soluciones-modulos-uhd.png]]

- **Opciones/configuraciones de módulos** (cassettes) de Siemon con estas características específicas:
  - **Pérdida ultra baja (ULL)**
  - **Polaridad universal**
  - **Shuttered LCs** (adaptadores LC con obturador)
  - **Unpinned** (sin pines de guía en el MPO)
  - **Mantener plazos de entrega cortos** (*keep lead times short*)
- **Referencias de la lámina (ejemplos):**
  - `LSF8-LS8V-04U` / `LSF8-LS8M-04U`: *Module, 8 MTP to LC, Ultra low loss, OM4, XGLD 550, Shutter, Aqua LC adapters, Universal polarity, Unpinned, Aqua MTP adapters*.
  - `LSF12-LS9V1U` / `LSF12-LS9M1U`: *Module, 12 MTP to LC, Ultra low loss, OS2 XGLD, Shutter, Blue LC adapters, Universal polarity, Unpinned, Black MTP adapters*.
  - Línea: módulos **8 MTP** y **12 MTP** a LC, en OM4 (aqua) y OS2 (azul/negro).
- `[criterio]` Unpinned + polaridad universal = el módulo sirve en el método A/B sin comprar referencia distinta; obturador protege la férula cuando no hay cordón; ULL es lo que permite entrar en el presupuesto de 2 dB del día 1.

### Soluciones Base-16 `[V: diapositiva, día 2]`

![[fotos/dia2-37-soluciones-base-16.png]]

- **Enfocada a los clientes que buscan adoptar velocidades de 400 y 800G.**
- **La solución actual admite:**
  - **Conexión directa mediante jumper Base-16** (MTP-16).
  - **Aprovecha una red troncal Base-8** mediante el método: **1 × Base-16 a 2 × Base-8 + jumper** (breakout).
- Foto: troncal **MTO/MPO-16** (conector verde con cuerpo magenta/rojo) que se divide en **2 × MTP-8** y luego jumpers LC dúplex (aqua MM y amarillo SM).
- Relación con el día 1: el día 1 vimos **Base-8 Type B** (128F trunk) para leaf-spine; **Base-16** (MTP-16) es la generación para 400/800G junto con MMC16 de alta densidad (diapositiva 18). `[criterio]`

### MTP®16 Jumpers `[V: diapositiva, día 2]`

![[fotos/dia2-38-mtp16-jumpers.png]]

- Utiliza el conector **MTP16/APC** con la **guía de desplazamiento** (conector aqua, cuerpo deslizante).
- Se utiliza en aplicaciones **400 y 800G, 16F**.
- Disponible en **OS2 y OM4**:
  - **OM4** disponible en estándar y **ultra baja pérdida (ULL)**.
  - OM4 disponible con cable **Aqua** o **Erika Violet**.
  - **OS2** disponible en pérdida estándar con **cable amarillo**.
- (La lámina tiene un "l." suelto al final — sin contenido.)

### MTP®16 Cordones de conversión `[V: diapositiva, día 2]`

![[fotos/dia2-39-mtp16-cordones-conversion.png]]

- **Unidad de 1 × MTP-16 a 2 × MTP-8** (cordón de conversión/breakout).
- Los cordones de conversión se fabrican **bajo pedido** debido a las opciones de longitud:
  - Se puede especificar la **longitud total** y la **longitud de las fibras terminales** al conector.
- Disponible en **OS2 y OM4** (OM4 estándar y ULL, Aqua o Erika Violet; OS2 estándar con cable amarillo).
- **Chaquetas Plenum y LS0H** disponibles.
- **Férulas APC** disponibles tanto para OS2 como para OM4; **férulas PC** disponibles para los extremos **Base-8 OM4**.
- Foto: jumper MTP-16 a 2× MTP-8 en cable amarillo (SM) con férulas APC verdes.

#### Aplicación #2 — del 800G-DR8 a 2× 400G-DR4

![[fotos/dia2-40-mtp16-conversion-application-2.png]]

- Ruta: **MTP-16** (transceptor **800G-DR8**) → **cordón de conversión 1×MTP-16 a 2×MTP-8** → **Base-8** (dos ramas con jumpers verde/aqua) → **2 × 400G-DR4** (conectores MTP-8).
- **Lectura:** un puerto **800G-DR8** (8 hilos paralelos en MTP-16) se parte en **dos enlaces 400G-DR4** (4 hilos cada uno, MTP-8) usando el troncal **Base-8 existente** — así el cliente reutiliza su red Base-8 sin recablear todo.
- `[criterio]` Este es el "1 × Base-16 a 2 × Base-8 + jumper" de la diapositiva anterior, dibujado con los transceptores reales.

### VSFF | Conectores 2F `[V: diapositiva, día 2]`

![[fotos/dia2-41-vsff-conectores-2f.png]]

- **VSFF = Very Small Form Factor** (factor de forma muy pequeño) para conectores **2F** (2 fibras, dúplex).
  - **Factor de forma muy pequeño** (la mitad de un LC aproximadamente → dobla la densidad en el faceplate).
  - **Permite breakouts de 4 puntas** (4 conectores dúplex en el espacio de un QSFP-DD).
  - **Listado en todos los MSA** (Multi-Source Agreements).
- **Familias y puertos (diagrama):**
  - **SFP-DD Interfaces:** **SN-Dual** (2 puertos: 1 Tx/Rx, 2 Tx/Rx) y **MDC-Dual** (2 puertos).
  - **QSFP-DD Interfaces:** **SN-Quad** y **MDC-Quad** (4 puertos: 1..4, cada uno Tx/Rx).
- Fotos: conectores azules **SN** (doble férula) y **MDC** (con lengüeta azul, cuerpo compacto) con sus boots.
- `[criterio]` SN (Senko) y MDC (US Conec) son los dos estándares VSFF competidores; para elegir módulo/transceptor hay que mirar qué interfaz trae el NIC/switch (SN o MDC) — no son intercambiables entre sí. `[?]` confirmar si el instructor nombró fabricantes y la referencia de transceptores 1.6T/800G que usan VSFF.

### Arquitectura de clúster Intel Gaudi® 3 — subclúster de 16 nodos `[V: diapositiva, día 2]`

![[fotos/dia2-42-gaudi3-subcluster-16-nodos.png]]

- **3 × Leaf Switch** (azul, morado, amarillo) arriba.
- **96 × OSFP 800GbE** — puertos OSFP de 800G (la fila de puertos donde bajan los cables).
- **128 × Accelerators** (Gaudi 3) y **16 nodos** (node 01 … node 16).
- **Lectura:** cada nodo aporta **8 aceleradores** (16 × 8 = 128); los tres colores de leaf reparten sus enlaces hacia todos los nodos en patrón **malla** (cada color baja a los 16 nodos) → 3 leaf switches × 32 puertos 800G = 96 OSFP 800GbE.
- `[cálculo]` 96 / 16 = **6 enlaces 800G por nodo** (2 por cada leaf, uno por color).

### Arquitectura de clúster Intel Gaudi® 3 — clúster de 512 nodos `[V: diapositiva, día 2]`

![[fotos/dia2-43-gaudi3-cluster-512-nodos.png]]

- **48 × Spine Switches de 64 puertos 800 Gb** (3 grupos de 16: azul, morado, amarillo de la lámina anterior).
- **2 × 800 GbE por cada conexión** (cada enlace leaf–spine es un par de 800G).
- **96 × Leaf Switches** (3 por clúster/subclúster).
- **512 × nodos · 4096 × aceleradores** → **Cluster 01 … Cluster 32** (32 subclústeres de 16 nodos: 32 × 16 = 512; 512 × 8 = 4096).
- **Lectura:** los 32 subclústeres (cada uno con 3 leaf) suben a los **48 spines** (cada subclúster se conecta a los 3 grupos de spines) → red **clos/fat-tree de dos niveles** con enlaces redundantes de 2×800G.
- `[cálculo]` cables leaf–spine: 96 leaf × 48 spines... por la lámina cada leaf se conecta a los 3 grupos; 48 spines × 64 puertos = 3072 puertos de spine. Consistente con 96 leaf × 32 enlaces (2×800G → 64 hilos/leaf? `[?]` número exacto por confirmar).
- **Estándar de la industria:** ver sección *Estándares de la industria — ANSI/TIA-568.3-E-2022* y *Los estándares para la polaridad dúplex han cambiado* (más abajo).

### Estándares de la industria — ANSI/TIA-568.3-E-2022 `[V: diapositiva, día 2]`

![[fotos/dia2-44-estandares-industria-tia-568-3-e.png]]

- **ANSI/TIA-568.3-E-2022, Optical Fiber Cabling and Components Standard**:
  - **Define los componentes** (cable de fibra, conectores, adaptadores, cordones).
  - **Proporciona métodos de polaridad del sistema de muestra** (los métodos A/B/C/U1/U2 y el tipo de cable/adaptador/transition/jumper).
- Es la norma que soporta el bloque de polaridad de este día y el código de colores TIA-598 (5-43).

### Los estándares para la polaridad dúplex han cambiado `[V: diapositiva, día 2]`

![[fotos/dia2-45-estandares-polaridad-duplex-cambiado.png]]

| Método de conectividad | Array Cable Type | Array Adapter Type | Transition Type | Duplex Jumper Type |
|---|---|---|---|---|
| **A** | Type-A | Type-A | Type-A | **(1) A-to-A & (1) A-to-B** |
| **B** | Type-B | Type-B | Type-A | A-to-B |
| **C** | Type-C | Type-A | Type-A | A-to-B |
| **U1** *(nuevo)* | Type-B | Type-A | **Type-U1** | A-to-B |
| **U2** *(nuevo)* | Type-B | Type-B | **Type-U2** | A-to-B |

- **Filas nuevas:** **U1** y **U2** (métodos universales); **columna nueva:** **Transition Type** (U1/U2).
- **Cambio clave en el Método A:** el cordón dúplex ya **no es A-to-B en ambos extremos** — ahora exige **un A-to-A y un A-to-B** (celda resaltada en rojo en la lámina, "(1) A-to-A & (1) A-to-B").
- **Lectura práctica:** al diseñar un canal con array (MPO), anotar **método (A/B/C/U1/U2) + tipos de cable, adaptador, transición y jumper**; el jumper correcto depende del método — usar la tabla anterior (Método A: mismo A-to-B en ambos lados) con el estándar nuevo deja el enlace mal polarizado. `[criterio]`
- `[?]` Confirmar si el instructor pidió aplicar este cambio ya en los diseños del día 1 (Base-8 Type B en leaf-spine) — el método B no cambia.

### Notas sueltas
- *(Sin notas sueltas pendientes; cada dictado quedó en su sección.)*

### ❓ Preguntas — Día 2
> Se nutre con cada diapositiva agregada. Marcar con ✅ cuando se responda.
- [ ] Confirmar cómo están realmente puestas las tierras del DC de hardware (PBB/SBB, barra de rack, terminal de cada equipo).

---

## 📝 Día 3 — Miércoles 23/12

### Arquitecturas de referencia para IA
- *(Pendiente — se llena el miércoles 23/12)*

### Plug & Play, MPO/MTP
- *(Pendiente — se llena el miércoles 23/12)*

### Pruebas y garantías Siemon
- *(Pendiente — se llena el miércoles 23/12)*

### Cierre / examen / certificado
- **Examen final en línea (FlexiQuiz):** 50 preguntas · nota mínima 80 % (40/50) → documentado en [[Siemon-Examen-Final-2026-12-23]]
- ✅ **APROBADO 23/12: 96/100 (96 %)** · Pass · 1h23m · certificado pendiente de envío por Siemon

### ❓ Preguntas — Día 3
> Se nutre con cada diapositiva agregada. Marcar con ✅ cuando se responda.
- [ ] 

---

## 🎯 Notas para el examen
> Puntos marcados como `🎯` en las secciones; esta lista es el repaso rápido.

- **Puntas de conectores / pulido:** PC y UPC = plano (multimodo y monomodo, housing azul); **APC = 8°**, monomodo, telecom/video/PON/DAS, mejora **RL (pérdida por retorno)**, housing verde; **todo MTP monomodo es APC**.
- **Longitudes de canal:** 100 m (328 pies) Cat 5e–7A; **Cat 8.1/8.2 → 30 m**. **Enlace permanente / horizontal: 90 m máx.** (TO↔FD/HC, cobre o fibra); mínimo 3 m en Z-MAX Cat 6A TERA; cobre >20 °C → reducir por norma. **Jumpers/patch cords + cordón de equipo en FD/HC: 5 m máx. combinados** (3.12).
- **IL máx. canal NVIDIA: 2 dB**, máx. 4 interfaces (2 pares mated), largos MM 50 m / MPO SM 500 m / LC SM 2 km.
- **Largos DAC/ACC/AOC (200G/lane):** DAC 1.5 m, ACC 3 m, AOC >30 m.
- **Código de colores (housing):** Multimodo → **Beige** OM1/OM2 · **Aqua** OM3/OM4 · **Erica Violet** OM4 · **Verde Lima** OM5. Monomodo → **Azul** PC/UPC · **Verde** APC.
- **Derivaciones y empalmes:** sin bridged taps (3.7); sin empalmes en cobre (3.8); fibra → **máx. 2 empalmes**, con CP **hasta 4** (3.9). **Fusión 0.04–0.08 dB** vs **mecánico 0.1–0.2 dB** típicos (3.51); en backbone el número lo fija el presupuesto de atenuación.
- **Tiers TIA-942:** I Basic (1 ruta, sin redundancia) · II Redundant (N+1, 1 ruta) · III Concurrently Maintainable (2 rutas, mantiene sin parar) · IV Fault Tolerant (2 rutas activas independientes).
- **BICSI 002:** 5 clases de disponibilidad **Class 0–4** (0 ruta única incompleta · 1 ruta única sin redundancia · 2 redundante N+1 · 3 concurrently maintainable · 4 fault tolerant); Class 1–4 ≈ Tier I–IV · y confiabilidad **F0–F4**.
- **Tierras (TIA-607):** cada rack con **rack bonding conductor** (cobre verde, ~6 AWG) a la barra (TGB/TMGB), nunca en cadena; **≤5 Ω** entre puntos del sistema; todo equipo y rack aterrizados.
- **InfiniBand (2–5):** SDR 10G · DDR 20G · QDR 40G · FDR 56G · EDR 100G · HDR 200G · NDR 400G · XDR 800G · GDR 1.6T (enlace 4×; por lane: 2.5→400 Gb/s).
- **Transceptores:** SFP 1× (hasta 25G) · **SFP DD 2×** (50/100G) · QSFP 4× · **QSFP-DD 8×** en jaula QSFP (400/800G) · **OSFP 8×**, más grande y térmico (800G/1.6T 8×200G). La jaula del puerto manda.
- **Fibre Channel:** Gen 3–9 (10GFC→256GFC), P = paralelo 8 fibras (6P 128G / 7P 256G); nomenclatura `800-SM-LC-S` = velocidad-medio-transceiver-distancia; Brocade X7 hasta 512 puertos 64G.
- **RoCE:** RDMA sobre Ethernet convergente — mueve datos memoria-a-memoria con el NIC/controlador, sin copias TCP/IP; latencia < 1 µs; todas las velocidades de Ethernet.
- **Canalizaciones (día 2):** fill ratio **≤ 50 %** del área; cielos falsos 75 mm sobre cielo falso / 150 mm apilamiento / 300 mm al techo; ubicaciones húmedas = losa a nivel, ducto enterrado → nada de riser/plenum/LSOH.
- **Seguridad con fibra:** gafas con protección lateral, nunca mirar el extremo (salvo certeza de que no hay señal), trozos de fibra en contenedor seguro y marcado, no comer/beber/fumar en el área.
- **Leaf-Spine Fat-Tree (día 2):** MDA = spines (interconnection), HDA/EDA = leaves (access), EDA = servidores; azul fibra switch-switch, rojo cordón corto a servidores; tráfico Este-Oeste de 1 salto entre hojas.
- **MPTL (TIA-568.2-D):** permanent link jack–plug, máx. **90 m**, directo al dispositivo (CCTV/AP/IoT); patch cord = cordón flexible ≤ 5 m; se prueba con adaptador de plug.
- **Bonding de racks (Ej. A/B/C):** RBC directo o RBB (arriba/vertical) → cada equipo a su terminal de bonding → PBB/SBB; TBC con clamp irreversible; `[ ]` confirmar tierras reales del DC de hardware.
- **Uniones de tierra (día 2):** soldadura exotérmica (fundición, permanente, enterrado/crítico) vs crimpado mecánico (a presión, tipo C, UL 467, torque calibrado, cuartos).
- **Canalizaciones metálicas (6.6/6.8/6.9):** cada cuarto con SBB; toda canalización y cada sección de bandeja unida a SBB/PBB con puentes de bonding → si una fase toca la bandeja, dispara el breaker.
- **Tierra día 2 (TIA-607):** SBB por piso → TBB (columna) → PBB en TER → TBC → electrodo de tierra; BBC = bonding del troncal.
- **Instalación troncal (5-48/5-49):** igual a cable típico pero cuidando conectores; vías con espacio para agarre de tracción; longitud A→B + holgura mínima (exceso = problema de almacenaje).
- **Trunks MPO (día 2):** longitud = ruta instalada completa A-1+A-2+A-3+X+B-3+B-2+B-1 + margen; medir antes de pedir (no se estira).
- **Módulos UHD (día 2):** ULL + polaridad universal + shutters LC + unpinned; 8/12 MTP→LC OM4/OS2 (refs LSF8-…/LSF12-…).
- **TIA-568.3-E-2022 (día 2):** define componentes y métodos de polaridad; cambio: **Método A** ahora usa (1) A-to-A + (1) A-to-B; nuevos métodos **U1/U2** y columna **Transition Type**.
- **Gaudi 3 (día 2):** subclúster 16 nodos = 3 leaf + 96 OSFP 800GbE + 128 aceleradores (8/nodo); clúster 512 nodos = 48 spine (64×800G) + 96 leaf + 4096 aceleradores (32 subclústeres), 2×800G por conexión.
- **VSFF 2F (día 2):** conectores muy pequeños (≈½ LC), breakouts de 4 puntas, listados en todos los MSA; SN-Dual/MDC-Dual para SFP-DD, SN-Quad/MDC-Quad para QSFP-DD.
- **MTP16 jumpers (día 2):** conector MTP16/APC con guía de desplazamiento; 400/800G 16F; OM4 estándar/ULL (aqua o Erika Violet), OS2 estándar amarillo.
- **MTP16 cordones de conversión:** 1×MTP-16 → 2×MTP-8 bajo pedido (largo total y largo de fibras terminales); plenum/LS0H; APC OS2/OM4, PC en Base-8 OM4; aplicación 800G-DR8 → 2×400G-DR4 sobre Base-8.
- **Soluciones Base-16 (día 2):** 400/800G; jumper directo Base-16 o aprovechar troncal Base-8 con 1×Base-16 → 2×Base-8 + jumper.
- **Z-PLUG (día 2):** macho/hembra, salida recta, **45° y/o 90°**; Cat 6A blindado (CAT 6A 26-316), con lengüeta y boot rojo; ángulo respeta el radio de curvatura en espacios estrechos.
- **Límites atenuación (8.32–8.34):** horizontal MM 100 % hilos a 850 **o** 1300 nm; backbone MM 850 **y** 1300, SM 1310 **y** 1550; OLTS, ≥1 dirección; enlace = cable + conectores + empalmes (ej. OM3 100 m: 0.35+1.50+0.60 = **2.45 dB**).
- **Prueba de troncales MPO/MTP:** procedimiento de campo, test cord n.1/n.2, link under test con adaptadores female; resultado **por fibra**; protocolos paralelos/dúplex (40GBASE-SR, 100–800G).
- **Conector metalizado (alta durabilidad):** cuerpo metálico en cordones de referencia Fluke (EF, OM3 50/125) — resiste ciclos de conectar/desconectar; los de campo son plásticos.
- **Limpieza fibra (8.24/8.25):** en seco con bastoncillos antiestáticos (LC/SC/MPO/MTP); muy sucio → solvente húmedo y **siempre terminar en seco**; limpio antes de probar o usar.
- **Limpieza (5-44/5-45):** tapas en puertos no usados y en extremos terminados; limpiar conector **y** adaptador antes de conectar (one-click / alcohol isopropílico 99 % + paño sin pelusa); inspeccionar con scope.
- **CP (punto de consolidación):** pasivo, interconexión (sin cross-connect), 1 por enlace, ≥15 m del FD/HC, ≤12 áreas de trabajo; sin equipo activo; no se mezcla con TP ni HCP.
- **Gabinetes (7.2/7.4/7.5):** pasillo frío/caliente ≥ **1,2 m**; gabinete **1200 mm (48 in) de fondo**; ancho > **600 mm (24 in)** para no encerrar cables tras los escapes de aire.
- **Prueba de canal de cobre (8.12):** resultados con configuración **Canal** en el certificador (incluye patch leads + horizontal + outlets).
- **Métodos de conexión A/B (día 2):** Método A dúplex = cordones de polaridad distinta en cada extremo + cable Type A (key up/key down en un lado); Método B dúplex = Type B + módulos de distinta polaridad en cada extremo; Método B paralelo = todos los componentes Type B, key up en todo.
- **Polaridad de la fibra (método A):** cada par dúplex (1-2, 3-4, 5-6) **invertido entre paneles**; pares alternados con llave A/B (key up/down) en el conector; colores invertidos por par en el panel B.
- **Polaridad óptica (5-43):** reverse pair positioning — Odd (1 azul) / Even (2 naranja); colores TIA-598: azul, naranja, verde, café, pizarra, blanco, rojo, negro, amarillo, violeta, rosa, aqua (ciclo de 12).
- **Jack blindado Cat 6A (día 2):** cuerpo zamak con alas, bloque IDC de 8 posiciones, placa metálica central entre pares, drenaje del cable al cuerpo → continuidad a tierra.
- **Radio de curvatura / tracción (5.27–5.28):** fibra horizontal 25 mm sin carga / 50 mm a 222 N; **cobre: 4× su diámetro** `[V: tip de examen]`; troncal 10×Ø / 20×Ø, tracción máx. ~2670 N (600 lbf).
- **Pisos de concreto (5-16):** nunca cable directo sobre losa que pueda humedecerse (degradación por interacción térmica); bandeja/soporte elevado o cable interior/exterior.
- **Requisitos de autorización (5-4):** bastidores/gabinetes con los espacios libres que exijan códigos; distancia de servicio **≥ 1,2 m (4 ft)** para acceso de personas y equipos.

## 🌀 Notas de Ley de Murphy aplicadas al cableado y DC

> Recopilación propia `[criterio]` a partir de las reglas del curso: cada punto conecta una regla con lo que pasa cuando se ignora. Si el instructor dio una frase exacta, agregarla aquí con `[V: clase]`.

- **El cable que no etiquetaste es el que hay que rastrear** — sin etiqueta en ambos extremos (regla 3.22, MUTOA) el mantenimiento se vuelve arqueología. Etiquetar es lo primero que se omite y lo primero que falla.
- **El 50 % de canalización existe porque el cable que agregues después no cabe** — si llenas la bandeja al 100 %, la próxima expansión obliga a retirar todo; el margen es para ese día.
- **El radio de curvatura se respeta hasta que "es un poquito más"** — doblar la fibra en la esquina de la bandeja (25 mm en TO, 3.38) es la causa silenciosa de atenuación que aparece meses después.
- **El conector que no limpiaste es el que da falla intermitente** — polvo en la férula (Fig. 2-7/2-8) da IL y RL erráticos que "a veces funciona"; en campo se culpa al transceptor.
- **La fibra que miras de frente es la que tiene señal** — nunca asumir que está apagada (láser invisible 850/1310/1550 nm); y el trozo de vidrio que cae al piso va a acabar en una mano o en un zapato.
- **El rack que no se aterrizó es el que da choque en mantenimiento** — sin bonding conductor a TMGB/TGB (TIA-607) el chasis flota; el fallo aparece cuando alguien toca el gabinete o al conectar una PDU.
- **El extremo que sobra es el que se rompe** — presupuesto de atenuación (2 dB de canal, 16) con 0 dB de margen falla en la primera fusión fuera de rango; siempre ajustar a fusión 0.04–0.08 dB antes que a mecánico 0.1–0.2 dB.
- **El cable "plenum" que usaron no lo es** — poner riser/LSOH en cielo de retorno o losa a nivel (5-16, 5-20) es el hallazgo de la primera inspección de bomberos.
- **El 90 m + 10 m de cordones se respeta solo en planos** — el enlace real suma el patch panel, la canaleta y el cordón del equipo (≤5 m, 3.12); un "ya no llega" se corrige con política, no con más cable.
- **El sistema que "nunca falla" es el que no se probó** — documentar, probar y etiquetar antes de que sea urgente: si no está en el as-built, no existe.

## 🗂️ Glosario rápido
- **RCDD:** Registered Communications Distribution Designer
- **CI:** Certified Installer (Siemon)
- **CIDC:** Certified Installer Data Center (Siemon)
- **DCDC / CDCD:** Data Center Design Consultant
- **MPO/MTP:** conectores de fibra de alta densidad (Multi-fiber Push-On / Multifiber Termination Push-on), 8/12/16 fibras
- **MPTL:** Modular Plug Terminated Link — enlace permanente con jack en un extremo y plug de campo en el otro (máx. 90 m)
- **VSFF:** Very Small Form Factor — conectores dúplex muy pequeños (SN, MDC); 2F
- **ULL:** Ultra Low Loss (componentes de pérdida ultra baja)
- **GFC:** Gigabit Fibre Channel (8GFC = 8 Gb/s)
- **SPE:** Single Pair Ethernet (Ethernet sobre 1 par; 10BASE-T1L hasta 1000 m)
- **PoDL:** Power over Data Lines (IEEE 802.3bu) — PoE por un solo par
- **APC / UPC:** pulido en ángulo 8° (verde) / plano (azul)
- **TBB / SBB / PBB:** Telecommunications Bonding Backbone / Secondary / Primary Bonding Busbar (TIA-607)
- **OLTS:** Optical Loss Test Set (equipo de prueba de pérdida óptica)
- **EF:** Encircled Flux (condición de lanzamiento en fibra multimodo)
- **Z-PLUG:** conector modular de campo Siemon (macho/hembra, 45°/90°, blindado)
- **Tier / Class:** niveles de disponibilidad de infraestructura (TIA-942 Tier I–IV; BICSI 002 Class 0–4)

## 🔗 Relacionadas
- [[Mapa-Maestro-DC-Fabricato]]
- [[Estandar-Operatividad-DC]]
- [[Manual-de-Procesos-DC]]
