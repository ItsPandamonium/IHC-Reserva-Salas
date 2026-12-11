# Evaluación de accesibilidad (Tabla 10)

Criterios: WCAG 2.2 AA. Contraste = (L1 + 0,05) / (L2 + 0,05), con luminancia relativa según WCAG.

## Técnica 1: contraste de colores

| Elemento | Texto | Fondo | Contraste | Mínimo | ¿Cumple? |
|---|---|---|---|---|---|
| Subtítulos de pantalla | #555555 | #FFFFFF | 7,46:1 | 4,5:1 | Sí |
| Texto de ejemplo (placeholder) | #777777 | #FFFFFF | 4,48:1 | 4,5:1 | No (por 0,02) |
| Pie «reservas encontradas» | #666666 | #FFFFFF | 5,74:1 | 4,5:1 | Sí |
| Etiqueta «Disponible» | #202020 | #FFFFFF | 16,29:1 | 4,5:1 | Sí |
| Etiqueta «Ocupado» | #202020 | #E8E8E8 | 13,30:1 | 4,5:1 | Sí |
| Texto de botones | #202020 | #D4D4D4 | 10,99:1 | 4,5:1 | Sí |
| Bordes de campos y botones | #777777 | #FFFFFF | 4,48:1 | 3:1 (1.4.11) | Sí |
| Fondo «Ocupado» vs. fondo «Disponible» | #E8E8E8 | #FFFFFF | 1,23:1 | 3:1 (1.4.11) | No (apoyado por texto «Ocupado») |
| Fondo del día seleccionado vs. blanco | #E5E5E5 | #FFFFFF | 1,26:1 | 3:1 (1.4.11) | No |

## Técnica 2: navegación por teclado (prototipo en Figma, modo Present)

| Código | Tecla | Resultado observado | Criterio WCAG | ¿Cumple? |
|---|---|---|---|---|
| A-03 | Tab / Shift+Tab | Sin efecto: no se alcanza ningún campo ni botón y no aparece foco | 2.1.1, 2.4.7 | No |
| A-03 | Orden del foco | No evaluable (el foco no ingresa) | 2.4.3 | No evaluable |
| A-03 | Trampa de teclado | No se produce | 2.1.2 | Sí |
| A-04 | Flecha derecha, Enter, Espacio | Avanzan a la pantalla siguiente | 2.1.1 | Parcial |
| A-04 | Flecha izquierda | Retrocede una pantalla | 2.1.1 | Parcial |
| A-04 | Esc | Sin efecto | — | — |
| A-04 | Interacción con elementos individuales | No posible con Tab | 2.1.1 | No |

Limitación: Figma no ofrece navegación con Tab en prototipos; el resultado refleja el prototipo y la herramienta.
