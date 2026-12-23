---
created: 2026-12-22
updated: 2026-12-22
source: "Resumen-SIEMON.pdf (Guía de estudio — Instalador Registrado) revisado por HERMES"
tags: [datacenter, siemon, certificacion, examen, evaluacion]
---

# 🧪 Resumen SIEMON — Evaluación de práctica (35 preguntas) — revisión

> Revisión pregunta por pregunta de `Resumen-SIEMON.pdf`. Cada respuesta fue contrastada con la nota viva del curso [[Siemon-Instalador-Certificado-CI-CIDC-2026-12]] y con las normas citadas.
> **Veredicto:** 32 de 35 respuestas son correctas; **3 reactivos son defectuosos** (6, 11, 17) y en ellos se indica la respuesta recomendada para el examen.
> **Nota mínima 80 %** → con peso igual hay que acertar **28 de 35**.

## Correcciones y observaciones a la clave del PDF

- **Pregunta 6 — "Sin letra única" → recomendada: F (Todas las anteriores).** TIA reconoce como medios: par trenzado balanceado de 4 pares, fibra MM (OM3/OM4), fibra SM (OS2) y **coaxial de banda ancha** (TIA-568.4). Si el examen cae en la lectura del manual (que separa el coaxial en otra norma), quedaría E; pero el examen enumera el coaxial como inciso, así que **la intención es F**.
- **Pregunta 11 — "Sin letra válida" (correcto).** CMP/CMR/CM/CMX son **clasificaciones de flamabilidad/propagación de llama**, no "bajo humo/bajo halógeno". **LS0H/LSZH no está en las opciones**. Si toca marcarla: es un reactivo defectuoso; se reclama con el instructor.
- **Pregunta 17 — "Sin letra única" (correcto).** El tamaño de agrupación para PoE Tipo 4 depende de **tipo de cable (UTP vs blindado) y temperatura ambiente**. Falta el dato en el enunciado.
- **Erratas de texto (no cambian la respuesta):** P31 dice "MPO/**MPT**" (debe ser **MTP**); P28 dice "WAN, **CAN** y MAN" (era **LAN**); P34 "cables de prueba" sobra.

## Evaluación — las 35 preguntas

1. **Vida esperada del cableado estructurado** → **C) 10–15 años.** ✅ (manual Siemon).
2. **Por qué se diseñan según normas** → **D) Todas** (producto, rendimiento, métodos de instalación). ✅
3. **Organización que establece los estándares en EE. UU.** → **B) TIA.** ✅ (ANSI acredita, IEEE es redes/electrónica).
4. **Topología física** → **C) Estrella.** ✅ (jerárquica desde distribuidores).
5. **NO es un espacio de telecomunicaciones** → **D) AC** (aire acondicionado). ✅ (ER, EF, TR sí).
6. **Cables horizontales reconocidos** → **F) Todas** *(recomendada; el PDF la deja sin letra)* ⚠️. Incluye coaxial TIA-568.4.
7. **NO es tipo de cobre** → **D) EMP.** ✅ (UTP, F/UTP, S/FTP sí).
8. **Distancia mínima del punto de consolidación (desde FD/HC)** → **C) 15 m (50 ft).** ✅ (CP→salida mínimo 5 m).
9. **Máximo de conexiones en el canal (TIA)** → **C) 4.** ✅
10. **Frecuencia máxima Cat 6A** → **D) 500 MHz.** ✅
11. **Chaqueta de poco humo y bajo halógeno** → **Sin letra válida** ⚠️ (falta LS0H/LSZH).
12. **Nivel del comprobador de campo para Cat 6A** → **C) IIIe.** ✅
13. **Canal incluye los cables de conexión en cada extremo** → **A) Verdadero.** ✅
14. **Separación máxima entre soportes discontinuos** → **D) 1.5 m (5 ft).** ✅
15. **Ocupación máxima de bandeja horizontal** → **B) 50 %.** ✅
16. **Espacio libre mínimo encima de canalización abierta** → **C) 300 mm (12 in).** ✅
17. **Agrupación recomendada PoE Tipo 4 en Cat 6A** → **Sin letra única** ⚠️ (depende de UTP/blindado y temperatura).
18. **MPTL** → **B) Modular Plug Terminated Link.** ✅ (enlace permanente con plug de campo, 90 m).
19. **Z-PLUG de Siemon** → **D) Todas** (22–26 AWG; sólido/trenzado; UTP/blindado). ✅
20. **Cables abandonados se retiran salvo etiqueta de uso futuro** → **A) Verdadero.** ✅
21. **Distancia del etiquetado al punto de terminación** → **B) 12 in (300 mm).** ✅ (el "12 ft" del manual es error de unidad).
22. **Principal causa de alta pérdida en fibra** → **B) Contaminación.** ✅
23. **OLTS** → **D) Optical Loss Test Set.** ✅ (no confundir con OTDR).
24. **Método de referencia en prueba de pérdida de fibra** → **A) Un cordón.** ✅
25. **Enlaces de backbone (subsistemas 2 y 3)** → **B) Al menos una dirección, en ambas longitudes de onda.** ✅ (coincide con 8.33 del curso).
26. **Etiquetas impresas o por dispositivo mecánico** → **A) Verdadero.** ✅
27. **Cable vertical soportado** → **B) Dos veces por piso.** ✅
28. **MM alcanza más que SM y se usa en WAN/MAN** → **B) Falso.** ✅ (SM es la de largo alcance).
29. **Color de cubierta de MM optimizada para láser** → **D) Aqua.** ✅ (OM3/OM4; Erica Violet también OM4).
30. **Terminación que exige menos habilidad** → **A) Empalme mecánico LightBow.** ✅
31. **Conector que termina varias fibras** → **D) MPO/MTP.** ✅ (erratas "MPT").
32. **Esquemas de cableado de salida reconocidos** → **D) Sólo T568A y T568B.** ✅
33. **Configuración más adecuada para MAC** → **C) 3 conectores con conexión cruzada.** ✅
34. **Prueba de MPTL: adaptador de enlace permanente + adaptador...** → **C) De patch cord.** ✅
35. **MM y SM: distinto núcleo, mismo revestimiento** → **A) Verdadero.** ✅ (50/125 vs 9/125 → ambos 125 µm).

## Puntos que también están en la nota del curso

- Longitudes: **canal 100 m · enlace permanente 90 m · jumpers ≤ 5 m combinados** (diapositivas 21, 28, 29).
- **4 conexiones máximo** por canal; **Cat 6A 500 MHz**.
- **Bandeja 50 %**, **300 mm sobre ruta abierta**, **150 mm apilamiento**, soportes **1.5 m**.
- **Prueba**: canal vs enlace permanente (8.12); fibra con **OLTS** tras limpiar; backbone **ambas ventanas** (8.32–8.34).
- **MPTL** (sección del Día 2) y **Z-PLUG 45°/90°** (diapositiva de muestras del Día 2).

## Relacionadas
- [[Siemon-Evaluacion-35-preguntas-explicadas]] — cada pregunta desarrollada con su porqué y distractores
- [[Siemon-Instalador-Certificado-CI-CIDC-2026-12]]
