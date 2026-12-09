---
created: 2026-12-09
tags: [datacenter, fabricato, cuarto, mmr3]
---

# Cuarto MMR3 — Meet Me Room 3

> Rellenar **en el cuarto**. Marcas obligatorias: `[V]` visto · `[D]` dicho por alguien · `[?]` supuesto sin confirmar.

---

## 1. Identificación

- **Número / nombre:** MMR3 — Meet Me Room 3
- **Ubicación:** Nivel 2, ala MMR (23.5 m²) [D-planos Oct-2026]
- **Acceso:** quién tiene llave o tarjeta: _
- **Fecha de esta visita:** 2026-12-09

## 2. Qué es

[D-planos] Cuarto neutro de interconexión — aquí entran los carriers externos, no hay cómputo.

## 3. Qué hace

[D-planos] Punto de entrada de fibra SOMOS + TERCEROS al edificio. Reparte hacia Network Rooms (NET 01/02, OPR, COR).

## 4. Cómo funciona

1. [D-planos] Recámara exterior 0.80×0.80 → tubería al edificio → fiber guide techo N+7.55/N+7.25 → MMR3
2. [D-planos] Termina en ODF / rack fibra SOMOS dentro de MMR3
3. [D-planos] 2 troncales por MMR hacia cada Network Room (redundancia A/B)
4. [V] Verificar en sitio: _

## 5. Entradas y salidas

| Qué | Nombre real | Marca |
|---|---|---|
| Alimenta a este cuarto | Carriers SOMOS + TERCEROS, 3 tubos IMC 2" (1 VACÍO reserva) [D-planos] | [D-planos] |
| Este cuarto alimenta a | NET 01 / NET 02 / OPR / COR vía troncales [D-planos] | [D-planos] |
| Etiqueta real en sitio | [V] _ (foto: ¿dice COL-MED FABR MMR3-Rx?) |  |

## 6. Encendido y apagado

- **Secuencia de apagado:** N/A — cuarto pasivo de fibra, no se apaga
- **Quién autoriza:** _
- **Qué se cae si lo haces:** [?] Cortar troncal tumba redundancia A/B hacia Network Rooms

## 7. Quién responde

- **Persona / cargo:** _
- **Contacto:** _

## 8. Riesgos observados

- [V] _
- [?] Polvo de obra en ODF / curvatura excesiva de fibra

## 9. Dudas abiertas

- [?] ¿Tubo VACÍO sigue vacío? (reserva futura)
- [?] ¿Cuántos hilos por troncal MMR3→NET? (¿24/48/144?)
- [?] ¿Tipo conector troncal? (¿MPO-12/24?)
- [?] ¿Etiqueta real: GR/NR/NW o GPU-R/NETR?

## 10. Evidencia

- Fotos: [V] _ (1. etiqueta rack/ODF · 2. troncales saliendo · 3. tubo vacío)
- Planos: PLANTA_SEGUNDO_NIVEL.pdf + XIO + detalle MMR3 (COL-MED FABR MMR3-R1/R2, fiber guide 0.10×0.10 — ojo: dice cm, debe ser m) [V-plano 09/12]
- Nota relacionada en el mapa maestro: [[Mapa-Maestro-DC-Fabricato]] §2 y §7

---

## 11. Visita 09/12 — estado real [V]

- [V] Solo 1 rack instalado de los 2 previstos en plano (R1/R2). Falta el segundo rack.
- [V 09/12] El montado es el R1. Sin etiquetas aún.
- [V] Salen 4 troncales del rack, sin equipos activos aún — solo ODF.
- [V] Faltan las conexiones entre R1-R2 (pendiente montar R2 e interconectar).
- [?] Confirmar en próxima visita: ¿hilos y conector de esas 4 troncales? ¿llega la etiqueta COL-MED FABR MMR3-R1?

---
## Relacionado
- [[00-Indice-Cuartos]]
- [[Protocolo-Documentacion-por-Cuarto]]
- [[Mapa-Maestro-DC-Fabricato]]
