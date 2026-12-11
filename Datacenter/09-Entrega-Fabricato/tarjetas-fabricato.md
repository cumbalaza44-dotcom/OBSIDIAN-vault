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
![[fotos/IMG_6303.jpg]]
![[fotos/IMG_6304.jpg]]
- [V] Rack 19" vacío, puertas desmontadas con film, 4 cajas blancas = probables chasis ODF vacíos sin conectores frontales.
- [V] Fibra amarilla monomodo embolsada en reserva sobre el riel, sujeción provisional con cinta. Cable negro cruzando sin gestión. Cartón = objeto extraño.
- Corrección clave: ; esto es pigtail/reserva esperando fusión.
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
- Foto: IMG_6196 (30/11). Trasera de rack de alta densidad con refrigeración líquida, aún embalado en film.
![[fotos/IMG_6196.jpg]]
- [V] 2× PDU inteligente KAILES ZD Series (A+B, tomas C13/C19 vacías, display + RJ45 de gestión en la inferior).
- [V] 2× manifold inoxidable supply/return con quick-disconnects antiderrame, tapados, sin mangueras; toma principal 1–1.5" tapada.
- [V] Sin servidores visibles, sin cables, sin CDU, sin placa legible.
- Corrección: con esta foto NO se puede afirmar que sea rack de nodos GPU ni su modelo — solo infra de potencia + agua. Para identificar: frontal sin puertas, placa lateral (P/N, kW), etiqueta de nodo/power shelf, CDU que lo alimenta.
- Cruce: W01/W02 (SU1/SU2 GPU) llevan SYS-422GS + ODF + SN2201 por rack (6 servidores c/u: 144/24 = 6 ✓ BOM Cierre_3SU); W03 (SU3) son los 8 racks GB300 NVL72 con power shelf 33 kW por busbar + CDU. El rack de la foto (PDUs + manifolds, sin busbar) calza con familia W01/W02 [D? por confirmar placa].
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
- [V] 6229 HALLAZGO: troncales/cobre azul colgando sin peinar, conectores expuestos al polvo, sin etiqueta, invadiendo pasillo. Material de punch-list: foto del problema + foto de la corrección.
- Estado: RACK 01/02/03 con cinta temporal — sin TIA-606 aún.
- [?] Falta: qué significan los 1/2 rojos (¿orden de montaje?), fecha de corrección del tendido.

## Pendientes generales
- [ ] Confirmar modelo ODF físico vs CommScope 760252003 del layout.
- [ ] Etiquetas reales: ¿GR/NR/NW o GPU-R/NET-R?
- [ ] Conector troncal: ¿MPO-12 o MPO-24? ¿hilos por troncal?
- [ ] Tubo VACÍO MMR3: ¿sigue vacío?
