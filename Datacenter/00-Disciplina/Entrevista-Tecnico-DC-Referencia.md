---
created: 2026-12-09
tags: [datacenter, entrevista, cargo, referencia]
---

# 🎤 Referencia de entrevista — Técnico Especialista DC Hardware

> Principio: en entrevista no gana el que más teoría recita — gana el que cada respuesta la amarra a algo que **vio, tocó o documentó**. Teoría sin campo = junior. Campo con evidencia = senior.

---

## Cómo responde un senior de 3 años (tu formato)

1. **Qué es** — una frase, sin rodeos
2. **Para qué sirve** — en el DC real, no en el libro
3. **Cómo lo verifiqué yo** — LED / log / BMC / foto / plano + marca [V]
4. Si no lo tocaste: *"en campo no lo he intervenido; en plano funciona así y lo validaría así"* — eso también es seniority

---

## Lo que YA puedes responder con autoridad (tu evidencia)

- **MMR / Meet-Me-Room** — cuarto neutro donde entran los carriers; R1 montado sin etiquetas, 4 troncales fuera, solo ODF, falta R2 → [[Cuarto-MMR3-MeetMeRoom3]]
- **Tubería de refrigerante bajo piso** — jacket metálico protege, espuma sella el pase (no la fuga), la estanqueidad la dan uniones + prueba de presión → [[Dos-Frentes-Estudio-DC]]
- **Cómputo IA** — SYS-422GS 8×B300 4U líquido, FRUs que sí tocas, 84 kg = 2 personas, `nvidia-smi` + Xid antes de cualquier RMA → [[Equipos-segun-cargo-Computo]]
- **Diagnóstico** — LED→log→SEL→validación cruzada; ningún FRU por sospecha → [[FRU-Diagnostico-Reemplazo]]
- **Disciplina** — ventana escrita antes de tocar, 7 pasos, 5 prohibidos (nunca apagar desde PDU sin shutdown) → [[Estandar-Operatividad-DC]]
- **Incidentes reales** — INC-001 link caído, INC-002 fibra (4 cables en riesgo = mazo completo) → `01-Incidentes/`
- **Gestión 80%** — DCIM el mismo turno, entrega que se entiende sin llamarte

## Banco de preguntas probables + tu ángulo

- *"¿Qué harías ante un LED ámbar en PSU?"* → evidencia: redundancia, `show environment`/iDRAC, foto, reemplazo hot-swap solo con ventana, DCIM + ticket
- *"¿Cómo entra la fibra al DC?"* → recámara → MMR (R1/R2) → 2 troncales por MMR a cada Network Room → ODF de fila → patch al equipo
- *"¿Qué es commissioning?"* → rack→cablear→energizar→BMC→firmware→test→entrega, checklist sin saltos
- *"¿Qué no tocas como FRU?"* → firmware corrupto, config errónea, cable dañado, energía del rack, bug de vendor
- *"Cuéntame un hallazgo tuyo"* → MMR3: 1 rack de 2, sin etiquetas, 4 troncales sin equipos — documentado con [V] y pendiente R2

---

## Gaps honestos → cómo cerrarlos (cada uno = 1 simulacro de 50')

- [ ] Commissioning de cero con checklist (aún no hecho)
- [ ] RMA completo con burn-in y validación en cuarentena
- [ ] Entrar por OOB/consola a un BMC con la red caída
- [ ] Presenciar una prueba de presión de tubería y anotar el valor
- [ ] Etiquetar un enlace real formato TIA-606 / SOMOS v3.2

---

## Simulacro 09/12 — resultado: 7/10 ✅

- **Q1 PSU ámbar: 1.5/2** — ubicación, redundancia, contexto, monitoreo, ticket. Falta: evidencia foto/SEL + ventana explícita + DCIM.
- **Q2 fibra calle→servidor: 1.5/2** — ruta real Envigado→Fabricato→MMR→troncales, honesto en gaps. Falta: hilos/conector de troncales.
- **Q3 tubería: 2/2** — espuma no evita fugas, pruebas de presión, chaqueta = protección/incendio.
- **Q4 PSU SYS-422GS: 1.5/2** — ticket, verificación física, EPP, avisos. Dudas honestas (cable, validación BMC). Falta: mencionar 2+2 vivo + foto/DCIM/seriales.
- **Q5 retorno RMA: 0.5/2** — solo logística de recepción. Falta: verificar PN/serial, burn-in 2-4h, validación POST/SEL, cierre con evidencia.

**Nivel: sólido (7/10)** — a un paso del nivel 3 años. Patrón: abres bien (ticket, verificación, avisos) y el gap está en el **cierre técnico**: validación post, burn-in, DCIM+seriales.

## Siguiente paso

Simulacro de entrevista: yo pregunto, tú respondes en voz como si fuera el panel, yo califico **evidencia vs teoría**. Pídelo cuando quieras.
