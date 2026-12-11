# Tarjetas Fabricato — documento vivo de trabajo
> Fuente: fotos corte 10-12-2026 (68 archivos) + Fabricato_Rack_Layout_3SU.xlsx (corte 30/10/2026) + notas de sitio.
> Marcas: [V] visto en foto · [D] documento/plano · [?] por confirmar en sitio.
> Este .md es el borrador: aquí se itera rápido, la presentación sale de aquí al final.

## Formato de ubicación (obligatorio en cada tarjeta)
`SU / Fábrica o White space / Fila-Rack / U / Nivel / Cuarto` — lo que no se sepa va con [?].

## Tarjeta 1 — Pigtails OS2 + APC [SELLADA]
- Ubicación: [?] (material en mano, sin fondo que lo ubique — ¿white space o fila F?).
- Foto: IMG_6305.
![[fotos/IMG_6305.jpg]]
- [V] Kit nuevo de pigtails monomodo OS2 (amarillo = 9/125 µm), conectores verdes = APC 8°, tapones blancos puestos.
- Por qué importa: el APC devuelve menos reflexión que el UPC azul; en enlaces largos/WDM es la diferencia entre link estable y errores.
- Regla: tapones puestos hasta insertar — polvo/grasa en férula = atenuación y retrabajo [aprendido por Mr. Jair 10/12].
- Pendiente: formato exacto conector (¿LC o SC?), cantidad del kit, ODF/bandeja destino [?].

## Tarjeta 2 — Rack en montaje, reserva vs troncal [BORRADOR]
- Ubicación: SU1 / Fábrica 1 / F01/R03–R04? / — / Nivel 1 / fila F (hipótesis Mr. Jair: entrando a fábrica 1, lado derecho, mitad — rack 3~6. Por confirmar con etiqueta).
- Foto: IMG_6303 (+ IMG_6304 misma zona, rack vacío con troncal embolsada en techo). Hipótesis: rack de fila F (fábrica), posible F01/R03–R04.
- Ver también: tarjeta 11 (cómo se etiquetan las troncales de fábrica — el plan de lo que va dentro de estos chasis vacíos).
![[fotos/IMG_6303.jpg]]
![[fotos/IMG_6304.jpg]]
- [V] Rack 19" vacío, puertas desmontadas con film, 4 cajas blancas = probables chasis ODF vacíos sin conectores frontales.
- [V] Fibra amarilla monomodo embolsada en reserva sobre el riel, sujeción provisional con cinta. Cable negro cruzando sin gestión. Cartón = objeto extraño.
- Corrección clave: NO hay troncal MPO terminada. Troncal MPO = cable pre-terminado con conector rectangular 12/24F ya pulido; esto es pigtail/reserva esperando fusión.
- Para sellar en sitio: número de rack, contar hilos, ver conector, etiquetas TIA-606 [?].

## Ruta de origen de troncales (CONFIRMADA por Mr. Jair 10/12 + documentos)
- [D] Carriers → MMR (piso 2): punto de entrada SOMOS + TERCEROS, 3 tubos IMC 2" (1 vacío reserva).
- [D] MMR → Network Rooms: troncales 96H (`ODF MMR01 <> NR01`, `MMR01 <> NR02`, etc.), 2 por MMR en redundancia A/B.
- [D] NR → fábricas: cada fila F se alimenta desde su NR (`ODF NETA01 <> NR01 / NR05` en F01/R01).
- [D] Dentro de la fila: concentrador de spine (F01/R01 U45–46) → ODF propios por rack (U44–48: A/B, FE, CORE, LC).
- [?] Falta en sitio: esquina exacta de bajada por fábrica + etiqueta de origen de cada troncal.

## Mapa F = fábrica (del layout)
- F01 = fábrica 1 → SU1 Red: Core + HPS + gestión.
- F02 = fábrica 2 → SU2 Red: Core + CP/DL + gestión.
- F03 = fábrica 3 → leaf + spine.
- W01–W03 = white space GPU (8 racks c/u). M01/M02 = piso 2 MMR.
- ODF estándar: CommScope PPL-2U 2U MPO-12 (U47–48 de cada rack) [D].

## Tarjeta 3 — Interferencia anclaje vs tubería refrigerante [BORRADOR]
- Ubicación: [?] / [?] / [?] / plénum bajo piso / Nivel 1 / [?] (confirmar sala con Mr. Jair).
- Video: IMG_6191.MOV (fotograma 00:01). Plénum bajo piso técnico, 2 losetas levantadas.
![[fotos/frame_6191.jpg]]
- [V] Tubería principal de acero aislado 6–8" con válvula de mariposa de palanca azul + acoples ranurados; derivaciones PPR azul/verde con válvulas rojas; cable de tierra de cobre desnudo; rejilla de fondo.
- [V] La vertical de la pata del rack (marca amarilla) cae sobre el haz de tuberías: sin tiro libre hasta losa.
- Decisión tomada en campo: anular ese anclaje y sostener con los restantes.
- Criterio técnico: anclaje típico 4 varillas 3/8"–1/2" a losa con taquete/químico; quitar 1 redistribuye carga en 3 — válido solo con aval de ingeniería y registro de desviación; alternativas: desplazar rack, puente de reparto, base sísmica superficial.
- Riesgo que se evitó: perforar agua helada a presión = inundación de plénum + corto + parada de CRAHs.
- Tubería verificada (norma + fabricante):
  - Tubo azul = PP-R (tipo aquatherm blue) para agua helada en circuito cerrado — el azul es el color propio del sistema para cooling/data centers, no pintura.
  - Accesorios verdes = misma familia PP-R unida por termofusión (sin pegantes).
  - Tubo grande de acero con chaqueta plateada = red principal aislada; la chaqueta (aluminio/PVC) es protección mecánica + barrera de vapor (obligatoria bajo punto de rocío).
  - "Químico interno" = el agua helada lleva tratamiento (inhibidores/biocidas, a veces glicol); por eso perforarla contamina y corroe además de inundar.
  - Manerales rojos = cierres locales; palanca azul = seccionamiento principal.
  - Cómo confirmar en sitio: buscar etiqueta de tubería — agua helada = texto blanco sobre verde (ASME A13.1); si fuera rojo = red contra incendios, otro sistema.
- [?] Falta: ¿cómo quedó la maniobra final? ¿torque aplicado? ¿acta de desviación firmada?

## Tarjeta 4 — Refrigeración: gabinetes In-Row CRAH (arriba + abajo) [BORRADOR]
- Ubicación: [?] / fábrica [?] / [?] — confirmar sala con Mr. Jair (fotos del 30/11, gabinetes por entrar).
- Fotos: IMG_6193 (compartimento superior: eléctrica y control), IMG_6194 (trasera inferior: hidráulica).
![[fotos/IMG_6193.jpg]]
![[fotos/IMG_6194.jpg]]
- Corrección Mr. Jair 11/12: NO es rear-door — son gabinetes In-Row vistos de arriba y de abajo antes de entrar.
- Ver también: tarjeta 12 (frontal del mismo tipo de equipo, fila R46).
- [V 6193] Techo eléctrico en commissioning: borneras DIN, canaleta sin tapa, mazo suelto marcado a mano, batería cobre-aluminio de fondo.
- [V 6194] Hidráulica: impulsión+retorno azul, válvula modulante con actuador proporcional, drenaje de condensados, canaleta de control, tarjetas naranjas de instalador.
- Contexto investigado: In-Row = gabinete entre racks, toma aire del pasillo caliente y lo devuelve frío; trabaja con agua helada ~7/12 °C; la válvula modula caudal según temperatura.
- Cruce Fabricato: topología lista 25 CRAH + 8 CDU + chillers en COP; estas fotos serían la evidencia de campo de ese sistema [D? por confirmar modelo/placa].
- [?] Falta: placa de características (modelo/serial), setpoints, prueba de presión y detector de fugas.

### Ficha In-Row CRAH agua helada (valores típicos [web], confirmar placa)
- Qué es: gabinete de 300–600 mm que va ENTRE racks; toma aire del pasillo caliente, lo pasa por batería de agua helada y lo devuelve frío al pasillo frío.
- Cómo funciona: ventiladores EC de velocidad variable mueven el aire; la válvula modulante abre/cierra el agua según la temperatura; el condensado cae a bandeja y se drena. Control por Modbus/BACnet hacia BMS.
- Valores típicos: 12–58 kW sensibles por unidad (modelos CW comunes 27–53 kW); agua 7/12 °C; aire impulsado 20–24 °C; caudal 3.200–11.200 m³/h; alimentación 208–460 V trifásica.
- Tu parte (hardware): inspección visual, rejillas y filtros limpios, sin fugas bajo la unidad, drenaje libre, cableado peinado, alarmas en display (temp impulsión/retorno, % válvula, % fans). NO tocas: hidráulica, setpoints ni válvulas — eso es Clima/Facilities.
- Quién responde: Clima/Facilities = agua, presión, setpoints; tú = reporte temprano (fuga, ruido anormal de fan, alarma en display, condensado).
- Alarmas que te importan: fuga de agua, alta temp impulsión, fan fallado, válvula 100% abierta permanente (pide más frío del que hay).

## Tarjeta 5 — Rack alta densidad en staging (trasera) [BORRADOR]
- Ubicación: [?] — zona de staging/almacén, no sala final (confirmar con Mr. Jair).
- Ver también: tarjeta 11 (etiquetado de troncales en fábrica F02).
- Foto: IMG_6196 (30/11). Trasera de rack de alta densidad con refrigeración líquida, aún embalado en film.
![[fotos/IMG_6196.jpg]]
- [V] 2× PDU inteligente KAILES ZD Series (A+B, tomas C13/C19 vacías, display + RJ45 de gestión en la inferior).
- [V] 2× manifold inoxidable supply/return con quick-disconnects antiderrame, tapados, sin mangueras; toma principal 1–1.5" tapada.
- [V] Sin servidores visibles, sin cables, sin CDU, sin placa legible.
- Corrección Mr. Jair 11/12: este rack está en FÁBRICA (fila F, red) — NO van servidores Supermicro aquí. Se retira la hipótesis SYS-422GS para esta foto.
- Cruce corregido [D layout Equipos]: las filas F llevan ODF (760252003 PPL-2U MPO12 + XP 48/12) + SN2201 OOB + Q3400 leaf/spine + SN5610 (GFE/CORE/HPS) + SN4700 border + UFM + nodos HPS Supermicro ASG-1115S 1U (storage, F01/R10-R11). O sea: en fábrica NO hay GPU, pero SÍ hay Supermicro de storage.
- El agua/manifolds de la 6196 no calza con ningún equipo de aire de la fila (Q3400/SN5610/SN4700 son aire) [?] — queda por identificar contra el equipo real.
- [?] Falta: qué familia de equipos alimenta este rack en fábrica, placa del rack, ubicación final, foto frontal.
- Cruce fibra (BOM Cierre_3SU): troncales MPO8 APC 144F + jumpers MPO8 + paneles Propel PPL-2U — las troncales son MPO-8, no MPO-12. Corrige hipótesis anterior.
- Nuevos documentos 11/12: `APD_Fabricato_Rack_Layout` (Network_Room01/02 con ODFs a MMR1/2/3 + matriz de conexiones edge RTR/FW/ETB en 100G) + `Cierre_3SU` (BOM V12: cantidades pedidas vs requeridas).
- [?] Falta: placa del rack (P/N, kW), ubicación final, foto frontal.

## Tarjeta 6 — Bloque 07/12: fase mecánica FÁBRICA 2 [BORRADOR]
- Ubicación: SU2 / Fábrica 2 / filas B (NET-R-B01…B12 s/plano) / Nivel 1. Corrección Mr. Jair 11/12: es fábrica 2, NO área blanca.
- Fotos: IMG_6222 (plano FAB 02 Sala B en pared) → 6229 (tendido azul sin peinar).
![[fotos/IMG_6222.jpg]]
![[fotos/IMG_6223.jpg]]
![[fotos/IMG_6224.jpg]]
![[fotos/IMG_6225.jpg]]
![[fotos/IMG_6226.jpg]]
![[fotos/IMG_6227.jpg]]
![[fotos/IMG_6228.jpg]]
![[fotos/IMG_6229.jpg]]
- [V] Plano CONECTA: Sala B, NET-R-B01…B12, cotas de pasillo 1.17/1.56 m, marcas rojas 1/2 de montaje. B01 y B12 tramados = cabeceras/acometida.
- [V] Pasillos white space: racks Legrand + In-Row Vertiv intercalados (Rack-Clima-Rack), RPP-NET-03-A/B, busway Legrand XLCS 200 A/418 V aéreo, bandeja amarilla + malla + EMT.
<<<<<<< HEAD
=======
<<<<<<< HEAD
- [V] 6229 HALLAZGO: cobre azul colgando sin peinar, conectores expuestos al polvo, sin etiqueta, invadiendo pasillo. Material de punch-list: foto del problema 
 tubería roja PCI + EMT con cajas abiertas y conductores sueltos (verde/blanco), sin tapas ni peinado. Fase obra gris.
- 6232: canalización amarilla + malla con cobre azul en tendido 
=======
>>>>>>> 77f57a14a7378aace2e84f9d3998be686cca8f0f
- In-Row (ficha completa en tarjeta 4): gabinete entre racks, toma aire del pasillo caliente, lo cruza por batería de agua helada 7/12 °C y lo devuelve frío; fans EC + válvula modulante + drenaje; 12–58 kW por unidad.
- [V] 6229 HALLAZGO: troncales/cobre azul colgando sin peinar, conectores expuestos al polvo, sin etiqueta, invadiendo pasillo. Material de punch-list: foto del problema + foto de la corrección.
- Estado: RACK 01/02/03 con cinta temporal — sin TIA-606 aún.
- [?] Falta: qué significan los 1/2 rojos (¿orden de montaje?), fecha de corrección del tendido.
- 6231: MEP en techo — tubería roja PCI + EMT con cajas abiertas y conductores sueltos (verde/blanco), sin tapas ni peinado. Fase obra gris.
- 6232: canalización amarilla + malla con cobre azul en tendido (pulling), busway crema sobre la fila. Sin peinar ni certificar.
>>>>>>> 5db99ce (Ficha In-Row en T6 y T12 (ref T4))
- 6233: FiberGuide CommScope + doble busway A/B con whips naranja/azul bajando a cada rack, tudo vacío. Racks en film, sin TI.
![[fotos/IMG_6231.jpg]]
![[fotos/IMG_6232.jpg]]
![[fotos/IMG_6233.jpg]]

## Tarjeta 7 — Red contra incendios frena el despliegue [BORRADOR]
- Ubicación: SU1 / Fábrica 1 / pasillo F01/R05 48U [V etiqueta] / Nivel 1.
- Foto: IMG_6230.
![[fotos/IMG_6230.jpg]]
- [V] Tubería roja = red de rociadores NFPA 13 en montaje, SIN cabezas; no se distingue húmedo vs pre-acción (válvula en cuarto aparte, fuera de encuadre). Cero detección (sin VESDA/detectores), cero agente limpio (sin cilindros ni nozzles: FM-200/Novec/Inergen son gases, no líquidos).
- [V] Paró el despliegue: red incompleta + contaminantes de obra (polvo de concreto y rebaba metálica) con racks ya plantados y film no hermético.
- [V] Seguridad: técnicos en el último peldaño de la tijera (violación de altura), pasillo bloqueado sin ruta de evacuación.
- Para el deck: titular corto — "Sin cabezas, sin detección, sin gas: la sala no tiene protección operativa".

## Tarjeta 8 — PDU Raritan iX7 en rack vacío [BORRADOR]
- Ubicación: [?] — confirmar sala/fila (fotos 07/12 12:43).
- Fotos: IMG_6237, 6238, 6239 (mismo rack, tres encuadres).
![[fotos/IMG_6237.jpg]]
![[fotos/IMG_6238.jpg]]
![[fotos/IMG_6239.jpg]]
- [V] Rack 19" vacío 0U ocupadas + 1× PDU vertical 0U Raritan iX7 (PX3/PX4): C13 10 A + C19 16 A, breakers 16 A por rama, display apagado, ETH/sensores vacíos.
- [V] Acometida HO7RN-F 5G6.0 mm² (3F+N+PE, trifásica) hacia arriba, destino fuera de encuadre [?].
- [V] Sin segunda PDU visible (diseño A+B exige dos), sin tierra conectada, sin red OOB, sin etiqueta operativa. Solo MAC de fábrica para inventario/DHCP.
- Para dejarla operativa: verificar fases y torque → ETH a OOB + IP/SNMP/thresholds → hostname RACK-XX-PDU-A/B → sensores DX2 si aplica → etiquetar A/B y circuito → tapas en tomas libres.

## Tarjeta 9 — Galería eléctrica del área blanca [BORRADOR]
- Ubicación: área blanca / galería de potencia / piso técnico 600×600 / [?] fila.
- Fotos: IMG_6242 (techo: PCI en montaje), IMG_6243 (fila de armarios Legrand).
![[fotos/IMG_6242.jpg]]
![[fotos/IMG_6243.jpg]]
- [V 6242] Tubería roja PCI 2–2½" con Victaulic, tramo vertical ABIERTO (niple roscado al aire, sin rociador ni tapón) = sistema fuera de servicio, en obra. Jamás PCI húmedo sobre racks sin pre-acción + drenaje.
- [V 6243] Fila de armarios Legrand = RPP/PDU de fila: reciben trifásica del busway superior (400–800 A) y reparten a racks. Display apagado, un armario abierto con barras expuestas (no energizar así), canal amarilla vacía, latiguillo suelto en piso.
- [V] Señalización: triángulo de alta tensión + etiqueta de arco en cada puerta; porta-etiquetas de circuito vacíos = sin etiquetado operativo aún.
- Para dejarla viva: torque de barras → cubre-bornes → cerrar paneles → etiquetar circuitos as-built → aislamiento + termo → tensión y comisionado de medidores.
- Qué es una RPP: Remote Power Panel — tablero de distribución final de la fila. Recibe trifásica del busway/UPS y la reparte en circuitos ramales con breaker + medición por ramal hacia cada rack.
- Cómo fluye: acometida (busway 400–800 A o UPS) → barraje interno → breakers ramales (típ. 20–60 A 3F) → whips bajo piso o aéreo → PDU A/B del rack → fuentes de los equipos. Cada rack con doble cordón: A a una RPP (o sección A), B a otra — si cae un lado, el otro sostiene el 100%.
- Tu parte (hardware): verificar porta-etiquetas = circuito real, reportar breaker disparado, nunca rearmar sin saber por qué cayó, medir carga por fase para balancear A/B.
- Cruce plano 11/12 [D]: PLANTA_PRIMER_NIVEL muestra white spaces con corona perimetral montada y núcleo central VACÍO = filas GPU aún no montadas; galerías UPR/BTR adyacentes. La foto 6243 es la verificación en campo: potencia lista, centro esperando GPU. Mr. Jair tenía razón.

## Tarjeta 10 — Estación de fusión en Network Room 1 [BORRADOR]
- Ubicación: Network Room 1, cuadrante 1 / rack ODF bajo bajada amarilla / Nivel [?] (confirmar).
- Foto: IMG_6247.
![[fotos/IMG_6247.jpg]]
- [V] Mesa de fusión: maletín de fusionadora, isopropílico, , stripper, bandeja de empalme, planilla de hilos. Proceso: pelar → limpiar → arco ~2000 °C (meta <0.05 dB en OS2) → horno → peinar en bandeja → OTDR + registro.

- Cruce APD [?] hipótesis: candidatos en NR01 = feeders SAT 288F / IPC-TIGO-MEDIA-MIDE 96F a ODF-P1-CJ01…CJ05. Verificar con planilla de empalmes de la mesa o etiqueta del feeder.
- [V] Sala correcta: fibra amarilla separada de energía, trompetas con radio >30 mm, pasamuros a sala contigua (sellar cortafuego pendiente), mini-split + ventilador (clima sin balancear).
- Pendiente: certificar OTDR, etiquetar TIA-606, sellar pasamuros, retirar plásticos.
- Seguridad: recortes de fibra = vidrio; contenedor anti-pinchazos, gafas, nunca soplar.

## Tarjeta 11 — Chuleta de instalación F02-R12: TR193/TR194 [BORRADOR]
- Ubicación: SU[?] / Fábrica F02 / FAR / rack R12 / ODF U47. Rack aún embalado — lo de la hoja es planificado, NO verificado en físico.
- Foto: IMG_6273 (hoja bajo film, girar 90° para leer).
![[fotos/IMG_6273.jpg]]
- [V] Hoja "cables por bajante": izquierda 1 troncal, derecha 1 troncal + 4 cordones LC largos. Fuente: X10 corte 24/11 Rev. 03 30-nov.
- [V] TR193 UNGLULUCH-JAM020 20 m 2 ramas: U47 X01+X03 → N02/R01 U41-42 X03+X06.
- [V] TR194 UNGLULUCH-JAM012 12 m 2 ramas: U47 X02+X04 → N01/R01 U41-42 X03+X06.
- [V] Enlaces: Fábrica↔NET1 y Fábrica↔NET2 en LC. Intercalado X01+X03 / X02+X04 para equilibrar; destinos simétricos N01 vs N02.
- Regla de etiqueta: línea 1 = TRONCAL + PN + largo; línea 2 = U + cassettes origen → destino (sala/rack, U, cassettes).
- Para verificar en campo: buscar TR193/TR194 físicas saliendo del ODF U47 del R12 y cotejar letra por letra.
- Estado físico (ver tarjeta 2): los racks de fábrica llegan así — chasis ODF vacíos sin conectores + reserva embolsada en el techo esperando fusión. La chuleta es lo que va DENTRO cuando se vistan: troncales TR + cordones por la bajante derecha. Antes (T2) → plan (T11) → verificación física letra por letra.

## Tarjeta 12 — Frontal In-Row: fans, display y llave de obra [BORRADOR]
- Ubicación: [?] / fila R46 rack 01 (etiqueta colgante `R46-01-...` [V]) / [?] (R46 NO aparece en los 3 layouts Excel — es numeración de replanteo de obra; falta mapear contra ID de layout).
- Cruce con tarjeta 11 [? hipótesis]: la chuleta F02-R12 muestra la anatomía de una fila de fábrica (ODF en U47 + troncales a NET1/NET2). El In-Row R46-01 vive en ese mismo ecosistema: filas F con red arriba y clima intercalado (ver tarjeta 6: Rack-Clima-Rack). R46 podría ser numeración corrida de obra sobre varias filas F — verificar contra plano de replanteo.
- Foto: IMG_6279 (girar 90°).
![[fotos/IMG_6279.jpg]]
- [V] In-Row junto a rack Legrand en film. 5–6 fans EC tras la malla, detenidos, nuevos. Display táctil ~7" APAGADO con mica de fábrica + LED rojo apagado = sin energía, sin comisionar.
- Cómo funciona (ficha completa en tarjeta 4): agua helada 7/12 °C a la batería + fans EC de velocidad variable + válvula modulante por temperatura + drenaje de condensados; 12–58 kW por unidad; control por Modbus/BACnet al BMS.
- [V] Llave de la puerta aún en su bolsita colgando = entrega de obra, activo sin registrar.
- [V] Cero tubería visible en frontal (normal: el agua entra por trasera/inferior/superior).
- Circuito que describes, confirmado: agua helada de planta → (bajo loseta o aéreo) → conexiones traseras → batería → ventiladores cruzan aire del pasillo caliente y lo devuelven frío. La 6194 era la trasera de este mismo tipo de equipo.
- Ver también: tarjeta 4 (trasera y ficha técnica del In-Row).
- Pendiente: placa lateral (modelo/serial/DX o CW), pipetear + purga + estanqueidad, drenaje + bomba, energizar + setpoints, BMS/SNMP, retirar films, guardar llaves.

## Tarjeta 13 — Área Blanca 2: estado actual y enchaquetado [BORRADOR]
- Ubicación: Área Blanca 2 / piso técnico 600×600 / Nivel 1.
- Foto: IMG_6282.
![[fotos/IMG_6282.jpg]]
- [V] Enchaquetado al ~70%: ductos/tuberías con forro metálico, aún con plástico y sin remates. OJO: el enchaquetado protege el AISLAMIENTO térmico (barrera de vapor + mecánica), NO es protección contra incendios — esa es la tubería roja aparte.
- [V] 2 contratistas trabajando bajo piso (EMT, aterrizaje); escalera con cartón en patas (buena práctica); casco en el suelo (mala práctica EPP).
- [V] 3–4 racks en staging sobre estibas, sin anclar. Cero RPP montados. Loops azules en reserva colgando.
- [V] 2 losetas levantadas: plénum abierto donde entrará agua helada + drenajes + whips.
- Precisión: RPP = potencia eléctrica (no "RPP de refrigeración"); lo de clima se distribuye por CDU + manifolds. Y sí: clima de fábrica (In-Row aire) ≠ clima GPU (líquida directa al chip) — arquitecturas distintas.
- Avance: civil 90 / piso 95 / overhead 80 / bandejas 85 / potencia 60 / racks-RPP 5 / clima 0.
- Complemento IMG_6285: registro de piso abierto (~70×35 cm) con tubería enchaquetada visible dentro, zunchos azules, tramo superficialmente íntegro.
![[fotos/IMG_6285.jpg]]
- HALLAZGO: cartón como tapa provisional (prohibido en área blanca), basura/herramientas alrededor, sin delimitación. El tubo está bien; el entorno lo pone en riesgo (polvo a la cavidad, daño mecánico, barrera de vapor no verificable). Acción: delimitar → retirar cartón/basura → QA al jacket → limpieza profunda → tapa sanitaria definitiva. Sin eso, área blanca NO liberada.

## Tarjeta 14 — Fan-coil DX: serpentín y filtro (interior) [BORRADOR]
- Ubicación: [?] — interior de equipo, sin contexto de sala (foto cerrada con flash).
- Foto: IMG_6290.
![[fotos/IMG_6290.jpg]]
- [V] Serpentín cobre-aleta DX (expansión directa), soldaduras de campo hechas; succión aislada con Superlon 1-3/4" ID × 3/4"; filtro plisado instalado; tapa abierta para inspección.
- Matiz importante: esto es clima de CONFORT (fan-coil DX), no de precisión de sala TI. Va al informe como evidencia de HVAC general, no como refrigeración de racks.
- [?] Falta: a qué zona sirve, refrigerante, placa, estado de bandeja de condensados.

## Tarjeta 15 — Baterías de litio AMPACE para UPS [BORRADOR]
- Ubicación: sala eléctrica / cuarto UPS [?] (confirmar: BTR).
- Fotos: IMG_6292 (interior: 11 módulos + control), IMG_6294 (gabinete Ampace, cables en pulling).
![[fotos/IMG_6292.jpg]]
![[fotos/IMG_6294.jpg]]
- [V] Gabinete Ampace (litio LFP, JV de CATL): 11–12 módulos negros con fan propio, bornes +/−, QR de serie, cubre-barras naranja HV DC + seccionador rotativo + MCCB + BMS con CAN/RS485 al UPS.
- [V] Cables de potencia jalados pero SIN terminar: terminales al aire, sin ponchar/torquear, sin Megger, sin peinar, sin etiquetas. Eléctrica ~35%, mecánica ~85%.
- [V] Aclaración de marcas: AMPACE (baterías, con E) ≠ AMPAC ≠ TECAM (clima). La 6295/6296 NO eran baterías: TECAM = manejadora, switchgear Schneider.
- Ante falla: estos strings sostienen la carga en milisegundos hasta que entran los gensets del FSR.
- Pendiente: terminaciones + torque + Megger + BMS + firmware + pruebas + limpieza + etiquetado arc-flash.

## Pendientes generales
- [ ] Confirmar modelo ODF físico vs CommScope 760252003 del layout.
- [~] Nomenclatura de campo: la chuleta usa F02-R12 / N01-N02 / R01 (F=fábrica, N=network). Falta mapear contra GR/NR/NW del XIO.
- [~] Filas F = red (chuleta: ODF U47 + troncales LC a NET1/NET2). Falta: qué equipo con agua va en el rack de la 6196.
- [ ] Anclaje tarjeta 3: ¿cómo quedó la maniobra final? ¿acta firmada?
- [ ] In-Row tarjeta 4: placa (modelo/serial), setpoints.
- [ ] Conector troncal: ¿MPO-12 o MPO-24? ¿hilos por troncal?
- [ ] Tubo VACÍO MMR3: ¿sigue vacío?
