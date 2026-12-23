---
created: 2026-12-22
updated: 2026-12-22
source: "Resumen-SIEMON.pdf — evaluación de práctica (35 preguntas) · explicación desarrollada"
tags: [datacenter, siemon, certificacion, examen, evaluacion, estudio]
---

# 📘 Evaluación de práctica SIEMON — 35 preguntas explicadas

> Nota de estudio: **cada pregunta con su respuesta y el porqué** (y por qué las otras opciones no). Basada en `Resumen-SIEMON.pdf` (Instalador Registrado), contrastada con las normas y con [[Siemon-Instalador-Certificado-CI-CIDC-2026-12]].
> **Nota mínima 80 % → 28 de 35.** Respuestas válidas: **32/35**; reactivos defectuosos: **6, 11 y 17** (se explican en su lugar).

---

## 1. Fundamentos y referencias

### 1. Vida esperada del cableado estructurado → **C) 10–15 años** ✅
El cableado estructurado es una **infraestructura genérica** para edificios comerciales que debe admitir **múltiples aplicaciones y proveedores**; el manual de Siemon le asigna un ciclo de vida de **10 a 15 años** (no 1–2, ni meses, ni 30+). Es la base de por qué se diseña con holgura por encima de la tecnología del momento (hoy Cat 6A, mañana 10GBASE-T o PoE más potente).
*Fuente en la nota del curso: Fundamentos, día 1.*

### 2. ¿Para qué se diseñan según las normas de la industria? → **D) Todas las anteriores** ✅
Las normas buscan tres cosas a la vez: **estandarizar el diseño del producto** (categorías, dimensiones, férulas), **el rendimiento del sistema** (categorías, dB, MHz) y **los métodos y prácticas de instalación** (radios, separación, soportes, pruebas). "Todas" es la respuesta; ninguna opción aislada describe la norma completa.

### 3. ¿Qué organización establece los estándares en EE. UU.? → **B) TIA** ✅
La **TIA** (Telecommunications Industry Association) publica los estándares de cableado (ANSI/TIA-568, 569, 606…). Distractores: **ANSI** acredita organismos de normalización (no redacta los 568 en sí), **IEEE** publica redes/electrónica (802.3 Ethernet), **TSA/CIA** no son nada en este campo.

### 4. Topología física del cableado estructurado → **C) Estrella** ✅
La topología es **estrella jerárquica**: distribuidor principal → distribuidores de piso → salidas de área de trabajo. Cada salida tiene su propio cable (no se comparte), lo que da un fallo aislado por enlace. Bus, anillo y "cuadrado" no existen en cableado estructurado.

### 5. ¿Cuál NO es un espacio de telecomunicaciones? → **D) AC** ✅
- **TR** = Telecommunications Room (cuarto de telecomunicaciones) · **ER** = Equipment Room (cuarto de equipos) · **EF** = Entrance Facility (entrada de servicios) → los tres **sí** son espacios de telecomunicaciones según TIA-569.
- **AC** = espacio de aire acondicionado / pleno de HVAC → **no** es un espacio de telecomunicaciones (aunque el cableado lo atraviese y deba ser plenum).

### 6. Cables horizontales reconocidos → **F) Todas las anteriores** ⚠️ *reactivo defectuoso en el PDF*
Medios reconocidos: **a)** par trenzado balanceado de 4 pares, **b)** fibra multimodo OM3/OM4, **c)** fibra monomodo OS2 y **d)** **coaxial de banda ancha** (cubierto en TIA-568.4). Por eso la respuesta más defendible es **F**.
El PDF la marcó "sin letra única" porque el manual de estudio separa el coaxial en otra norma: si el examen pregunta estrictamente por la norma horizontal base, la intención sería **E (sólo a y b)**. En examen: **marcar F** y anotar la ambigüedad.

### 7. ¿Cuál NO es un tipo de cable de cobre? → **D) EMP** ✅
- **UTP**: sin apantallamiento.
- **F/UTP**: pantalla global de aluminio, pares sin apantallar.
- **S/FTP**: cada par apantallado + pantalla global.
- **EMP** no es una designación de construcción de cable de cobre (se afina a "EMP" como ruido). La respuesta es D.

### 8. Distancia mínima del punto de consolidación (CP) → **C) 15 m (50 ft)** ✅
Reglas del CP en oficina abierta: **FD/HC → CP mínimo 15 m** y **CP → salida mínimo 5 m**. El "punto de consolidación del TR" del enunciado se refiere a ese tramo mínimo de 15 m. Descartar 5 m (eso es el otro extremo), 10 y 20.

### 9. Máximo de conexiones en el canal (TIA) → **C) 4** ✅
Un canal puede tener hasta **4 conexiones**: patch cord (TO), patch panel o CP… y también `90 m + 2 patch cords` de 5 m. Más de 4 conexiones ya no cumple el modelo de canal de TIA y hay que justificarlo por atenuación.

### 10. Frecuencia máxima de Cat 6A → **D) 500 MHz** ✅

mD.KJADSNF-ER
- Cat 5e: 100 MHz · Cat 6: 250 MHz · **Cat 6A: 500 MHz** (hasta 10GBASE-T a 100 m).
- "1000 MHz" no corresponde a ninguna categoría de cobre de este estándar.

---

## 2. Cobre, instalación y espacios

### 11. Chaqueta de poco humo y bajo halógeno → **Sin letra válida** ⚠️ *reactivo defectuoso*
Las opciones son **clasificaciones de propagación de llama de la NPFA/CSA**: CMP (plenum), CMR (riser), CM (general), CMX (exterior limitado). **Ninguna** significa "Low Smoke Zero Halogen".
La respuesta técnica sería **LS0H/LSZH** (poco humo, sin halógenos), que **no está en las opciones**. En examen: reclamar. (CMP = plenum: baja emisión de humo tóxica en incendio, pero no es "libre de halógenos".)

### 12. Nivel del comprobador de campo para Cat 6A → **C) IIIe** ✅
El estándar de certificación (TIA-1152) exige para Cat 6A un comprobador **Level IIIe** o superior (permanente + canal + MPTL). **Level I/IIe** es insuficiente; **Level IV** no existe en esa escala.

### 13. ¿La prueba de canal incluye los patch cords en cada extremo? → **A) Verdadero** ✅
- **Enlace permanente**: excluye los patch cords (cable fijo + conectores de panel/salida).
- **Canal**: incluye **patch cords de ambos extremos** → se prueba con la configuración "Channel" del certificador (lamina 8.12 del día 2: *Channel Link* = patch lead → outlet → horizontal → outlet → patch lead).

### 14. Separación máxima entre soportes discontinuos → **D) 1.5 m (5 ft)** ✅
Soportes discontinuos (ganchos, J-hooks, anillos) no deben separarse más de **1.5 m**; en vertical **mínimo 2 soportes por piso** (ver P27). Es la regla de TIA-569 que evita flecha y tensión en el cable.

### 15. Llenado máximo de bandeja horizontal → **B) 50 %** ✅
El área ocupada por cables **no debe superar el 50 %** del área interior de la bandeja: deja lugar para añadir/mover cables sin arrastrar los existentes y favorece la disipación térmica (PoE). Ejemplo del curso: bandeja 300×150 mm → 22.500 mm² → ~510 cables Cat 6A de Ø7.5 mm.

### 16. Espacio libre mínimo encima de canalización abierta → **C) 300 mm (12 in)** ✅
Sobre una ruta abierta (bandeja sin tapa) debe quedar **300 mm** libres al techo o estructura para acceso y ventilación. Distractores: 75 mm es altura de cables por encima del cielo falso; 150 mm es el apilamiento horizontal.

### 17. Agrupación recomendada PoE Tipo 4 en Cat 6A → **Sin letra única** ⚠️ *reactivo defectuoso*
La temperatura del haz de cables depende de **cuántos cables juntos (agrupación)** y de si son **UTP o blindados** (los blindados disipan mejor). La tabla de TSB-184A/IEEE 802.3bt da distintos máximos según el tipo y la temperatura ambiente; el enunciado omite esos datos. En examen: reclamar.

### 18. MPTL → **B) Modular Plug Terminated Link** ✅
**MPTL** = enlace permanente que en vez de jack+patch cord termina con un **plug de campo** (Z-PLUG) directo en el dispositivo (cámara, AP, sensor). Reglas: **90 m de enlace permanente**, **canal 100 m**, cordón ≤ 5 m; se prueba con adaptador de plug. En el curso (día 2) quedó con la "diferencia vital": **cable sólido** para dispositivos que casi no se desconectan.

### 19. Z-PLUG de Siemon → **D) Todas las anteriores** ✅
El Z-PLUG (conector modular de campo) acepta **conductores 22–26 AWG**, **cables sólidos o trenzados** y **UTP o blindado** según la referencia. De ahí que D contenga las tres. En campo ver la ficha: la versión con PCB interno es para automatización y PoE.

### 20. Los cables abandonados deben retirarse salvo etiquetados → **A) Verdadero** ✅
Norma de administración: el cable abandonado se **retira**; solo queda si está **etiquetado para uso futuro**. Razón: el cable muerto ocupa bandeja (fill ratio), acumula calor y confunde el etiquetado/TIA-606.

### 21. ¿A qué distancia del punto de terminación se etiquetan? → **B) 12 in (300 mm)** ✅
La etiqueta va **cerca de la terminación**, a ambos extremos: **300 mm = 12 pulgadas** desde el conector/panel. El "12 ft" del manual es un error de traducción/unidad (12 ft = 3.6 m, no tiene sentido); el estándar es 300 mm.

### 22. Principal causa de alta pérdida en fibra → **B) Contaminación** ✅
Partículas en la **cara del conector** (polvo, grasa) son la primera causa de pérdida y de daño de férula; por eso se **inspecciona y limpia antes** de conectar y de medir (5-44/5-45, 5-46, 8.24/8.25: húmedo → seco). Tensión del cable, tipo de fibra o polaridad no son pérdida de inserción en el sentido de la pregunta.

### 23. OLTS → **D) Optical Loss Test Set** ✅
Equipo de prueba de **pérdida óptica** (fuente + medidor): mide IL y longitud/retardo, con cordones de referencia. **No confundir con OTDR**, que hace reflectometría (eventos, distancia,RONA).

### 24. Método de referencia para pruebas de pérdida en fibra → **A) Un cordón** ✅
Para medir la pérdida del enlace se usa el **método de referencia de un cordón** (1-jumper): el cordón de referencia queda incluido en la trayectoria y el resultado es la pérdida del enlace bajo prueba. (3-cordones es una alternativa más, canal/enlace permanente son modos de prueba de cobre.)

### 25. Enlaces de backbone (subsistemas 2 y 3) → **B) Al menos una dirección, en ambas longitudes de onda** ✅
El backbone **se prueba en ambas ventanas** (MM: 850 y 1300 nm; SM: 1310 y 1550 nm), en al menos una dirección. El horizontal/canal corto se prueba en una sola ventana (8.32 vs 8.33 del curso). Por eso B; las otras opciones o solo una ventana (a/c) o exigen bidireccional sin necesidad (d).

### 26. Etiquetas impresas o por dispositivo mecánico → **A) Verdadero** ✅
La administración exige que toda etiqueta se **imprima o se genere mecánicamente** (no manuscrita): legibilidad, uniformidad y perdurabilidad. Se registra cable, puerto, espacio, ruta y cambios (MAC).

### 27. Cable tendido verticalmente → **B) Dos veces por piso** ✅
Un cable vertical en riser/shaf está soportado **al menos dos veces por piso** (arriba y abajo del tramo), para no dejar carga en el conector ni en la chaqueta. Combinada con P14 (separación ≤1.5 m).

### 28. ¿MM alcanza más distancia que SM y se usa en WAN/MAN? → **B) Falso** ✅
Al contrario: la **monomodo** (núcleo 9 µm, 1310/1550 nm) alcanza **kilómetros** (WAN/MAN/backbone campus); la **multimodo** (50/125 µm, 850 nm) está limitada a unos cientos de metros (400G a 50 m en el presupuesto de NVIDIA). La frase mezcla el rol de la SM con el nombre MM → falsa.

### 29. Color de cubierta de MM optimizada para láser → **D) Aqua** ✅
**Aqua** = OM3/OM4 (láser optimizada). **Erika Violet** también se usa en OM4; **naranja** = OM1/OM2 (heredada); **amarillo** = monomodo; **azul** = monomodo UPC. En el curso: "Multimodo → Aqua OM3/OM4 · Erica Violet OM4 · Verde Lima OM5".

### 30. Terminación que requiere menos habilidad → **A) Empalme mecánico LightBow** ✅
El **LightBow** de Siemon es un empalme **mecánico** (alineación asistida): no necesita máquina de fusión ni pulido → menor habilidad. **Fusión** exige equipo y destreza; **OptiFuse** y **epoxi/pulido LightSpeed** requieren más proceso. En la nota del curso: fusión 0.04–0.08 dB vs mecánico 0.1–0.2 dB.

### 31. Conector que termina varias fibras → **D) MPO/MTP** ✅
**MPO/MTP** termina 8/12/16/24 fibras en un solo conector (base-8, base-16, MMC16). ST, SC y LC son **2 fibras** (LC dúplex / simplex). Errata del PDF: dice "MPO/**MPT**".

### 32. Esquemas de cableado de salida reconocidos → **D) Sólo a y b (T568A y T568B)** ✅
TIA reconoce **T568A** y **T568B** como esquemas de conectorización de 8 posiciones; **T568C** no existe como tal. La diferencia es el intercambio de los pares verde/naranja; da igual cuál se use si toda la instalación es consistente.

### 33. Configuración más adecuada para MAC (movimientos, adiciones y cambios) → **C) 3 conectores con conexión cruzada** ✅
El **cross-connect** (patch panel + patch cord en ambos extremos) permite mover una salida con un cambio de cordón en el cuarto, sin tocar el cable fijo: por eso "3 conectores con conexión cruzada" (TO + cross-connect). El punto de consolidación (b) se usa en oficina abierta, no es lo más flexible para MAC; 2 conectores (a) es enlace directo sin flexibilidad.

### 34. Prueba de MPTL: adaptador de enlace permanente + adaptador… → **C) De patch cord** ✅
El MPTL tiene **plug** en un extremo y **jack** en el otro; para certificar se usa la configuración de enlace permanente del tester con un **adaptador de plug/patch cord** en el extremo macho (y el adaptador de enlace permanente en el jack). De ahí "adaptador de patch cord".

### 35. MM y SM: distinto núcleo pero mismo revestimiento → **A) Verdadero** ✅
Multimodo: **50/125 µm** (OM3/OM4) o 62.5/125 (OM1); monomodo: **9/125 µm**. El núcleo cambia, el **revestimiento es 125 µm** en ambos. Consecuencia práctica: los conectores LC/SC son los mismos; cambia el cable (color y pulido).

---

## Chuleta de respuestas

| # | Resp. | # | Resp. | # | Resp. |
|---|---|---|---|---|---|
| 1 | C | 13 | A | 25 | B |
| 2 | D | 14 | D | 26 | A |
| 3 | B | 15 | B | 27 | B |
| 4 | C | 16 | C | 28 | B |
| 5 | D | 17 | sin letra ⚠️ | 29 | D |
| 6 | F (recom.) ⚠️ | 18 | B | 30 | A |
| 7 | D | 19 | D | 31 | D |
| 8 | C | 20 | A | 32 | D |
| 9 | C | 21 | B | 33 | C |
| 10 | D | 22 | B | 34 | C |
| 11 | sin letra ⚠️ | 23 | D | 35 | A |
| 12 | C | 24 | A | | |

**Válidas para responder sin reclamar: 32.** Con nota mínima 80 % → **28 aciertos**.

## Relacionadas
- [[Siemon-Resumen-Evaluacion-35-preguntas]] — versión corta (revisión y veredictos)
- [[Siemon-Instalador-Certificado-CI-CIDC-2026-12]] — nota viva del curso
