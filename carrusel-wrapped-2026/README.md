# Carrusel OAJNU · Nuestro 2026 (estilo resumen anual)

Son 9 placas de 1080 × 1350 px (4:5), con estética de “resumen musical del año”: pistas, ecualizador, barra de reproducción y disco. Todo está en los colores y la tipografía del manual de marca de OAJNU. Las imágenes finales están en `png/`. Para editar, cambiá `wrapped.html` y volvé a exportar con `node render.mjs` (necesita Playwright).

| # | Placa | Fondo |
|---|-------|-------|
| 1 | Portada: Tu 2026 con OAJNU ya está listo | Naranja |
| 2 | 21 proyectos en un solo año | Cyan |
| 3 | +2800 participantes | Blanco |
| 4 | Top 5 de temas | Naranja |
| 5 | +160 voluntarios/as nuevos/as (“lanzamientos”) | Blanco |
| 6 | De gira: 23 voluntarios/as viajaron a otras sedes | Cyan |
| 7 | +180 alianzas en 8 provincias (“OAJNU feat.”) | Naranja |
| 8 | Cita: detrás de cada número… | Blanco |
| 9 | Cierre: ¿Qué momento pondrías en repetición? | Naranja |

## Texto del posteo

> Si nuestro 2026 fuera una playlist, la habríamos hecho entre miles. 🎧 Gracias a cada participante, voluntario/a y organización que le puso voz a este año. Contanos en comentarios qué proyecto te marcó y etiquetá a quien lo vivió con vos. ¡Nos vemos en 2027!

## Huecos para fotos

Las placas 2, 3 y 6 tienen marcos con línea punteada para poner fotos. Cada marco es un `<div class="hueco">…</div>` dentro de un `.marco`. Para poner la foto, se reemplaza ese div por `<img src="assets/NOMBRE.jpg" alt="…">`: se recorta sola (`object-fit: cover`) y se le puede agregar una silueta en PNG con fondo transparente.

| Placa | Huecos | Proporción |
|-------|--------|------------|
| 2 · Proyectos | 1 foto de participantes | cuadrada, de 1:1 |
| 3 · Participantes | 3 fotos tipo polaroid | casi cuadradas, de 1:1,1 |
| 6 · De gira | 1 foto de voluntarios/as viajando | cuadrada, de 1:1 |

Conviene que cada foto tenga al menos 900 px de lado.

Ya están puestas las fotos que mandó el equipo (`assets/foto-p2.jpg`, `foto-p3a/b/c.jpg` y `foto-p6.jpg`). Las recorté para centrar a las personas y sacar la marca de agua de OAJNU de las esquinas.

## Antes de publicar

- **Top 5 (placa 4):** confirmar con qué criterio está ordenado (por ejemplo, cantidad de proyectos o de participantes por tema). Como “los que más sonaron” se lee como un ranking, el orden tiene que tener respaldo. Si no hay un criterio claro, conviene sacar los números y presentarlo como “los temas que sonaron en 2026”.
- **Datos:** verificar los números finales (21 proyectos, +180 alianzas en 8 provincias, +2800 participantes, +160 voluntarios/as, 23 de gira).
- **Web (placa 9):** confirmar que la dirección sea www.oajnu.org.
- **Gráfico de la placa 6:** la ruta punteada es ilustrativa. No representa sedes ni recorridos reales.
