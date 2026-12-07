# Talleres por temas

Página de devolución de los talleres del proyecto de tesis doctoral *Devenir hombres en la era postdigital: masculinidades, adolescencia y radicalización en América Latina* (Fernanda Rojas Müller, Doctorado en Antropología, Pontificia Universidad Católica de Chile).

**Este repositorio es privado y contiene trabajos de estudiantes menores de edad, aunque estén anonimizados. No lo hagas público, no lo copies a otros servicios y no compartas las imágenes fuera del proyecto.**

## Cómo verla

Abre `index.html` en un navegador. No necesita servidor ni instalación. Si alguna función del navegador lo exige, desde esta carpeta:

```
python3 -m http.server 8000
```

y luego abre `http://localhost:8000`.

## Estructura

```
index.html      toda la página: textos, datos, estilos y código
frascos/        la repisa de frascos-mochila (página propia, enlazada desde Emociones)
tarjetas/       las 36 tarjetas del T4 y las 4 que crearon los estudiantes
mundos/         fotos de los mundos digitales (T4); en mundos/t/, las miniaturas
krafts/         fotos de los kraft-scentes (T2 a T6)
redes/          láminas de redes sociales del T5; en redes/t/, las miniaturas
perritos/       perritos de ropa del T1
deco/           pancartas, dibujos y fotos del T6
AUDITORIA.md    auditoría de UX y accesibilidad
```

Todas las imágenes están en WebP. Las miniaturas se usan en grillas y carruseles, y la imagen grande solo al abrirla.

## Cómo está armado `index.html`

La página es una sola. Se navega con la parte de la dirección después de `#`:

- `#sobre`: presentación del proyecto. Aparece la primera vez que alguien entra (se recuerda en el navegador).
- `#inicio`: el cordel con los seis talleres.
- `#adolescencia`, `#mundos-digitales`, `#futuros`, `#mundo-adulto`, `#emociones`: los cinco temas.
- `#tema/pestaña`: una pestaña dentro de un tema. Las pestañas se generan solas a partir de cada `S(['Título', contenido])`.
- `#kraft-<id>`: la página de un kraft-scente.

Los datos están en constantes, dentro del `<script>`:

| Constante | Qué guarda |
|---|---|
| `T` | los seis talleres |
| `EJES`, `SALE` | los cinco temas y qué taller alimenta cada uno |
| `KRAFTS` | cada kraft-scente: ficha, post-its, emociones, cómo se hizo |
| `TJ`, `PROPIAS` | las tarjetas del T4 |
| `MUNDOS` | cada mundo digital: fotos, tarjetas que usó y textos |
| `REDES`, `HALLAZGOS` | redes de los kraft-scentes y hallazgos del T5 |
| `ALGO` | "El algoritmo y yo", agrupado por tipo de respuesta |
| `CREEN` | lo que creen que piensan los adultos de su mundo digital |
| `PANC` | las pancartas del T6, por destinatario |

En los textos, `'q'` marca algo escrito o dicho por estudiantes (va entre comillas) y `'p'` marca una paráfrasis del equipo.

## Criterios de cuidado

Antes de agregar material, revisa que:

- no aparezcan nombres, apodos, iniciales, cursos ni nada que identifique al liceo;
- se tapen o difuminen caras de personas reales que no sean figuras públicas, firmas y cuentas de redes;
- no se publique letra manuscrita reconocible: se transcribe o se reconstruye;
- no se publique contenido sobre autolesiones, salud, identidad sexual o de género, ni conflictos familiares de estudiantes.

## Cómo trabajar en conjunto

1. Trabaja en una rama propia (`git checkout -b nombre-del-cambio`).
2. Haz cambios pequeños y describe en el commit qué cambiaste.
3. Abre un pull request para que Fernanda lo revise antes de unirlo a `main`.

## La repisa de frascos

`frascos/index.html` es una página independiente: los papelitos están dentro del mismo archivo y cada vez que se abre uno se le asigna al azar una letra manuscrita, un color de tinta y una inclinación. Comparte la paleta y las tipografías del resto del sitio, salvo en los papelitos. También existe como artifact aparte en Claude; si se cambia una, hay que copiar el cambio a la otra.
