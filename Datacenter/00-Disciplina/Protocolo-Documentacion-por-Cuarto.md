---
created: 2026-12-08
tags: [datacenter, fabricato, documentacion, protocolo]
---

# 📐 Protocolo — Documentación por Cuarto (Fabricato)

> **Regla base:** un cuarto, una nota. Se escribe **estando en el cuarto**, no después.
> Si no lo viste con tus ojos, va marcado como tal.

---

## Por qué existe

La documentación de un DC no falla por falta de plantillas, falla porque se escribe de memoria tres días después. Este protocolo captura lo que **tú** observas mientras la construcción avanza, en el único momento en que la información es gratis: cuando estás ahí.

---

## Las tres marcas de origen (obligatorias)

Toda afirmación en la nota lleva una de estas tres etiquetas:

| Marca | Significa | Ejemplo |
|---|---|---|
| `[V]` | **Visto** con mis ojos | `[V] El tablero B tiene 3 breakers de 32A` |
| `[D]` | **Dicho** por alguien (nombre y rol) | `[D] Contratista Ruiz: esa línea es de respaldo` |
| `[?]` | **Supuesto** mío, sin confirmar | `[?] Este ducto debe ir al cuarto frío` |

Sin marcas, la nota se vuelve inútil en 2 semanas: no sabrás qué puedes usar para maniobrar y qué era una suposición.

---

## Cadencia

- **1 cuarto por turno.** No más. Un cuarto bien documentado vale más que siete a medias.
- **5–10 minutos por cuarto**, en el momento.
- Si algo no sabes, **no lo investigues ahí**: escríbelo como `[?]` y sigue. La investigación va después, en bloque.

---

## Estructura de cada nota

```
08-Cuartos/Cuarto-XX-Nombre.md
```

Campos fijos (la plantilla está en `_Plantilla-Cuarto.md`):

1. **Identificación** — número, nombre real, piso/ubicación, acceso (quién tiene llave)
2. **Qué es** — en una frase, como se lo explicarías a alguien que nunca entró
3. **Qué hace** — la función dentro del DC: ¿alimenta qué? ¿protege qué? ¿aloja qué?
4. **Cómo funciona** — el flujo de energía o de datos, paso a paso
5. **Qué lo alimenta / qué alimenta** — entradas y salidas, con nombres reales de tableros, UPS, switches
6. **Cómo se enciende y cómo se apaga** — secuencia, quién autoriza, qué se cae si lo haces
7. **Quién responde** — persona y cargo, no "el contratista"
8. **Riesgos observados** — lo que te haría daño o tumbaría el servicio
9. **Dudas abiertas** — los `[?]` pendientes de resolver
10. **Evidencia** — fotos, planos, ubicación de la nota en el mapa maestro

---

## Qué NO va aquí

- Procedimientos de maniobra → `06-Maniobras/`
- Inventario de equipos por serial → `04-Inventario/`
- Incidentes → `01-Incidentes/`
- Planos y topología → `07-Planos/`

Esta carpeta responde una sola pregunta: **¿qué es este cuarto y qué hace?** Cuando la responda, enlaza a las demás.

---

## Al terminar cada nota

1. Añadir la fila al índice `00-Indice-Cuartos.md`
2. `git add -A && git commit && git push` (el watcher ya lo hace, pero verifica)
3. Si encontraste algo que contradice el Mapa Maestro → anotarlo en `Mapa-Maestro-DC-Fabricato.md` como `⚠️ CONTRADICCIÓN`

---

## Relacionado

- [[Mapa-Maestro-DC-Fabricato]]
- [[Estandar-Operatividad-DC]]
- [[SOP-001-Maniobra-Estandar]]
