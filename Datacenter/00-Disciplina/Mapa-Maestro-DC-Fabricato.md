# Mapa Maestro — DC Fabricato de afuera hacia adentro
> Fecha: 2026-12-08 | Fase: construcción | Fuente: planos Nivel 1+2 (Oct-2026) + XIO (74/637/10049) + observación turno
> Idea: una sola nota que une todo. De la calle al GPU.

## 0. Dónde estás hoy (lo que viste en obra)

- White space con todos los racks puestos = obra civil cerrada
- Red contra incendios en montaje = pasaste a sistemas activos
- Troncales desplegadas MMR → Network Rooms, 2 por cada MMR a cada Network Room = autopista principal lista

Orden lógico: primero edificio, luego troncales vacías, luego energía/clima/incendio, al final encendido. No se energiza un rack de millones sin incendio + tierra + frío listos.

## 1. Las 7 capas (calle → GPU)

1. **Calle:** acometida eléctrica + subestación, acometida fibra carriers por recámara exterior 0.80×0.80, agua, diésel, Starlink respaldo (plano N2 eje M-N → MMR3)
2. **Edificio:** losa que aguanta toneladas, polvo controlado, pasalosas 0.40×0.20 para fibra entre niveles
3. **MMR (Nivel 2):** MMR 01/02/03 (23.5 m² c/u). Aquí entran SOMOS + TERCEROS + 1 tubo VACÍO reserva. 3 tubos IMC 2". Carriers en N+7.85 / N+7.55 / N+7.25. Cuarto neutro, no cómputo.
4. **Network Rooms (Nivel 2):** NET 01/02 (24 m²), OPR 42 m², COR 32 m². Reparten hacia abajo. Aquí viven agregación/core/OOB.
5. **Sistemas que protegen (Nivel 1):** UPR (UPS IT + UPS CL), BTR (baterías 33-40), TB-UPS/TB-BYP por módulo A/B/C/D, 6× TR 2.0MW, TB-G-01…08. Clima: 25× CRAHP + 8× CDU-600kW plano (8× LCS-SCDU-250 en XIO). Incendio: red pre-acción + VESDA → al BMS.
6. **White Space (Nivel 1):** FAR-M01 A/B, FAR-M02 C/D, WSP-M01 A/B, WSP-M02 C/D, WSP-M03 E/F. 60 posiciones dibujadas (24 GPU + 36 NET) + resto hasta 74 en XIO.
7. **Cómputo:** Rack 48U → SYS-422GS (8× B300) + ARS-121GL + NVLink SW + Power Shelf → ToR/Leaf → Spine → Network Room → MMR → mundo.

## 2. Nivel 2 → Nivel 1: ruta de la fibra (tus troncales)

Recámara exterior → tubería al edificio → fiber guide 0.30/0.15/0.10 por techo N+7.55/N+7.25 → MMR (termina en ODF/rack fibra SOMOS) → 2 troncales por MMR a cada Network Room → pasalosa 0.40×0.20 baja a Nivel 1 → fiber guide 0.30×0.10 por filas → ODF de cada fila (84 ODF total) → patch 1-3m al equipo.

Por qué 2 troncales: redundancia A/B física. Una en mantenimiento, la otra viva. Más capacidad. Es doble calzada.

Cables plano: LSZH 96h y 48h, 6.5mm. En XIO: 10.049 cables ÷ 84 ODF ≈ 120 cables/ODF.

## 3. XIO en una tabla (lo que vas a operar)

74 racks 48U · 637 equipos · 10.049 cables

- GR 24 = GPU-R en plano = racks GB300 (144× SYS-422GS + 144× ARS-121GL + 72× NVLink SW + 64× Power Shelf)
- NR 36 = NET-R-A/B/C en plano = racks red
- NW 8 = por ubicar (hipótesis: GER/FSR o borde) — validar etiqueta en sitio
- MMR 6 posiciones = MMR 01/02/03 × 2 filas
- Energía: 64× Power Shelf 33kW (6×5.5kW a 50VDC) = 2.112 kW DC. 8× CDU 250kW = 2.000 kW frío — calza.
- 1.152 GPUs (144×8) ÷ 72 = 16 sistemas NVL72 equivalentes.

## 4. Todas las fábricas (fabrics) — las 4 de red + 3 físicas

### F1. NVLink intra-rack (no sale del rack)
72× SSE-NVL72SW. GPU↔GPU a 1.8TB/s NVLink 5. All-reduce, gradientes. Si falla: entrenamiento lento/caído pero la red sigue viva. Nunca lleva IP.

### F2. GPU Fabric entre racks (InfiniBand)
16 leaf + 8 spine Q3400-RA (144p XDR, 115.2 Tb/s). Fat-tree 2 niveles. RDMA + SHARP. Es la autopista este-oeste IA. UFM ×2 la vigila (Subnet Manager + telemetría).

### F3. OOB gestión (tu red)
52× SN2201 (48×1G a BMC) + 2× SN4700 spine. Totalmente separada. Por aquí haces SSH/iDRAC/IPMI aunque todo lo demás caiga. Opengear CM8132 ×2 = plan C serial cuando ni OOB responde.

### F4. Servicio / Core / Borde (Ethernet)
12× SN5610 (Core/GFE/HPS/CPDL, 800G, 51.2T) + 2× SN4700 Border Leaf + 4 routers (2× MX204 + 2× CCR2004). Core = entre zonas · GFE = cara exterior · HPS = storage (9× ASG-1115S) · CPDL = control. Puerta al mundo: BGP/ACL.

### F5. Energía (el otro fabric)
Calle → TR 2MW → TB-G → UPS (IT+CL) + BTR → TB-UPS/TB-BYP por módulo → busbar → Power Shelf 50VDC → GPU/CPU. Doble riel left/right (32+32). Regla: cambio físico = actualizar DCIM mismo turno.

### F6. Frío líquido + aire
Primario agua helada planta → CDU 250kW → secundario cerrado a cold plates → retorno caliente. Aire: 25× CRAHP pasillo frío/caliente. 250kW ≈ 3 racks GB300. Sin frío no hay boot.

### F7. Incendio + BMS (el que estás viendo montar)
Tubería vacía → presurización/limpieza → pruebas descarga simulada → integración BMS. VESDA detecta antes que veas humo. Pre-acción: no inunda sin confirmar fuego real (protege GPUs).

## 5. HARD vs FABRICATO (las otras sedes/fábricas)

- **HARD (actual):** DC operando. Evidencia: INC-001 (S4048), INC-002 (fibra), CLI 17/11. Aquí practicas maniobras M1-M8 hoy.
- **FABRICATO (nuevo, en construcción):** el de planos+XIO. Sin campo aún, solo validación teórica vs etiqueta.
- **COL-MED:** etiquetas COL-MED FABR MMR2-Rx / NETR1/R2 en plano = naming del site Medellín-Fabricato. Cuando veas COL-MDE-HARD es el otro extremo.
- Regla: lo que aprendas en HARD (FRU, CLI, OOB) lo aplicas en FABRICATO el día del commissioning. M8 (1 ficha rack/turno) es el puente: 74 racks → ~15 turnos mapeado.

## 6. Orden de misiones (afuera → adentro)

1. Edificio + White Space (donde estás)
2. Energía A/B + busbar + Power Shelf
3. Clima + líquido CDU
4. Incendio + BMS
5. Fibra MMR → Network Room → ODF fila (tus 2 troncales)
6. F1→F4 fabrics en orden
7. Racks + SYS-422GS/ARS + FRUs
8. Operación: DCIM/XIO + NOC + RMA

## 7. Qué validar en tu próximo turno (lleva esto)

- [ ] Foto etiqueta real de 1 rack GPU y 1 NET — ¿dice GR-xx o GPU-R-xx?
- [ ] Ubicar NW-01…08 — ¿GER/FSR/borde?
- [ ] Contar hilos por troncal MMR→NET (¿24/48/144?) + tipo conector (MPO-12/24?)
- [ ] Foto placa CDU y Power Shelf — confirmar modelo vs XIO
- [ ] ¿Tubo VACÍO sigue vacío? (reserva futura)

> Todo lo anterior alimenta: Ficha-Rack-Template + DCIM-Validacion-Cruzada + M8.
