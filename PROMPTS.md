# Cómo pedir esta página (y sus variantes)

## 1. Prompt maestro (recrear o ampliar la bitácora)

> Crea un `index.html` autocontenido (HTML + CSS + JS, sin frameworks) que sea mi **bitácora de interfaz**: un portafolio-laboratorio personal donde se ve **en vivo** cada regla de diseño que tengo guardada.
>
> **Secciones:** 1) identidad propia vs. web genérica (con un interruptor), 2) radio concéntrico con sliders, 3) todas mis microinteracciones y transiciones, cada una con demo, “cuándo usarla” y código clave, 4) menús (push back, kebab popover, fold down y command palette funcional), 5) leyes de Fitts, Hick y Doherty con demo, 6) catálogo de efectos (demos de 3 o 4 + tabla de los 10 con veredicto), 7) método de los 8 documentos antes de programar con IA, 8) checklists de pulido visual y técnico/SEO interactivos que se guarden en `localStorage`.
>
> **Requisitos:** aplica mis reglas anti “web genérica hecha con IA”, el radio concéntrico y el checklist de pulido sobre la propia página. Tokens con variables CSS, modo claro/oscuro con transición que se expande desde el clic, selector de arquetipo que cambie acento, tipografía y radio. Respeta `prefers-reduced-motion`, sin scroll horizontal a 320 px, anillo de foco visible y Open Graph.
>
> **Entrega:** el HTML, `404.html`, `robots.txt`, `sitemap.xml`, un `README.md` con pasos para GitHub Pages y una imagen `og-image.png`. Revisa capturas en escritorio y en móvil antes de entregar.

## 2. Prompt para una variante por arquetipo

Adjunta el `index.html` actual y completa los corchetes:

> Usando este `index.html` como base, crea una **variante para el arquetipo [ARQUETIPO]**. Mantén la estructura y las demos, pero cambia el **sistema de diseño completo**: paleta [o “propón una”], tipografía [o “propón una que no sea Inter ni Geist”], radio, densidad, tono de los textos y contenido de ejemplo coherente con [PÚBLICO / RUBRO].
>
> Del catálogo de efectos elige **máximo 2** que calcen con este arquetipo, explica por qué y descarta el resto con su motivo. Pasa los checklists de pulido y técnico/SEO al final y dime qué ítems cumple.
>
> Guarda el resultado como `variantes/[arquetipo].html`.

## 3. Variantes listas para pedir

| Archivo | Arquetipo | Qué cambiar | Efectos que calzan |
|---|---|---|---|
| `variantes/portafolio.html` | Portafolio personal | Tono en primera persona, proyectos reales (LBWUS, inventario, biombos) | Tipografía cinética, acordeón de imágenes |
| `variantes/artesanal.html` | E-commerce artesanal | Fotos reales del producto, cálido sin crema+serif+terracota, foco en compra | Despiece animado, acordeón de imágenes |
| `variantes/institucional.html` | Institucional / salud | Alta legibilidad, contraste AA+, cero decoración, lenguaje claro | Ninguno o scrollytelling para un informe |
| `variantes/dashboard.html` | Dashboard interno | Densidad alta, tablas, estados con texto, radios chicos | Ninguno (solo microinteracciones) |
| `variantes/editorial.html` | Blog / editorial | Serif para títulos, medida de línea 60–70 caracteres, citas colgantes | Scrollytelling, parallax solo en portada |

Pide **una variante por conversación** y adjunta siempre el `index.html` base: así cada versión sale completa y consistente.

## 4. Frases que mejoran el resultado

- “Muéstrame primero la paleta y las tipografías antes de construir.”
- “Pásale los checklists de pulido y SEO y corrige lo que falle.”
- “Dame capturas en 375 px y 1280 px.”
- “Explícame en 2 líneas por qué elegiste cada efecto o por qué no usaste ninguno.”
- “Agrega un índice en `index.html` que enlace a todas las variantes.”
