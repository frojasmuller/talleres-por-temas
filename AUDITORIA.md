# Auditoría de UX y accesibilidad

Revisión de la página "Talleres por temas" hecha el 7 de diciembre de 2026, en escritorio (1280 × 900) y en celular (390 × 844).

## Cómo se revisó

- **Accesibilidad automática:** axe-core 4, en cada vista y en cada pestaña.
- **Imágenes:** peso de lo que carga cada vista, imágenes sin carga diferida, imágenes mucho más grandes que el espacio donde se muestran.
- **Celular:** desplazamiento horizontal, botones y enlaces demasiado chicos, largo de cada página.
- **Lectura manual** de la navegación, los modales y el orden de los títulos.

No se hizo una prueba con lector de pantalla real ni con personas usuarias. La revisión automática encuentra cerca de un tercio de los problemas de accesibilidad. El resto requiere probar con personas.

## Lo que se encontró y qué se hizo

### Peso de las imágenes

| Vista | Antes | Después |
|---|---|---|
| Mundos digitales (todo junto) | 14,1 MB | se divide en pestañas |
| Galería de mundos digitales | incluida arriba | 1,8 MB (miniaturas) |
| Lo que vimos en sus redes | incluida arriba | 82 KB |
| Mensajes al mundo adulto (todo junto) | 3,6 MB | entre 0,2 y 0,9 MB por pestaña |
| Página de un kraft-scente | 0,8 MB | 0,17 MB |
| Todas las imágenes del sitio | 34 MB | 16 MB más 3,6 MB de miniaturas |

Qué se cambió:
- Todas las imágenes pasaron de JPG y PNG a WebP. Las que tenían fondo transparente lo conservan.
- Se fijó un tamaño máximo por carpeta: 1100 px para mundos, kraft-scentes y decoración, y 1200 px para redes.
- Se crearon miniaturas (carpetas `t/`) para la galería en carrusel, el reverso de las tarjetas y las redes. La imagen grande solo se carga al abrirla.
- Las tarjetas se redujeron a 340 px, porque nunca se muestran más grandes.
- Todas las imágenes tienen `loading="lazy"` y `decoding="async"`. Antes, 29 imágenes de Mensajes al mundo adulto se cargaban de inmediato.

Queda pendiente:
- Las fuentes de Google (5 familias) bloquean el primer dibujo de la página. Se podrían reducir a 3, o servir desde el repositorio.
- `index.html` pesa unos 270 KB porque guarda todos los datos. No es grave, pero si crece mucho conviene separar los datos en un archivo `datos.js`.

### Accesibilidad

| Problema | Gravedad (axe) | Dónde | Estado |
|---|---|---|---|
| Botones de imagen sin nombre accesible | Crítico | Redes y hallazgos del T5 | Corregido: `aria-label="Ver la imagen más grande"` |
| Contraste insuficiente (3,3 y 3,6 a 1) | Serio | Números de los platos y post-its de los kraft-scentes | Corregido: se quitó la transparencia y el texto pasó a 12 px en negrita |
| El nombre accesible no incluye el texto visible | Serio | Platos de los acuerdos (40 botones) | Corregido: "platos" quedó como texto oculto dentro del botón |
| Títulos que saltan de h1 a h3 | Moderado | Páginas de kraft-scentes | Corregido: pasaron a h2 con el mismo aspecto |
| No había enlace para saltar al contenido | No lo detecta axe | Todas | Agregado: "Saltar al contenido" aparece al usar el teclado |

Después de los cambios, axe no encuentra infracciones en ninguna vista ni pestaña.

Queda pendiente:
- Al cerrar un modal, el foco del teclado no vuelve al botón que lo abrió.
- Los textos alternativos de las fotos de mundos digitales son genéricos ("Mundo digital"). Sirven, pero una descripción breve de cada obra sería mejor para quien usa lector de pantalla.
- El modo oscuro no se revisó a fondo.

### Experiencia de uso

1. **Las páginas eran demasiado largas.** En celular, Mensajes al mundo adulto medía unos 21 000 px y Emociones y bienestar unos 18 000 px. *Se resolvió con pestañas:* cada tema muestra una parte a la vez. Las pestañas quedan fijas arriba al bajar y al final de cada parte hay un enlace a la siguiente. Cada pestaña tiene su propia dirección (por ejemplo, `#mundo-adulto/pancartas-a-diputados-y-senadores`), así que se puede enviar un enlace directo.
2. **Faltaba contexto para quien llega de afuera.** No se explicaba la investigación, quién la hace ni cómo se ordena la página. *Se agregó una presentación* que aparece la primera vez y queda en el menú como "Sobre el proyecto".
3. **No había forma de volver desde un kraft-scente.** *Se agregó* "← Todos los kraft-scentes" arriba de cada página de personaje.
4. **Una nota del inicio había quedado desactualizada.** Decía que solo había fotos de perritos y kraft-scentes. *Se corrigió.*
5. **Las pancartas eran un bloque de más de 30 carteles.** *Se dividieron* en tres pestañas, una por destinatario.

Queda pendiente, para decidir:
- **Pestañas vacías.** "Futuros" y "Cómo ven la adolescencia" dicen "Por agregar". Para alguien de afuera se ven como algo sin terminar. Conviene ocultarlas hasta tener el material.
- **Títulos largos de pestaña.** "Lo que creen que piensan los adultos de su mundo digital" ocupa mucho en la barra. Se podría acortar.
- **La repisa de frascos** sigue en otra página (otro artifact). Si el sitio se publica fuera de Claude, habrá que integrarla o copiarla al repositorio.

## Actualización: paleta y tipografías (7 de diciembre de 2026)

- Paleta nueva: #8FD5B7, #7ACBD0, #6394C0, #585FA5, #6C4F9A, con fondo #F3F6F7 y tinta #2B2748. El azul medio (#6394C0) no alcanza 4,5:1 ni con blanco ni con tinta oscura, así que solo se usa como decoración.
- Tipografías: Crimson Pro (títulos), DM Sans (texto) y Patrick Hand (textos de chicas y chicos). Pasamos de 5 familias a 3; Caveat y Kalam salieron.
- Se mantienen los colores que reproducen materiales reales (papel kraft, cordel, colores de las pancartas y de los platos).
- axe-core: 0 violaciones en 11 vistas, en modo claro y oscuro.
