# Entre palillos y panderos, la zambona de los iluminatis · v0.4.2

Cancionero navideño responsive. HTML, CSS y JavaScript sin dependencias. Borrador de revisión del contenido.

## Instalación y despliegue

- Descomprime el ZIP y sube su contenido (incluido `.nojekyll`) a la raíz del repositorio.
- GitHub: Settings → Pages → Deploy from a branch → main → / (root) → Save.
- No necesita npm ni compilación. Para probar en local, abre index.html o usa `python3 -m http.server 8000`. La PWA y el service worker necesitan HTTPS o localhost.
- **Antes de publicar en una web pública**, comprueba los derechos de reproducción de las letras y las traducciones. Los textos aportados se incluyen en esta edición de trabajo para revisión; su presencia en un cancionero no constituye autorización. No subir públicamente las letras sin derechos verificados.

## Novedades v0.4.2

- Todos los archivos están en la raíz, sin subcarpetas. Rutas HTML, manifest y precaché actualizados.
- Descomprime y selecciona los archivos individuales. Si GitHub no muestra `.nojekyll`, activa los archivos ocultos (Ctrl+H en Ubuntu) o créalo desde GitHub.
- Repertorio y preferencias sin cambios.

## Novedades v0.4.1

- Nuevo nombre oficial, conservando literalmente la grafía «zambona» indicada por el usuario. Actualizados cabecera, pie, título del navegador, nombre de la PWA y versión de caché.
- No se modifica el repertorio, los IDs, ni las preferencias guardadas.

## Novedades v0.4.0

- Incorporadas letras de los cancioneros y capturas aportados, Jaleo, Sirva tu cuna y Fiesta de Nochebuena. Se conserva Agua fresca de El Barrio como ficha distinta.
- 100 fichas, 88 con texto (incluyendo transcripciones, variantes y un texto parcial), 12 sin letra. No se afirma que todas estén completas ni sean 100 canciones únicas.
- Estribillos estructurados, búsqueda por título, alias, número, intérprete y texto; favoritos, tamaño de letra, modo canto, tema automático y caché sin conexión.
- IDs de duplicados reutilizados: 4 Jaleo (movido al bloque flamenco), 13 25 de diciembre, 15 Pampanitos verdes, 16 Canta, ríe y bebe. Los títulos anteriores se conservan como alias de 3, 2, 9 y 14. Las variantes 22, 58 y 98 siguen pendientes de decisión. Los recuentos por bloque cambian por la reclasificación.
- Las letras procedentes de PDF pueden contener erratas, cortes o estribillos abreviados. Revisión humana y derechos pendientes; no probado en móviles físicos.
- Caché actualizada a v0.4.2.

## Inventario

| Bloque | Fichas | Con texto |
|---|---:|---:|
| Tradicionales españoles | 19 | 19 |
| Populares andaluces | 15 | 14 |
| Zambombas jerezanas | 30 | 29 |
| Flamencos y actuales | 26 | 21 |
| Fiesta y sobremesa | 10 | 5 |

## Pendientes de letra o versión exacta

- 22. Los campanilleros
- 58. Mi alma no te la doy (Ramiré)
- 68. Alumbra el camino
- 69. La estrella
- 71. Vente pa’ Jerez
- 72. Ven, ven, ven
- 90. Nochebuena por bulerías
- 93. La historia de Elena
- 94. Desempiedra tu calle
- 95. Gerineldo
- 96. Yo tengo un cascabel
- 97. Mira cómo se pasea

## Estructura

- `index.html`: interfaz
- `estilos.css`: responsive y temas
- `datos.js`: fichas, fuentes, letras y estribillos
- `app.js`: búsqueda y navegación
- `icon.svg`, `icon-192.png`, `icon-512.png`: iconos
- `manifest.webmanifest`, `sw.js`: PWA

Para actualizar el repertorio, edita `datos.js`, conserva identificadores, actualiza el texto y sus partes y cambia la versión de caché. Los datos se guardan en localStorage, sin cuentas ni envío a servidor. Los enlaces a buscadores externos requieren conexión.
