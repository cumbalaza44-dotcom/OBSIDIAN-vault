# Cruce Planos ↔ Topología XIO (Fabricato)

> Fecha: 2026-12-07 | Fuente: PLANTA_PRIMER_NIVEL.pdf + PLANTA_SEGUNDO_NIVEL.pdf (AutoCAD 2021, Oct-2026) + Fabricato_Topologia_XIO.html
> PDFs guardados en: `Datacenter/07-Planos/`

## 1. Lo que muestran los planos

### Primer nivel — White Space + Energía + Clima
- **White space (zona amarilla):** 4 salas — FAR-M01 A/B, FAR-M02 C/D, WSP-M01 A/B, WSP-M02 C/D + 1 sala WSP-M03 E/F
- **Racks dibujados:**
  - GPU: `GPU-R-01 … GPU-R-16` (16) + `GPU-R-A01 … GPU-R-A08` (8) = **24 racks GPU**
  - NET: `NET-R-A01 … A12` (12) + `NET-R-B01 … B12` (12) + `NET-R-C01 … C12` (12) = **36 racks NET**
  - **Total plano:** 60 posiciones rack
- **Energía:** salas UPR (UPS IT + UPS CL), BTR (baterías), tableros TB-UPS/TB-BYP por módulo A/B/C/D, 6 transformadores TR-01…TR-06 de 2.0MW, tableros generales TB-G-01…08
- **Clima:** 25 CRAHP (CRAHP-01…25), 8 CDU-600kW, RPPs A/B por fila, ODFs por fila
- **Fibra:** fiber guide 0.30×0.10, pasalosa 0.40×0.20, recámara exterior 0.80×0.80 que sube por tubería externa al segundo nivel

### Segundo nivel — Carrier / Meet-Me
- **MMR 01/02/03** (23.5 m² c/u), salas NET 01/02 (24 m²), OPR 42 m², COR 32 m², COP 1300 m² (patio condensadoras)
- **Carriers:** CARRIER 1 (N+7.85), CARRIER 2 (N+7.55), CARRIER 3 (N+7.25)
- **Fibra:** ingresos desde poste + recámara, cables LSZH 96h y 48h, canaletas fiber guide 0.30/0.15/0.10, 3 tubos IMC 2" (RED SOMOS / TERCEROS / VACÍO), antena Starlink entre ejes M-N hacia MMR3

## 2. Cruce con topología XIO (export HTML)

| Concepto | Topología XIO | Planos | Estado |
|---|---|---|---|
| Racks totales | 74 × 48U (GR 24 + NR 36 + NW 8 + MMR 6) | 60 posiciones (24 GPU + 36 NET) + MMR | ⚠️ Diferencia de nomenclatura |
| NET-R-C01…C12 | ✅ existen en XIO | ✅ en plano nivel 1 | ✅ Match directo |
| NET-R-A/B | ❌ no aparecen como tal en XIO | ✅ en plano | ⚠️ En XIO los equivalentes son GR-xx / NR-xx |
| GPU-R-01…16, A01…A08 | ❌ no aparecen como tal en XIO | ✅ en plano | ⚠️ En XIO los GPU viven en GR-xx (24 racks GB300) |
| MMR | MMR01/02/03 en XIO | MMR 01/02/03 en plano nivel 2 | ✅ Match |
| NW-01…08 | ✅ en XIO | No rotulados en plano (probable zona GER/FSR o MMR) | ❓ Por ubicar en sitio |
| GR-xx / NR-xx | ✅ en XIO (60 racks) | 60 posiciones GPU+NET en plano | ✅ 24+36 = 60 — calza en cantidad |

**Hipótesis de equivalencia (a validar en sitio):**
- `GR-xx (24)` ↔ `GPU-R-xx (24)` — racks de cómputo GB300
- `NR-xx (36)` ↔ `NET-R-A/B/C (36)` — racks de red
- `NW-xx (8)` ↔ zona GER/FSR o fila especial — por confirmar
- `MMR (6 posiciones)` ↔ MMR 01/02/03 (3 salas × 2 filas)

## 3. Lo que falta / por validar en sitio
1. Confirmar equivalencia GR↔GPU-R y NR↔NET-R con etiqueta física de rack
2. Ubicar NW-01…08 en plano (¿GER? ¿FSR? ¿fila de borde?)
3. Confirmar que CDU del plano (8× 600kW) ↔ CDU de topología (8× LCS-SCDU-250)
4. Rastrear ruta fibra: recámara exterior → segundo nivel → MMR → fiber guide → ODF de cada fila

## 4. Archivos
- `Datacenter/07-Planos/PLANTA_PRIMER_NIVEL.pdf` (1.6 MB)
- `Datacenter/07-Planos/PLANTA_SEGUNDO_NIVEL.pdf` (224 KB)
- Export XIO: `media/inbound/openclaw-staged-101a2ec4-*/input-Fabricato_Topologia_XIO-*.zip` (4.4 MB, contiene HTML 28 MB)
