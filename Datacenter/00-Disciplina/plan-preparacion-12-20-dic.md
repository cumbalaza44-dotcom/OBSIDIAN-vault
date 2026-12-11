# Plan Preparación 12–20 Dic — Exterior → Interior (ponderado a Hardware)

> Objetivo: llegar al 21/12 dominando el DC de afuera hacia adentro, con el peso en TU función (hardware: despliegue, FRUs, diagnóstico, commissioning, inventarios).
> Base: 15 tarjetas Fabricato + plataforma mapeada (racks y conexiones ya inventariados — no reinventar la rueda) + autoevaluación 7/10 del 09/12.
> Método: cada día = 1 capa + 1 entregable al vault. Reconocimiento documental ↔ validación en sitio.

## Punto de partida (autoevaluación 09/12: 7/10)
- Fortaleza: abres bien (ticket, verificación, avisos a equipos).
- Gap: el CIERRE técnico — validación post, burn-in, DCIM+seriales, foto LED final.
- Dirección de las vacaciones: cada día de estudio cierra con protocolo de cierre. El gap se ataca todos los días, no en un día.

## Reconocimiento documental ↔ sitio
- La plataforma ya tiene cada rack y cada conexión mapeados: úsala como fuente de verdad, no la repliques.
- Método: plano/documento primero → validar en sitio después (o viceversa si ya estuviste ahí).
- Durante vacaciones (sin acceso al despliegue): reconocimiento sobre documentos + plataforma. Al volver el 21: validación física de lo estudiado.
- **Exterior → Interior:** se avanza por capas, de lo general a lo específico.
- **Peso mayor (60%)** en capas 4–5: red física + cómputo (tu responsabilidad directa).
- **Peso menor (40%)** en capas 1–3: contexto necesario para operar sin romper nada ajeno.

---

## Día 1 (12/12) — CAPA 1: Sitio y obra civil
- Qué es: SU1/SU2, fábricas vs white space, accesos, rutas de evacuación, zonas de staging.
- Por qué te importa: saber dónde estás parado antes de tocar nada; no bloquear rutas, no meter equipos donde hay obra húmeda.
- Entregable: mapa mental SU1/SU2 + regla "qué NO hacer en obra gris" (tarjeta 7 como ejemplo).
- Peso: 10%

## Día 2 (13/12) — CAPA 2: Envolvente y cuartos
- Qué es: MMR, Network Rooms, galerías eléctricas (BTR/UPR), cuartos UPS/baterías, salas de clima.
- Por qué te importa: cada cuarto tiene dueño y reglas (no tocar hidráulica, no rearmar breakers sin saber por qué cayó).
- Entregable: tabla cuarto → dueño → tu límite (tarjetas 9, 10, 15 como base).
- Peso: 15%

## Día 3 (14/12) — CAPA 3: Infraestructura compartida
- Qué es: potencia (busway, RPP, PDU A/B), clima (In-Row, agua helada 7/12°C, CDU/manifolds), PCI/detección, puesta a tierra.
- Por qué te importa: contexto para NO romper nada + reporte temprano (fuga, alarma, breaker disparado). NO operas esto, pero lo entiendes.
- Entregable: ficha In-Row completa + flujo potencia A/B + qué reportar a quién (tarjetas 4, 6, 8, 9).
- Peso: 15%

## Día 4 (15/12) — CAPA 4A: Red física — fibra ⭐
- Qué es: OS2 vs OM, MPO-8/APC, LC, ODFs, troncales, fusión (<0.05 dB), OTDR, TIA-606.
- TU función: vestir ODFs, verificar troncales TR193/TR194 letra por letra, etiquetado, reservas, tapones hasta insertar.
- Entregable: chuleta de fibra (tipos, conectores, regla de etiqueta) + verificación T11 en campo (tarjetas 1, 2, 10, 11).
- Peso: 20%

## Día 5 (16/12) — CAPA 4B: Red física — cobre y tableros
- Qué es: cobre Cat6A/azul, patch panels, OOB (SN2201), RPP como reparto, whips a PDU.
- TU función: peinado, certificación pendiente, OOB accesible, PDU A/B verificadas.
- Entregable: checklist cobre + PDU (qué verificar antes de energizar un rack).
- Peso: 10%

## Día 6 (17/12) — CAPA 5A: Cómputo — red (switches) ⭐
- Qué es: Q3400 leaf/spine, SN5610 (core), SN4700 border, UFM, topología fila F (spine U45-46 → ODF U44-48).
- TU función: montaje en U correcto, cableado según plano, LEDs de estado, reemplazo FRU (fuente, fan), inventario por serial.
- Entregable: ficha por modelo (Us, LEDs, FRUs, qué NO tocar = configuración).
- Peso: 15%

## Día 7 (18/12) — CAPA 5B: Cómputo — servidores y GPU ⭐
- Qué es: Supermicro ASG-1115S (storage en filas F) vs SYS-422GS + ARS-121L (GPU en white space), NVLink, power shelves, refrigeración líquida vs aire.
- TU función: FRUs (fuente, fan, disco, RAM, NIC, GPU), RMA, diferencia aire vs líquida (NO abrir loops).
- Entregable: tabla FRU por modelo + procedimiento RMA + regla líquida (reportar, no tocar).
- Peso: 15%

## Día 8 (19/12) — Integración: conducto regular + punch-list
- Qué es: a quién reportar cada cosa (Clima, Eléctrica, Fibra, Ingeniería, Network Ops), formato de reporte, evidencia foto antes/después.
- TU función: operar por conducto, no por WhatsApp. Cada hallazgo = foto + ubicación formato obligatorio + dueño.
- Entregable: matriz conducto (hallazgo → dueño → formato) + plantilla de reporte.
- Peso: 5% (pero multiplica todo lo anterior)

## Día 9 (20/12) — Repaso y simulacro
- Repasar las 8 fichas/entregables. Simulacro: "si X falla a las 3pm, ¿mi primer movimiento?" por cada capa.
- Verificar pendientes generales de tarjetas-fabricato.md (los [?]).
- Entregable: checklist día 21 (qué llevar, qué preguntar, qué verificar primero en sitio).
- Peso: 5%

---

## Regla de oro (toda la semana)
Cada día: **1 hora teoría → 2 horas práctica en vault/fotos → 1 entregable escrito.**
Sin entregable = día no contado. Lo que no está escrito no existe.

## Conducto por capa (quién es dueño)
| Capa | Dueño | Tu límite |
|---|---|---|
| Obra civil | Construcción/CONECTA | No intervenir, no bloquear |
| Cuartos | DC Operations | Acceso autorizado, registro |
| Potencia | Eléctrica/Facilities | Nunca rearmar sin causa, reportar |
| Clima | Clima/Facilities | Reporte temprano, NO tocar válvulas/setpoints |
| Fibra | Physical Connectivity | Vestir, etiquetar, verificar — NO fusionar sin autorización |
| Red lógica | Network Ops | Hardware sí, configuración NO |
| Cómputo | Tú + vendor | FRUs, RMA, inventario |
