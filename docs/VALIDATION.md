<p align="right"><strong>Español</strong> · <a href="VALIDATION.en.md">English</a></p>

# Validación y QA

[← Portada](../README.md) · [Ficha técnica](TECHNICAL_OVERVIEW.md) · [Documentación](README.md)

**Revisión documental del 17 de diciembre de 2026.** Cada campaña conserva su versión y su entorno. Las pruebas focalizadas pueden coincidir entre sí. Las cifras de distintas ejecuciones se presentan por separado.

## 1.0.5+59 · Integración local

| Qué se comprobó | Resultado observado |
| --- | --- |
| Catálogo definitivo | El lector recuperó 348 IDs en cada uno de los ocho idiomas. En total, 2.784 guías, 16.704 fichas y 66.816 explicaciones de movimientos. |
| Significado de los textos | La primera revisión conjunta examinó directamente 464 pasajes y resolvió 45 incidencias en español y una sincronización en japonés. Los cambios de equipo posteriores tuvieron revisión propia. |
| Interfaz en ocho idiomas | Se comprobaron 23.280 mensajes de interfaz en total y 1.293 entradas terminológicas por idioma. La revisión de 111 claves por idioma produjo 33 correcciones. |
| Presentación | 19 capturas de prueba con ambos temas, ancho reducido y escalado hasta el 130 %. La galería pública conserva las imágenes anteriores. |
| Persistencia en Windows Release | Tres sesiones con dos reinicios reales en un mismo perfil sintético. Se recuperaron la lectura de novedades, una nota y una copia personal. |
| Pruebas Flutter | 165 pruebas distintas superadas en la revisión del parche. Tras reorganizar los equipos, la comprobación final superó 20 pruebas focalizadas. Análisis Dart focalizado limpio. |

### Tres casos que se pueden contrastar

1. **Notas desde Batalla.** Guardar a Venusaur con naturaleza Modesta, 12 SP en PS y 20 en Ataque Especial. Tras reiniciar y cargar la nota, el Ataque Especial volvió a mostrar 154 con esa configuración.
2. **Idioma e identidad.** Cambiar de idioma con una ficha abierta y completar una carga anterior fuera de orden. Se corrigió una desincronización entre interfaz y glosario. En la revisión final se recorrieron las variantes A/B de Tatsugiri Curvada y la lectura en japonés.
3. **Selección y copia.** Se comprobó la precarga de Charizard X B de Dobles en Entradas y Batalla, y la persistencia independiente de la copia personal. También se verificó que Abomasnow base mostrase la Abomasita equipada con el icono correcto.

La lectura estructural abarca todas las ediciones. La revisión visual y semántica se hizo por muestras. El auditor general dejó avisos sobre datos canónicos, inventarios y categorías históricas. Los controles específicos de mensajes, términos y pantallas se completaron. Los ensayos de Windows no acreditan el funcionamiento de esta compilación en un teléfono Android.

[Recorrido del producto](PROGRESS.md) · [Mediciones de Windows](PERFORMANCE.md)

## Revisión multilingüe del 14 de noviembre

[Casos y matriz completa](SCENARIOS.md). Ocho idiomas, variante pt-PT, 64 capturas de 1.0.1 (24 Android y 40 HOST), 16 variantes visuales adicionales, 88 pruebas de interacción/almacenamiento en ocho ejecuciones separadas y 10 regresiones focales para las dos correcciones de texto. En la fecha de esta campaña, ambas correcciones estaban en revisión. Análisis de lib/test sin incidencias tras completar las dependencias del checkout de revisión. Los intentos previos se conservan. Ninguna cifra se añade a la suite global del 05/11.

Batería compartida focal sobre la revisión publicada: **207 pases, 0 fallos, salida 0; 8 min 36 s**, 12 archivos. Incluye auditorías independientes de Versus, contrato mínimo y ciclo de vida de 1HITKO, selectores/destinos de Batalla, notas, filtros, inicio de turno, Entradas, SQLite de Histórico y EV Lab/Modo Maestro. No es una suite global ni repite cada caso en ocho idiomas. Las fórmulas no cambiaron en la propuesta de textos.

## Evidencia de 1.0.1 del 5 de noviembre

| Comprobación | Entorno y resultado | Límite |
| --- | --- | --- |
| Suite global final, 05/11/2026 | HOST Windows, copia de la entrega 1.0.1/46, ejecución serial sin filtro: **13.706 pases, 0 fallos, 17 omisiones, salida 0; 92 min 48 s**. | Las omisiones son capturas opcionales; el total no es un porcentaje de cobertura. |
| Análisis y localización, 05/11/2026 | Análisis estático y comprobaciones i18n sin incidencias en la preparación final. | No demuestra comportamiento en hardware físico. |
| Pruebas focales, 05/11/2026 | 21 pases iniciales y 13 finales sobre la copia de entrega. | Ejecuciones separadas; no se añaden a 13.706. |
| Actualización 1.0.0/31 → 1.0.1/46 | Emulador Android API 36, x86_64, páginas de 4 KiB, instalación de release. Conservó equipo, nota con habilidad/SP, partida y preferencias de la fixture. | Datos sintéticos en un almacén propio. No acredita todos los datos históricos. |
| Recorridos nativos de 1.0.1/46 | Mismo emulador: notas en Batalla/Versus, elección de habilidad ausente, 1HITKO, Entradas, filtros de Biblioteca y reproducción/pausa/reanudación de audio. | No es prueba física, ensayo de Bluetooth ni benchmark. |
| Compatibilidad de 16 KiB | Comprobación estática de alineación ELF y empaquetado ZIP del artefacto. | Pendiente ejecución real con páginas de 16 KiB. |

Una actualización de una fixture nueva no resuelve un almacén anterior incompatible: ese caso sigue pendiente y sus datos se conservaron. No se afirma recuperación universal ni compatibilidad con cualquier estado previo.

Las capturas HOST de la [galería](GALLERY.md) se renderizan con widgets reales y datos ficticios; validan su presentación, no la ejecución del backend Android. No se añaden sus pruebas de captura al total global anterior.

## Evidencia histórica

| Campaña | Resultado y alcance conservados |
| --- | --- |
| Suite HOST, 20/09/2026 | **5.058 pases, 0 fallos, 0 omisiones, salida 0**. Serial y sin filtros; iniciada el 19 y aceptada a las 00:44 Europe/Madrid del 20. Ya no es el total actual. |
| Reparación focal de septiembre | 373 pases focales, con trazabilidad de 79 fallos previos. No constituye otra suite global. |
| Suite HOST, 14/09/2026 | 4.849 pases, 0 fallos y 0 omisiones, tras corregir una importación. |
| Comparación histórica de Versus | 104.091 escenarios, dentro del catálogo y alcance de esa campaña. |
| Validación histórica de 1HITKO | 361 formas y 12.987 pares atacante/defensor de esa campaña. |
| QA física histórica | POCO F5, Android 15: instalación, identidad, navegación, persistencia, apariencia y actualizaciones de entregas iniciales, incluida 1.0.0+2. No acredita 1.0.1/46. |

Las últimas tres campañas ya constaban en el escaparate de septiembre. El resumen público no identifica sus fechas exactas y revisiones completas: se conservan como antecedentes, no como mediciones recientes ni garantía del catálogo actual. Los intentos fallidos y sus revalidaciones permanecen en los registros privados.

## Comprobaciones pendientes

La prueba física de la compilación final en Android queda fuera de esta campaña. El audio prolongado, las páginas de 16 KiB y el almacén histórico incompatible conservan el estado de su revisión anterior. El [estudio de rendimiento](PERFORMANCE.md) distingue el emulador Android de Windows Release.

Play Console no se ha inspeccionado: canal efectivo, acceso de testers, códigos usados y certificado de subida registrado necesitan evidencia allí. Esto se refiere a los detalles de entrega; la ficha pública se comprobó de forma independiente el 14/11/2026, como se recoge a continuación.

## Enlaces públicos

El 05/11/2026, una petición HTTP anónima obtuvo **200** de la [política de privacidad](https://pokechampions-core-privacidad.pages.dev/) y del [perfil de contacto](https://github.com/DiegoARRFRA). La política pública todavía identifica la versión **1.0.0**: está accesible, pero su actualización editorial externa queda pendiente. El correo mostrado por la política no ha sido probado mediante envío.

En la revisión del **05/11/2026**, la consulta anónima de Google Play había devuelto HTTP **404**. Ese resultado histórico ya no describe la disponibilidad actual.

El **14/11/2026** se obtuvo la [ficha pública de Google Play](https://play.google.com/store/apps/details?id=com.pokechampionscore.external) mediante una petición sin iniciar sesión. Mostraba **POKECHAMPIONS CORE**, desarrollador **Rakull Dev**, una acción de descarga y la descripción de la primera versión pública: gratis, sin anuncios, sin compras integradas y sin registro. La portada enlaza ahora a esa ficha. Esta comprobación verifica la publicación de la ficha, no instala la app ni certifica cada dispositivo, territorio o versión posterior.

La política de privacidad también se volvió a consultar el 14/11/2026: sigue indicando versión 1.0.0. Su actualización editorial externa permanece pendiente.

## Comprobaciones del escaparate

El [verificador](../CONTRIBUTING.md#validación-del-showcase) revisa enlaces, anclas, mayúsculas, pares técnicos ES/EN, portadas y galerías en ocho idiomas, inventario, hashes y decodificación multimedia. La revisión visual y de información privada es independiente. La [documentación multimedia](../media/README.md) distingue procedencias y transformaciones. Estas comprobaciones no recompilan ni certifican la aplicación.
