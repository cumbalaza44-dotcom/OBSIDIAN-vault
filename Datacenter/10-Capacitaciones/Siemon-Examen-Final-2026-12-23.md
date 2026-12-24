---
created: 2026-12-23
updated: 2026-12-23
source: "Mr. Jair — capturas del examen (FlexiQuiz)"
tags: [datacenter, siemon, certificacion, examen, evaluacion]
---

# 🧪 Examen Final — Curso Siemon CI | CIDC (Instalador Certificado)

> Documentación del examen en línea. Plataforma: **FlexiQuiz** (`flexiquiz.com/SC/StartSC`).
> **50 preguntas** · Nota mínima **80 %** → 40/50.
> Curso: [[Siemon-Instalador-Certificado-CI-CIDC-2026-12]] · Repaso: [[Siemon-Resumen-Evaluacion-35-preguntas]]

## Estado

- **Fecha:** Miércoles 23/12/2026 (Día 3 del curso, Itagüí)
- **Resultado:** ✅ **APROBADO — 96/100 (96 %)** · Grade: Pass · Duración: 01h:23m:14s
- **Aspirante:** Jair Armando Cumbalaza Bolivar · Somos Internet · jair.cumbalaza@somosinternet.co
- **Certificado:** pendiente de envío por Siemon

### Resultado final

![[fotos/examen-17-resultado-final.png]]

| Campo | Valor |
|---|---|
| Result | **Pass** |
| Score | **96/100 (96 %)** |
| Grade | Pass |
| Duration | 01h:23m:14s |

**Nota mínima 80 % (40/50) → 48/50.**

## Capturas

### Preguntas 4–6

![[fotos/examen-01-preguntas-4-6.png]]

| # | Pregunta | Respuesta marcada | Correcta | ✅/❌ |
|---:|---|---|---|---|
| 4 | La luz se "guía" por el centro de la fibra llamado: | Núcleo | **Núcleo** | ✅ |
| 5 | Tamaño del núcleo de la fibra OM4 | 50 µm | **50 µm** | ✅ |
| 6 | Ancho de banda del sistema Clase I/II — Categoría 8.1/8.2 | 2 GHz | **2 GHz** | ✅ |

**Por qué:**
- **4 — Núcleo.** La fibra tiene núcleo (core), revestimiento (cladding) y cubierta; la luz viaja confinada en el **núcleo** por reflexión total interna.
- **5 — 50 µm.** OM4 es multimodo **50/125 µm** (núcleo 50 µm, revestimiento 125 µm). OM1 es 62,5/125.
- **6 — 2 GHz.** Cat 8.1 (Clase I) y Cat 8.2 (Clase II) trabajan hasta **2000 MHz = 2 GHz**, con canal máximo de **30 m**.

---

### Preguntas 13–15

![[fotos/examen-02-preguntas-13-15.png]]

| # | Pregunta | Respuesta correcta |
|---:|---|---|
| 13 | Longitud máx. del enlace permanente horizontal y del canal horizontal | **90 m (295 ft) y 100 m (328 ft)** |
| 14 | Los cuartos de telecomunicaciones deben… | **Todas las anteriores** |
| 15 | Distancia mínima CP→Salida (TO) y CP→FD/HC | **5 m y 15 m** |

**Por qué:**
- **13 — 90 m / 100 m.** Enlace permanente horizontal ≤ **90 m**; canal horizontal (incluye patch cords + cordón de equipo) ≤ **100 m**. La opción 1 invierte los valores.
- **14 — Todas.** El cuarto de telecomunicaciones debe estar dedicado a telecomunicaciones, con acceso restringido solo a personal autorizado, y no usarse para mantenimiento del edificio.
- **15 — 5 m y 15 m.** CP→TO mínimo **5 m**; CP→FD/HC mínimo **15 m** (50 ft).

---

### Preguntas 7–9

![[fotos/examen-03-preguntas-7-9.png]]

| # | Pregunta | Respuesta correcta |
|---:|---|---|
| 7 | Requisitos de gabinetes/armarios como espacios alternativos (TR/ER) | **Cumpla separación según reglamento, puerta con cerradura y montado en ubicación fija** |
| 8 | Cableado centralizado de fibra óptica permite interconexión, empalme o pull-through en el cuarto de telecomunicaciones | **Cierto** |
| 9 | Cada Área de Trabajo (WA) debe ser atendida por un FD/HC ubicado en: | **El mismo piso o en el piso adyacente** |

**Por qué:**
- **7 —** un gabinete/armario usado como espacio alternativo debe cumplir las **distancias de separación** del reglamento aplicable, tener **puerta con cerradura** y estar **montado en ubicación fija** (no reubicable, no abierto a cualquiera).
- **8 — Cierto.** El diseño centralizado admite **interconexión, empalme o pull-through** en la TR entre el backbone intrabuilding y el horizontal (flexibilidad y migración a sistema distribuido).
- **9 — Mismo piso o adyacente.** La topología en estrella exige que cada TO/WA llegue a su **FD/HC en el mismo piso o en el piso adyacente**.

---

### Preguntas 10–12

![[fotos/examen-04-preguntas-10-12.png]]

| # | Pregunta | Respuesta correcta |
|---:|---|---|
| 10 | Topología estrella se define como: | **Cada salida de telecomunicaciones se enlaza con un distribuidor de piso (FD)** |
| 11 | Conectores de fibra dúplex con polaridad para cordones de equipo (Siemon) | **SC y LC** |
| 12 | Máximo de subsistemas cross-connect/distribuidores en el backbone | **2** |

**Por qué:**
- **10 —** la topología en estrella (3.2) conecta cada **TO** directo a su **FD/HC**; no es punteo entre salidas (eso sería bus/malla) ni al distribuidor de edificio (BD/MC es backbone).
- **11 — SC y LC.** La regla 3.32 exige cordones de equipo de fibra con **conectores dúplex con posicionador de polaridad**, en estilo **LC** y **SC**. MTP/M12 no son los de área de trabajo.
- **12 — 2.** La jerarquía del backbone tiene como máximo **2 niveles** de cross-connect: **MC/BD** (main) y **HC/FD** (horizontal). Más niveles rompen la topología jerárquica en estrella.

---

### Pregunta 16

![[fotos/examen-06-pregunta-16.png]]

| # | Pregunta | Respuesta correcta |
|---:|---|---|
| 16 | Longitud máx. de los cordones/cables del área de trabajo (usuario individual) | **5 m** |

**Por qué:** el cordón de equipo/área de trabajo (work area cord) no debe exceder **5 m**; es el mismo tope que el combinado de patch cords + cordón de equipo en el FD/HC (3.12). Opciones 1/3/7 m no corresponden.

---

### Preguntas 17–19

![[fotos/examen-05-preguntas-17-19.png]]

| # | Pregunta | Respuesta correcta |
|---:|---|---|
| 17 | Medio de backbone NO permitido en Siemon para voz y datos | **Coaxial de 150 Ω** |
| 18 | Empalmes de fibra en horizontal permitidos (2–4) para acomodar: | **Todas las anteriores** |
| 19 | MUTOA ventajoso en oficinas abiertas con movimiento/reconfiguración frecuente | **Cierto** |

**Por qué:**
- **17 — Coaxial de 150 Ω.** Los medios de backbone Siemon son par trenzado 100 Ω 4 pares, multipar UTP 100 Ω (**solo voz**), fibra MM OM3/OM4/OM5 y SM OS1/OS2. El coaxial de 150 Ω (Twinax) no está en la lista para voz y datos.
- **18 — Todas.** 3.9 permite hasta 4 empalmes de fibra en horizontal cuando hay CP, para cambios de cableado, terminaciones con pigtails y conectores de factor de forma reducida (VSFF).
- **19 — Cierto.** El MUTOA agrupa las salidas en oficinas abiertas con puestos que se mueven/reconfiguran con frecuencia; se etiqueta con la distancia máxima del cordón (20 m).

---

### Preguntas 20–22 (BAS / TIA-862-B)

![[fotos/examen-07-preguntas-20-22.png]]

| # | Pregunta | Respuesta correcta |
|---:|---|---|
| 20 | Área de cobertura por dispositivo en estacionamiento cubierto (sensores incendio, seguridad, CO, HVAC) | **50 m²** |
| 21 | Sistemas BAS específicos con baluns, adaptadores o alimentación de energía son externos al SO/EO | **Cierto** |
| 22 | Máximo de SCP/HCP en el enlace de cableado horizontal | **1** |

**Por qué:**
- **20 — 50 m².** ANSI/TIA-862-B da un área de cobertura estimada de **50 m² por dispositivo** para aplicaciones de estacionamiento cubierto (indoor parking). En oficinas/aulas/hospitales es 25 m².
- **21 — Cierto.** Los sistemas de aplicación específica del BAS que usan **baluns, adaptadores o fuentes de alimentación** deben quedar **externos al SO/EO** (no dentro del outlet).
- **22 — 1.** Un solo **SCP/HCP** por enlace horizontal — un segundo punto de concentración rompería la topología en estrella y el modelo de canal.

---

### Pregunta 23

![[fotos/examen-08-pregunta-23.png]]

| # | Pregunta | Respuesta correcta |
|---:|---|---|
| 23 | Cordones de par trenzado para conectar dispositivos con el SCP/HCP no deben exceder… | **5 m** |

**Por qué:** el cordón de conexión del dispositivo al SCP/HCP se limita a **5 m** (salvo que se apliquen los factores de decremento del MUTOA). Es el mismo tope de 5 m del cordón de área de trabajo / patch cord.

---

### Preguntas 24–26

![[fotos/examen-09-preguntas-24-26.png]]

| # | Pregunta | Respuesta correcta |
|---:|---|---|
| 24 | El hardware de conexión se puede colocar **sin fijarse** en paredes, pisos, muebles, racks… | **Falso** |
| 25 | Soportes de cable no continuos (colgadores, ganchos) a intervalos ≤ 1.5 m (5 ft) | **Cierto** |
| 26 | Bordes metálicos expuestos de canalizaciones se protegen con… | **Bushings/cojinetes** |

**Por qué:**
- **24 — Falso.** El hardware de conexión **debe fijarse** a superficies estables y accesibles (paredes, pisos, muebles modulares, racks, gabinetes, marcos). No puede quedar suelto.
- **25 — Cierto.** Soportes discontinuos (J-hooks, ganchos, anillos) a **≤ 1.5 m** de separación; en vertical mínimo 2 soportes por piso.
- **26 — Bushings/cojinetes.** Los bordes metálicos expuestos llevan **bushing/cojinete** (o protección equivalente) para que la cubierta del cable no se dañe al instalarlo.

---

### Preguntas 27–29

![[fotos/examen-10-preguntas-27-29.png]]

| # | Pregunta | Respuesta correcta |
|---:|---|---|
| 27 | Caras finales muy contaminadas → métodos "secos" (ruptura de enlace estática) | **Falso** |
| 28 | Radio de curvatura mínimo sin carga, par trenzado 4 pares | **4** (veces el diámetro) |
| 29 | Capacidad máxima de canaleta perimetral y de mobiliario (fill) | **60 %** |

**Por qué:**
- **27 — Falso.** Para contaminación **pesada/persistente** se usan métodos **"húmedos"** (solventes); sus propiedades de ruptura de enlace estática no dejan residuos. El método seco es para limpieza rutinaria (y luego se termina en seco: húmedo→seco).
- **28 — 4.** Cobre: radio de curvatura mínimo **4 × el diámetro** del cable (sin carga). Fibra: 25 mm horizontal / 10×Ø troncal.
- **29 — 60 %.** TIA-569: planificación al **40 %**, con máximo permitido de **60 %** para canaleta perimetral y de mobiliario (adiciones no planificadas).

---

### Preguntas 30–32

![[fotos/examen-11-preguntas-30-32.png]]

| # | Pregunta | Respuesta correcta |
|---:|---|---|
| 30 | Fibra de tubo apretado interior/exterior en conductos exteriores con humedad/agua de forma… | **Temporal** |
| 31 | No deben colocarse cables directamente sobre suelo de concreto mojado/húmedo | **Cierto** |
| 32 | Capacidad máxima de la canalización (charola/escalerilla) a máx. 150 mm de profundidad | **50 %** |

**Por qué:**
- **30 — Temporal.** 5-20: el cable tight-buffer interior/exterior puede ir en conductos exteriores con humedad o agua **temporal**, siempre que cumpla la clasificación interior.
- **31 — Cierto.** Nunca cable directo sobre losa que esté o pueda estar mojada/húmeda; va en bandeja/soporte elevado.
- **32 — 50 %.** Bandeja/charola: fill máximo **50 %** y apilamiento ≤ 150 mm (6 in).

---

### Preguntas 33–35 (puesta a tierra / TIA-607)

![[fotos/examen-12-preguntas-33-35.png]]

| # | Pregunta | Respuesta correcta |
|---:|---|---|
| 33 | Equipos con partes metálicas y paneles de parcheo para cableado blindado → conductor de unión mínimo | **12 AWG** |
| 34 | Gabinetes y racks metálicos a la malla/SBB/PBB → conductor mínimo | **6 AWG** |
| 35 | Cada cuarto de telecomunicaciones contendrá un ___ | **SBB** |

**Por qué:**
- **33 — 12 AWG.** El **TEBC** (equipment bonding conductor) de cada equipo/panel de parcheo blindado al sistema de bonding es de **12 AWG** mínimo.
- **34 — 6 AWG.** El **rack bonding conductor (RBC)** que une el gabinete/rack al SBB/PBB es de **6 AWG** mínimo (cobre verde, sin daisy-chain).
- **35 — SBB.** 6.6: cada cuarto de telecomunicaciones debe contener su **Secondary Bonding Busbar (SBB)**.

---

### Preguntas 36–38

![[fotos/examen-13-preguntas-36-38.png]]

| # | Pregunta | Respuesta correcta |
|---:|---|---|
| 36 | Método de polaridad MTP/MPO ideal para aplicaciones ópticas paralelas | **Método B** |
| 37 | Clase/Categoría mínima de cableado balanceado en un centro de datos nuevo | **Clase EA / Categoría 6A** |
| 38 | Longitud máxima de canal Cat 8 para 25GBASE-T o 40GBASE-T | **30 m** |

**Por qué:**
- **36 — Método B (paralelo).** Todos los componentes del canal con la **misma polaridad** (Type-B-1-1 en cable y cordones, key up en todos los acoples); la inversión ocurre una sola vez, en el cable Type B. Es el método para óptica paralela (MPO/MTP).
- **37 — Clase EA / Cat 6A.** TIA-942 exige **Cat 6A (Clase EA)** como mínimo en un centro de datos nuevo.
- **38 — 30 m.** Cat 8.1/8.2 (Clase I/II) tiene **canal máximo de 30 m** (soporta 25G/40GBASE-T).

---

### Preguntas 41–43

![[fotos/examen-14-preguntas-41-43.png]]

| # | Pregunta | Respuesta correcta |
|---:|---|---|
| 41 | ¿Qué significan las siglas MPTL? | **Modular Plug Terminated Link** |
| 42 | 100 % de enlaces horizontales y backbone de fibra se prueban en… | **Todas las anteriores** (longitud, atenuación, polaridad) |
| 43 | ¿En qué formato se envían los resultados de pruebas a Siemon? | **Software provisto por el fabricante del equipo de pruebas** |

**Por qué:**
- **41 — Modular Plug Terminated Link.** Enlace permanente que termina con un plug de campo (Z-PLUG) directo al dispositivo; 90 m enlace permanente, 100 m canal, cordón ≤ 5 m.
- **42 — Todas.** La fibra se prueba al 100 % en **longitud, atenuación y polaridad** (incluye trunk y ensambles MTP de Siemon).
- **43 — Software del fabricante del equipo de pruebas.** Los resultados deben ir en el **formato nativo del tester** (no PDF/Excel); el software de Siemon no es el formato exigido.

---

### Preguntas 44–47 (pruebas y garantía)

![[fotos/examen-15-preguntas-44-47.png]]

| # | Pregunta | Respuesta correcta |
|---:|---|---|
| 44 | Todos los probadores de campo deben tener la última versión del software | **Cierto** |
| 45 | Configurar el NVP del cable da… | **Resultados más precisos de Longitud** |
| 46 | Excepciones a la normativa se envían a Siemon antes de instalar, vía Solicitud de excepción (siemon.com/ally) | **Cierto** |
| 47 | Resultado que se envía al registro de garantía sin aprobación previa de excepción | **PASA** |

**Por qué:**
- **44 — Cierto.** Última versión del software del tester = parámetros y valores de prueba más precisos y actuales.
- **45 — Longitud.** El **NVP** (nominal velocity of propagation) es la velocidad de propagación; con él el tester calcula la **longitud** del enlace. Mal NVP = longitud mal medida.
- **46 — Cierto.** Las excepciones se solicitan **antes** del inicio de la instalación mediante la Solicitud de excepción del Centro de soporte para aliados (siemon.com/ally).
- **47 — PASA.** Un **PASA** limpio se acepta directo; el **PASA\*** (marginal) o una **FALLA** requieren aprobación previa de excepción.

---

### Preguntas 47–50

![[fotos/examen-16-preguntas-47-50.png]]

| # | Pregunta | Respuesta correcta |
|---:|---|---|
| 47 | Resultado que se envía al registro de garantía sin aprobación previa | **PASA** |
| 48 | El Instalador Certificado debe **modificar** los ajustes de autoprueba del tester | **Falso** |
| 49 | Método de ___ cordón(es) de referencia para ajustar fuente de luz y medidor de potencia | **1** |
| 50 | Todos los canales y enlaces permanentes blindados se prueban para verificar continuidad del blindaje y el tester debe indicar PASA | **Cierto** |

**Por qué:**
- **47 — PASA.** El PASA limpio va directo; PASA\* (marginal) y FALLA requieren excepción previa.
- **48 — Falso.** Los ajustes de autoprueba **no se modifican**; son los provistos por el fabricante.
- **49 — 1.** Método de referencia de **un cordón** para ajustar la fuente de luz y el medidor de potencia (OLTS).
- **50 — Cierto.** El blindaje exige prueba de **continuidad del blindaje** y resultado PASA.

---

## Relacionadas
- [[Siemon-Instalador-Certificado-CI-CIDC-2026-12]]
- [[Siemon-Resumen-Evaluacion-35-preguntas]]
- [[Siemon-Evaluacion-35-preguntas-explicadas]]
