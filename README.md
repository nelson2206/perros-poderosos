# 🐾 Huellas Poderosa

Censo colaborativo de perros de la mina **La Poderosa** (Pataz, La Libertad).

Sube la foto de un perrito que veas en cualquiera de las 7 sedes, marca cada vez que lo vuelvas a ver, y entre todos construimos una base de datos que permite estimar si es un perro abandonado o si solo está paseando con dueño.

## Cómo funciona

1. **📸 Reportá un perro** desde el botón superior. Subís foto, nombre/apodo y la sede donde lo viste.
2. **👀 Lo vi** — cada vez que veas un perro ya censado, hacés click en el botón en su tarjeta. Te pregunta en qué sede y queda registrado con tu nombre y la hora.
3. **Clasificación automática** — el sistema cruza:
   - **# de sedes distintas** donde fue avistado (movilidad)
   - **# total de avistamientos**
   - **Bandera de urgencia** (herido/en peligro)
4. **Heatmap por sede** — muestra dónde se concentra la población canina.

### Reglas de clasificación

| Estado | Lógica |
|---|---|
| 🆕 Recién censado | Menos de 3 avistamientos |
| 🏠 Probable con dueño | Avistado en ≤2 sedes (rutina marcada) |
| 🏚️ Probable abandono | ≥3 sedes distintas o ≥10 avistamientos dispersos |
| 🚑 Atención urgente | Flag manual del reportero |

## Sedes registradas

Vijus · Cedro · Santa María · Paraíso · Hualanga · Montañita · Suyubamba

## Stack

- HTML + CSS + JS vanilla (sin build, sin backend)
- Persistencia en `localStorage` del navegador
- Tipografía Bebas Neue + Aleo
- Paleta oficial Minera Poderosa (charcoal + dorado + azul)

## Para usarlo

Solo abrí `index.html` en cualquier navegador moderno, o visitá la URL de GitHub Pages.

---

**Iniciativa de bienestar animal · Minera Poderosa S.A. · 2026**
