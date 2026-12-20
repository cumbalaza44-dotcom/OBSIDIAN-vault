# 💰 Presupuesto y Control — Finanzas Personales Especialista

> Nota única. Señor reporta gasto → H.E.L.L.E.N. anota mismo día.

## 📐 Criterios

1. **Corte:** ciclo 25–25 (día de pago). Ciclo actual: 25 Nov–25 Dic.
2. **Fijos (9):** Arriendo, Alimentación, Servicios, Combustible, Deuda, Gym, Móvil, Hetzner+OpenRouter, Barbería = $1.925.000 tope (58,3%).
3. **Crecimiento (5):** Semillas ($660k/20%), Colchón meta ($1.925.000, aporte $400k/12%), Variables ($200k/6%), Buffer hogar ($65k/2%), Formación ($50k/1,5%) = $1.375.000 (41,7%).
4. **Método:** sobres día 25. Semillas primero, lo no separado no existe para gastar.
5. **Registro:** `fecha | concepto | categoría | monto`. Mercado va a Alimentación, no a Variables.
6. **Turnos rotativos:** 100% a Semillas hasta promediar 3 meses.
7. **Deuda:** solo cuota $450k/mes hasta colchón completo ($1.925.000). Luego evaluar abono extra con extracto.
8. **Semáforo:** 🟢 <90% tope, 🟡 90–100%, 🔴 >100%.
9. **Conciliación:** domingo rápido + cierre día 25. Desvíos >10% → ajuste ciclo siguiente.
10. **Meta norte:** 300M COP. Semillas no se tocan para gasto.

---

## ⚙️ REGLAS DE FUNCIONAMIENTO (estándar permanente)

> Estas reglas aplican a todos los ciclos futuros. No se modifican sin orden explícita de Mr. Jair.

### R1. Reporte de gasto
- Mr. Jair reporta por Telegram: fecha + concepto + monto (+ categoría si la sabe).
- H.E.L.L.E.N. anota el mismo día en la tabla del ciclo activo, clasifica al bolsillo correcto y actualiza Gasto/Disponible/% de ese bolsillo.
- Formato fila: `| DD/MM | concepto | Categoría | $monto |`
- Sin excepciones: todo gasto con dinero real queda registrado. Lo no registrado no existe para el cruce.

### R2. Mapa de categorías → bolsillo (fijo, no se improvisa)
| Si el gasto es... | Va al bolsillo |
|---|---|
| Arriendo mensual | Arriendo |
| Mercado, carnes, pollo, comida casa | Alimentación |
| Comida calle, antojos, salidas, Spotify, gaseosa, postre | Variables |
| Agua, luz, gas, internet, 4x1000, banco | Servicios |
| Gasolina, mantenimiento moto, repuestos, casco, aceite | Variables (moto) — tope compartido con Variables |
| Cuota deuda madre, cuota moto, préstamo | Deuda |
| Mensualidad gym, suplementos | Gym |
| Recarga, plan móvil | Telefonía móvil |
| VPS, APIs, dominios, IA | Hetzner + OpenRouter |
| Corte, barba | Barbería |
| Aporte mensual seguridad | Colchón |
| Capital trading, ads, negocio, herramientas productivas | Semillas |
| Curso, libro, certificación, examen | Formación |
| Ajuste hogar nuevo (2-3 meses) | Buffer hogar |
| Préstamo a tercero, gasto por otro (Don Iván, etc.) | Variables + nota `préstamo — retorno esperado DD/MM` |
| Ducha, cable, imprevisto casa | Variables |
- Duda de clasificación → Variables por defecto + nota, se reclasifica en conciliación dominical.

### R3. Descuento automático por gasto
1. Sumar monto a la columna **Gasto** del bolsillo.
2. Restar de **Disponible** del mismo bolsillo.
3. Recalcular **% usado** = Gasto ÷ Monto tope.
4. Actualizar semáforo (R7).
5. Actualizar **Total ciclo** y **Cruce total vs total**.
6. Si Disponible llega a $0 o negativo → 🔴 y aviso inmediato a Mr. Jair, no se toca otro bolsillo sin su orden.

### R4. Prohibiciones
- No mover plata entre bolsillos sin orden explícita.
- Semillas y Colchón nunca financian Variables.
- Variables agotado = no más variables hasta el 25, salvo orden explícita con bolsillo origen.
- No borrar filas de ciclos cerrados. Corrección = fila nueva con `ajuste +/−`.

### R5. Cierre de ciclo (día 25)
1. Congelar tabla del ciclo que cierra (no más filas).
2. Calcular: Ingreso − Gasto registrado = Saldo esperado. Comparar con saldo real → diferencia debe ser <1%.
3. Crear tabla nueva del ciclo entrante con Gasto=$0, Disponible=Monto tope.
4. Arrastrar a la nueva tabla: Colchón acumulado y Semillas acumuladas (no se resetean).
5. Reportar a Mr. Jair: gastado, disponible, semáforos 🔴, desvíos >10% y propuesta de ajuste.

### R6. Conciliación dominical (rápida)
- Revisar gastos de la semana, reclasificar dudosos, verificar semáforos.
- Variables se controla en 4 sobres semanales de $50k (ciclo 25-25 ≈ 4 semanas).
- Reporte corto: gastado semana, disponible por bolsillo, alertas 🔴.

### R7. Semáforo
- 🟢 Gasto <90% del tope. 🟡 90–100%. 🔴 >100% o disponible ≤$0.
- Todo 🔴 se reporta el mismo día con causa y propuesta.

### R8. Estándar meses futuros
- Montos tope se mantienen salvo orden de cambio (ej: Buffer hogar se apaga tras 2-3 meses → pasa a Semillas).
- Cuando Colchón llegue a $1.925.000: aporte $400k/mes pasa a Semillas → Semillas sube a $1.060.000/mes (32%).
- Deuda pagada total: cuota $450k/mes pasa a Semillas.
- Todo cambio de topes queda registrado con fecha y motivo en esta sección.

---

## 💰 Presupuesto base — Nov 2026 (reajuste desde cero)

**Salario neto:** $3.300.000 COP
**Turnos rotativos:** variable adicional pendiente (promediar cuando lleguen)

### 📌 BOLSILLOS Fijos mensuales — $1.925.000 (58,3%)

| Categoría            | Monto (% salario)      | Gasto (% usado)    | Disponible (% libre) |
| -------------------- | ---------------------- | ------------------ | -------------------- |
| Arriendo             | $550.000 (16,7%)       | $0 (0%)            | $550.000 (16,7%) 🟢  |
| Alimentación         | $400.000 (12,1%)       | $400.000 (100%)    | $0 (0%) comprado🟢   |
| Servicios            | $130.000 (3,9%)        | $0 (0%)            | $130.000 (3,9%) 🟢   |
| Combustible          | $120.000 (3,6%)        | $60.000 (50%)      | $60.000 (1,8%) 🟢    |
| Deuda                | $450.000 (13,6%)       | $450.000 (100%)    | $0 (0%) ✅ pagada     |
| Gym                  | $130.000 (3,9%)        | $0 (0%)            | $130.000 (3,9%) 🟢   |
| Telefonía móvil      | $35.000 (1,1%)         | $15.000 (43%)      | $20.000 (0,6%) 🟢    |
| Hetzner + OpenRouter | $60.000 (1,8%)         | $21.000 (35%)      | $39.000 (1,2%) 🟢    |
| Barbería             | $50.000 (1,5%)         | $22.000 (44%)      | $28.000 (0,8%) 🟢    |
| **Total fijos**      | **$1.925.000 (58,3%)** | **$968.000 (50%)** | **$957.000 (29,0%)** |

**Libre tras fijos:** $3.300.000 − $1.925.000 = **$1.375.000 (41,7%)**


### 🌱 Bolsillos de Crecimiento (41,7%) — $1.375.000

| Categoría | Monto (% salario) | Gasto (% usado) | Disponible (% libre) |
|---|---|---|---|
| Semillas | $660.000 (20%) | $690.000 (105%) | −$30.000 🔴 |
| Colchón (meta $1.925.000) | aporte $400.000 (12%) | $430.000 (108%) | −$30.000 🔴 |
| Variables | $200.000 (6%) | $680.900 (340%) | $0 — excedido −$480.900 🔴 |
| Buffer hogar | $65.000 (2%) | $0 (0%) | $65.000 (2%) 🟢 |
| Formación | $50.000 (1,5%) | $0 (0%) | $50.000 (1,5%) 🟢 |
| **Total crecimiento** | **$1.375.000 (41,7%)** | **$1.800.900** | — |


---

## 📅 Nov 2026 (parcial 25–30)

| Fecha    | Concepto         | Categoría       | Monto    |
| -------- | ---------------- | --------------- | -------- |
| 25/11    | Spotify          | Variables       | $19.000  |
| 25/11    | Comida calle     | Variables       | $8.000   |
| 26/11    | Comida calle     | Variables       | $4.000   |
| 26/11    | Carnes           | Alimentación    | $100.000 |
| 26/11    | Combustible      | Combustible     | $50.000  |
| 26/11    | Comida calle     | Variables       | $10.000  |
| 26/11    | Pago deuda madre | Deuda           | $150.000 |
| 27/11    | Pago moto        | Deuda           | $300.000 |
| 27/11    | Comida calle     | Variables       | $10.000  |
| 27/11    | Pago Don Iván    | Variables       | $180.000 |
| 27/11    | Impresión 3D     | Variables       | $20.000  |
| 28/11    | Comida calle     | Variables       | $5.000   |
| 28/11    | Cable            | Variables       | $40.000  |
| 28/11    | Comida calle     | Variables       | $15.000  |
| 28/11    | Comida calle     | Variables       | $12.000  |
| 29/11    | Comida calle     | Variables       | $10.000  |
| 29/11    | Ducha eléctrica  | Variables       | $80.000  |
| 29/11    | Telefonía        | Móvil           | $20.000  |
| 25–29/11 | Impuesto 4x1000  | Servicios/banco | $1.500   |
| 30/11    | Comida calle     | Variables       | $9.000   |
| 30/11    | comida calle     | variables       | $7.900   |

**Por categoría:**
- Deuda: $450.000 (madre $150k + moto $300k)
- Variables: $422.000 (Don Iván $180k + ducha $80k + cable $40k + resto $122k)
- Alimentación: $100.000 (carnes)
- Combustible: $50.000
- Móvil: $20.000
- Servicios/banco: $1.500

**Total gastado Nov: $1.043.500**
**En cuenta: $2.256.500** ✅

## 📅 Dic 2026

| Fecha | Concepto                                   | Categoría                      | Monto      |
| ----- | ------------------------------------------ | ------------------------------ | ---------- |
| 01/12 | casco seguridad                            | variables                      | 40.000     |
| 01/12 | comida calle                               | variables                      | 17.000     |
| 02/12 | comida calle                               | variables                      | 6.000      |
| 03/12 | barberia                                   | barberia                       | 22.000     |
| 03/12 | Mantenimiento moto                         | Variables                      | $100.000   |
| 03/12 | Comida calle                               | Variables                      | $67.000    |
| 04/12 | mercado                                    | mercado                        | $300.000   |
| 09/12 | OpenRouter modelos IA                      | Hetzner+OpenRouter             | $21.000    |
| 09/12 | comida calle                               | variables                      | 21.000     |
| 09/12 | casco nuevo (reposición, pérdida anterior) | Colchón $315k + Semillas $315k | $630.000   |


**Gastado fijos Dic:** $21.000 / $1.925.000
**Colchón:** $315.000 / $400.000 🔴 | **Semillas:** $315.000 / $660.000 🔴 | **Variables:** $251.000 / $250.000 🔴 | **Buffer:** $0 / $125.000 | **Barbería:** $22.000 | **Mercado/Alimentación:** $300.000

**Total Dic (18/12): $2.724.000** (parcial 1–9 $1.224.000 + TV $1.500.000)

## 🧮 TOTAL GENERAL REGISTRADO (18/12/2026)

- Nov 2026 (25–30): $1.051.400 (incluye comida $7.900 del 30/11)
- Dic 2026 (1–18): $2.724.000
- **Gran total: $3.775.400**

## 🔄 CICLO ACTUAL — Nov (25 Nov–25 Dic)

- Gastado ciclo (25 Nov–18 Dic): **$3.775.400**
- Cierre ciclo: 25 Dic ⚠️ gasto registrado ya supera el ingreso base de $3.300.000 — el TV explica $1.500.000 de eso. Revisar con el ingreso extra del 11/12.

## 🔁 CRUCE TOTAL vs TOTAL (6/12/2026 09:05)

- Ingreso ciclo: $3.300.000
- Saldo real (cuenta + efectivo): $1.707.000
- Gasto real: $3.300.000 − $1.707.000 = **$1.593.000**
- Gasto registrado: **$1.603.400**
- **Diferencia: +$10.400 a favor registrado** ✅ — prácticamente cuadra (dif. 0,6%, probable redondeo o 4x1000)
- Verificado 6/12 09:20: saldo real en cuenta confirmado $1.707.000 ✅
- Bolsillos: ignorados para este ejercicio (orden Mr. Jair)
- 09/12: +$21.000 OpenRouter → gasto registrado ciclo **$1.624.400**. Cruce pendiente de verificar con saldo real actual.
- 09/12 (2): +$21.000 comida calle Variables → gasto registrado ciclo **$1.645.400**. Cruce pendiente de verificar con saldo real actual.
- 09/12 (3): +$630.000 casco nuevo (Colchón $315k + Semillas $315k) → gasto registrado ciclo **$2.275.400**. Cruce pendiente de verificar con saldo real actual.

---


---


## 🏦 Deuda — seguimiento

- Cuota: $450.000 | Cuotas restantes: ~24 (por confirmar con extracto)
- Saldo total: por confirmar | Tasa: por confirmar

## 🛡️ Colchón — seguimiento

- Meta: $1.925.000 (1 mes fijos) | Actual: $0 | Falta: $1.925.000

## ⏭️ Pendientes

- [ ] Confirmar cuotas restantes deuda + tasa
- [ ] Primer promedio turnos rotativos (cuando lleguen)
- [x] Revisar en 30 días si alimentación $400k aguanta en lugar nuevo buen balance 
- [ ] Aprobar criterios 1–10
- [ ] Viernes 11/12: llega ingreso extra → tapar primero los −$30.000 de Colchón y −$30.000 de Semillas (casco), antes de cualquier otro uso
