---
created: 2026-12-09
tags: [datacenter, estudio, cargo, obra, senior]
---

# 🎯 Dos frentes de estudio — 70/30

> Presupuesto: 3 sesiones × 50 min/día. Reparto: 70% nivel 3 años (2 sesiones) · 30% obra viva (1 sesión).
> Fuente oficial: PDF `Técnico Especialista Data Center Hardware` (recibido vía OpenClaw 28/09/2026, en media/inbound). Propósito: garantizar disponibilidad y operatividad del hardware crítico de DCs de IA — despliegue, preventivo, diagnóstico, reparación, reemplazo de componentes y recuperación de servidores, red y cómputo de alto rendimiento, con inventarios y DCIM actualizados. Las 12 responsabilidades del PDF ya están cubiertas en el vault (80% gestión / 20% fierros).

---

## Qué es CÓMPUTO (tu pregunta)

**Cómputo = los equipos que calculan y guardan.** Todo lo demás (red, energía, frío, fibra) existe para que estos trabajen.

- GPU Server SYS-422GS ×144 + ARS-121GL ×144 — entrenan e infieren (el corazón IA)
- CPU Node SYS-122H ×12 — servicios, virtualización, APIs
- Storage ASG-1115S ×9 — datasets y checkpoints (NVMe)
- HARD: XE9680 (GPU) + R660 (general)

Red = cómo se hablan · Energía/frío = cómo viven · Fibra = cómo se conectan. Tú eres especialista en que el cómputo nunca pare.

---

## FRENTE 1 (30%) — Obra viva: lo que viste hoy

### Caso 09/12: tubería de refrigerante bajo piso

Lo que describiste, pieza por pieza:

1. **Tubo bajo piso** — circuito de agua helada: primario (planta→CDU) o secundario (CDU→racks). Confirmar cuál con el contratista.
2. **Recubrimiento de "lata"** — jacket metálico sobre el aislamiento: protección mecánica + acabado. NO es por sí solo la barrera de vapor (esa la da el aislamiento de celda cerrada + sellado de juntas).
3. **Químico que crece y se adapta** — espuma/sellante en el pase por losa: cierra el espacio anular tubo↔losa. Para qué: evita paso de aire/agua/humo/fuego, mantiene continua la barrera de vapor. NO es la estanqueidad contra fugas.
4. **La estanqueidad real contra fugas** la dan las uniones (soldadas/prensadas) + **prueba de presión** (típico 1.5× presión de operación, sostenida). La espuma jamás sustituye eso.

Fuentes: práctica estándar tubería chilled-water + firestop en pases (ASTM E814/UL 1479): aislamiento continuo en el pase, jacket según ubicación, sello anular listado.

### Para mañana en campo [D] — 3 preguntas + 2 fotos

- ¿Qué fluido lleva ese tubo (agua, agua+glicol, refrigerante)? ¿primario o secundario?
- ¿Qué químico aplicaron (nombre/producto)? ¿qué prueba de presión hicieron y a cuánto?
- ¿Ese pase por losa es cortafuego listado? ¿quién lo certifica?
- Fotos: placa del tubo + pase sellado terminado

---

## FRENTE 2 (70%) — Nivel 3 años: el listón

Un especialista de 3 años en DC de IA ya cerró el ciclo completo, sin adivinar:

1. **Diagnóstico con evidencia** — LED→log→BMC/iDRAC SEL→validación cruzada (CLI + Zabbix + físico). Nunca cambia FRU por sospecha.
2. **FRU + RMA cerrados** — PSU/fan/DIMM/NVMe/óptico con foto pre/post, serial viejo→nuevo, burn-in, DCIM al día, caso vendor con RMA#.
3. **Commissioning** — rack→cablear→energizar→BMC→firmware→test→entrega. Checklist sin saltos.
4. **Gestión (80%)** — tickets con evidencia, DCIM mismo turno, ventana escrita antes de tocar, entrega que el siguiente turno entiende sin llamarte, CLI/OOB (SSH, IPMI, Opengear cuando todo cae).
5. **Coordinación** — sabe cuándo escalar: NetOps (config/fabric), PhysConn (fibra), Facility (energía/clima). En P1 lidera el hardware.

### Auto-nivel — márcate ✅/❌

- [ ] Diagnostico un PSU ámbar solo con evidencia (LED+SEL+CLI) sin adivinar
- [ ] Cambio un FRU hot-swap y dejo DCIM + ticket + fotos el mismo turno
- [ ] Abro y cierro un RMA con burn-in y validación en cuarentena
- [ ] Hago commissioning de un servidor de cero con checklist
- [ ] Entro por OOB a un BMC aunque la red de datos esté caída
- [ ] Pido ventana escrita, evalúo impacto y aviso a los 3 equipos antes de tocar

Tus ❌ = tu plan de las próximas 2 semanas. Cada ❌ se convierte en 1 simulacro de 50 min.

### Reparto diario 3×50

- **Sesión 1 (50') — Obra:** 1 cuarto o 1 proceso (como el tubo de hoy). Ver→preguntar→registrar [V][D][?]→foto.
- **Sesión 2 (50') — Senior:** 1 pilar del listón con simulacro (ej: RMA en papel, SEL real, FRU checklist).
- **Sesión 3 (50') — Senior:** CLI/OOB o gestión (SSH a BMC, DCIM, entrega de turno, SOP/MOP).

---
## Relacionado
- [[Equipos-segun-cargo-Computo]]
- [[Estandar-Operatividad-DC]]
- [[Plan-Estudio-DataCenter-Hardware]]
- [[Cuarto-MMR3-MeetMeRoom3]]
